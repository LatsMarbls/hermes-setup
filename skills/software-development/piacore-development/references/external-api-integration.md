# External API Integration Patterns

Class-level patterns for integrating third-party financial/stock APIs in PiaCore projects. Covers Yahoo Finance, Alpha Vantage, and general external HTTP API patterns.

## scheb/yahoo-finance-api v5

### Constructor pattern

The `ApiClientFactory` accepts Guzzle `clientOptions` as the first parameter. Always pass a browser-like `User-Agent` to avoid 429 rate limiting:

```php
public function __construct()
{
    $this->client = ApiClientFactory::createApiClient(
        clientOptions: [
            'headers' => [
                'User-Agent' => 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/125.0.0.0 Safari/537.36',
            ],
        ],
        retries: 3,
        retryDelay: 1000,
    );
}
```

### Method name mapping (v5 differences from v4)

`SearchResult` methods:
| What you'd expect | Actual v5 method | Notes |
|---|---|---|
| `getExchange()` | `getExch()` | Short exchange code (e.g. "NMS") |
| `getTypeDisplayName()` | `getTypeDisp()` | Display name (e.g. "Equity") |
| `getType()` | `getType()` | ✅ Same (raw type code) |
| `getName()` | `getName()` | ✅ Same |
| `getSymbol()` | `getSymbol()` | ✅ Same |

`Quote` methods:
| What you'd expect | Actual v5 method | Return type |
|---|---|---|
| `getPriceEarningsRatio()` | `getTrailingPE()` | `?float` |
| `getDividendYield()?->getRaw()` | `getTrailingAnnualDividendYield()` | `?float` (raw value, e.g. 0.0034 for 0.34%) |
| `getMarketCap()` | `getMarketCap()` | `?int` |
| `getExchange()` | `getExchange()` | `?string` |

### Caching strategy

Yahoo Finance has no official rate limits but will 429 if hit too fast. Cache aggressively:

| Data type | Cache TTL | Key prefix |
|---|---|---|
| Search results | 30 minutes | `yahoo_search_` + md5(query) |
| Quote data | 5 minutes | `yahoo_quote_` + symbol |
| Historical prices | 1 day | `yahoo_history_` + symbol + date range + interval |

### Error handling

The API throws different exception types. Catch all of them:

```php
use GuzzleHttp\Exception\ClientException;   // 429 Too Many Requests, 404, etc.
use GuzzleHttp\Exception\ConnectException;  // DNS / connection failures
use Scheb\YahooFinanceApi\Exception\ApiException;  // Yahoo API errors

try {
    $results = $this->client->search($query);
} catch (ApiException|ClientException|ConnectException|\Throwable $e) {
    Log::warning('Yahoo Finance search failed', [
        'query' => $query,
        'error' => $e->getMessage(),
    ]);
    return [];  // Always degrade gracefully
}
```

**⚠️ The try/catch inside `Cache::remember()` is critical** — otherwise a cached closure that threw would propagate the exception on every subsequent cache-miss retry.

### Market suffix pattern

Philippine stocks use `.PS` suffix on Yahoo Finance:

```php
$apiSymbol = $stock->market === 'ph' ? $stock->symbol . '.PS' : $stock->symbol;
```

## Alpha Vantage (free tier)

### Rate limits
- 5 API calls/minute
- 500 calls/day (free key)
- Returns `Note` key in JSON response when exceeded

### Caching
Use hour-long TTLs for technical indicators since they're computed from daily data:

```php
return Cache::remember($cacheKey, now()->addHour(), function () use ($symbol) {
    return $this->query([...]);
});
```

### API key detection
Return `null` when no key is configured so the app doesn't crash:

```php
if (empty($this->apiKey)) {
    return null;
}
```

## General external API patterns for Laravel

### Service structure
```php
class ExternalApiService
{
    private Client $http;

    public function __construct()
    {
        $this->http = new Client([
            'timeout' => 15,
            'headers' => [
                'User-Agent' => 'Mozilla/5.0 (...)',  // Prevents bot blocking
                'Accept' => 'application/json',
            ],
        ]);
    }

    public function getData(string $param): ?array
    {
        return Cache::remember("prefix_{$param}", now()->addMinutes(5), function () use ($param) {
            try {
                $response = $this->http->get("https://api.example.com/data", [
                    'query' => ['symbol' => $param],
                ]);
                return $response->successful() ? $response->json() : null;
            } catch (\Throwable $e) {
                Log::warning('API call failed', ['param' => $param, 'error' => $e->getMessage()]);
                return null;
            }
        });
    }
}
```

### Controller integration with graceful degradation

Wrap API calls in try/catch so the page renders even when the data source is down:

```php
$quote = null;
$chartData = [];

try {
    $quote = $this->yahooFinance->getQuote($symbol);
    $history = $this->yahooFinance->getHistory($symbol, $from, $to);
    $chartData = array_map(fn($item) => [...], $history);
} catch (\Throwable $e) {
    Log::warning('Detail fetch failed', ['symbol' => $symbol, 'error' => $e->getMessage()]);
}

return inertia('Page', [
    'quote' => $quote,
    'chartData' => $chartData,
]);
```

The Vue template must handle null/empty data with `v-if` guards.
