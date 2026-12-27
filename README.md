# Jobrona MCP Server

[![Jobrona MCP connector](https://glama.ai/mcp/connectors/com.jobrona/jobrona/badges/score.svg)](https://glama.ai/mcp/connectors/com.jobrona/jobrona)
[![Official MCP Registry](https://img.shields.io/badge/MCP%20Registry-com.jobrona%2Fjobrona-blue)](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.jobrona/jobrona)
[![ChatGPT App](https://img.shields.io/badge/ChatGPT%20App-1--Click%20Install-10a37f)](https://chatgpt.com/plugins/plugin_asdk_app_6af0555bb9d88191bd5a1c4431173064)

Remote Streamable HTTP [Model Context Protocol (MCP)](https://modelcontextprotocol.io) server for **[Jobrona](https://jobrona.com)** — search **8,000,000+ live jobs** (including direct company ATS boards like Greenhouse, Lever, Ashby, Workday, Workable, SmartRecruiters, BambooHR, Personio), match a resume with **zero sign-in**, benchmark salaries, inspect live employer reply rates, and automate fact-grounded job applications.

- **Remote MCP Endpoint (Streamable HTTP):** `https://app.jobrona.com/mcp`
- **Authentication:** Optional OAuth 2.1 (Dynamic Client Registration + PKCE) — **5 public read-only tools work with zero sign-in**, 39 account tools unlock after OAuth.
- **Official ChatGPT App (1-click):** https://chatgpt.com/plugins/plugin_asdk_app_6af0555bb9d88191bd5a1c4431173064
- **Human Setup Guide:** https://app.jobrona.com/chatgpt-claude
- **Glama Listing:** https://glama.ai/mcp/connectors/com.jobrona/jobrona
- **Agent Spec / OpenAPI:** https://app.jobrona.com/SKILL.md · https://app.jobrona.com/openapi.json · https://app.jobrona.com/llms.txt

---

## Quick Install

### Cursor (1-Click or `.cursor/mcp.json`)

[![Install in Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](cursor://anysphere.cursor-deeplink/mcp/install?name=jobrona&config=eyJ1cmwiOiAiaHR0cHM6Ly9hcHAuam9icm9uYS5jb20vbWNwIn0=)

```json
{
  "mcpServers": {
    "jobrona": {
      "url": "https://app.jobrona.com/mcp"
    }
  }
}
```

### VS Code / GitHub Copilot (`.vscode/mcp.json`)

[![Install in VS Code](https://img.shields.io/badge/VS%20Code-Install%20MCP-007ACC?logo=visualstudiocode)](vscode:mcp/install?%7B%22name%22%3A%20%22jobrona%22%2C%20%22type%22%3A%20%22http%22%2C%20%22url%22%3A%20%22https%3A//app.jobrona.com/mcp%22%7D)

```json
{
  "servers": {
    "jobrona": {
      "type": "http",
      "url": "https://app.jobrona.com/mcp"
    }
  }
}
```

### Claude Code

```bash
claude mcp add --transport http jobrona https://app.jobrona.com/mcp
```

### Claude.ai / Claude Desktop

Go to **Settings → Connectors → Add custom connector** and enter:
`https://app.jobrona.com/mcp`

### ChatGPT (Official App — 1-Click)

Install directly from the official ChatGPT Plugin Store:
https://chatgpt.com/plugins/plugin_asdk_app_6af0555bb9d88191bd5a1c4431173064

### Windsurf / Cline / Stdio Bridge (`mcp-remote`)

```json
{
  "mcpServers": {
    "jobrona": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://app.jobrona.com/mcp"]
    }
  }
}
```

---

## Tools (44 Total)

### 5 Public Read-Only Tools (No Sign-In Required)

| Tool | Description |
| --- | --- |
| `search_jobs` | Search 8M+ live jobs by `query`, `role`, `skill`, `level`, `country`, `city`, `remote`, `min_salary`, `direct` (direct ATS boards), `responsive`, `posted_within_days`, `sort_by`. |
| `get_job` | Read full details of a job posting (returns up to 5 similar live roles if closed). |
| `match_resume_text` | Paste resume text to match against live jobs with fit reasons and direct `apply_url` (stateless — nothing is saved). |
| `get_salary_range` | Live p25 / median / p75 salary ranges for a role and country. |
| `best_paying_roles` | Highest-paying roles for a given skill set and location. |

### 39 Account Tools (OAuth 2.1 with DCR + PKCE)

- **Read (14):** `list_my_matches`, `list_my_applications`, `list_open_questions`, `get_application`, `find_hiring_manager`, `get_search_settings`, `get_overview`, `get_my_profile`, `list_saved_answers`, `get_onboarding_status`, `get_github_import`, `list_my_mail`, `get_mail_message`, `get_mail_activity`.
- **Write (25):** `start_onboarding`, `apply_to_job`, `mark_applied_myself`, `withdraw_application`, `dismiss_match`, `restore_match`, `answer_question`, `pause_search`, `resume_search`, `update_search_settings`, `block_company`, `unblock_company`, `set_github_import`, `update_profile_preferences`, `add_fact`, `update_fact`, `remove_fact`, `set_work_authorization`, `remove_work_authorization`, `set_saved_answer`, `remove_saved_answer`, `mark_thread_not_scam`, `edit_reply_draft`, `approve_reply` (requires explicit confirmation), `undo_mail_action`.

---

## Example Prompts

- *"Search remote senior Rust engineer jobs in Europe with salary above $120k posted in the last 7 days."*
- *"Here is my resume text — find the top matching live direct-ATS roles and tell me why each fits."*
- *"What is the median salary for a Staff Backend Engineer in Germany vs the US?"*
- *"List my top Jobrona matches and queue applications for the top 3."*

## Open Public Datasets (No API Key)

- Live reply rates across company ATS boards: https://app.jobrona.com/reply-rates (`GET /api/v1/public/reply-rates`)
- Salary benchmarks & 2026 take-home calculator: https://app.jobrona.com/salary (`GET /api/v1/public/salary`)
- Live job index count: https://jobrona.com/stats.json

## Privacy, Terms & Support

- Privacy Policy: https://app.jobrona.com/legal/privacy
- Terms of Service: https://app.jobrona.com/legal/terms
- Support: https://app.jobrona.com/contact · Telegram: https://t.me/Jobrona_bot

## License

MIT — see [LICENSE](./LICENSE).
