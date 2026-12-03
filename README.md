# AmIOwed MCP server

[![M8ven Score](https://m8ven.ai/badge/mcp/juicykebab/amiowed-mcp)](https://m8ven.ai/mcp/juicykebab/amiowed-mcp?s=readme)

A hosted [Model Context Protocol](https://modelcontextprotocol.io/) server that lets AI assistants check flight-delay / cancellation compensation eligibility under **EU261** and **UK261** — jurisdiction, distance band, and the exact amount owed.

Powered by [AmIOwed](https://amiowedcompensation.com) — the same regulation engine as the site's calculator, so the answer never diverges.

- **Endpoint:** `https://amiowedcompensation.com/mcp`
- **Transport:** Streamable HTTP
- **Auth:** none (public, read-only)

## Install

Claude Code:

```bash
claude mcp add --transport http amiowed https://amiowedcompensation.com/mcp
```

Any MCP client that supports Streamable HTTP: point it at `https://amiowedcompensation.com/mcp`.

```json
{
  "mcpServers": {
    "amiowed": {
      "transport": "http",
      "url": "https://amiowedcompensation.com/mcp"
    }
  }
}
```

## Tools

| Tool | What it does |
|------|--------------|
| `check_compensation` | Given departure + arrival airports (IATA), delay hours, and whether the flight was cancelled, returns eligibility, jurisdiction (EU261 vs UK261), distance band, and the amount owed in EUR/GBP, plus a link to start a claim. |
| `list_airports` | List supported airports with IATA code, city and region. |

## Example

> "My LHR→JFK flight landed 4 hours late — am I owed anything?"

The assistant calls `check_compensation` (from: LHR, to: JFK, delayHours: 4) and answers: yes, UK261, long-haul band, **£520**, with a link to the claim letter on amiowedcompensation.com.

## Notes

- Read-only. No account, no API key.
- Informational eligibility estimate based on the published EU261 / UK261 rules; it is not legal advice.
- Compensation can be reduced (e.g. 50%) when a re-route limits the arrival delay, and excluded for extraordinary circumstances — the tool returns the standard entitlement.

## About

Built and maintained by [AmIOwed](https://amiowedcompensation.com) — check what your delayed or cancelled flight owes you under EU261 and UK261, free.

## License

MIT — see [LICENSE](LICENSE).
