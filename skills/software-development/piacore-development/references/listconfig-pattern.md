# ListConfig DTO — Fluent Service Config

## What it replaces

Services implementing `ListsRecords` used to return a raw array:
```php
public function list(...): array
{
    return [
        'baseQuery' => fn (...) => ...,
        'tabs' => [...],
        'filters' => [...],
        'sorts' => [...],
        'range' => [...],
    ];
}
```

Now they return a typed `ListConfig` DTO:
```php
public function list(...): ListConfig
{
    return (new ListConfig)
        ->baseQuery(fn (...) => ...)
        ->tabs([...])
        ->filters([...])
        ->sorts([...])
        ->range([...]);
}
```

## Why fluent

- **IDE discoverability** — no guessing array keys, tab-completes methods
- **PhpStan/Pint safety** — typed properties, not loose array access
- **Reusable between index AND export** — `ExportAction` auto-calls `$service->list()` to resolve the config, same as `ListAction`
- **No backward compat** — this was a clean break; all 13 services were migrated at once

## BaseQuery signature

The `baseQuery` callback receives `(Builder $query, Request $request)` — make sure your closure accepts both:

```php
->baseQuery(fn (Builder $query, Request $request) => $query
    ->when($request->filled('start_date'), fn ($q) => $q->where('date', '>=', $request->input('start_date')))
)
```

The old single-param version (`fn (Builder $query) => $query`) still works at the call level but you lose access to the request.

## Export auto-resolution

`ExportAction::applyScopes()` calls `$options->resolveListConfig()` which:

1. Returns explicit `$listConfig` if one was passed to ExportOptions
2. Otherwise calls `$service->list($modelClass, $request)` if the service is `ListsRecords`

This means you DON'T need to manually pass filters/sorts to export — the service config flows through automatically.

## No backward compat

The `HandlesListQueries` trait was updated to only accept `ListConfig` objects (no array fallback). If a service still returns `array`, it'll crash at runtime. All services must be migrated together.

## User preference signals (from this session)

- **Don't over-engineer** — if the user says "remove the $with and $manifest argument", they want the simplest possible API, not more params
- **Don't add manifest ref to export** — headers come from Title Case conversion of resource keys, not from ManifestStructure
- **Don't support backward compat** — when migrating architecture, clean break is preferred ("remove the backward compatibility since we will migrate all of our project to this")
- **Export should mirror index** — same scoping, same service config, just no pagination + streamed
