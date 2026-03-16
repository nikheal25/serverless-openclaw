# How Serverless OpenClaw Works

A complete explanation of the project — what it is, why it exists, how its components fit together, and how data flows through the system.

---

## What Is This Project?

**Serverless OpenClaw** runs the [OpenClaw](https://github.com/openclaw/openclaw) AI agent on AWS serverless infrastructure. Instead of a server running 24/7 (which costs $15–25/month in idle compute), it starts a container only when a user sends a message, then shuts it down after a period of inactivity. The result is a fully featured AI agent that costs **under $1–2/month** for personal use.

Users interact with the agent through:
- **A web chat UI** (React SPA hosted on S3 + CloudFront)
- **A Telegram bot** (messages forwarded via webhook)

---

## Architecture at a Glance

```
User (Browser)        ──► CloudFront ──► S3 (React SPA)
                                         │
User (Telegram)       ──► Telegram API   │
                              │          │
                              ▼          ▼
                         API Gateway (WebSocket + REST)
                              │
                              ▼
                      Gateway Lambda (7 functions)
                         │         │
                         ▼         ▼
                    Lambda Agent   ECS Fargate Task
                    Container      (OpenClaw + Bridge)
                         │         │
                         ▼         ▼
                      DynamoDB   S3 (data)
```

---

## The Two Compute Modes

The system supports two compute paths, controlled by `AGENT_RUNTIME` in `.env`:

| Mode | Description | Best For |
|------|-------------|----------|
| `lambda` | OpenClaw runs directly inside a Lambda Container Image | Short tasks (< 15 min), lowest cost |
| `fargate` | OpenClaw runs inside an ECS Fargate Spot container | Long-running tasks |
| `both` | Lambda is primary; Fargate is fallback. Smart routing chooses automatically | Recommended (production) |

**Default:** `both` — Lambda handles most requests (1.35s cold start, $0 idle), Fargate handles `/heavy` or `/fargate`-hinted tasks.

---

## Component Breakdown

### 1. Web UI (`packages/web`)
- **React + Vite + TypeScript** SPA
- Hosted statically on **S3**, served globally by **CloudFront**
- Authenticates with **AWS Cognito** (email/password). Receives a JWT token on login
- Opens a **WebSocket** connection to API Gateway using `?token={jwt}` for real-time chat
- Uses `amazon-cognito-identity-js` for auth — no backend auth server needed

### 2. Telegram Bot (via Lambda)
- Users message the bot normally in Telegram
- Telegram delivers the message to API Gateway via a **webhook** (POST /telegram)
- The `telegram-webhook` Lambda processes the message and routes it to the agent
- Responses are sent back using the Telegram `sendMessage` API
- Users can link their Telegram account to their Web account with a 6-digit OTP so both share the same agent container

### 3. API Gateway (WebSocket + REST)
- **WebSocket API** handles real-time chat from the web UI
  - `$connect` route → validates Cognito JWT, stores connection in DynamoDB
  - `$default` route → forwards messages to the agent
  - `$disconnect` route → cleans up connection record
- **REST API (HTTP API)** handles:
  - Telegram webhook (POST `/telegram`)
  - Conversation history (GET `/conversations`)
  - Container status (GET `/status`)
  - Telegram account linking (`/link/*`)

### 4. Gateway Lambda (`packages/gateway`)
Seven small, single-purpose Lambda functions:

| Function | Trigger | Purpose |
|----------|---------|---------|
| `ws-connect` | WebSocket $connect | Validates JWT, stores connection ID |
| `ws-message` | WebSocket $default | Routes message to agent compute |
| `ws-disconnect` | WebSocket $disconnect | Cleans up connection from DB |
| `telegram-webhook` | REST POST /telegram | Receives and routes Telegram messages |
| `api-handler` | REST GET/POST /api/* | Conversation history, settings, linking |
| `watchdog` | EventBridge every 5 min | Stops idle/zombie Fargate containers |
| `prewarm` | EventBridge cron (optional) | Pre-warms containers before scheduled usage |

**Key pattern — `ws-message`:** When a message arrives:
1. Check DynamoDB `TaskState` for a running container
2. If running → forward message to Lambda Agent or Fargate Bridge via HTTP
3. If not running → send "Waking up..." to client, then call `ECS RunTask` or invoke Lambda Agent

### 5. Lambda Agent (`packages/lambda-agent`)
- A **Lambda Container Image** (Docker image pushed to ECR)
- Calls OpenClaw's `runEmbeddedPiAgent()` function directly — no separate process
- **ARM64 / Graviton** (cheaper + faster)
- Session state is persisted to **S3** between invocations (DynamoDB is used for concurrency control)
- Cold start: **~1.35s**. Warm start: **~0.12s**

### 6. ECS Fargate Container (`packages/container`)
- A Docker container running on **ECS Fargate Spot** (70% cost discount)
- Contains:
  - **OpenClaw** (the AI agent process)
  - **Bridge Server** (Express/Fastify HTTP server on port 8080)
- The Bridge server is the intermediary: Lambda sends messages to it via HTTP, it forwards them to OpenClaw's JSON-RPC WebSocket (port 18789), and streams responses back to the client via API Gateway callbacks
- **ARM64 / Graviton**, placed in a public subnet (no NAT Gateway needed)
- Auto-terminated after 15 minutes of inactivity by the watchdog Lambda

### 7. CDK Infrastructure (`packages/cdk`)
All AWS infrastructure is defined as code using **AWS CDK (TypeScript)**.

CDK Stacks and their dependency order:

```
SecretsStack + NetworkStack
        ↓
   StorageStack
        ↓
AuthStack  ComputeStack  LambdaAgentStack
        ↓
    ApiStack
        ↓
WebStack + MonitoringStack
```

| Stack | What It Creates |
|-------|----------------|
| `SecretsStack` | SSM Parameter Store entries for all secrets |
| `NetworkStack` | VPC, public subnets, security groups, VPC Gateway Endpoints |
| `StorageStack` | DynamoDB tables (5), S3 buckets (2), ECR repositories |
| `AuthStack` | Cognito User Pool + App Client |
| `ComputeStack` | ECS Cluster, Fargate task definition, IAM roles |
| `LambdaAgentStack` | Lambda Container Image function + IAM role |
| `ApiStack` | API Gateway (WebSocket + HTTP), all 7 Lambda functions |
| `WebStack` | S3 static hosting, CloudFront distribution |
| `MonitoringStack` | CloudWatch dashboard with 6 rows of metrics |

### 8. Storage

**DynamoDB (5 tables, all PAY_PER_REQUEST):**

| Table | Purpose |
|-------|---------|
| `Conversations` | Full chat history per user |
| `Settings` | User settings + Telegram linking records |
| `TaskState` | Which Fargate task is running for which user |
| `Connections` | Active WebSocket connection → user mapping |
| `PendingMessages` | Message queue during container cold start |

**S3 (2 buckets):**
- Static web assets (React build)
- Session data / backups (Lambda Agent sessions, OpenClaw data)

---

## How a Message Flows End-to-End

### Web UI → Lambda Agent (default path)

```
1. User types a message in the React web UI
2. React sends it over WebSocket to API Gateway
3. API Gateway triggers ws-message Lambda
4. Lambda checks DynamoDB TaskState for user
5a. Container running → invoke Lambda Agent Container directly
5b. No container → queue message in PendingMessages + start Lambda Agent
6. Lambda Agent calls OpenClaw (runEmbeddedPiAgent)
7. OpenClaw calls Anthropic/GPT API for LLM response
8. Lambda streams response chunks back through API Gateway WebSocket
9. React renders chunks as they arrive (streaming)
```

### Message During Cold Start (PendingMessages queue)

If a message arrives while the container is starting:
1. Lambda stores the message in `PendingMessages` table (5-minute TTL auto-cleanup)
2. Lambda sends "Waking up the agent..." to the client
3. Once the container/function is ready, it reads `PendingMessages` and processes them in order

---

## Security Model

| Layer | Mechanism |
|-------|-----------|
| **Web auth** | AWS Cognito JWT — verified on every WebSocket connect and REST call |
| **Telegram auth** | Webhook secret token header verifies requests came from Telegram |
| **Bridge auth** | Bearer token (`BRIDGE_AUTH_TOKEN`) required for all Bridge endpoints |
| **Container isolation** | Runs as non-root user (`openclaw`), Gateway port 18789 bound to localhost only |
| **Secrets** | All API keys stored in SSM Parameter Store SecureString — never in code or on disk |
| **IDOR prevention** | `userId` is always derived server-side from JWT or connectionId lookup — never from client input |
| **Network** | No NAT Gateway → Fargate gets a Public IP. Multi-layer defense (Security Group + Bearer token + TLS) protects the Bridge |
| **HTTPS everywhere** | CloudFront enforces HTTPS for Web UI; API Gateway uses TLS |

---

## Cost Model

Designed to run at **under $1–2/month** for personal use:

| Component | Cost |
|-----------|------|
| Lambda Agent (primary compute) | ~$0.01/month (100 requests × 1.5s) |
| ECS Fargate Spot (fallback) | ~$0.27–$1.11/month |
| API Gateway (WebSocket + HTTP) | ~$0 within free tier |
| DynamoDB (PAY_PER_REQUEST) | ~$0 at low volume |
| S3 + CloudFront | ~$0 within free tier |
| CloudWatch | ~$0 at low volume |
| **Total** | **~$0.01–$1.11/month** |

### Why So Cheap?

- **No NAT Gateway** — saves $33+/month
- **No ALB** — saved by using API Gateway ($18–25/month saved)
- **DynamoDB PAY_PER_REQUEST** — no reserved capacity
- **Lambda instead of always-on Fargate** — $0 idle cost
- **Fargate Spot** — 70% discount on Fargate price
- **Graviton (ARM64)** — 20% cheaper than x86 Fargate

---

## Local Development

```bash
npm install           # Install all dependencies
cp .env.example .env  # Configure AWS profile + region
npm run build         # TypeScript compile
npm run lint          # ESLint check
npm run format        # Prettier
npm run test          # Unit tests (~233 tests)
npm run test:e2e      # E2E tests — CDK synth (35 tests, needs AWS credentials)
```

Git hooks (Husky):
- `pre-commit` → build + lint + unit tests
- `pre-push` → E2E tests

---

## Project Structure

```
serverless-openclaw/
├── packages/
│   ├── shared/        # Shared TypeScript types, constants (TABLE_NAMES, BRIDGE_PORT)
│   ├── cdk/           # AWS CDK stacks (all AWS infrastructure)
│   ├── gateway/       # 7 Lambda handler functions
│   ├── container/     # Fargate container (Bridge server + OpenClaw)
│   ├── lambda-agent/  # Lambda Container Image (runs OpenClaw directly)
│   └── web/           # React SPA (Vite + TypeScript)
├── docs/              # Design docs, deployment guide, architecture
├── scripts/           # Helper scripts (deploy-image.sh, cold-start measurement)
└── Makefile           # Common operational commands
```

Organized as an **npm workspaces monorepo** with TypeScript project references for fast incremental builds.

---

## Further Reading

- [Architecture Design](architecture.md) — Deep-dive on network, DB schema, security
- [Deployment Guide](DEPLOY.md) — Step-by-step AWS deployment with IAM setup
- [Cost Optimization](cost-optimization.md) — Detailed cost analysis
- [Lambda Migration Journey](lambda-migration-journey.md) — How and why we moved to Lambda
- [User Guide](user-guide.md) — End-user quick start
