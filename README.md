<p align="center">
  <a href="https://crewvineai.com"><img src="assets/home.png" alt="Crewvine — find a job with AI" width="100%"></a>
</p>

# Crewvine MCP server

**Job search for your AI.** Crewvine is a remote [Model Context Protocol](https://modelcontextprotocol.io) server that lets Claude, ChatGPT, Cursor, Codex, VS Code, Gemini CLI and other MCP clients search **300,000+ active jobs in 180+ countries**. Results come back in 9 languages and link to the original employer posting.

```
https://crewvineai.com/mcp
```

- **No sign-in needed** to search, read and compare jobs.
- **Streamable HTTP**, so there is nothing to install or run locally.
- **Live data.** Listings come from public employer career sites and job boards. They are refreshed continuously, and every job links back to its source.
- **Listed in the official [MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=crewvine)** as `com.crewvineai/crewvine`.

> Try asking: *"Find 5 remote iOS jobs in Europe that pay over €80k and were posted in the last 2 weeks. Show the salary and a link for each."*

---

## Connect

### Claude (claude.ai / Desktop)
Go to **Customize → Connectors → Add → Add custom connector**, paste `https://crewvineai.com/mcp`, then turn on Crewvine in your chat.

### Claude Code
```sh
claude mcp add --transport http crewvine https://crewvineai.com/mcp
```

### ChatGPT
Go to **Plugins → + → Add custom MCP server**, paste `https://crewvineai.com/mcp`, and choose guest access for public job search. Then mention **@Crewvine** in a chat. Whether you can add custom servers depends on your plan and workspace.

### Cursor
Add this to `~/.cursor/mcp.json` (global) or `.cursor/mcp.json` (project):
```json
{
  "mcpServers": {
    "crewvine": { "url": "https://crewvineai.com/mcp" }
  }
}
```

### VS Code (GitHub Copilot)
Add this to `.vscode/mcp.json`:
```json
{
  "servers": {
    "crewvine": { "type": "http", "url": "https://crewvineai.com/mcp" }
  }
}
```

### Codex CLI
```sh
codex mcp add crewvine --url https://crewvineai.com/mcp
```

### Gemini CLI
Add this to `~/.gemini/settings.json`:
```json
{
  "mcpServers": {
    "crewvine": { "httpUrl": "https://crewvineai.com/mcp" }
  }
}
```

### Any other MCP client
Point it at the Streamable HTTP endpoint `https://crewvineai.com/mcp`. No API key is needed for public job search.

Setup guides in all 9 languages: [English](https://crewvineai.com/en/ai) · [简体中文](https://crewvineai.com/zh-cn/ai) · [繁體中文](https://crewvineai.com/zh-tw/ai) · [日本語](https://crewvineai.com/ja/ai) · [한국어](https://crewvineai.com/ko/ai) · [Español](https://crewvineai.com/es/ai) · [Deutsch](https://crewvineai.com/de/ai) · [Français](https://crewvineai.com/fr/ai) · [Português](https://crewvineai.com/pt-br/ai)

---

## What it looks like

<img src="assets/demo.gif" alt="Searching Crewvine for remote iOS engineer jobs and opening a posting" width="100%">

| Search 300,000+ live jobs | Connect your AI in one step |
|---|---|
| <img src="assets/jobs.png" alt="Crewvine job search for remote iOS engineer roles"> | <img src="assets/ai.png" alt="Crewvine for AI: MCP and CLI setup"> |

## Tools

Guests get three tools. Each tool takes an `action` plus `params`, which keeps the tool list short and saves tokens.

| Tool | Actions |
|---|---|
| `jobs` | `search`: filter by role or skill (`q`), city, country, remote region, working language, salary and posting date. `detail`: up to 20 jobs, with the original posting URL. `similar`, `recommend`, `collection`, `company`. |
| `job_detail` | `read`: read-only view of a posting, for clients that render widgets. |
| `account` | `schema`: returns the input fields for any action. |

Example:
```json
{ "action": "search", "params": { "q": "iOS engineer", "workMode": "remote", "salaryMin": 120000, "salaryPeriod": "year", "posted": 14, "pageSize": 5 } }
```

The older single-purpose tools still work: `search_jobs`, `get_job`, `similar_jobs`, `match_jobs` (paste resume text, get ranked jobs with a score and reasons) and `get_stats`.

**With a Crewvine account (OAuth).** You can also save jobs, set alerts, keep resumes, prepare applications and use the community. Anything sent on your behalf needs your confirmation first. See the [setup guide](https://crewvineai.com/en/ai).

## Prefer a terminal?

<img src="assets/cli.png" alt="Crewvine CLI searching remote iOS engineer jobs" width="100%">

```sh
npm i -g crewvineai            # Node.js 22.12+
crewvine search "data engineer" --remote --salary 120000 --days 14
crewvine show <job-id>
```

## Limits

Anonymous use is limited to 60 units/minute and 2,000/day per IP or recognized MCP session. Signing in raises this to 20,000/day per account. On HTTP 429, wait for `Retry-After`. Full details are in [llms.txt](https://crewvineai.com/llms.txt).

## Links

- Website: https://crewvineai.com
- For AI agents: [llms.txt](https://crewvineai.com/llms.txt) · [llms-full.txt](https://crewvineai.com/llms-full.txt) · [OpenAPI](https://crewvineai.com/openapi.json)
- Data sources and credits: https://crewvineai.com/en/data-sources
- Privacy: https://crewvineai.com/en/privacy

Questions or problems? [Open an issue](https://github.com/crewvine/crewvine-mcp/issues).

This repository contains documentation only. The text is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
