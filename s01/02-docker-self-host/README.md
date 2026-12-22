<!-- github-only-start -->
> **Read the formatted guide on [jsonbourneai.com](https://jsonbourneai.com/01/dossier02/docs/n8n-ollama-docker-stack)** -- includes copy-ready code blocks and the full architecture walkthrough.
> **Blueprint pack:** [https://jsonbourneai.com/01/dossier02](https://jsonbourneai.com/01/dossier02)
<!-- github-only-end -->

# Dossier #02: $0 Self-Hosted n8n Docker Stack

- **Status:** `DECLASSIFIED // v1.0`
- **Runtime:** Docker Compose (Self-Hosted n8n + Local Ollama)
- **Blueprint Download (.json):** [https://jsonbourneai.com/01/dossier02](https://jsonbourneai.com/01/dossier02)
- **Video Walkthrough:** [https://youtu.be/tIFW_axH0q0](https://youtu.be/tIFW_axH0q0)
- **Weekly Drops (Free):** [https://jsonbourneai.com/subscribe](https://jsonbourneai.com/subscribe)

---

## Mission Brief

Cloud automation plans cap monthly executions and cloud LLM APIs charge per token. **Dossier #02** deploys a self-hosted Docker Compose stack combining n8n and local Ollama on a shared internal container network (`http://ollama:11434`), complete with persistent volumes, timezone alignment, automatic execution pruning, and a 6-node **Local Stack Health & Ollama Benchmark Agent** to verify end-to-end `$0/month` inference.

> **Distribution Policy:** The import-ready `dossier-02-docker-self-host.json` workflow blueprint is distributed via [https://jsonbourneai.com/01/dossier02](https://jsonbourneai.com/01/dossier02) and is intentionally excluded from this public documentation repository.

---

## Docker Compose Deployment

### 1. Environment Configuration (`.env.example`)
Save this file as `.env` in your stack directory and replace `N8N_ENCRYPTION_KEY` with a unique 32-byte hex key (`openssl rand -hex 32`):

```dotenv
# Timezone
TZ=UTC
GENERIC_TIMEZONE=UTC

# n8n Network & Host
N8N_HOST=localhost
N8N_PORT=5678
N8N_PROTOCOL=http
WEBHOOK_URL=http://localhost:5678/
N8N_SECURE_COOKIE=false

# n8n Security
N8N_ENCRYPTION_KEY=CHANGE_ME_REPLACE_WITH_32_CHAR_HEX_KEY
N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS=true

# Execution Pruning & Queue Tuning
EXECUTIONS_MODE=regular
EXECUTIONS_DATA_PRUNE=true
EXECUTIONS_DATA_MAX_AGE=168
EXECUTIONS_DATA_PRUNE_MAX_COUNT=10000
EXECUTIONS_DATA_SAVE_ON_ERROR=all
EXECUTIONS_DATA_SAVE_ON_SUCCESS=all
EXECUTIONS_DATA_SAVE_MANUAL_EXECUTIONS=true
N8N_CONCURRENCY_PRODUCTION_LIMIT=10

# Local Ollama Service Wiring
OLLAMA_PORT=11434
OLLAMA_BASE_URL=http://ollama:11434
OLLAMA_DEFAULT_MODEL=llama3.2:3b
OLLAMA_KEEP_ALIVE=5m
```

### 2. Stack Definition (`docker-compose.yml`)
Save this `docker-compose.yml` next to your `.env` file:

```yaml
services:
  n8n:
    image: docker.n8n.io/n8nio/n8n:latest
    container_name: jsonbourne-n8n
    restart: unless-stopped
    ports:
      - "${N8N_PORT:-5678}:5678"
    environment:
      - TZ=${TZ:-UTC}
      - GENERIC_TIMEZONE=${GENERIC_TIMEZONE:-UTC}
      - N8N_HOST=${N8N_HOST:-localhost}
      - N8N_PORT=5678
      - N8N_PROTOCOL=${N8N_PROTOCOL:-http}
      - WEBHOOK_URL=${WEBHOOK_URL:-http://localhost:5678/}
      - N8N_SECURE_COOKIE=${N8N_SECURE_COOKIE:-false}
      - N8N_ENCRYPTION_KEY=${N8N_ENCRYPTION_KEY}
      - N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS=${N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS:-true}
      - EXECUTIONS_MODE=${EXECUTIONS_MODE:-regular}
      - EXECUTIONS_DATA_PRUNE=${EXECUTIONS_DATA_PRUNE:-true}
      - EXECUTIONS_DATA_MAX_AGE=${EXECUTIONS_DATA_MAX_AGE:-168}
      - EXECUTIONS_DATA_PRUNE_MAX_COUNT=${EXECUTIONS_DATA_PRUNE_MAX_COUNT:-10000}
      - EXECUTIONS_DATA_SAVE_ON_ERROR=${EXECUTIONS_DATA_SAVE_ON_ERROR:-all}
      - EXECUTIONS_DATA_SAVE_ON_SUCCESS=${EXECUTIONS_DATA_SAVE_ON_SUCCESS:-all}
      - EXECUTIONS_DATA_SAVE_MANUAL_EXECUTIONS=${EXECUTIONS_DATA_SAVE_MANUAL_EXECUTIONS:-true}
      - N8N_CONCURRENCY_PRODUCTION_LIMIT=${N8N_CONCURRENCY_PRODUCTION_LIMIT:-10}
      - OLLAMA_BASE_URL=${OLLAMA_BASE_URL:-http://ollama:11434}
    volumes:
      - n8n_data:/home/node/.n8n
    depends_on:
      - ollama
    networks:
      - ai_stack

  ollama:
    image: ollama/ollama:latest
    container_name: jsonbourne-ollama
    restart: unless-stopped
    ports:
      - "${OLLAMA_PORT:-11434}:11434"
    environment:
      - TZ=${TZ:-UTC}
      - OLLAMA_KEEP_ALIVE=${OLLAMA_KEEP_ALIVE:-5m}
    volumes:
      - ollama_data:/root/.ollama
    networks:
      - ai_stack

volumes:
  n8n_data:
    name: jsonbourne_n8n_data
  ollama_data:
    name: jsonbourne_ollama_data

networks:
  ai_stack:
    name: jsonbourne_ai_stack
    driver: bridge
```

### 3. Launch & Pull Local Model
```bash
cp .env.example .env
docker compose up -d
docker exec -it jsonbourne-ollama ollama pull llama3.2:3b
```

> **Networking Rule:** Inside n8n, always connect to Ollama via `http://ollama:11434` (the Docker Compose service hostname on `ai_stack`), never `http://localhost:11434`.

---

## Node Architecture

Exact node names and configurations defined in the Dossier #02 verification blueprint (`Local Stack Health & Ollama Benchmark Agent`):

| # | Node Name | n8n Node Type | Key Configuration |
| :--- | :--- | :--- | :--- |
| 1 | `Schedule Trigger` | `n8n-nodes-base.scheduleTrigger` (`v1.2`) | Runs automatically every 6 hours (aligned to `GENERIC_TIMEZONE`) or on demand via Test workflow |
| 2 | `System Diagnostics` | `n8n-nodes-base.httpRequest` (`v4.2`) | `GET http://ollama:11434/api/tags` (`timeout: 10000` ms) to probe container DNS and inspect pulled models |
| 3 | `AI Agent` | `@n8n/n8n-nodes-langchain.agent` (`v1.7`) | `promptType: define`, evaluates live Ollama inventory with strict anti-hallucination `systemMessage` |
| 4 | `Ollama Chat Model` | `@n8n/n8n-nodes-langchain.lmChatOllama` (`v1`) | Local `llama3.2:3b` model (`temperature: 0.2`) connected via internal `http://ollama:11434` credential |
| 5 | `Window Buffer Memory` | `@n8n/n8n-nodes-langchain.memoryBufferWindow` (`v1.3`) | `sessionIdType: customKey`, `sessionKey: local-stack-benchmark` (default 5-turn window) |
| 6 | `Readiness Report` | `n8n-nodes-base.set` (`v3.4`) | Emits structured JSON (`stack`, `status`, `ollamaEndpoint`, `modelsLoaded`, `monthlyApiCostUsd`, `checkedAt`, `agentSummary`) |

### Wiring Map
- `Schedule Trigger` (`main`) -> `System Diagnostics`
- `System Diagnostics` (`main`) -> `AI Agent`
- `Ollama Chat Model` (`ai_languageModel`) -> `AI Agent`
- `Window Buffer Memory` (`ai_memory`) -> `AI Agent`
- `AI Agent` (`main`) -> `Readiness Report`

---

## Required Credentials

| Service | Credential Type | Configuration Notes |
| :--- | :--- | :--- |
| **Local Ollama** | Ollama API | Set Base URL to `http://ollama:11434`. No API key required (`$0/month` local inference). |

---

## Key Expressions & Guardrails

### 1. Diagnostic Prompt Expression (`AI Agent`)
Configured on the `text` parameter (`promptType: define`) inside the `AI Agent` node:

```javascript
={{ 'Run a local Docker stack readiness check. Checked at: ' + $now.toISO() + '. Internal endpoint: http://ollama:11434/api/tags. Installed Ollama models: ' + JSON.stringify($json.models || []) }}
```

### 2. Anti-Hallucination System Prompt (`AI Agent`)
Configured under `options.systemMessage` inside the `AI Agent` node:

```text
You are a self-hosted infrastructure diagnostics agent running 100% locally inside Docker with zero cloud API fees. Inspect the Ollama model inventory provided in the prompt, verify that at least one local model is pulled, and return a concise plain-text readiness summary stating status (READY or ACTION_REQUIRED), total model count, primary model name, and one concrete self-hosting optimization tip. Never invent models that are not present in the input.
```

### 3. Readiness Status Expression (`Readiness Report`)
Configured on the `status` field inside the `Readiness Report` node:

```javascript
={{ ($('System Diagnostics').item.json.models || []).length > 0 ? 'READY' : 'ACTION_REQUIRED' }}
```

---

## Deployment & Verification

1. Boot the stack (`docker compose up -d`) and pull at least one model (`docker exec -it jsonbourne-ollama ollama pull llama3.2:3b`).
2. Download `dossier-02-docker-self-host.json` from [https://jsonbourneai.com/01/dossier02](https://jsonbourneai.com/01/dossier02).
3. Open your local n8n UI at `http://localhost:5678`, create a new workflow, click the top-right menu (`...`), and choose **Import from File**.
4. Open the `Ollama Chat Model` node, create an **Ollama API** credential with Base URL `http://ollama:11434`, and confirm `model` matches a pulled model (default: `llama3.2:3b`).
5. Click **Test workflow** on `Schedule Trigger` and inspect the `Readiness Report` JSON output:

```json
{
  "stack": "n8n-docker-ollama",
  "status": "READY",
  "ollamaEndpoint": "http://ollama:11434",
  "modelsLoaded": 1,
  "monthlyApiCostUsd": 0,
  "checkedAt": "2026-01-01T12:00:00.000Z",
  "agentSummary": "READY: 1 local model available (llama3.2:3b)..."
}
```

---

## Video Chapters

| Timestamp | Section |
| :--- | :--- |
| `00:00` | LIVE EXECUTION - $0/MONTH LOCAL AI |
| `00:15` | DOSSIER #02 - DECLASSIFIED |
| `00:32` | STEP 01 - ONE-COMMAND DOCKER STACK |
| `00:44` | STEP 02 - PERSISTENT VOLUMES |
| `01:03` | STEP 03 - TIMEZONE & EXECUTION PRUNING |
| `01:16` | STEP 04 - SYSTEM DIAGNOSTICS CHECK |
| `01:33` | STEP 05 - INTERNAL DOCKER BASE URL |
| `01:49` | STEP 06 - AI AGENT & BUFFER MEMORY |
| `02:04` | STEP 07 - STRUCTURED JSON REPORT |
| `02:20` | LIVE VERIFICATION - END-TO-END RUN |
| `02:35` | DEPLOY NOW - FREE DOCKER STACK + .JSON |
