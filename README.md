# Jobrona MCP Server

[![Official MCP Registry](https://img.shields.io/badge/MCP_Registry-com.jobrona%2Fjobrona-blue)](https://registry.modelcontextprotocol.io/v0.1/servers/com.jobrona%2Fjobrona/versions/latest)
[![Glama MCP](https://img.shields.io/badge/Glama-Listed-10B981)](https://glama.ai/mcp/connectors/com.jobrona/jobrona)
[![ClawHub Skill](https://img.shields.io/badge/ClawHub-jobrona-purple)](https://clawhub.ai/lightsmite/jobrona)
[![HOL Registry](https://img.shields.io/badge/HOL_Registry-Verified-0EA5E9)](https://hol.org/registry/agent/uaid:aid:2XMJNC1Nm77hxSLoc79pWYbXMxBi9ah48FPw1Y4u5SzBvipVJ4ik1twJFSUdLrq1fv;uid=jobrona_mcp;registry=hashgraph-online;proto=mcp;nativeId=https://app.jobrona.com/mcp)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Remote **Streamable HTTP MCP server** for **[Jobrona](https://jobrona.com/)** — search **8,000,000+ live job openings** (including direct company ATS boards with `direct=true`), match resumes, benchmark salaries, and manage fact-grounded applications across **44 tools**.

- **Remote MCP Endpoint:** `https://app.jobrona.com/mcp`
- **Authentication:** Public read-only tools (job search, details, salary benchmarks) require **no sign-in**. Account & application tools use **OAuth 2.1 with Dynamic Client Registration (RFC 7591)**.
- **Official Server Card:** [`https://app.jobrona.com/.well-known/mcp.json`](https://app.jobrona.com/.well-known/mcp.json)
- **Human Setup Guide:** [`https://app.jobrona.com/chatgpt-claude`](https://app.jobrona.com/chatgpt-claude)

---

## One-Click Install

[![Install in ChatGPT](https://img.shields.io/badge/Install_in-ChatGPT-10A37F?logo=openai&logoColor=white)](https://chatgpt.com/plugins/plugin_asdk_app_6af0555bb9d88191bd5a1c4431173064)
[![Add to Claude](https://img.shields.io/badge/Add_to-Claude-D97757?logo=claude&logoColor=white)](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Jobrona&connectorUrl=https%3A%2F%2Fapp.jobrona.com%2Fmcp)
[![Add to Cursor](https://img.shields.io/badge/Add_to-Cursor-000000?logo=cursor&logoColor=white)](https://cursor.com/en/install-mcp?name=jobrona&config=eyJ1cmwiOiAiaHR0cHM6Ly9hcHAuam9icm9uYS5jb20vbWNwIn0%3D)
[![Install in VS Code](https://img.shields.io/badge/Install_in-VS_Code-007ACC?logo=visualstudiocode&logoColor=white)](https://insiders.vscode.dev/redirect/mcp/install?name=jobrona&config=%7B%22name%22%3A%20%22jobrona%22%2C%20%22type%22%3A%20%22http%22%2C%20%22url%22%3A%20%22https%3A%2F%2Fapp.jobrona.com%2Fmcp%22%7D)

---

## Client Configurations

### Claude Code CLI
```bash
claude mcp add --transport http jobrona https://app.jobrona.com/mcp
```

### OpenAI Codex CLI
```bash
codex mcp add jobrona --url https://app.jobrona.com/mcp
```

### Cursor (`.cursor/mcp.json`) / Cline / Windsurf
```json
{
  "mcpServers": {
    "jobrona": {
      "type": "http",
      "url": "https://app.jobrona.com/mcp"
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)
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

### Zed (`settings.json`)
```json
{
  "context_servers": {
    "jobrona": {
      "url": "https://app.jobrona.com/mcp"
    }
  }
}
```

### Goose (`~/.config/goose/config.yaml`)
```yaml
extensions:
  jobrona:
    type: streamable_http
    uri: https://app.jobrona.com/mcp
    enabled: true
```

---

## Key Capabilities (44 Tools)

- **Public (Zero Auth):** Search 8M+ live openings by role, country, remote policy, salary, or direct ATS (`direct=true`), inspect full job descriptions, and query real salary ranges.
- **Account & Applications (OAuth 2.1):** Match your resume against live roles, inspect application status & pending screening questions, block companies, adjust search limits, and queue applications (with explicit user confirmation).
- **Mail Triage (OAuth 2.1):** Read bounded employer replies with scam detection, review drafts, and send explicitly confirmed replies.

## Example Prompts

- *"Find remote senior backend engineer jobs in Germany on direct company ATS boards."*
- *"What is the realistic salary range for a Staff Rust Engineer in Europe?"*
- *"Show my top Jobrona job matches and any open screening questions."*

## Links

- Website: https://jobrona.com/
- Claude Plugin Bundle: https://github.com/lightsmite/jobrona-plugin
- Privacy Policy: https://app.jobrona.com/legal/privacy
- Terms of Service: https://app.jobrona.com/legal/terms
- Support: https://app.jobrona.com/contact
