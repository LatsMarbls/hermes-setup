---
name: stock-market-analysis
description: >-
  Gather and report on US and Philippine stock market data. Multi-source fallback patterns
  for indices, sector performance, and individual stocks. Morning Briefing / Midday Update /
  Closing Summary report formats.
category: research
triggers:
  - morning briefing
  - market report
  - stock analysis
  - PSEi
  - S&P 500
  - "Piana market watch"
  - stock analyst
---

# Stock Market Analysis

## Workflow

### 1. Determine report type

| Time (PH, UTC+8) | Type | Content |
|------------------|------|---------|
| 8:00 AM | Morning Briefing | US futures/settled close, PH overnight, watchlist movers |
| 12:00 PM | Midday Update | PH market midpoint, significant moves |
| 8:00 PM | Closing Summary | PH close, US pre-market, daily P&L |

### 2. Gather US market data

**Primary source: CNBC** (most reliable for full index data)
- S&P 500: `https://www.cnbc.com/quotes/.SPX`
- Dow: `https://www.cnbc.com/quotes/.DJI`
- Nasdaq: `https://www.cnbc.com/quotes/.IXIC`
- Russell 2000: `https://www.cnbc.com/quotes/RUT`

**Fallback: Google Finance**
- S&P 500: `https://www.google.com/finance/quote/.INX:INDEXSP`
- Also shows related indices (Dow, Russell 2000, FTSE 100) on the same page.

**Avoid:** Yahoo Finance API (aggressive rate-limiting from non-residential IPs; likely to return "Too Many Requests" or "Edge: Too Many Requests").

### 3. Gather Philippine market data

**PSEi index data: PSE Edge** (best source, see pitfalls)
1. Navigate to `https://edge.pse.com.ph/`
2. Use `browser_console(expression="document.querySelector('table tbody')?.innerText")` to extract the full index summary table
3. This yields PSEi + all sector indices with values, changes, and percentages

**PH individual stocks: CNBC** (delayed data, ~15 min)
- JFC → Jollibee Foods Corp ✓ resolves correctly
- BDO → BDO Unibank ✓ resolves correctly
- SM → SM Energy Co (US) ✗ NOT SM Investments
- BPI → Grayscale Bitcoin Premium Income ETF ✗ NOT Bank of PI
- ALI, TEL, AC → check individually; many PH tickers have US conflicts

**PH context/news:** BusinessWorld Online (`https://www.bworldonline.com/stock-market/`)
- Extracts headlines about PSEi movement and key drivers
- Requires reading article text for specific index values

**Avoid:** Investing.com (Cloudflare), direct PSE Edge API paths (Cloudflare blocks on deeper pages).

### 4. Fetch individual stock data (CNBC)

Navigate to `https://www.cnbc.com/quotes/{TICKER}` and extract from the snapshot:

Key stats visible:
- Last price, change, percentage
- Volume
- 52-week range
- Open / High / Low
- Before/after-hours prices (US stocks)

For PH stocks, CNBC shows "Last | 2:59 PM CTT" (China Time = PHT) and labels "Philippine Stock Exchange".

### 5. Report format

```
--- Piana Market Watch ---
[Type: Morning Briefing / Midday Update / Closing Summary]

Markets:
  - S&P 500: X,XXX.XX (+/-X.XX%)
  - Dow: X,XXX.XX (+/-X.XX%)
  - Nasdaq: X,XXX.XX (+/-X.XX%)
  - PSEi: X,XXX.XX (+/-X.XX%)

Sector Breakdown (PSE):
  - Holding Firms: X,XXX.XX (+/-X.XX%)
  - Financials: X,XXX.XX (+/-X.XX%)
  - etc.

Your Watchlist Movers:
  - [Symbol]: $XXX.XX (+/-X.XX%) [context]

News That Moves Markets:
  - [Headline bullet with source attribution]

Piana's Take:
  - [Plain language commentary on market context]
  - [Key risks or catalysts to watch today]
```

## Pitfalls

- **Yahoo Finance API** rate-limits aggressively from non-residential IPs. Use browser-based sources instead.
- **Google Finance** does NOT cover PSE stocks at all (neither `:PHS` nor `:PSE` suffixes resolve).
- **CNBC ticker conflicts**: SM, BPI, and other common PH tickers point to US stocks. Always verify the exchange label. CNBC shows "JFC:Philippine Stock Exchange" correctly but "BPI:NYSE Arca" for the same-ticker US ETF.
- **PSE Edge blocks** deeper API/subpage calls with Cloudflare. The homepage index summary table is accessible; don't try to navigate deeper programmatically.
- **PH stock data is delayed** even on CNBC (shows "2:59 PM CTT" with ~15-min delay). Mark as delayed in reports.
- **BusinessWorld** archives pages load but individual article links may not navigate correctly via browser_click. Extract from the archive page headlines instead.
- **Cron jobs** that fire on weekends should report "markets closed" — PH market is Mon-Fri; US market is Mon-Fri.

## References

See `references/ph-stock-data-sources.md` for the detailed source table, PH ticker resolution guide, and fallback priority chain discovered during May 2026 usage.
