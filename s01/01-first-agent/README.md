<!-- github-only-start -->
> **Read the formatted guide on [jsonbourneai.com](https://jsonbourneai.com/01/dossier01/docs/first-autonomous-ai-agent)** -- includes copy-ready code blocks and the full architecture walkthrough.
> **Blueprint Pack (.json):** [https://jsonbourneai.com/01/dossier01](https://jsonbourneai.com/01/dossier01)
<!-- github-only-end -->

# Dossier #01: Your First Autonomous AI Agent

- **Status:** `DECLASSIFIED // v1.0`
- **Runtime:** n8n (Self-Hosted Docker or n8n Cloud)
- **Blueprint Download (.json):** [https://jsonbourneai.com/01/dossier01](https://jsonbourneai.com/01/dossier01)
- **Video Walkthrough:** [https://jsonbourneai.com/youtube](https://jsonbourneai.com/youtube)
- **Weekly Drops (Free):** [https://jsonbourneai.com/subscribe](https://jsonbourneai.com/subscribe)

---

## Mission Brief

Linear email automations fail as soon as incoming formatting changes. **Dossier #01** deploys a tool-calling AI agent inside n8n that connects a built-in chat interface to an LLM brain, conversational window memory, unread Gmail filtering, anti-hallucination system guardrails, and autonomous Notion task creation via dynamic `$fromAI()` expressions.

> **Distribution Policy:** The import-ready `dossier-01-first-agent.json` blueprint is distributed via [https://jsonbourneai.com/01/dossier01](https://jsonbourneai.com/01/dossier01) and is intentionally excluded from this public documentation repository.

---

## Node Architecture

Exact node names and configurations defined in the Dossier #01 blueprint:

| # | Node Name | n8n Node Type | Key Configuration |
| :--- | :--- | :--- | :--- |
| 1 | `When chat message received` | `@n8n/n8n-nodes-langchain.chatTrigger` (`v1.1`) | Instant built-in n8n chat trigger for live testing with zero frontend code |
| 2 | `AI Agent` | `@n8n/n8n-nodes-langchain.agent` (`v1.7`) | Central Tools Agent orchestrator connected to Language Model, Memory, and Tool sub-ports |
| 3 | `OpenAI Chat Model` | `@n8n/n8n-nodes-langchain.lmChatOpenAi` (`v1.2`) | Default model `gpt-4o-mini`, or `$0` execution via Google Gemini OpenAI-compatible endpoint |
| 4 | `Simple Memory` | `@n8n/n8n-nodes-langchain.memoryBufferWindow` (`v1.3`) | `contextWindowLength: 5` to preserve the last 5 conversational turns |
| 5 | `Get Unread Emails` | `n8n-nodes-base.gmailTool` (`v2.1`) | `operation: getAll`, `limit: 10`, `filters.readStatus: unread` to prevent token spikes |
| 6 | `Create Notion Task` | `n8n-nodes-base.notionTool` (`v2.2`) | `resource: databasePage`, `databaseId: YOUR_NOTION_DATABASE_ID`, dynamic `$fromAI()` title |

### Wiring Map
- `When chat message received` (`main`) -> `AI Agent`
- `OpenAI Chat Model` (`ai_languageModel`) -> `AI Agent`
- `Simple Memory` (`ai_memory`) -> `AI Agent`
- `Get Unread Emails` (`ai_tool`) -> `AI Agent`
- `Create Notion Task` (`ai_tool`) -> `AI Agent`

---

## Required Credentials

| Service | Credential Type | Configuration Notes |
| :--- | :--- | :--- |
| **LLM Brain (Option A - $0)** | OpenAI API | Google AI Studio Key, Base URL `https://generativelanguage.googleapis.com/v1beta/openai/`, Model `gemini-3.8-flash` |
| **LLM Brain (Option B)** | OpenAI API | Standard OpenAI API Key with Model `gpt-4o-mini` |
| **Gmail** | Gmail OAuth2 | Read access for querying unread inbox messages |
| **Notion** | Notion API | Internal Integration Secret shared with your target tasks database (`YOUR_NOTION_DATABASE_ID`) |

---

## Key Expressions & Guardrails

### 1. Dynamic Notion Title Expression (`Create Notion Task`)
Configured on the `title` parameter inside the `Create Notion Task` node:

```javascript
={{ $fromAI('task_title', 'Clear concise action item title extracted from the email') }}
```

### 2. Anti-Hallucination System Prompt (`AI Agent`)
Configured under `options.systemMessage` inside the `AI Agent` node:

```text
You are an autonomous executive assistant. Check unread emails using the Gmail tool when asked, ignore newsletters and automated notifications, extract actionable client tasks, and create structured task entries in Notion. Never invent emails or tasks. Confirm every Notion entry you created concisely.
```

---

## Deployment & Verification

1. Download the `.json` blueprint from [https://jsonbourneai.com/01/dossier01](https://jsonbourneai.com/01/dossier01).
2. Open your n8n instance, create a new workflow, click the top-right menu (`...`), and select **Import from File**.
3. Attach your LLM credentials to `OpenAI Chat Model` (`gpt-4o-mini` or Gemini Flash via OpenAI-compatible Base URL).
4. Attach your Gmail OAuth2 credential to `Get Unread Emails`.
5. Attach your Notion API credential to `Create Notion Task` and replace `YOUR_NOTION_DATABASE_ID` with your target database ID.
6. Open the built-in chat panel on `When chat message received` and run the verification prompt:

```text
Check my unread emails and add real client action items to Notion.
```

---

## Video Chapters

| Timestamp | Section |
| :--- | :--- |
| `00:00` | LIVE EXECUTION - 0 LINES OF CODE |
| `00:14` | DOSSIER #01 - DECLASSIFIED |
| `00:30` | ARCHITECTURE - BRAIN + MEMORY + TOOLS |
| `00:44` | STEP 01 - CHAT TRIGGER |
| `00:54` | STEP 02 - TOOLS AGENT |
| `01:04` | STEP 03 - LLM BRAIN |
| `01:16` | STEP 04 - WINDOW BUFFER MEMORY |
| `01:26` | STEP 05 - GMAIL TOOL |
| `01:38` | STEP 06 - DYNAMIC $fromAI() PARAMETER |
| `01:50` | STEP 07 - ANTI-HALLUCINATION GUARDRAILS |
| `02:03` | LIVE TEST - END-TO-END EXECUTION |
| `02:16` | NEXT BRIEFING - $0 SELF-HOSTED DOCKER SETUP |
