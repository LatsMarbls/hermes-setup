# External API Service Integration (PiaCore Projects)

## Yahoo Finance (scheb/yahoo-finance-api)

### Package
`composer require scheb/yahoo-finance-api` (v5.x, PHP 8.1+)

### Client setup
```php
use Scheb\YahooFinanceApi\ApiClient;
use Scheb\YahooFinanceApi\ApiClientFactory;

$this->client = ApiClientFactory::createApiClient(
    retries: 3,
    retryDelay: 1000,
);
```

### Available methods
- `search(string $query)` — symbol/name search, returns array of SearchResult
- `getQuote(string $symbol)` — single quote (returns Quote or null)
- `getQuotes(array $symbols)` — multiple quotes
- `getHistoricalQuoteData(string $symbol, string $interval, DateTime $from, DateTime $to)` — OHLCV history

### Quote fields (via getters)
`getRegularMarketPrice()`, `getRegularMarketChange()`, `getRegularMarketChangePercent()`, `getRegularMarketOpen()`, `getRegularMarketDayHigh()`, `getRegularMarketDayLow()`, `getRegularMarketVolume()`, `getRegularMarketPreviousClose()`, `getMarketCap()`, `getPriceEarningsRatio()`, `getDividendYield()`→`getRaw()`, `getFiftyTwoWeekHigh()`, `getFiftyTwoWeekLow()`, `getFiftyDayAverage()`, `getTwoHundredDayAverage()`

### PH stocks
Append `.PS` suffix: `JFC.PS`, `BDO.PS`, `SM.PS`, `TEL.PS`, `ALI.PS`, `BPI.PS`

### History intervals
- `ApiClient::INTERVAL_1_DAY` — daily
- `ApiClient::INTERVAL_1_WEEK` — weekly
- `ApiClient::INTERVAL_1_MONTH` — monthly

### Cache TTLs
- Quotes: 5 min (`stock_prices` table or cache)
- History: 1 day (table)
- Search: 30 min (cache)
- Indicators: 1 hour (table)

---

## Alpha Vantage

### Endpoint
`https://www.alphavantage.co/query`

### Free tier limits
- 5 calls/minute
- 500 calls/day

### Available functions
- `RSI` — Relative Strength Index
- `MACD` — Moving Average Convergence Divergence
- `SMA` — Simple Moving Average (20, 50, 200 periods)
- `BBANDS` — Bollinger Bands
- `NEWS_SENTIMENT` — News + sentiment for tickers

### Usage
```php
use Illuminate\Support\Facades\Http;

$response = Http::timeout(15)->get('https://www.alphavantage.co/query', [
    'function' => 'RSI',
    'symbol' => $symbol,
    'interval' => 'daily',
    'time_period' => 14,
    'series_type' => 'close',
    'apikey' => $apiKey,
]);

$data = $response->json();
// Check for errors: $data['Error Message'] or $data['Note']
// RSI data: $data['Technical Analysis: RSI'][date]['RSI']
// MACD: $data['Technical Analysis: MACD'][date]['MACD']
// SMA: $data['Technical Analysis: SMA'][date]['SMA']
```

### Error handling
Alpha Vantage returns errors as response fields, not HTTP status codes. Always check `Error Message` and `Note` keys.

---

## PiaCore Nova-style Resource Services

For non-CRUD services that wrap external data, you don't have to implement PiaCore contracts. Use simple injected services:

```php
class YahooFinanceService
{
    public function __construct()
    {
        $this->client = ApiClientFactory::createApiClient(...);
    }

    public function search(string $query): array { ... }
    public function getQuote(string $symbol): ?array { ... }
    public function getHistory(string $symbol, DateTime $from, DateTime $to): array { ... }
}
```

Inject into controllers:
```php
class StockSearchController extends Controller
{
    public function __construct(
        private readonly YahooFinanceService $yahooFinance,
    ) {}

    public function index(Request $request)
    {
        $results = $this->yahooFinance->search($request->input('q'));
        return inertia('Admin/Stocks/Search', ['results' => $results]);
    }
}
```
