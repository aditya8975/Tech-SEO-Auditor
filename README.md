&lt;div align=&quot;center&quot;&gt;

# Tech SEO Auditor v5.0 Enterprise

**Local-First, 1M-URL Technical SEO Crawler, WCAG 2.2 Auditor, Server Log Analyzer, Cloud Worker API & 8-Tool MCP Server**

[Version](https://www.google.com/search?q=.%2Fpackage.json)
[Node.js](https://www.google.com/search?q=https%3A%2F%2Fnodejs.org)
[](#testing--verification)
[](#mcp-server-ai-agent-integration)
[](#license)

Built directly on primary web standards: **RFC 9110**, **RFC 9309**, **RFC 6596**, **RFC 8288**, **RFC 5646 (BCP 47)**, **RFC 8446**, **WHATWG HTML Living Standard**, **sitemaps.org 0.9**, **Schema.org**, **W3C WCAG 2.2**, and **Google Search Central**.

&lt;/div&gt;

---

## Verified Benchmarks

| Metric | Measured Result |
| :--- | :--- |
| **Crawl Throughput** | `900.9 URLs/sec` (200-page local benchmark) |
| **Memory Footprint** | `46.8 MB RSS` peak on 200-page benchmark |
| **Automated Test Coverage** | `67 / 67` checks passing across 8 test suites |
| **False-Positive Gate** | `0` false alarms on `/clean-page` control URL |
| **Architecture Scale** | Up to `1,000,000 URLs` via SQLite cursor streaming |

---

## Key Capabilities

### 1. 1M-URL End-to-End Streaming Architecture
- **SQLite-First Storage & Cursors (`src/storage.js`)**: Chunked cursor iterators (`iteratePages`, `iterateIssues`, `iterateEdges`), batched transactions, and live Pause / Resume / Stop checkpoints with automatic JSON fallback.
- **Paginated Electron IPC (`electron/main.js`)**: Caps initial UI IPC payloads at 500 rows (`truncatedForIpc`) while driving table browsing and filtering directly from SQLite cursors (`audit:queryPages`, `audit:queryIssues`).
- **Constant-RAM Finalization & Export (`src/checks/linkGraph.js`, `src/reporter.js`)**: `Float64Array` streaming PageRank (`computeStreamingPageRank`) plus streaming `pages.csv`, `issues.csv`, and **SARIF 2.1.0** writers (`--stream-export`).

### 2. HTTP/2, Proxy Tunneling & Network Layer Depth
- **HTTP/2 Multiplexing (`src/utils/httpClient.js`)**: Optional `undici` HTTP/2 client (`--http2`) with transparent `gzip`, `deflate`, and `br` decompression and `MISSING_HTTP_COMPRESSION` auditing.
- **HTTP & HTTPS `CONNECT` Proxy Pool (`--proxy`)**: Round-robin proxy rotation with basic proxy authentication and real `HTTP CONNECT` + TLS upgrade tunneling for HTTPS targets.
- **Granular Timings & TLS Inspector**: Measures DNS, TCP, TLS, TTFB, and Total latency per URL and audits TLS certificates once per HTTPS host (`TLS_CERT_EXPIRED`, `TLS_CERT_EXPIRING_SOON`, `TLS_CERT_INVALID`).

### 3. Technical SEO, Server Logs & Visual SPA Auditing
- **Server Log Analyzer (`src/checks/logAnalyzer.js`)**: Parses Apache/Nginx Combined Log Format and Cloudflare JSONL logs; detects Search bots (`Googlebot`, `Bingbot`, `Applebot`) and AI crawlers (`GPTBot`, `OAI-SearchBot`, `ClaudeBot`, `PerplexityBot`) to surface **Crawl Budget Waste** and **Unvisited Indexable Pages**.
- **Internal PageRank & Link Opportunities (`src/checks/linkGraph.js`)**: Power-method PageRank (`0–100`) pairing high-authority donors with orphan or low-inlink pages in the same semantic topic cluster.
- **Playwright JS Rendering, Visual Diff & WAF Stealth (`src/checks/jsRenderDiff.js`)**: Full SPA link discovery with `RenderSemaphore` (`--js-concurrency`), third-party tracker blocking, console/network error capture, disk-saved Desktop (`1440×900`) & Mobile (`390×844`) screenshots, line-level Raw vs. Rendered HTML Diff, Interactive Browser Login (`--storage-state`), and optional `stealthMode`.
- **Deep Audit Depth**: External broken links (`--check-external`), Image/CSS/JS asset & CLS audit (`--check-assets`), nested Schema.org + RDFa Rich Results validation, faceted crawl trap detection (`FACETED_CRAWL_TRAP`), pagination/UTM hygiene, boilerplate-stripped readability (`--readability`), WCAG 2.2 (`axe-core`), and Lighthouse CWV.

### 4. Neural Embeddings, Multi-Language NLP & Off-Page Data
- **Near-$O(N)$ Duplicate & Cannibalization Detection (`src/checks/duplicates.js`, `src/checks/embeddings.js`)**: 4-band 16-bit SimHash near-duplicates + multi-band random hyperplane LSH keyword cannibalization (`--cannibalization`) backed by pluggable **ONNX (`all-MiniLM-L6-v2`)**, **OpenAI**, **Gemini**, or zero-download multilingual dense embeddings.
- **Multi-Language Spellchecking (`src/checks/spellingGrammar.js`)**: Pluggable `nspell` / Hunspell (`.aff`/`.dic`), 220+ curated web/SEO misspellings, and optional LanguageTool API.
- **Off-Page Authority Connectors (`src/integrations/offPageApi.js`)**: Pluggable **DataForSEO** (`backlinks/summary`) and **Majestic** (`GetIndexItemInfo`) connectors attaching Referring Domains, Backlinks, Trust Flow, and Spam Score directly to crawled URLs.

### 5. Enterprise Workflows, Cloud Worker & Commercial Ops
- **Historical Projects Workspace (`src/workspace.js`)**: Persistent per-domain crawl history with inline SVG Health Score & P0 Critical trend charts.
- **Issue Trackers, BI Warehouses & OAuth2 (`src/integrations/`)**: 1-click push to **Jira**, **Linear (GraphQL)**, and **GitHub Issues**; streaming **BigQuery & Snowflake** NDJSON + auto-generated JSON schemas and Snowflake DDL (`--warehouse-export`); localhost loopback **OAuth2 PKCE** desktop sign-in for Google Search Console & GA4.
- **Cloud Crawl Worker REST API (`src/cloud/workerServer.js`)**: Deployable Node + Docker Compose team server (`POST /api/crawls`, `GET /api/crawls/:id`, `GET /api/crawls/:id/pages`, `GET /api/projects`) with Bearer API-key authentication.
- **Offline Ed25519 Licensing & Billing Webhooks (`src/licensing.js`, `src/cloud/licenseServer.js`)**: Cryptographically signed `TSA4.` keys (`FREE`, `PRO`, `AGENCY`, `ENTERPRISE`), `runSiteAudit` tier enforcement, HMAC-SHA256 verified **Stripe** and **LemonSqueezy** webhook minting server, opt-in PII-scrubbed crash telemetry (`src/telemetry.js`), `electron-updater`, and Windows/macOS code-signing CI (`.github/workflows/release-sign.yml`).


## License

MIT — see `LICENSE` for details.
