# Yahoo Finance API Integration (scheb/yahoo-finance-api v5)

Patterns for integrating stock data via `scheb/yahoo-finance-api` v5.x in PiaCore Laravel projects.

## Method Mapping (v4 → v5)

The v5 package renamed several getter methods on `SearchResult` and `Quote`. Using v4 methods produces `Call to undefined method` at runtime.

### SearchResult methods

| v4 (wrong) | v5 (correct) | Return Type |
|---|---|---|
| `getExchange()` | `getExch()` | `?string` — exchange code (e.g. "NMS") |
| `getTypeDisplayName()` | `getTypeDisp()` | `?string` — display name (e.g. "Equity") |
| — | `getType()` | `?string` — raw type code |
| — | `getExchDisp()` | `?string` — exchange display name |

### Quote methods

| v4 (wrong) | v5 (correct) | Return Type |
|---|---|---|
| `getPriceEarningsRatio()` | `getTrailingPE()` | `?float` |
| `getDividendYield()->getRaw()` | `getTrailingAnnualDividendYield()` | `?float` (direct float, not an object) |
| `getMarketCap()` | `getMarketCap()` | `?int` (unchanged) |

## Service Pattern (Laravel)

```php
<?php

namespace App\Services;

use GuzzleHttp\Exception\ClientException;
use GuzzleHttp\Exception\ConnectException;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Log;
use Scheb\YahooFinanceApi\ApiClient;
use Scheb\YahooFinanceApi\ApiClientFactory;
use Scheb\YahooFinanceApi\Exception\ApiException;

class YahooFinanceService
{
    private ApiClient $client;

    public function __construct()
    {
        $this->client = ApiClientFactory::createApiClient(
            clientOptions: [
                'headers' => [
                    // REQUIRED: Prevents 429 rate limiting from Yahoo's anti-bot
                    'User-Agent' => 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/125.0.0.0 Safari/537.36',
                ],
            ],
            retries: 3,
            retryDelay: 1000,
        );
    }

    public function search(string $query): array
    {
        return Cache::remember('yahoo_search_'.md5($query), now()->addMinutes(30), function () use ($query) {
            try {
                $results = $this->client->search($query);
                return array_map(fn($r) => [
                    'symbol'   => $r->getSymbol(),
                    'name'     => $r->getName(),
                    'exchange' => $r->getExch() ?? '',
                    'type'     => $r->getTypeDisp() ?? $r->getType() ?? '',
                ], $results);
            } catch (ApiException|ClientException|ConnectException|\Throwable $e) {
                Log::warning('YF search failed', ['query' => $query, 'error' => $e->getMessage()]);
                return [];
            }
        });
    }

    public function getQuote(string $symbol): ?array
    {
        return Cache::remember('yahoo_quote_'.$symbol, now()->addMinutes(5), function () use ($symbol) {
            try {
                $quote = $this->client->getQuote($symbol);
                if (!$quote) return null;

                return [
                    'symbol'                    => $quote->getSymbol(),
                    'regularMarketPrice'        => $quote->getRegularMarketPrice(),
                    'regularMarketChange'       => $quote->getRegularMarketChange(),
                    'regularMarketChangePercent'=> $quote->getRegularMarketChangePercent(),
                    'regularMarketOpen'         => $quote->getRegularMarketOpen(),
                    'regularMarketDayHigh'      => $quote->getRegularMarketDayHigh(),
                    'regularMarketDayLow'       => $quote->getRegularMarketDayLow(),
                    'regularMarketVolume'       => $quote->getRegularMarketVolume(),
                    'regularMarketPreviousClose'=> $quote->getRegularMarketPreviousClose(),
                    'marketCap'                 => $quote->getMarketCap(),
                    'priceEarningsRatio'        => $quote->getTrailingPE(),
                    'dividendYield'             => $quote->getTrailingAnnualDividendYield(),
                    'fiftyTwoWeekHigh'          => $quote->getFiftyTwoWeekHigh(),
                    'fiftyTwoWeekLow'           => $quote->getFiftyTwoWeekLow(),
                    'fiftyDayAverage'           => $quote->getFiftyDayAverage(),
                    'twoHundredDayAverage'      => $quote->getTwoHundredDayAverage(),
                ];
            } catch (ApiException|ClientException|ConnectException|\Throwable $e) {
                Log::warning('YF quote failed', ['symbol' => $symbol, 'error' => $e->getMessage()]);
                return null;
            }
        });
    }

    public function getHistory(string $symbol, \DateTime $from, \DateTime $to, string $interval = ApiClient::INTERVAL_1_DAY): array
    {
        return Cache::remember("yahoo_history_{$symbol}_{$from->format('Ymd')}_{$to->format('Ymd')}", now()->addDay(), function () use ($symbol, $from, $to, $interval) {
            try {
                return array_map(fn($q) => [
                    'date'    => $q->getDate()->format('Y-m-d'),
                    'open'    => $q->getOpen(),
                    'high'    => $q->getHigh(),
                    'low'     => $q->getLow(),
                    'close'   => $q->getClose(),
                    'adjClose'=> $q->getAdjustedClose(),
                    'volume'  => $q->getVolume(),
                ], $this->client->getHistoricalQuoteData($symbol, $interval, $from, $to));
            } catch (ApiException|ClientException|ConnectException|\Throwable $e) {
                Log::warning('YF history failed', ['symbol' => $symbol, 'error' => $e->getMessage()]);
                return [];
            }
        });
    }

    public function refreshStockPrice(Stock $stock): ?StockPrice
    {
        $symbol = $stock->market === 'ph' ? $stock->symbol . '.PS' : $stock->symbol;
        $quote = $this->getQuote($symbol);
        if (!$quote) return null;

        return StockPrice::updateOrCreate(
            ['stock_id' => $stock->id, 'date' => now()->toDateString()],
            [
                'open'   => $quote['regularMarketOpen'],
                'high'   => $quote['regularMarketDayHigh'],
                'low'    => $quote['regularMarketDayLow'],
                'close'  => $quote['regularMarketPrice'],
                'volume' => $quote['regularMarketVolume'],
                'source' => 'yahoo',
            ]
        );
    }
}
```

