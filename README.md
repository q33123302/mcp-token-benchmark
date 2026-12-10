# MCP Server Token Benchmark

Measured `tools/list` payload sizes and resident token cost of popular MCP servers — from the protocol, not from READMEs.

**Why this exists**: every MCP directory copies the tool count from the README. That count is frequently wrong, and the context cost is never published at all. This repo spawns each server, speaks JSON-RPC, and measures what it actually returns.

**33 servers measured · 574 tools · 254,743 tokens total · 2195× spread**

Last run: 2026-12-10 · Debian 13 / node 22 · protocol `2025-06-18`

---

## Results

| Server | Real tools | README claims | Schema bytes | Resident tokens | Per tool | % of 200K |
|---|---:|---:|---:|---:|---:|---:|
| [getsentry/sentry-mcp](https://ai.dengwolai.com/en/p/getsentry--toolkit/) | 79 | — | 288,628 | **70,251** | 889 | 35.1% |
| [firecrawl/firecrawl-mcp-server](https://ai.dengwolai.com/en/p/firecrawl--firecrawl-mcp-server/) | 34 | — | 141,665 | **31,915** | 939 | 16.0% |
| [INSANE0777/Awwwards-mcp](https://ai.dengwolai.com/en/p/insane0777--awwwards-mcp/) | 42 | — | 87,036 | **20,431** | 486 | 10.2% |
| [mongodb-js/mongodb-mcp-server](https://ai.dengwolai.com/en/p/mongodb-js--mongodb-mcp-server/) | 31 | — | 85,030 | **19,337** | 624 | 9.7% |
| [makenotion/notion-mcp-server](https://ai.dengwolai.com/en/p/makenotion--notion-mcp-server/) | 24 | 24 | 76,215 | **17,500** | 729 | 8.8% |
| [haris-musa/excel-mcp-server](https://ai.dengwolai.com/en/p/haris-musa--excel-mcp-server/) | 46 | — | 69,051 | **17,075** | 371 | 8.5% |
| [apify/apify-mcp-server](https://ai.dengwolai.com/en/p/apify--apify-mcp-server/) | 13 | — | 61,547 | **13,983** | 1076 | 7.0% |
| [supabase-community/supabase-mcp](https://ai.dengwolai.com/en/p/supabase-community--supabase-mcp/) | 37 | **20** +17 | 35,459 | **8,565** | 231 | 4.3% |
| [ChromeDevTools/chrome-devtools-mcp](https://ai.dengwolai.com/en/p/chromedevtools--chrome-devtools-mcp/) | 33 | — | 33,210 | **7,344** | 223 | 3.7% |
| [chrisryugj/korean-law-mcp](https://ai.dengwolai.com/en/p/chrisryugj--korean-law-mcp/) | 10 | — | 21,380 | **6,065** | 607 | 3.0% |
| [DeusData/codebase-memory-mcp](https://ai.dengwolai.com/en/p/deusdata--codebase-memory-mcp/) | 17 | — | 21,684 | **5,031** | 296 | 2.5% |
| [microsoft/playwright-mcp](https://ai.dengwolai.com/en/p/microsoft--playwright-mcp/) | 25 | **21** +4 | 21,199 | **4,589** | 184 | 2.3% |
| [zhouxiaoka/autoclip](https://ai.dengwolai.com/en/p/zhouxiaoka--autoclip/) | 20 | — | 18,056 | **4,411** | 221 | 2.2% |
| [modelcontextprotocol/server-github](https://ai.dengwolai.com/en/p/modelcontextprotocol--server-github/) | 26 | 26 | 15,854 | **3,548** | 136 | 1.8% |
| [modelcontextprotocol/servers](https://ai.dengwolai.com/en/p/modelcontextprotocol--servers/) | 14 | **7** +7 | 13,113 | **2,879** | 206 | 1.4% |
| [modelcontextprotocol/server-memory](https://ai.dengwolai.com/en/p/modelcontextprotocol--server-memory/) | 9 | 9 | 11,065 | **2,448** | 272 | 1.2% |
| [modelcontextprotocol/server-git](https://ai.dengwolai.com/en/p/modelcontextprotocol--server-git/) | 14 | 14 | 9,568 | **2,217** | 158 | 1.1% |
| [MarkusPfundstein/mcp-obsidian](https://ai.dengwolai.com/en/p/MarkusPfundstein--mcp-obsidian/) | 15 | 15 | 9,147 | **2,062** | 137 | 1.0% |
| [XinaTian/MROffice](https://ai.dengwolai.com/en/p/xinatian--mroffice/) | 11 | — | 7,415 | **1,801** | 164 | 0.90% |
| [modelcontextprotocol/server-everything](https://ai.dengwolai.com/en/p/modelcontextprotocol--server-everything/) | 13 | 13 | 7,653 | **1,708** | 131 | 0.85% |
| [tavily-ai/tavily-mcp](https://ai.dengwolai.com/en/p/tavily-ai--tavily-mcp/) | 5 | 5 | 7,694 | **1,653** | 331 | 0.83% |
| [bethington/ghidra-mcp](https://ai.dengwolai.com/en/p/bethington--ghidra-mcp/) | 8 | — | 6,431 | **1,511** | 189 | 0.76% |
| [exa-labs/exa-mcp-server](https://ai.dengwolai.com/en/p/exa-labs--exa-mcp-server/) | 3 | **5** -2 | 6,633 | **1,500** | 500 | 0.75% |
| [onehumanbeing/esp32-iphone-agent](https://ai.dengwolai.com/en/p/onehumanbeing--esp32-iphone-agent/) | 15 | — | 5,709 | **1,374** | 92 | 0.69% |
| [upstash/context7](https://ai.dengwolai.com/en/p/upstash--context7/) | 2 | — | 5,599 | **1,227** | 614 | 0.61% |
| [modelcontextprotocol/servers-time](https://ai.dengwolai.com/en/p/modelcontextprotocol--servers-time/) | 3 | 3 | 4,291 | **1,052** | 351 | 0.53% |
| [modelcontextprotocol/server-sequential-thinking](https://ai.dengwolai.com/en/p/modelcontextprotocol--server-sequential-thinking/) | 1 | 1 | 4,642 | **1,003** | 1003 | 0.50% |
| [slack/mcp-server](https://ai.dengwolai.com/en/p/slack--mcp-server/) | 8 | 8 | 3,116 | **681** | 85 | 0.34% |
| [modelcontextprotocol/server-puppeteer](https://ai.dengwolai.com/en/p/modelcontextprotocol--server-puppeteer/) | 7 | 7 | 2,448 | **540** | 77 | 0.27% |
| [modelcontextprotocol/server-sqlite](https://ai.dengwolai.com/en/p/modelcontextprotocol--server-sqlite/) | 5 | 5 | 1,646 | **365** | 73 | 0.18% |
| [modelcontextprotocol/server-fetch](https://ai.dengwolai.com/en/p/modelcontextprotocol--server-fetch/) | 1 | 1 | 1,449 | **326** | 326 | 0.16% |
| [modelcontextprotocol/server-brave-search](https://ai.dengwolai.com/en/p/modelcontextprotocol--server-brave-search/) | 2 | 2 | 1,451 | **319** | 160 | 0.16% |
| [modelcontextprotocol/server-postgres](https://ai.dengwolai.com/en/p/modelcontextprotocol--server-postgres/) | 1 | 1 | 131 | **32** | 32 | 0.02% |

Sorted by token cost, heaviest first. Tokens are counted with `o200k_base` (the GPT-4o / o-series encoding) directly on the `tools/list` response body — **not** estimated from byte length. Earlier revisions of this repo used `bytes / 3.6`; the measured ratio actually ranges from 3.5 to 4.4 depending on how repetitive a given schema is, so estimates drifted by up to 20%.

## Three things this shows

**1. README tool counts are frequently wrong.** Of 33 servers, 4 disagree with their own README.

- `supabase-mcp` claims **20**, `tools/list` returns **37**
- `playwright-mcp` claims **21**, `tools/list` returns **25**
- `servers` claims **7**, `tools/list` returns **14**
- `exa-mcp-server` claims **5**, `tools/list` returns **3**

Anyone sizing a stack from READMEs is off by 2× in either direction.

**2. Per-tool cost is not a constant — it varies 28×.** It ranges from 32 to 1076 tokens per tool. `server-postgres` exposes one tool and costs 32 tokens; `sentry-mcp` exposes 79 and averages 889 each. "N tools × 110 tokens" style estimates are not usable.

**3. Stacking blows the context budget fast.**

| Stack | Tools | Tokens | % of 200K |
|---|---:|---:|---:|
| firecrawl-mcp-server | 34 | 31,915 | 16.0% |
| playwright-mcp | 25 | 4,589 | 2.3% |
| server-github | 26 | 3,548 | 1.8% |
| context7 | 2 | 1,227 | 0.61% |
| **Total** | **87** | **41,279** | **20.6%** |

That is 20.6% of a 200K window **before the conversation starts**.

The extreme end is worse: the three heaviest servers alone total **122,597 tokens — 61.3% of a 200K window**.

## Reproduce

```bash
node probe-standalone.mjs npx -y @modelcontextprotocol/server-memory
node probe-standalone.mjs --batch        # the batch set
node probe-standalone.mjs --diagnose     # environment check
```

Protocol version, Node version and OS all affect the payload slightly. The numbers above come from one machine; treat ±5% as run-to-run noise and re-measure when a server changes its tool surface.

## Full per-tool detail

Every server name in the table links to its page on **[ai.dengwolai.com](https://ai.dengwolai.com/en/)**, which adds the individual tool names and descriptions, copy-paste `mcpServers` configs for Claude Desktop / Claude Code / Cursor / VS Code / Codex / Gemini CLI / Windsurf, install commands, and a calculator that estimates an arbitrary combination before you install it.

- [All 33 measured servers](https://ai.dengwolai.com/en/lab/)
- [Token calculator](https://ai.dengwolai.com/en/token/) — paste any `mcpServers` JSON, get the resident cost
- [Config converter](https://ai.dengwolai.com/en/convert/)
- [All projects](https://ai.dengwolai.com/en/all/)

## License

Data: CC0. Project names and descriptions belong to their respective authors.
