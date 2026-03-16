# Step-by-Step Deployment Guide

This guide walks you through deploying Serverless OpenClaw to AWS from scratch, including how to create the necessary AWS IAM user and permissions. Follow every step in order.

---

## Overview

Deployment takes approximately **30–45 minutes** on a clean AWS account.

**What you'll set up:**
1. AWS account + IAM user (if you don't have one yet)
2. Local tools (AWS CLI, Node.js, Docker, CDK)
3. Telegram bot (optional)
4. API keys (Anthropic / OpenAI etc.)
5. Deploy all AWS infrastructure with CDK
6. Push the Docker container image
7. Create a Cognito user account to log in
8. Verify everything works

---

## Part 1 — AWS Account & IAM Setup

### Step 1.1 — Create an AWS Account (skip if you already have one)

1. Go to [https://aws.amazon.com](https://aws.amazon.com) and click **Create an AWS Account**
2. Enter your email address and choose an account name
3. Enter a password and your contact information
4. Enter a credit card (required by AWS; charges only apply for usage)
5. Verify your phone number
6. Choose the **Free** support plan
7. Your account is ready — sign in to the [AWS Console](https://console.aws.amazon.com)

---

### Step 1.2 — Create an IAM User for Deployment

> **Why?** You should never deploy using your root AWS account. An IAM user with limited permissions is safer and the AWS CLI requires IAM credentials.

**Do this in the AWS Console:**

1. Sign in to [https://console.aws.amazon.com](https://console.aws.amazon.com)
2. In the search bar at the top, type **IAM** and click on it
3. In the left sidebar, click **Users**
4. Click **Create user** (top right)
5. Enter a username, e.g. `serverless-openclaw-deployer`
6. Click **Next**

---

### Step 1.3 — Attach Permissions to the IAM User

**Option A — Simplest (recommended):**

1. On the "Set permissions" page, select **Attach policies directly**
2. Search for and tick **`AdministratorAccess`**
3. Click **Next** → **Create user**

> ⚠️ `AdministratorAccess` gives full AWS account access. Fine for a personal/dev account — tighten permissions after your first deploy if needed.

---

**Option B — Least privilege (no quota issues):**

> AWS limits managed policies to **10 per IAM entity**. With 13+ services needed, you'll hit that quota every time. Use a **custom inline policy** instead — no limit applies.

1. Click **Next** → **Create user** without attaching any policies yet
2. Click the new user's name → **Permissions** tab → **Add permissions** → **Create inline policy**
3. Click the **JSON** tab and paste:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": "cloudformation:*", "Resource": "*" },
    { "Effect": "Allow", "Action": ["ec2:*", "ecs:*", "ecr:*"], "Resource": "*" },
    { "Effect": "Allow", "Action": ["dynamodb:*", "s3:*"], "Resource": "*" },
    { "Effect": "Allow", "Action": ["lambda:*", "apigateway:*"], "Resource": "*" },
    { "Effect": "Allow", "Action": ["cognito-idp:*", "cognito-identity:*"], "Resource": "*" },
    { "Effect": "Allow", "Action": ["ssm:*", "secretsmanager:*"], "Resource": "*" },
    { "Effect": "Allow", "Action": ["iam:*", "sts:*"], "Resource": "*" },
    { "Effect": "Allow", "Action": ["logs:*", "cloudwatch:*", "events:*", "scheduler:*"], "Resource": "*" }
  ]
}
```

4. Name it `OpenClawDeployPolicy` → click **Create policy**

---

### Step 1.4 — Create Access Keys for the IAM User

After creating the user:

1. Click on the user name you just created
2. Click the **Security credentials** tab
3. Scroll down to **Access keys** and click **Create access key**
4. Select **Command Line Interface (CLI)** as the use case
5. Tick the confirmation checkbox and click **Next**
6. Click **Create access key**
7. **Important:** Copy both values now — you will not see the secret again:
   - **Access key ID** (looks like: `AKIAIOSFODNN7EXAMPLE`)
   - **Secret access key** (looks like: `wJalrXUtnFEMIEK7MDENGbPxRfiCYEXAMPLEKEY`)

---

### Step 1.5 — Configure the AWS CLI

Open your terminal and run:

```bash
aws configure --profile serverless-openclaw
```

Enter the values when prompted:

```
AWS Access Key ID: <paste your Access Key ID>
AWS Secret Access Key: <paste your Secret Access Key>
Default region name: ap-southeast-2
Default output format: json
```

Verify it works:

```bash
aws sts get-caller-identity --profile serverless-openclaw
```

You should see your account ID and user ARN printed. If you get an error, double-check your access keys.

---

## Part 2 — Install Local Tools

### Step 2.1 — Install Node.js (v20 or later)

Check if already installed:
```bash
node -v   # Should show v20.x.x or higher
```

If not installed, download from [https://nodejs.org](https://nodejs.org) (choose the LTS version).

---

### Step 2.2 — Install Docker

Check if already installed:
```bash
docker --version
```

If not installed:
- **Mac:** Download [Docker Desktop for Mac](https://www.docker.com/products/docker-desktop/)
- **Linux:** Follow the [official Docker install guide](https://docs.docker.com/engine/install/)

After installing, make sure Docker is **running** (the whale icon in the menu bar on Mac).

---

### Step 2.3 — Install AWS CDK CLI

```bash
# Install (first time)
npm install -g aws-cdk

# Update (if already installed)
npm update -g aws-cdk

# Verify
cdk --version    # Should show 2.170.0 or higher (you have 2.1018.0 ✓)
```

---

## Part 3 — Clone and Configure the Project

### Step 3.1 — Clone the Repository

```bash
git clone https://github.com/<owner>/serverless-openclaw.git
cd serverless-openclaw
```

Replace `<owner>` with the actual GitHub username or org.

---

### Step 3.2 — Install Dependencies

```bash
npm install
```

---

### Step 3.3 — Configure `.env`

```bash
cp .env.example .env
```

Open `.env` in a text editor and fill in the values. Here is what every setting means:

```bash
# Core deployment settings
AWS_PROFILE=serverless-openclaw    # The IAM profile name you created in Step 1.5
AWS_REGION=ap-southeast-2          # Fixed to ap-southeast-2 per documentation

# Messenger integration
TELEGRAM_BOT_TOKEN=                # Telegram bot token (leave blank if not using Telegram)

# Runtime configuration (optional)
# FARGATE_CPU=1024                 # vCPU units for the fallback container (default: 1024)
# FARGATE_MEMORY=2048              # Memory in MB for the container (default: 2048)
# OPENCLAW_VERSION=latest          # Specific OpenClaw version to pull (default: latest)

# Predictive pre-warming (optional, disabled by default)
# Eliminates cold starts during these scheduled times by starting a container early
# PREWARM_SCHEDULE=0 9 ? * MON-FRI *     # e.g., Weekdays 9:00 AM UTC
# PREWARM_DURATION=60                    # Keep container alive for X minutes
```

Load the environment variables into your shell (run this in every new terminal session):

```bash
set -a; source .env; set +a
```

---

## Part 4 — Get Your API Keys

### Step 4.1 — LLM API Key (Required)

You need an API key from **one** of the supported LLM providers. See the full guide here: **[LLM_PROVIDERS.md](LLM_PROVIDERS.md)**

Quick summary:

| Provider | Sign-up URL | Key prefix | Recommended model |
|----------|------------|------------|-------------------|
| **Anthropic** ⭐ | [console.anthropic.com](https://console.anthropic.com) | `sk-ant-...` | `claude-sonnet-4-5-20250929` |
| **OpenAI** | [platform.openai.com](https://platform.openai.com) | `sk-proj-...` | `gpt-4o` |
| **DeepSeek** | [platform.deepseek.com](https://platform.deepseek.com) | `sk-...` | `deepseek-chat` |
| **Google Gemini** | [aistudio.google.com](https://aistudio.google.com/) | *(variable)* | `gemini-1.5-pro` |
| **Mistral** | [console.mistral.ai](https://console.mistral.ai/) | *(variable)* | `mistral-large` |
| **Ollama** | [ollama.com](https://ollama.com/) | *(local proxy)* | `llama3` |
| **OpenRouter** | [openrouter.ai](https://openrouter.ai) | `sk-or-v1-...` | Any model |

**Steps (same for all providers):**
1. Sign up at your chosen provider's URL above
2. Go to their **API Keys** section
3. Create a new key and copy it
4. Add a payment method / purchase credits on their platform
5. Save the key — you'll paste it in Part 7

> The `AnthropicApiKey` parameter in the deploy command accepts keys from **any** provider. The actual provider/model is configured in the Web UI after deployment.

---

### Step 4.2 — Telegram Bot Token (Optional)

Skip this if you only want the Web UI.

**How to create a Telegram bot:**

1. Open the Telegram app on your phone or desktop
2. In the search bar, search for **`@BotFather`** (the official bot, has a blue tick ✓)
3. Tap **Start** or send `/start`
4. Send the command: `/newbot`
5. BotFather will ask: **"Alright, a new bot. How are we going to call it?"**
   - Enter a display name, e.g. `Serverless OpenClaw`
6. BotFather will ask: **"Good. Now let's choose a username for your bot."**
   - Enter a username ending in `bot`, e.g. `serverless_openclaw_bot`
   - Must be unique globally — if taken, try another name
7. BotFather replies with a message containing your **HTTP API token**, e.g.:
   ```
   Done! Congratulations on your new bot. You will find it at t.me/serverless_openclaw_bot.
   Use this token to access the HTTP API:
   123456789:ABCdefGHIjklmNoPQRsTUVwxyZ
   ```
8. Copy that token (the `123456789:ABC...` part)
9. Open your `.env` file and paste it:
   ```bash
   TELEGRAM_BOT_TOKEN=123456789:ABCdefGHIjklmNoPQRsTUVwxyZ
   ```

> ⚠️ Keep this token private — anyone with it can control your bot.

If you don't want Telegram, leave `TELEGRAM_BOT_TOKEN` blank. You'll use `unused` as a placeholder value when deploying in Part 7.

---


## Part 5 — CDK Bootstrap (One-Time Setup)

**What is AWS and what is "CDK Bootstrap"?**
If you are completely new to AWS, think of AWS as a massive, empty digital plot of land you just signed up for. Before you can build your project (Serverless OpenClaw) on that land, you need to hire an automated construction crew and give them a place to store their tools.

Running the **CDK Bootstrap** command below is literally just telling AWS: *"Hey, create a secure storage locker on my land so the automated deployment crew has a place to temporarily put their files while building."*

It is secure, costs nothing, and only needs to be done once!

**Run CDK bootstrap:**
```bash
set -a; source .env; set +a
export ACCOUNT_ID=$(aws sts get-caller-identity --profile $AWS_PROFILE --query Account --output text)
npx -y cdk bootstrap aws://$ACCOUNT_ID/$AWS_REGION --profile $AWS_PROFILE
```

### What happens after bootstrap?
Once finished, you'll see a green checkmark saying `Environment bootstrapped.`! This means AWS has successfully prepared your account, and you are ready to send your infrastructure to the cloud. You only ever need to run this **once per AWS account per region**.

---

## Part 6 — Build the Project

Before we can deploy the stacks, the local source code needs to be compiled into executable files. CDK will then package these files up and send them to AWS.

### Step 6.1 — Install & Build TypeScript
> **Why did my build fail?** If you see errors like `tsc: command not found`, `vite: command not found`, or `Cannot find module '@serverless-openclaw/shared'`, it means you skipped downloading or compiling the base modules. Run these exact commands in order!

This compiles the AWS Lambda backend code from TypeScript into JavaScript. Because this project is a monorepo, **you must build the `shared` library first** before running the main build, or everything else will crash.

Run these exact commands one by one from your project root:
```bash
# 1. Install all required node modules
npm install

# 2. Build the shared library (Fixes the "Cannot find module '@serverless-openclaw/shared'" error)
npm run build -w packages/shared

# 3. Build the rest of the backend files
npm run build
```

### Step 6.2 — Web UI Placeholder Build

CDK's `BucketDeployment` requires `packages/web/dist/` to exist before it can deploy WebStack. Build a placeholder now — you will rebuild with real values in Part 8.5:

```bash
cd packages/web && npm install && npx vite build && cd ../..
```

---

## Part 7 — Deploy the SecretsStack First

The SecretsStack stores all sensitive values in AWS SSM Parameter Store. It **must** be deployed before all other stacks.

### Step 7.1 — Set your Keys

Before running the deployment, tell your terminal what your Anthropic and Gateway keys are.

**`AnthropicApiKey`**: This architecture is explicitly configured to use Anthropic's Claude. You MUST provide a valid API Key (e.g. `sk-ant-api03-...`).
**`OpenclawGatewayToken`**: Optional. If you are just building a standalone personal Telegram bot (highly recommended), type `unused`.

Paste your Anthropic key below and run it to export it into the terminal:

```bash
export ANTHROPIC_API_KEY="sk-ant-api-your-key-here"
export GATEWAY_TOKEN="unused"
```

### Step 7.2 — Run the deployment

> 💡 **Wait, how does this command actually work? Where is the Telegram Bot Token?**
> Here is a breakdown of what the bash script below actually does under the hood:
> 1. `set -a; source .env; set +a` reads your `.env` file (where you put your `TELEGRAM_BOT_TOKEN` in Step 3) and temporarily loads it into the terminal's memory.
> 2. The `${TELEGRAM_BOT_TOKEN:-unused}` syntax is a special **Bash Terminal parameter expansion trick**. It dynamically tells your Mac: *"Extract the TELEGRAM_BOT_TOKEN from my `.env` file and insert it here as a string. BUT, if I left it completely blank, gracefully insert the string `unused` instead."*
> 3. Your terminal automatically evaluates these variables (`$ANTHROPIC_API_KEY`, `$GATEWAY_TOKEN`, `${TELEGRAM_BOT_TOKEN:-unused}`) and swaps them with the real text *before* AWS CDK even starts executing.
> 4. AWS CDK intercepts those literal strings and permanently saves them securely into the AWS Systems Manager (SSM) Parameter Store in the cloud.

Run this command exactly as written. You **do not** need to manually alter this command block since it dynamically reads your `.env` file!

```bash
set -a; source .env; set +a
cd packages/cdk

npx -y cdk deploy SecretsStack \
  --parameters "BridgeAuthToken=$(openssl rand -hex 32)" \
  --parameters "OpenclawGatewayToken=$GATEWAY_TOKEN" \
  --parameters "AnthropicApiKey=$ANTHROPIC_API_KEY" \
  --parameters "TelegramBotToken=${TELEGRAM_BOT_TOKEN:-unused}" \
  --parameters "TelegramWebhookSecret=$(openssl rand -hex 32)" \
  --require-approval never \
  --profile $AWS_PROFILE
```

> **Note about warnings:** You may see a wall of yellow text warning you about `installLatestAwsSdk`. This is completely normal and safe to ignore. It is a known quirk where CDK alerts you that it is using the default built-in AWS SDK inside its native Lambda functions to save your secrets.

> After this first deploy, CDK automatically securely stores and reuses these secret values on all future deploys — you don't need to pass them again.

---

## Part 8 — Deploy All Remaining Stacks

```bash
cd packages/cdk
npx -y cdk deploy --all --profile $AWS_PROFILE --require-approval broadening
```

CDK will show you a list of changes and ask for confirmation before creating resources that broaden security access. Type `y` when prompted.

This step takes **10–20 minutes** on first deploy.

When it finishes, CDK prints **Output values** — save these:

```
ApiStack.HttpApiEndpoint = https://xxxxxxxx.execute-api.ap-southeast-2.amazonaws.com
ApiStack.WebSocketApiEndpoint = wss://xxxxxxxx.execute-api.ap-southeast-2.amazonaws.com/prod
AuthStack.UserPoolId = ap-southeast-2_XXXXXXXXX
AuthStack.UserPoolClientId = xxxxxxxxxxxxxxxxxxxxxxxxxx
WebStack.WebAppUrl = https://xxxxxxxxxxxx.cloudfront.net
StorageStack.EcrRepositoryUri = 123456789012.dkr.ecr.ap-southeast-2.amazonaws.com/serverless-openclaw
```

---

## Part 8.5 — Rebuild the Web UI with Stack Outputs

The Web UI needs four environment variables baked in at build time. These values come from the stacks you just deployed — they did not exist during the placeholder build in Step 6.2.

### Step 8.5.1 — Get the values

Copy the four output values from the CDK deploy output above:
- `AuthStack.UserPoolId` → `VITE_COGNITO_USER_POOL_ID`
- `AuthStack.UserPoolClientId` → `VITE_COGNITO_CLIENT_ID`
- `ApiStack.HttpApiEndpoint` → `VITE_API_URL`
- `ApiStack.WebSocketApiEndpoint` → `VITE_WS_URL`

### Step 8.5.2 — Rebuild and redeploy

Replace the placeholder values below with your actual stack outputs, then run:

```bash
cd packages/web

VITE_COGNITO_USER_POOL_ID=ap-southeast-2_XXXXXXXXX \
VITE_COGNITO_CLIENT_ID=xxxxxxxxxxxxxxxxxxxxxxxxxx \
VITE_API_URL=https://xxxxxxxx.execute-api.ap-southeast-2.amazonaws.com \
VITE_WS_URL=wss://xxxxxxxx.execute-api.ap-southeast-2.amazonaws.com/prod \
npx vite build

cd ../..
```

Then upload the new build and invalidate the CDN cache:

```bash
set -a; source .env; set +a
make deploy-web
```

> **How do I verify it worked?** Open the CloudFront URL from `WebStack.WebAppUrl`. If you see a login page without any console errors, the build is correct. If you see `Both UserPoolId and ClientId are required` in the browser console (F12), the VITE_ variables were not set — rebuild.

---

## Part 9 — Build and Push the Docker Image

> **This step is required.** Without a Docker image in ECR, the Fargate agent container cannot start. If you skip this, sending a message in the chat will show "Waking up the agent..." forever and the ECS task will fail with `CannotPullContainerError`.

The Fargate container needs a Docker image pushed to ECR.

### Step 9.1 — Authenticate Docker with ECR

```bash
set -a; source .env; set +a
export ACCOUNT_ID=$(aws sts get-caller-identity --profile $AWS_PROFILE --query Account --output text)

aws ecr get-login-password --region $AWS_REGION --profile $AWS_PROFILE \
  | docker login --username AWS --password-stdin \
    $ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com
```

### Step 9.2 — Build and Push

Run the deployment script to build and push the image:
```bash
./scripts/deploy-image.sh
```

---

## Part 10 — Register the Telegram Webhook (Optional)

If you set up a Telegram bot, register it now:

```bash
# From the project root (reads SSM secret automatically)
make telegram-webhook
```

---

## Part 11 — Create Your First User Account

You need a Cognito user to log in to the Web UI.

Run the following Make command to create and verify your user:
```bash
make user-create EMAIL=you@example.com PASS="YourPassword1!"
```

Password requirements: at least 8 characters, uppercase, lowercase, number, and special character.

---

## Part 12 — How to Test the Deployment

Once everything is deployed, you need to verify it actually works.

### Test 1: Open the Web UI
1. Go to your terminal and find the CloudFront URL printed in the CDK output (it looks like `https://xxxxxxxxxxxx.cloudfront.net` from `WebStack.WebAppUrl`).
2. Open that URL in your web browser.
3. Log in using the email and password you just created in Part 11.
4. Send a chat message (e.g. "Hello!").
5. The very first time you do this, you should see **"Waking up the agent..."**. This is completely normal (called a Fargate "cold start").
6. Wait 30–70 seconds. The agent should successfully reply to you.

### Test 2: Test the Telegram Bot (Optional)
If you connected a Telegram bot in Part 4:
1. Open the Telegram app and search for your bot's username.
2. Send the command `/start` or any regular message.
3. You should see a "Waking up" message, followed shortly by the agent's AI response.

### Step 12.3 — Check Logs (If Something Is Wrong)

```bash
# Fargate container logs
aws logs tail /ecs/serverless-openclaw --follow --profile $AWS_PROFILE

# Lambda function logs
aws logs tail /aws/lambda/serverless-openclaw-ws-message --follow --profile $AWS_PROFILE

# List running ECS tasks
aws ecs list-tasks --cluster serverless-openclaw --profile $AWS_PROFILE
```

---

## Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `Cannot find module '@serverless-openclaw/shared'` | Failed to build the shared package. | Run `npm run build -w packages/shared` before `npm run build`. |
| `Cannot find asset at .../packages/web/dist` | Web UI not built | Run `cd packages/web && npx vite build` |
| `SSM parameter not found` | SecretsStack not deployed | Deploy SecretsStack first (Part 7) |
| SecretsStack in `DELETE_FAILED` state | Previous deployment failed | Run `aws cloudformation delete-stack --stack-name SecretsStack --profile $AWS_PROFILE` and re-deploy |
| `The parameter already exists` during SecretsStack deploy | Leftover secrets from an interrupted/failed previous deployment | Run **`aws ssm delete-parameters --names /serverless-openclaw/secrets/bridge-auth-token /serverless-openclaw/secrets/openclaw-gateway-token /serverless-openclaw/secrets/anthropic-api-key /serverless-openclaw/secrets/telegram-bot-token /serverless-openclaw/secrets/telegram-webhook-secret --profile $AWS_PROFILE`** and re-deploy |
| Fargate task fails to start | Docker image not pushed | Push the image (Part 9) |
| Telegram webhook not responding | Webhook URL not registered | Run `make telegram-webhook` |
| `NoCredentialProviders` | AWS profile not loaded | Run `set -a; source .env; set +a` |

---

## Disaster Recovery: "My Environment is Stuck/Broken"

If you try to run `cdk destroy` and receive an error like:
`Role arn:aws:iam::...:role/cdk-hnb659fds-cfn-exec-role is invalid or cannot be assumed`
And bootstrapping fails with `BucketNotEmpty`, your CDKToolkit is broken. **Run this exact sequence of commands to unbrick your AWS account:**

```bash
# 1. Find the name of the stuck S3 bucket blocking the deployment
aws s3 ls --profile serverless-openclaw
# Look for a bucket named: cdk-hnb659fds-assets-<YOUR-ACCOUNT>-<REGION>

# 2. Empty and delete the bucket (Replace the bucket name below with your actual bucket name)
export BUCKET_NAME="cdk-hnb659fds-assets-275040121138-ap-southeast-2"
export AWS_PROFILE=serverless-openclaw
aws s3api delete-objects --bucket $BUCKET_NAME --delete "$(aws s3api list-object-versions --bucket $BUCKET_NAME --query='{Objects: Versions[].{Key:Key,VersionId:VersionId}}')" || true
aws s3api delete-objects --bucket $BUCKET_NAME --delete "$(aws s3api list-object-versions --bucket $BUCKET_NAME --query='{Objects: DeleteMarkers[].{Key:Key,VersionId:VersionId}}')" || true
aws s3 rb s3://$BUCKET_NAME --force --profile serverless-openclaw

# 3. Delete the broken Toolkit stack mapping in AWS
aws cloudformation delete-stack --stack-name CDKToolkit --region ap-southeast-2 --profile serverless-openclaw

# 4. Wait 10 seconds, then successfully reinstall the CDK Toolkit from scratch
export ACCOUNT_ID=$(aws sts get-caller-identity --profile $AWS_PROFILE --query Account --output text)
npx -y cdk bootstrap aws://$ACCOUNT_ID/ap-southeast-2 --profile serverless-openclaw
```
Once you reach step 4 and see the green checkmark, your environment is fixed and you can deploy again.

---

## Updating After Code Changes

```bash
# Rebuild TypeScript
npm run build

# Rebuild Web UI
cd packages/web && npx vite build && cd ../..

# Redeploy all stacks (secrets are auto-reused)
cd packages/cdk
npx cdk deploy --all --profile $AWS_PROFILE
```

To update just the Fargate Docker image (e.g. new OpenClaw version):
```bash
./scripts/deploy-image.sh

# Stop running tasks so the next request uses the new image
aws ecs list-tasks --cluster serverless-openclaw --profile $AWS_PROFILE
aws ecs stop-task --cluster serverless-openclaw --task <TASK_ARN> --profile $AWS_PROFILE
```

---

## Tearing Down Everything

> ⚠️ **Warning:** This permanently deletes all DynamoDB data. Back up anything you need first.

```bash
cd packages/cdk
npx cdk destroy --all --profile $AWS_PROFILE
```

---

## What the IAM Roles Do (Created Automatically by CDK)

CDK automatically creates these IAM roles — you don't need to create them manually. Here's what they do:

### `gateway-lambda-role` (used by all 7 Lambda functions)
- Read/write DynamoDB tables (`serverless-openclaw-*`)
- Start/stop/describe ECS tasks on the serverless-openclaw cluster
- `iam:PassRole` on the Fargate task and execution roles
- Send messages to API Gateway WebSocket connections
- Read secrets from Secrets Manager (`serverless-openclaw/*`)

### `openclaw-task-role` (used by the Fargate container)
- Read/write DynamoDB tables
- Read/write/list S3 data bucket
- Read SSM Parameter Store parameters (`/serverless-openclaw/*`)
- Read LLM API keys from Secrets Manager (`serverless-openclaw/llm-*`)
- Send messages to API Gateway WebSocket connections

### `openclaw-exec-role` (ECS execution — used by AWS, not your code)
- Pull Docker images from ECR
- Write logs to CloudWatch Logs

### `lambda-agent-role` (used by the Lambda Agent Container)
- Read/write S3 (session persistence)
- Put metrics to CloudWatch
- DynamoDB read/write for concurrency control

All roles follow **least-privilege** — they only have access to the specific resources they need.

---

## Next Steps

- Read [HOW_IT_WORKS.md](HOW_IT_WORKS.md) to understand the system architecture
- Enable **Predictive Pre-Warming** to eliminate cold starts during busy hours — see the [README](../README.md#pre-warming-configuration)
- Check the [Cost Optimization doc](cost-optimization.md) for tips on keeping costs down
- Link your Telegram account via the Web UI Settings page
