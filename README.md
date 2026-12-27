# JobPost MCP server

Search live job openings and read full job details from [JobPost](https://jobpost.com), straight from your AI assistant.

JobPost indexes 2M+ live jobs from 16,000+ employers across 150+ countries, refreshed daily, with structured pay, location, seniority and workplace data.

- **Endpoint:** `https://jobpost.com/mcp` (Streamable HTTP, no API key)
- **Registry name:** `com.jobpost/jobs`

## Tools

| Tool | What it does |
| --- | --- |
| `search_jobs` | Search open jobs by keywords, location, remote, job type, seniority, posting date, minimum salary or employer. 10 results a page. |
| `get_job` | Full details for one job: description, pay, location and the apply link. |

## Connect

**Claude (claude.ai / Claude Desktop):** Settings → Connectors → Add custom connector → `https://jobpost.com/mcp`

**Claude Code:**

```bash
claude mcp add --transport http jobpost https://jobpost.com/mcp
```

**Any MCP client that supports remote servers:**

```json
{
  "mcpServers": {
    "jobpost": { "type": "http", "url": "https://jobpost.com/mcp" }
  }
}
```

## Example prompts

- "Find remote senior product designer jobs posted this week."
- "Python jobs in Toronto paying at least $120,000."
- "Show me the full description for the first one."

## Limits

Fair-use rate limits apply per network. For bulk access, contact [jobpost.com](https://jobpost.com/contact).

---

[jobpost.com](https://jobpost.com) · [Jobs by city](https://jobpost.com/jobs/cities) · [Salary data](https://jobpost.com/salaries)
