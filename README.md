# Market Insight Global (MIG) MCP Starter (v2.0.0)

SEC catalyst and red-flag Alpha Tape over Web, REST, and keyless Streamable HTTP MCP.

Daily open-market Form 4 cluster buys (10b5-1 stripped), 8-K structural red flags, XBRL forensic accounting diffs, Form 13F-HR institutional diffs, GLEIF LEI resolution, and FRED/ALFRED macro vintages with Ed25519 signed receipts.

- **Website:** https://market-insight-global.com
- **Live MCP Endpoint (Streamable HTTP, 2025-03-26):** `https://market-insight-global.com/mcp`
- **Docs:** https://market-insight-global.com/docs
- **Keyless Trial:** 15 free MCP calls per IP per UTC day (no API key required)
- **Pricing:** Free (EUR 0, 15 keyless MCP calls/IP/UTC-day) | Starter EUR 29/mo | Builder EUR 79/mo | Pro EUR 149/mo

## 1. Claude Code (Keyless)

```bash
claude mcp add --transport http mig https://market-insight-global.com/mcp
```

## 2. Cursor (`.cursor/mcp.json`)

This repository includes a working [`.cursor/mcp.json`](.cursor/mcp.json):

```json
{
  "mcpServers": {
    "mig": {
      "url": "https://market-insight-global.com/mcp"
    }
  }
}
```

## 3. Python (`httpx`)

Install `httpx` and run [`example.py`](example.py) against the live keyless endpoint:

```bash
pip install httpx
python example.py
```

Optional: set `OPEN_AGENTS_API_KEY` in your environment to use a paid or self-serve Bearer key for higher limits and account-scoped tools.

## 4. n8n Workflow (Ready to Import)

Import [`n8n/mig-morning-sec-alpha-digest.json`](n8n/mig-morning-sec-alpha-digest.json) into n8n (**Workflows -> Import from File**) to post a weekday morning SEC Alpha Tape digest to Slack:

1. Runs Monday through Friday at 07:30.
2. Calls `mig_alpha_tape` on `https://market-insight-global.com/mcp` (keyless trial works out of the box; 15 calls/IP/UTC-day).
3. Formats cohort stats, top open-market Form 4 insider buys and 8-K structural red flags, scores, and direct SEC EDGAR links, then posts to Slack when signals are found.
4. For higher volume, mint a free Bearer key via `POST https://market-insight-global.com/keys/self-serve` and add an `Authorization: Bearer YOUR_KEY` header in the HTTP Request node.

## Verified Live Output (2026-12-20)

Captured live from `mig_alpha_tape` via `python example.py` (full payload in [`sample_output.json`](sample_output.json)):

```json
{
  "as_of_utc": "2026-12-20T10:16:16+00:00",
  "count": 3,
  "cohort_stats": {
    "tracked_red_flag_8k_count": 31,
    "friday_after_close_8k_count": 31,
    "tracked_open_market_buys": 18,
    "multi_insider_cluster_buys": 0,
    "note": "Observed counts in MIG tracked EDGAR archive (non-10b5-1 filtered)."
  },
  "signals": [
    {
      "id": "8k:0001193125-26-503413",
      "signal_type": "red_flag_8k",
      "ticker": "SLTE",
      "cik": "0001680581",
      "company_name": "Fulcrum Therapeutics, Inc.",
      "form": "8-K",
      "filed_date": "2026-12-18",
      "accepted_utc": "2026-12-18T17:08:15-05:00",
      "friday_after_close": true,
      "severity": "high",
      "score": 100,
      "headline": "Auditor resignation or dismissal, Officer/director departure (Item 5.02) [Friday after-close]",
      "details": {
        "items": [
          {
            "item": "4.01",
            "tag": "auditor_change",
            "label": "Auditor resignation or dismissal",
            "severity": "high"
          },
          {
            "item": "5.02",
            "tag": "executive_change",
            "label": "Officer/director departure (Item 5.02)",
            "severity": "medium"
          }
        ],
        "all_items": [
          "1.01",
          "2.01",
          "2.02",
          "3.02",
          "3.03",
          "4.01",
          "5.01",
          "5.02",
          "5.03",
          "5.05",
          "7.01",
          "9.01"
        ],
        "friday_after_close": true,
        "summary_excerpt": "Filed:  2026-12-18  AccNo:  0001193125-26-503413  Size:  4 MB\n Item 1.01: Entry into a Material Definitive Agreement\n Item 2.01: Completion of Acquisition or Disposition of Assets\n Item 2.02: Results of Operations and Financial Condition\n Item 3.02: Unregistered Sales of Equity S"
      },
      "filing_url": "https://www.sec.gov/Archives/edgar/data/1680581/000119312526503413/0001193125-26-503413-index.htm"
    }
  ]
}
```

## Available Tools (v2.0.0)

- **Keyless (no API key required):** `mig_alpha_tape`, `mig_ticker_verdict`, `mig_insider_trades`, `mig_financials_diff`, `mig_institutional_diff`, `mig_company_resolve`, `mig_macro_revisions`
- **Authenticated (Bearer API key):** `mig_watch`, `mig_account_status`

## Files

- `.cursor/mcp.json` - Cursor Streamable HTTP MCP configuration
- `example.py` - Minimal Python `httpx` client for `https://market-insight-global.com/mcp`
- `sample_output.json` - Full live JSON response captured on 2026-12-20
- `n8n/mig-morning-sec-alpha-digest.json` - Ready-to-import n8n weekday morning SEC Alpha digest workflow