## PH Stock Support

Append `.PS` suffix to ticker symbols for Philippine stocks:
- `JFC.PS` — Jollibee Foods Corporation
- `BDO.PS` — BDO Unibank
- `SM.PS` — SM Investments
- `TEL.PS` — PLDT

## Rate Limiting

- **429 Too Many Requests**: Yahoo's unofficial API rate-limits aggressively without a browser-like User-Agent. The `clientOptions.headers.User-Agent` fix is essential.
- **Caching**: Always cache aggressively. TTL suggestions:
  - Quote: 5 min
  - History/OHLCV: 1 day
  - Search: 30 min
- **Retries**: The factory's `retries` parameter retries crumb/cookie fetching, NOT failed API calls. Wrap API calls in try/catch for `ClientException`, `ConnectException`, `ApiException`, and `\Throwable`.
- **Constitution**: This is an unofficial API — may break without notice. Always degrade gracefully.

## Controller Error Handling Pattern

```php
public function show(string $symbol)
{
    $stock = Stock::where('symbol', $symbol)->firstOrFail();
    $quote = null;
    $chartData = [];

    try {
        $quote = $this->yahooFinance->getQuote($apiSymbol);
        $history = $this->yahooFinance->getHistory($apiSymbol, $from, $to);
        $chartData = array_map(/* ... */, $history);
    } catch (\Throwable $e) {
        Log::warning('Stock detail fetch failed', ['symbol' => $symbol, 'error' => $e->getMessage()]);
    }

    return inertia('Admin/Stocks/Show', [
        'stock' => $stock,
        'quote' => $quote,
        'chartData' => $chartData,
    ]);
}
```

**Vue component must handle null/missing props**: use `withDefaults(defineProps<{...}>(), {...})` to provide safe defaults for optional API data:

```ts
const props = withDefaults(defineProps<{
    stock: StockData;
    quote: StockQuote | null;
    chartData: ChartCandle[];
    indicators: Indicator[];
}>(), {
    indicators: () => [],
    chartData: () => [],
    quote: null,
});
```

## Composer

```bash
composer require scheb/yahoo-finance-api:^5.1
```

## Alpha Vantage (secondary data source)

Free tier: 5 calls/min, 500 calls/day. Provides technical indicators (RSI, MACD, SMA, BBANDS) and news sentiment. Use cache aggressively and always handle null responses gracefully.
