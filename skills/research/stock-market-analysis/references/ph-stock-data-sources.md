# Philippine Stock Data Sources — Reference

Discovered and verified May 23, 2026 session.

## Source Fallback Priority Chain

```
CNBC (individual stocks)  ← try first for US + PH stocks
  └─ PSE Edge (index data only, via browser_console)
       └─ Google Finance (US indices only, no PSE)
            └─ BusinessWorld (news context / headlines, not raw prices)
```

## Which PH Tickers Resolve on CNBC

| Ticker | Company | CNBC Resolution | Works? |
|--------|---------|----------------|--------|
| JFC | Jollibee Foods Corp | JFC:Philippine Stock Exchange | ✅ Yes |
| BDO | BDO Unibank Inc | BDO:Philippine Stock Exchange | ✅ Yes |
| SM | SM Investments | SM:NYSE (SM Energy Co) | ❌ US stock |
| BPI | Bank of PI | BPI:NYSE Arca (Bitcoin ETF) | ❌ US ETF |
| TEL | PLDT | — | Untested |
| ALI | Ayala Land | — | Untested |
| AC | Ayala Corp | — | Untested |
| AREIT | AREIT Inc | — | Untested |

**Workaround for conflicted tickers:** Use the full company name search on CNBC search box, or try `{TICKER}:PHS` suffix in the URL. Some PH stocks may be findable via search but not direct URL navigation due to ticker collision handling.

## PSE Edge Index Extraction

URL: `https://edge.pse.com.ph/`

Extraction technique (works on homepage):
```javascript
document.querySelector('table tbody')?.innerText
```

Returns format:
```
PSEi\t5,961.40\t40.70\t0.69▲
All Shares\t3,356.83\t20.98\t0.63▲
Financials\t1,779.97\t17.83\t1.01▲
Industrial\t8,569.36\t44.58\t0.52▲
Holding Firms\t4,454.29\t63.99\t1.46▲
Services\t3,026.43\t-0.62\t-0.02▼
Mining and Oil\t17,782.03\t123.40\t0.70▲
Property\t1,926.71\t11.69\t0.61▲
```

Deeper URLs on PSE Edge trigger Cloudflare blocks (Ray ID observed).

## US Index Data

All three major indices extractable from CNBC:

| Index | CNBC URL | Notes |
|-------|----------|-------|
| S&P 500 | `/quotes/.SPX` | 52wk range visible, open/high/low |
| Dow Jones | `/quotes/.DJI` | "New 52 Week High Today" badge shown when applicable |
| Nasdaq Composite | `/quotes/.IXIC` | Same structure |

Google Finance (`/finance/quote/.INX:INDEXSP`) is a viable fallback for US indices and also shows related indices (Dow, Russell 2000, FTSE 100) plus sector performance.

## BusinessWorld PH News

Archive URL: `https://www.bworldonline.com/stock-market/`

Headlines visible on the archive page include useful context like:
- "PSEi halts losing streak on Iran peace deal hopes"
- "Stocks extend losses as market weighs war risks"
- "PSE index sinks to 5,800 range on oil, peso woes"

Individual article links may not navigate correctly via `browser_click` (appears to stay on archive page). Extract from archive page.

## No-Go Sources (Blocked)

- **Yahoo Finance API** (`query1.finance.yahoo.com`): Returns "Edge: Too Many Requests" from non-residential IPs.
- **investing.com**: Cloudflare challenge page.
- **marketwatch.com**: DataDome CAPTCHA.
- **PSE Edge deeper pages**: Cloudflare block on paths beyond the homepage.
