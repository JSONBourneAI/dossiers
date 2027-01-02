<!-- github-only-start -->
> **Formatted Web Documentation:** Browse all declassified guides with copy-ready code blocks at [https://jsonbourneai.com](https://jsonbourneai.com).
<!-- github-only-end -->

![JSONBourneAI](https://static.jsonbourneai.com/static/github.jpeg?v=2)

# JSONBourneAI // Declassified Dossiers

Technical documentation, architecture specifications, and system guardrails for autonomous AI agents and zero-budget n8n automation workflows.

- **Blueprint Vault & Web Docs:** [https://jsonbourneai.com](https://jsonbourneai.com)
- **Video Briefings:** [https://jsonbourneai.com/youtube](https://jsonbourneai.com/youtube)
- **Weekly Briefing (Free):** [https://jsonbourneai.com/subscribe](https://jsonbourneai.com/subscribe)

---

## Dossier Index

### Season 01 -- Core AI Agents & Self-Hosted Stack

| ID | Mission Title | Stack | Status | Documentation | Blueprint (.json) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **#01** | Your First Autonomous AI Agent | n8n, OpenAI / Gemini, Gmail, Notion | `DECLASSIFIED` | [Web Guide](https://jsonbourneai.com/01/dossier01/docs/first-autonomous-ai-agent) / [Markdown](./s01/01-first-agent/README.md) | [Download Blueprint](https://jsonbourneai.com/01/dossier01) |
| **#02** | $0 Self-Hosted n8n Docker Stack | Docker, n8n Self-Hosted, Ollama | `DECLASSIFIED` | [Read Docs](./s01/02-docker-self-host/README.md) | [Download Blueprint](https://jsonbourneai.com/01/dossier02) |
| **#03** | MCP Tool-Discovery AI Agent | n8n, Model Context Protocol (MCP), Gemini / Ollama | `DECLASSIFIED` | [Read Docs](./s01/03-mcp-tool-server/README.md) | [Download Blueprint](https://jsonbourneai.com/01/dossier03) |
| **#04** | $0 Local RAG Knowledge Agent | n8n, Ollama (nomic-embed-text + llama3.2), Simple Vector Store | `LOCKED` | Drops 2027-01-05 | Incoming |

---

## Deployment Standard

1. Select an active mission from the index above and download the import-ready `.json` blueprint via the Vault link.
2. Open your **n8n** instance (self-hosted Docker or n8n Cloud).
3. Click the top-right menu (`...`) -> **Import from File** and select the downloaded dossier.
4. Connect your API credentials as documented in the mission folder and run the verification test prompt.

> **Security Notice:** Raw importable `.json` workflow blueprints are distributed via the Vault links above rather than committed to this public repository. Never commit `.env` files, Webhook URLs, or live API keys when forking workflows.
