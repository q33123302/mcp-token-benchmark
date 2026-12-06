# MCP Server Token Benchmark

Measured `tools/list` payload sizes and resident token cost of popular MCP servers — from the protocol, not from READMEs.

**Why this exists**: every MCP directory copies the tool count from the README. That count is frequently wrong, and the context cost is never published at all. This repo spawns each server, speaks JSON-RPC, and measures what it actually returns.

## Results

Measured on Debian 13 / node 22.23.3, protocol `2025-06-18`.

| Server | Real tools | README claims | Schema bytes | Resident tokens | Per tool |
|---|---|---|---|---|---|
| `@modelcontextprotocol/server-sequential-thinking` | 1 | — | 4,642 | 1,289 | **1,289** |
| `@modelcontextprotocol/server-memory` | 9 | — | 11,065 | 3,074 | 342 |
| `@modelcontextprotocol/server-filesystem` | **14** | 7 | 13,113 | 3,643 | 260 |
| `@upstash/context7-mcp` | 2 | 2 | 5,599 | 1,555 | 777 |
| `github-mcp-server` | 26 | 97 | 15,854 | 4,404 | 169 |
| `@notionhq/notion-mcp-server` | 24 | — | 76,215 | **21,171** | 882 |
| `@playwright/mcp` | **25** | 21 | 21,199 | 5,889 | 236 |
| `chrome-devtools-mcp` | 33 | — | 33,210 | 9,225 | 280 |
| `firecrawl-mcp` | 28 | — | **98,311** | **27,309** | 975 |

Conversion: `tokens ≈ schema bytes / 3.6` — JSON schema is highly repetitive and compresses harder than prose.

## Three things this shows

**1. README tool counts are unreliable.** `server-filesystem` claims 7 tools; `tools/list` returns **14**. `playwright-mcp` claims 21, actual 25. `github-mcp-server` claims 97, actual 26. Anyone sizing a stack from READMEs is off by 2x in either direction.

**2. Per-tool cost varies 7.6x** (169 → 1,289 tokens). It is not a constant. `sequential-thinking` has exactly **one** tool and costs 1,289 tokens because its parameter tree is deep. So "N tools × 110 tokens" style estimates are not usable.

**3. Stacking blows the context budget fast.**

| Stack | Tools | Tokens | % of 200K |
|---|---|---|---|
| github + playwright + firecrawl + context7 | 81 | **39,157** | **19.6%** |

That is 19.6% of a 200K window **before the conversation starts**. Firecrawl alone is 27,309 of it.

## Reproduce

```bash
node probe-standalone.mjs npx -y @modelcontextprotocol/server-memory
node probe-standalone.mjs --batch        # the 7-server set above
node probe-standalone.mjs --diagnose     # environment check
```

`probe-standalone.mjs` is a single file with zero dependencies. It:

1. spawns the server's own `npx` / `uvx` command
2. sends `initialize` (protocol `2025-06-18`)
3. sends `notifications/initialized`
4. sends `tools/list`
5. measures the byte length of the returned JSON
6. kills the process tree

Run each server **twice** if you care about startup time — the first run is dominated by `npx` downloading the package (1,700–3,200ms), the second is the real startup (330–480ms).

## Caveats

- These are **stdio** servers only. HTTP/SSE servers with auth are excluded.
- Some servers require an API key. Where `initialize` + `tools/list` only checks non-empty env vars, a placeholder value was used and is recorded in the JSON as `used_placeholder_env`.
- Token counts are a `bytes / 3.6` approximation of a real tokenizer, not an exact BPE count. Relative comparison between servers holds; the absolute number is within roughly ±10%.
- Startup times are from a warm `npx` cache. Your first install will be slower.

## Live, continuously updated

- Full table with per-server detail: https://ai.dengwolai.com/en/lab/
- Paste your own `mcp.json` and get the total cost: https://ai.dengwolai.com/en/token/
- Convert between Claude / Cursor / Codex TOML / VS Code formats: https://ai.dengwolai.com/en/convert/

## License

MIT for the script. The measured data is free to reuse with attribution.
