# LLM Providers

> ⚠️ **CRITICAL ARCHITECTURE NOTE:** While the open-source `OpenClaw` framework natively supports the 26+ providers listed below, **this Serverless AWS Infrastructure codebase is strictly hardcoded to use Anthropic Claude models out of the box.** 
> 
> The AWS CDK `SecretsStack` and the Fargate/Lambda runtime configurations are explicitly wired to look for and inject the `ANTHROPIC_API_KEY` environment variable. 
> 
> *To use a provider other than Anthropic, you will need to manually edit `packages/cdk/lib/stacks/compute-stack.ts` to map a different secret in the AWS Systems Manager Parameter Store into the ECS containers / Lambda.*

Serverless OpenClaw (via OpenClaw) supports multiple LLM providers. You need at least one API key to run the agent. This document explains how to get a key for each supported provider.

---

## Supported Providers

OpenClaw natively supports a large ecosystem of LLMs and AI providers out-of-the-box. 

### Major Frontier Providers
| Provider | Main Models | Best For |
|----------|-------------|----------|
| **Anthropic** | Claude Opus, Sonnet, Haiku | Recommended — best tool use & instruction following |
| **OpenAI** | GPT-4o, GPT-5.4, GPT-3.5, Codex | Wide community support, highly capable |
| **Google** | Gemini 1.5 Pro, Flash | Fast multi-modal processing |
| **DeepSeek** | DeepSeek-V3, DeepSeek-R1 | Low cost, OpenAI-compatible API |
| **Mistral AI** | Mistral Large, Mixtral | Strong European open-weights models |
| **xAI** | Grok | Open weights |

### Aggregation & Developer Platforms
| Provider | Main Models | Best For |
|----------|-------------|----------|
| **OpenRouter** | 100+ models from all providers | One API key for any model |
| **AWS Bedrock**| Assorted AWS hosted models | Enterprise AWS integration |
| **Hugging Face**| Numerous | Access to open weights ecosystem via Inference |
| **GitHub Copilot**| Copilot proxy | Devs already paying for Copilot |
| **Together AI** | Assorted | Fast inference for open weights |
| **LiteLLM** | Unified gateway | Managing multiple models |
| **Cloudflare AI Gateway** | Proxy | Managing/caching API calls |
| **Vercel AI Gateway** | Proxy | Vercel integrations |
| **Venice AI** | Anonymous proxy | Privacy focused inference |

### Chinese Frontier Models
| Provider | Main Models | Best For |
|----------|-------------|----------|
| **Alibaba Cloud** | Qwen, Qwen OAuth | Best Chinese open model |
| **Moonshot AI** | Kimi, Kimi Coding | Ultra-long context |
| **Zhipu AI** | GLM-4, Z.AI | Strong local benchmarks |
| **Baidu** | Qianfan | Enterprise Baidu ecosystem |
| **MiniMax** | MiniMax M2.5 | Fast domestic API |
| **BytePlus** | Volcano Engine / Doubao | ByteDance ecosystem |
| **Xiaomi MiMo** | MiMo | Xiaomi ecosystem |

### Local & Self-Hosted Providers
| Provider | Main Models | Best For |
|----------|-------------|----------|
| **Ollama** | Llama 3, Local | Easy local Mac/Windows hosting |
| **vLLM** | High-perf local inference | Production self-hosting |
| **Synthetic** | Private infra | Enterprise local models |

_Other supported providers include: Kilocode, OpenCode (Go, Zen), Deepgram._

---

## Option 1 — Anthropic (Recommended)

Claude models are the most reliable for agentic tasks — best tool use, long context, and instruction following.

### How to Get an API Key

