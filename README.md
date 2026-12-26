# Quietframe Labs — Public-API & Regulatory MCP Servers

[![Apify Store](https://img.shields.io/badge/Apify_Store-QuietframeLabs-00A859?logo=apify&logoColor=white)](https://apify.com/QuietframeLabs)
[![MCP Compatible](https://img.shields.io/badge/MCP-Streamable_HTTP_%26_Stdio-5B21B6)](https://mcp.apify.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Daily Canary](https://img.shields.io/badge/Health_Checks-Daily_Automated-22C55E)](https://apify.com/QuietframeLabs)

**12 fast, browserless, 100% legal Model Context Protocol (MCP) servers** hosted on [Apify](https://apify.com/QuietframeLabs) for AI agents (**Claude Desktop, Cursor, Windsurf**) and workflow automation (**n8n, Make**).

Every server runs on **256 MB pure HTTP** (~1 s latency), pulls exclusively from **official US & Canadian government open APIs** (plus direct HTTP GEO/AI-search inspection), and is verified by **daily automated canary health checks**.

---

## MCP Server Fleet (12 Servers)

| # | MCP Server | Status | Official Data Source | Pay-Per-Event Pricing | Paired n8n Workflow |
|---|---|---|---|---|---|
| 1 | [**SEC EDGAR Filings MCP**](https://apify.com/QuietframeLabs/sec-edgar-filings-mcp) | Live | US SEC EDGAR API (8-K, Form D, 10-K, Form 4, 13F) | `$0.005` start + `$0.005`/filing | `01_sec_edgar_daily_filing_alerts.json` |
| 2 | [**North America Regulatory Recalls MCP**](https://apify.com/QuietframeLabs/na-regulatory-recalls-mcp) | Live | US openFDA + Health Canada Recalls APIs | `$0.005` start + `$0.004`/recall | `02_na_recall_compliance_monitor.json` |
| 3 | [**GEO & llms.txt Audit MCP**](https://apify.com/QuietframeLabs/geo-llms-audit-mcp) | Live | Direct HTTP (`robots.txt`, `/llms.txt`, JSON-LD, 0–100 score) | `$0.005` start + `$0.02`/site | `03_weekly_geo_llms_audit_tracker.json` |
| 4 | [**US Federal Register Rules MCP**](https://apify.com/QuietframeLabs/federal-register-rules-mcp) | Live | US Federal Register API (Rules, Executive Orders, Deadlines) | `$0.005` start + `$0.004`/doc | `04_federal_register_daily_compliance_alerts.json` |
| 5 | [**CanadaBuys Federal Tenders MCP**](https://apify.com/QuietframeLabs/canadabuys-tenders-mcp) | Live | Government of Canada CanadaBuys Open Data | `$0.005` start + `$0.005`/tender | `05_canadabuys_daily_tender_radar.json` |
| 6 | [**USASpending Federal Awards MCP**](https://apify.com/QuietframeLabs/usaspending-awards-mcp) | Launching Dec 27 | USASpending.gov API (Contracts, Grants, IDVs, Loans) | `$0.005` start + `$0.005`/award | `06_usaspending_weekly_govcon_awards_tracker.json` |
| 7 | [**US OFAC & Canada SEMA Sanctions MCP**](https://apify.com/QuietframeLabs/sanctions-watchlist-mcp) | Launching Dec 27 | US Treasury OFAC SDN + Canada SEMA Sanctions | `$0.005` start + `$0.005`/match | `07_sanctions_kyc_watchlist_screener.json` |
| 8 | [**CISA KEV & NIST NVD CVE MCP**](https://apify.com/QuietframeLabs/cisa-nvd-cve-mcp) | Launching Dec 27 | US CISA KEV + NIST NVD CVE 2.0 APIs | `$0.005` start + `$0.004`/CVE | `08_cisa_kev_daily_cve_security_alerts.json` |
| 9 | [**ClinicalTrials.gov v2 Pharma MCP**](https://apify.com/QuietframeLabs/clinicaltrials-v2-mcp) | Launching Dec 27 | ClinicalTrials.gov REST API v2 | `$0.005` start + `$0.005`/trial | `09_clinicaltrials_pharma_pipeline_tracker.json` |
| 10 | [**SEC EDGAR XBRL Financials MCP**](https://apify.com/QuietframeLabs/sec-xbrl-financials-mcp) | Launching Dec 28 | US SEC EDGAR XBRL Company Facts API (10-K/10-Q GAAP) | `$0.005` start + `$0.005`/fact | `10_sec_xbrl_quarterly_financials_tracker.json` |
| 11 | [**OSV.dev & GHSA Package Vulns MCP**](https://apify.com/QuietframeLabs/osv-package-vulns-mcp) | Launching Dec 28 | Google OpenSSF OSV.dev & GHSA (npm, PyPI, Go, Maven, Cargo) | `$0.005` start + `$0.004`/vuln | `11_osv_daily_dependency_vuln_scanner.json` |
| 12 | [**North America FX & Treasury Rates MCP**](https://apify.com/QuietframeLabs/na-fx-treasury-rates-mcp) | Launching Dec 28 | Bank of Canada Valet + US Treasury Fiscal Data APIs | `$0.005` start + `$0.004`/obs | `12_na_daily_fx_treasury_rates_sync.json` |

---

## 1-Click MCP Client Configuration

All 12 Actors are automatically exposed over Apify's official MCP endpoint (`https://mcp.apify.com`).

### Streamable HTTP (Recommended — Cursor, Windsurf, Remote MCP Clients)

**Option A — OAuth (no token in config):**
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com"
    }
  }
}
```

**Option B — Bearer Token:**
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

### Local Stdio (Claude Desktop & Stdio-Only Clients)

```json
{
  "mcpServers": {
    "actors-mcp-server": {
      "command": "npx",
      "args": ["-y", "@apify/actors-mcp-server"],
      "env": {
        "APIFY_TOKEN": "YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

> Get a free Apify account & API token (includes **$5/month free usage credits** — enough for ~1,000+ regulatory records/month) at [console.apify.com](https://console.apify.com/settings/integrations).

---

## Try Online via Glama MCP Directory

Browse tools, check quality scores, and test online using [Glama MCP Servers](https://glama.ai/mcp/servers) and [MCP Inspector](https://glama.ai/mcp/inspector).

*(Update this link to your exact `glama.ai/mcp/servers/@quietframelab/mcp-servers` slug once indexed.)*

---

## Why Quietframe Labs?

- **100% Public Official Sources**: Zero login walls, zero copyright/TOS gray areas — built strictly on US & Canadian federal open data APIs and public HTTP standards (`robots.txt`, `/llms.txt`, JSON-LD).
- **Transparent Pay-Per-Event (PPE) Pricing**: Pay only for actual structured records returned — no monthly subscriptions or idle compute fees.
- **Automated Daily Reliability**: Every Actor is continuously monitored by automated canary tests and schema checks.
- **Paired n8n Templates**: Every MCP server ships with a free, ready-to-import n8n workflow template for Slack, Google Sheets, and email alerting.

---

## License

MIT License — © 2026 Quietframe Labs. See [LICENSE](./LICENSE).
