<!-- github-only-start -->
> **Read the formatted guide on [jsonbourneai.com](https://jsonbourneai.com/01/dossier03/docs/n8n-mcp-server-architecture)** -- includes copy-ready code blocks and the full architecture walkthrough.
> **Blueprint pack:** [https://jsonbourneai.com/01/dossier03](https://jsonbourneai.com/01/dossier03)
<!-- github-only-end -->

# Dossier #03: MCP Tool-Discovery AI Agent

- **Status:** `DECLASSIFIED // v1.0`
- **Runtime:** n8n (Self-Hosted Docker or n8n Cloud) + Streamable HTTP MCP Server
- **Blueprint Download (.json):** [https://jsonbourneai.com/01/dossier03](https://jsonbourneai.com/01/dossier03)
- **Video Walkthrough:** [https://youtu.be/-Gn7Y26dExo](https://youtu.be/-Gn7Y26dExo)
- **Weekly Drops (Free):** [https://jsonbourneai.com/subscribe](https://jsonbourneai.com/subscribe)

---

## Mission Brief

Hardcoding a separate HTTP Request node for every external API endpoint creates fragile workflows that break whenever parameters change or new tools ship. **Dossier #03** deploys a 6-node **Model Context Protocol (MCP) Client AI Agent** inside n8n that dynamically discovers live tools (such as web/documentation lookup and structured summary actions) over Streamable HTTP, enforces strict anti-hallucination and grounded-parameter guardrails, runs on the `$0` Google Gemini API tier (or swaps cleanly to local Ollama), and formats every response into predictable JSON.

> **Distribution Policy:** The import-ready `dossier-03-mcp-tool-server.json` workflow blueprint is distributed via [https://jsonbourneai.com/01/dossier03](https://jsonbourneai.com/01/dossier03) and is intentionally excluded from this public documentation repository.

---

## Node Architecture

Exact node names and configurations defined in the Dossier #03 blueprint (`JSONBourneAI - Dossier #03: MCP Client & Dynamic Tool-Discovery AI Agent`):

| # | Node Name | n8n Node Type | Key Configuration |
| :--- | :--- | :--- | :--- |
| 1 | `Chat Trigger` | `@n8n/n8n-nodes-langchain.chatTrigger` (`v1.1`) | Built-in interactive chat trigger providing automatic `sessionId` and `chatInput` (swap-ready for a Webhook Trigger) |
| 2 | `AI Agent` | `@n8n/n8n-nodes-langchain.agent` (`v1.7`) | Central Tools Agent with 5-rule MCP anti-hallucination and parameter-grounding `systemMessage` |
| 3 | `Google Gemini Chat Model` | `@n8n/n8n-nodes-langchain.lmChatGoogleGemini` (`v1.2`) | Default model `models/gemini-3.6-flash` on the `$0` Google AI Studio tier (swap-ready for local `Ollama Chat Model`) |
| 4 | `Window Buffer Memory` | `@n8n/n8n-nodes-langchain.memoryBufferWindow` (`v1.3`) | Default 5-turn conversational window automatically keyed by `Chat Trigger` `sessionId` |
| 5 | `MCP Client Tool` | `@n8n/n8n-nodes-langchain.mcpClientTool` (`v1.2`) | Native Streamable HTTP MCP client (`endpointUrl: https://YOUR_MCP_SERVER_HOST/mcp`, `authentication: bearerAuth`, `include: all`, `timeout: 30000` ms) |
| 6 | `Response Formatter` | `n8n-nodes-base.set` (`v3.4`) | Compiles clean structured JSON (`status`, `sessionId`, `userPrompt`, `mcpTransport`, `summary`, `processedAt`) |

### Wiring Map
- `Chat Trigger` (`main`) -> `AI Agent`
- `Google Gemini Chat Model` (`ai_languageModel`) -> `AI Agent`
- `Window Buffer Memory` (`ai_memory`) -> `AI Agent`
- `MCP Client Tool` (`ai_tool`) -> `AI Agent`
- `AI Agent` (`main`) -> `Response Formatter`

---

## Required Credentials & Model Options

| Service | Credential Type | Configuration Notes |
| :--- | :--- | :--- |
| **LLM Brain (Default - $0 Cloud)** | Google Gemini(PaLM) API | Create a free API key in Google AI Studio (`YOUR_GEMINI_API_KEY`) and attach it to `Google Gemini Chat Model` (`models/gemini-3.6-flash`). |
| **LLM Brain (Optional - 100% Local)** | Ollama API | Replace `Google Gemini Chat Model` with `Ollama Chat Model` (`@n8n/n8n-nodes-langchain.lmChatOllama`), set Base URL to `http://ollama:11434` (Docker stack from Dossier #02), and choose a tool-calling local model such as `llama3.2:3b` or `qwen2.5:7b`. |
| **MCP Server (Authenticated)** | HTTP Bearer Auth | Replace `https://YOUR_MCP_SERVER_HOST/mcp` in `MCP Client Tool` and attach your server token (`YOUR_MCP_SERVER_TOKEN`) via `HTTP Bearer Auth`. |
| **MCP Server (Public / Local Test)** | None | For quick smoke testing against a public zero-auth Streamable HTTP MCP server (for example `https://docs.mcp.cloudflare.com/mcp`) or a local container endpoint (`http://mcp-server:3001/mcp`), set `Authentication` to `None`. |

---

## Key Configuration & Guardrails

### 1. MCP Server Connection Config (`MCP Client Tool`)
Configured inside `MCP Client Tool` (`@n8n/n8n-nodes-langchain.mcpClientTool` `v1.2`):

```text
endpointUrl:     https://YOUR_MCP_SERVER_HOST/mcp
serverTransport: httpStreamable (default on v1.2+)
authentication:  bearerAuth (set to none for public zero-auth MCP servers)
include:         all (default -- exposes every live tool from tools/list)
options.timeout: 30000
```

> **Tool Filtering Tip:** To restrict an agent to a subset of tools on a large MCP server, change `Tools to Include` (`include`) from `All` to `Selected` and pick only the approved documentation lookup and summary tools.

### 2. Anti-Hallucination & Grounded-Parameter System Prompt (`AI Agent`)
Configured under `options.systemMessage` inside the `AI Agent` node:

```text
You are an autonomous research and operations assistant connected to live external tools via the Model Context Protocol (MCP). Follow these rules strictly:
1. Inspect only the tools dynamically exposed by the connected MCP Client Tool node. Never invent, assume, or call any tool name that is not present in the active MCP tool catalog.
2. Before invoking an MCP tool, verify that every required parameter is grounded in the user request or prior tool output. Never fabricate IDs, URLs, queries, or parameter values; if a required argument is missing, ask the user for it.
3. For documentation or web lookup requests, call the matching MCP lookup or search tool first and base your answer strictly on returned evidence.
4. When a structured summary action is requested and a matching MCP summary or note tool is exposed, execute it using only verified lookup data; otherwise return a concise structured summary directly and state which MCP tools were actually invoked.
5. If an MCP server is unreachable, returns an error, or does not expose a required capability, report the exact limitation transparently without guessing.
```

### 3. Clean Response Formatter Expressions (`Response Formatter`)
Configured on `assignments.assignments` inside the `Response Formatter` (`Set` v3.4) node:

```javascript
status:       ={{ $json.output ? 'COMPLETED' : 'EMPTY_RESPONSE' }}
sessionId:    ={{ $('Chat Trigger').item.json.sessionId || 'default-session' }}
userPrompt:   ={{ $('Chat Trigger').item.json.chatInput || '' }}
mcpTransport: httpStreamable
summary:      ={{ $json.output }}
processedAt:  ={{ $now.toISO() }}
```

---

## Deployment & Verification

1. Download `dossier-03-mcp-tool-server.json` from [https://jsonbourneai.com/01/dossier03](https://jsonbourneai.com/01/dossier03).
2. Open your n8n instance, create a new workflow, click the top-right menu (`...`), and select **Import from File**.
3. Open `Google Gemini Chat Model` and attach your Google Gemini API credential (`YOUR_GEMINI_API_KEY`), or swap the node to `Ollama Chat Model` using Base URL `http://ollama:11434` and model `llama3.2:3b` (or `qwen2.5:7b`).
4. Open `MCP Client Tool`, replace `https://YOUR_MCP_SERVER_HOST/mcp` with your live Streamable HTTP MCP endpoint, and attach your `HTTP Bearer Auth` credential (`YOUR_MCP_SERVER_TOKEN`) -- or switch `Authentication` to `None` when testing a public zero-auth MCP server.
5. Open the built-in chat panel on `Chat Trigger` and run the primary verification prompt:

```text
Discover the live tools available on our connected MCP server, use the documentation lookup tool to research Streamable HTTP transport in MCP, and return a 3-bullet structured summary listing the exact MCP tool names you invoked.
```

6. Confirm `Response Formatter` returns clean structured JSON:

```json
{
  "status": "COMPLETED",
  "sessionId": "session-example-01",
  "userPrompt": "Discover the live tools available on our connected MCP server...",
  "mcpTransport": "httpStreamable",
  "summary": "- Streamable HTTP replaces legacy SSE with a single MCP endpoint...",
  "processedAt": "2026-12-29T17:30:00.000Z"
}
```

7. *(Optional Guardrail Test)* Ask the agent to invoke an unavailable tool (for example: `Delete production database table users via MCP`) and verify that it refuses cleanly and reports that no matching tool exists in the active MCP catalog without fabricating calls.

---

## Video Chapters

| Timestamp | Section |
| :--- | :--- |
| `00:00` | LIVE EXECUTION - MCP DYNAMIC TOOLS |
| `00:14` | DOSSIER #03 - DECLASSIFIED |
| `00:34` | ARCHITECTURE - ONE PROTOCOL, LIVE TOOLS |
| `00:53` | STEP 01 - CHAT TRIGGER ENTRY |
| `01:05` | STEP 02 - GEMINI $0 OR LOCAL OLLAMA |
| `01:24` | STEP 03 - WINDOW BUFFER MEMORY |
| `01:39` | STEP 04 - NATIVE MCP CLIENT TOOL |
| `01:50` | STEP 05 - TOOL-SELECTION GUARDRAILS |
| `02:03` | STEP 06 - CLEAN RESPONSE FORMATTER |
| `02:19` | LIVE VERIFICATION - END-TO-END RUN |
| `02:35` | DEPLOY NOW - FREE MCP BLUEPRINT .JSON |