1. Go to [https://console.anthropic.com](https://console.anthropic.com)
2. Click **Sign Up** and create an account (email or Google)
3. Verify your email and complete the onboarding
4. In the left sidebar, click **API Keys**
5. Click **+ Create Key**
6. Give it a name (e.g. `serverless-openclaw`)
7. Copy the key — it starts with `sk-ant-api03-...`

> ⚠️ You will only see the key once. Save it immediately.

### Add Credit

New accounts need to add a payment method before making API calls:

1. Left sidebar → **Billing**
2. Click **Add credit** → enter a card
3. $5 is enough to get started

### Recommended Models

| Model | Speed | Cost | Notes |
|-------|-------|------|-------|
| `claude-opus-4-6` | Slow | High | Most capable, complex tasks |
| `claude-sonnet-4-5-20250929` | Fast | Medium | **Recommended default** |
| `claude-haiku-4-5` | Very fast | Low | Simple tasks, lowest cost |

### Set in `SecretsStack`

```
AnthropicApiKey = sk-ant-api03-...
```

---

## Option 2 — OpenAI

GPT-4o and GPT-4 are well-supported and a solid alternative to Claude.

### How to Get an API Key

1. Go to [https://platform.openai.com](https://platform.openai.com)
2. Click **Sign Up** and create an account
3. Verify your email
4. Click your profile icon (top right) → **API keys**
5. Click **+ Create new secret key**
6. Give it a name (e.g. `serverless-openclaw`)
7. Copy the key — it starts with `sk-proj-...` or `sk-...`

> ⚠️ You will only see the key once. Save it immediately.

### Add Credit

1. Left sidebar → **Billing** → **Add payment method**
2. Add a card and purchase credits ($5–10 to start)

### Recommended Models

| Model | Notes |
|-------|-------|
| `gpt-4o` / `gpt-5.4` | Best OpenAI models for agents |
| `gpt-4o-mini` | Cheaper, fast, good for simple tasks |

### Set in `SecretsStack`

OpenClaw uses the `AnthropicApiKey` parameter for the primary key. If using OpenAI, set:

```
AnthropicApiKey = sk-proj-...   ← your OpenAI key
```

Then configure the provider in the Web UI Settings → LLM Provider → OpenAI.

---

## Option 3 — DeepSeek

The most affordable option. DeepSeek uses an OpenAI-compatible API so it works as a drop-in replacement.

### How to Get an API Key

1. Go to [https://platform.deepseek.com](https://platform.deepseek.com)
2. Click **Sign Up** and create an account
3. In the left sidebar, click **API Keys**
4. Click **Create API Key**
5. Give it a name and copy the key — it starts with `sk-...`

### Add Credit

1. Left sidebar → **Top Up**
2. Add a payment method and top up (even $2 goes a long way)

### Recommended Models

| Model | Notes |
|-------|-------|
| `deepseek-chat` (DeepSeek-V3) | Best DeepSeek model, very cheap |
| `deepseek-reasoner` (DeepSeek-R1) | Reasoning model, slower but strong |

### Pricing Comparison

DeepSeek is roughly **10–30x cheaper** than Claude Sonnet or GPT-4o for the same number of tokens.

### Set in `SecretsStack`

```
AnthropicApiKey = sk-...   ← your DeepSeek key
```

Then configure the provider in the Web UI Settings → LLM Provider → DeepSeek.

---

## Option 4 — Google Gemini

### How to Get an API Key
1. Go to [Google AI Studio](https://aistudio.google.com/)
2. Sign in with your Google Account
3. Click **Get API key** in the left sidebar
4. Click **Create API key**
5. Copy the generated key.

### Recommended Models
- `gemini-1.5-pro` (Strongest reasoning)
- `gemini-1.5-flash` (Fast and very cheap)

### Set in `SecretsStack`
```
AnthropicApiKey = <your_gemini_key>
```
Then select Google/Gemini in the Web UI.

---

## Option 5 — OpenRouter (Any Model via One Key)

OpenRouter aggregates 100+ models from all major providers under a single API key. Useful if you want to switch models without managing multiple accounts.

### How to Get an API Key

1. Go to [https://openrouter.ai](https://openrouter.ai)
2. Click **Sign In** → create an account (GitHub or Google)
3. Click your profile → **Keys**
4. Click **Create Key**
5. Give it a name and copy the key — it starts with `sk-or-v1-...`

### Add Credit

1. Profile → **Credits** → **Add Credits**
2. Add a payment method

### Set in `SecretsStack`

```
AnthropicApiKey = sk-or-v1-...   ← your OpenRouter key
```

Then configure the provider in the Web UI Settings → LLM Provider → OpenRouter, and choose any model.

---

## Which One Should I Choose?

| Situation | Recommendation |
|-----------|----------------|
| First time / want the best results | **Anthropic Claude Opus/Sonnet** |
| Highly capable multi-modal needs | **Google Gemini 1.5 Pro** |
| Already have an OpenAI account | **OpenAI GPT-4o / GPT-5.4** |
| Want the lowest cost possible | **DeepSeek deepseek-chat** |
| Running on your own hardware | **Ollama (Llama 3)** |
| Want flexibility to try any model | **OpenRouter** |

---

## After Getting Your Key

Go back to [DEPLOY.md](DEPLOY.md) Part 7 and use your key as the `AnthropicApiKey` parameter when deploying `SecretsStack`. The parameter name is `AnthropicApiKey` regardless of which provider you choose — the provider is configured in the Web UI after deployment.
