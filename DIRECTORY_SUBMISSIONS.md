# MCP Directory Submission Playbook — Quietframe Labs

Push this repository to `https://github.com/quietframelab/mcp-servers` first, then submit in the exact order below (Official MCP Registry & Glama feed downstream aggregators automatically).

---

## 1. Official MCP Registry (`registry.modelcontextprotocol.io`)

`server.json` in this repo is pre-formatted to schema `2025-12-11` for remote Streamable HTTP servers (`io.github.quietframelab/mcp-servers`).

**Publish commands (run inside repo root):**
```bash
# 1. Install official mcp-publisher CLI (macOS/Linux Homebrew or GitHub release)
brew install mcp-publisher
# Or download binary from: https://github.com/modelcontextprotocol/registry/releases

# 2. Authenticate with GitHub (verifies io.github.quietframelab namespace)
mcp-publisher login github

# 3. Validate & publish server.json
mcp-publisher publish
```

**Verify listing:**
- `https://registry.modelcontextprotocol.io/v0/servers?search=quietframelab`

---

## 2. Glama MCP Directory (`glama.ai/mcp/servers`)

`glama.json` is already in the repo root with `"maintainers": ["quietframelab"]`.

- **Submission URL:** https://glama.ai/mcp/servers (click **Add Server** / submit GitHub repo URL)
- **Repository URL:** `https://github.com/quietframelab/mcp-servers`
- **Claim ownership:** Sign in with GitHub (`quietframelab`) and click **Claim Ownership** — Glama reads `glama.json` automatically.
- **After indexing:** Copy your exact Glama listing URL into `README.md` before opening the `awesome-mcp-servers` PR (required by their backlink check).

---

## 3. GitHub `punkpeye/awesome-mcp-servers` (and `awesome-remote-mcp-servers`)

**Prerequisite:** Complete Step 2 (Glama) and ensure the Glama backlink is in `README.md`.

### A. `punkpeye/awesome-mcp-servers`
- **Repo:** https://github.com/punkpeye/awesome-mcp-servers
- **Recommended Category:** `💰 Finance & Fintech` or `📊 Data Platforms` (alphabetical order)
- **Exact 1-line Markdown PR Entry:**
```markdown
- [Quietframe Labs MCP Servers](https://github.com/quietframelab/mcp-servers) 📇 ☁️ - 9 browserless US & Canada public-API MCP servers on Apify (SEC EDGAR, FDA/Health Canada recalls, Federal Register, CanadaBuys, USASpending, OFAC/SEMA sanctions, CISA KEV/NVD CVEs, ClinicalTrials v2, and GEO/llms.txt audits).
```
- **PR Note:** Mention that `README.md` includes the backlink to the Glama MCP server listing.

### B. `punkpeye/awesome-remote-mcp-servers` (Hosted Remote Endpoints)
- **Repo:** https://github.com/punkpeye/awesome-remote-mcp-servers
- **Exact 1-line Markdown PR Entry:**
```markdown
- [Quietframe Labs MCP Servers](https://apify.com/QuietframeLabs) - Hosted Apify MCP fleet (`https://mcp.apify.com`) covering US/Canada regulatory, GovCon, sanctions, CVE, clinical trials, and GEO/llms.txt audits. ([Docs](https://github.com/quietframelab/mcp-servers))
```

---

## 4. LobeHub MCP Marketplace (`lobehub.com/mcp`)

- **Submission URL:** https://lobehub.com/mcp (click **Submit MCP Server**)
- **Repository URL:** `https://github.com/quietframelab/mcp-servers`
- **Title:** `Quietframe Labs — US & Canada Regulatory, GovCon & GEO MCP Servers`
- **Short Description:** `12 fast, browserless MCP servers on Apify backed by official US/Canada government APIs (SEC EDGAR, openFDA, Health Canada, Federal Register, CanadaBuys, USASpending, OFAC/SEMA, CISA KEV/NVD, ClinicalTrials.gov v2) plus GEO/llms.txt AI-search audits.`
- **Tags:** `mcp`, `apify`, `sec-edgar`, `govcon`, `compliance`, `sanctions`, `cve`, `clinical-trials`, `geo`, `llms-txt`

---

## 5. mcp.so (`mcp.so/submit`)

- **Submission URL:** https://mcp.so/submit (choose the **Free** queue option — no need for paid listing)
- **Repository URL:** `https://github.com/quietframelab/mcp-servers`
- **Endpoint URL:** `https://mcp.apify.com`
- **Title:** `Quietframe Labs MCP Servers (US/Canada Gov, Regulatory & GEO)`
- **Description:** `9 production-ready, 256MB browserless MCP servers hosted on Apify covering official US & Canadian government data (SEC EDGAR, FDA/Health Canada recalls, Federal Register, CanadaBuys, USASpending, OFAC/SEMA sanctions, CISA KEV/NVD CVEs, ClinicalTrials v2) and GEO/llms.txt website audits. Includes paired n8n workflow templates and daily automated health checks.`
