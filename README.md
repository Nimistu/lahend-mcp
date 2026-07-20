# lahend MCP — Estonian court decisions for AI assistants

Connect any MCP-compatible AI assistant (Claude, Cursor, ChatGPT, and more) to the
**full published case law of the Estonian courts** — civil, administrative and criminal
decisions from Riigi Teataja. Search the actual decision text, read a ruling in full, or
pull every case involving a given company — in plain language, **free, no API key,
read-only**.

Powered by **[lahend.ee](https://lahend.ee)**, a free, ad-free court-decision search
engine that indexes the Riigi Teataja corpus and links every ruling to the companies
named in it (via the Estonian Business Register / [nimistu.ee](https://nimistu.ee)).

- **Endpoint (Streamable HTTP):** `https://lahend.ee/api/lahend-mcp/mcp`
- **Free** — no API key, no signup, read-only
- **Full-text** — searches the decision text, not just metadata
- **Company-linked** — every ruling ties to the companies it names

## Why this over a Riigi Teataja API wrapper

Riigi Teataja publishes the decisions; lahend.ee makes them *usable* for an agent:

- **Full-text search** over the decision body, inflection-tolerant, with exact `"quoted
  phrases"` — not just title/metadata lookups.
- **Company ↔ case-law join** — `rulings_by_company` returns every decision naming a
  company by its 8-digit registry code, with each party's role (claimant / defendant).
  No other Estonian legal tool exposes this.
- **Browsable structure** — courts and areas of law with live counts, as filters.
- **ChatGPT-compatible** `search` + `fetch`, so the same server works across clients.

## Quick start

### Claude Code

```bash
claude mcp add --transport http lahend https://lahend.ee/api/lahend-mcp/mcp
```

### Cursor

Add to `~/.cursor/mcp.json` (global) or `.cursor/mcp.json` (project):

```json
{
  "mcpServers": {
    "lahend": {
      "url": "https://lahend.ee/api/lahend-mcp/mcp"
    }
  }
}
```

### Claude Desktop and other clients

```json
{
  "mcpServers": {
    "lahend": {
      "url": "https://lahend.ee/api/lahend-mcp/mcp"
    }
  }
}
```

Stdio-only clients can bridge via [`mcp-remote`](https://www.npmjs.com/package/mcp-remote):

```json
{
  "mcpServers": {
    "lahend": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://lahend.ee/api/lahend-mcp/mcp"]
    }
  }
}
```

**Transports:** Streamable HTTP at `https://lahend.ee/api/lahend-mcp/mcp` (recommended) ·
SSE at `https://lahend.ee/api/lahend-mcp/sse`.

## What you can ask

You talk to it in natural language — you don't need to know case numbers or tool details.

- Find Estonian rulings about `kahju hüvitamine` (damages)
- Show me the full text of case `2-26-111516/11`
- Every court case involving company registry code 16887028, and their outcomes
- Recent bankruptcy (`pankrot`) decisions
- Which courts have the most decisions? Which areas of law?
- Administrative-court rulings on `korrakaitse` since 2026-01-01

## Tools

Seven tools over the full lahend.ee corpus:

| Tool | What it does |
| --- | --- |
| **search** | Full-text ruling search; returns matches with a stable id + lahend.ee URL (ChatGPT-compatible) |
| **fetch** | A decision's full text + metadata by id (ChatGPT-compatible) |
| **search_rulings** | Filtered search: court, case type (civil/administrative/criminal), area of law, date range |
| **rulings_by_company** | Every ruling naming a company, by registry code, with each party's role — unique to lahend.ee |
| **list_courts** | All courts, with decision counts |
| **list_categories** | All areas of law, with decision counts |
| **recent_rulings** | The newest published decisions |

## Data sources and attribution

Decisions are **Riigi Teataja open data**, reused under the Riigi Teataja Act. Natural
persons are anonymised by the courts. Company links come from
[nimistu.ee](https://nimistu.ee), which aggregates the Estonian Business Register and
related open data.

- Website — <https://lahend.ee>
- MCP connection page — <https://lahend.ee/mcp>
- Company data — <https://nimistu.ee>

## License

The configuration examples and documentation in this repository are released under the
[MIT License](LICENSE). The lahend.ee service and the underlying Riigi Teataja data have
their own terms.
