# ListConfig — Fluent Service List Configuration

## Overview

`PiaCore\Actions\Options\ListConfig` is a fluent DTO that replaces array returns from `ListsRecords::list()`. Services return a configured `ListConfig` object instead of a plain array.

## Before (array)

```php
class EmployeeService implements ListsRecords
{
    public function list(Model|string|Relation $model, Request $request): array
    {
        return [
            'baseQuery' => function (Builder $query): Builder {
                return $query->with(['position', 'position.department', 'device']);
            },
            'tabs' => [
                'default' => ['countKey' => 'defaultCount'],
                'archived' => ['countKey' => 'archivedCount', 'scope' => fn ($q) => $q->onlyTrashed()],
            ],
            'filters' => [
                'position' => fn ($q, $v) => $q->whereIn('position_id', $v),
                'status' => fn ($q, $v) => $q->whereIn('status', $v),
                'type' => fn ($q, $v) => $q->whereIn('type', $v),
            ],
            'sorts' => [
                'name' => 'first_name',
                'created' => 'created_at',
            ],
        ];
    }
}
```

## After (fluent ListConfig)

```php
use PiaCore\Actions\Options\ListConfig;

class EmployeeService implements ListsRecords
{
    public function list(Model|string|Relation $model, Request $request): ListConfig
    {
        return (new ListConfig)
            ->baseQuery(function (Builder $query): Builder {
                return $query->with(['position', 'position.department', 'device']);
            })
            ->tabs([
                'default' => ['countKey' => 'defaultCount'],
                'archived' => ['countKey' => 'archivedCount', 'scope' => fn ($q) => $q->onlyTrashed()],
            ])
            ->filters([
                'position' => fn ($q, $v) => $q->whereIn('position_id', $v),
                'status' => fn ($q, $v) => $q->whereIn('status', $v),
                'type' => fn ($q, $v) => $q->whereIn('type', $v),
            ])
            ->sorts([
                'name' => 'first_name',
                'created' => 'created_at',
            ]);
    }
}
```

## Available methods

| Method | Signature | Purpose |
|--------|-----------|---------|
| `baseQuery()` | `(callable(Builder, Request): (Builder\|void)): self` | Apply base scoping (eager loads, always-on filters) |
| `tabs()` | `(array): self` | Define filter tabs with scopes |
| `filters()` | `(array): self` | Define request-bound query filters |
| `sorts()` | `(array): self` | Define allowed sort columns |
| `range()` | `(array): self` | Define date-range filters |

## Migration guide (array → ListConfig)

### Step 1: Update the signature
```php
// Before
public function list(Model|string|Relation $model, Request $request): array
// After
public function list(Model|string|Relation $model, Request $request): ListConfig
```

### Step 2: Add the import
```php
use PiaCore\Actions\Options\ListConfig;
```

### Step 3: Convert the return
Replace `return [...]` with `return (new ListConfig)->baseQuery(...)->tabs(...)->filters(...)->sorts(...)->range(...)`.

**If the array didn't have a key** (e.g., no `baseQuery`), just skip the corresponding method call. All config properties default to `[]` or `null`.

### Step 4: Delete the array docblock
Remove any `@return array{...}` PHPDoc — the return type is now explicit via `: ListConfig`.

## Structure of ListConfig

```php
class ListConfig
{
    public ?Closure $baseQuery = null;
    public array $tabs = [];
    public array $filters = [];
    public array $sorts = [];
    public array $range = [];
}
```

## How ListAction consumes it

In `HandlesListQueries`:

1. `isMinimalListConfig($result)` checks `$result instanceof ListConfig`
2. `buildConfiguredData()` reads typed properties: `$config->tabs`, `$config->filters`, etc.
3. `tabDefsForCounts()` extracts tabs from `$serviceResult->tabs` if it's a `ListConfig`

## No backward compatibility

The interface changed from `: array` to `: ListConfig`. All services must be migrated at once. If a service still returns an array, PHP will throw a type error at runtime.
