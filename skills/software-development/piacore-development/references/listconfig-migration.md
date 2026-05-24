# ListConfig Migration Guide

## Background

The `ListsRecords` contract now requires a `ListConfig` return type instead of a raw array. This enforces type safety and enables IDE autocompletion on the fluent API.

### Old Pattern (removed)

```php
use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\Relation;
use Illuminate\Http\Request;

class EmployeeService implements ListsRecords
{
    public function list(Model|string|Relation $model, Request $request): array
    {
        return [
            'baseQuery' => fn (Builder $query) => $query->with(['position', 'position.department']),
            'tabs'      => [
                'default'  => ['countKey' => 'defaultCount'],
                'archived' => ['countKey' => 'archivedCount', 'scope' => fn ($q) => $q->onlyTrashed()],
            ],
            'filters'   => [
                'position' => fn ($query, $value) => $query->whereIn('position_id', $value),
                'status'   => fn ($query, $value) => $query->whereIn('status', $value),
            ],
            'sorts'     => [
                'name'    => 'first_name',
                'created' => 'created_at',
            ],
            'range'     => [
                'created' => 'created_at',
            ],
        ];
    }
}
```

### New Pattern (current)

```php
use PiaCore\Actions\Options\ListConfig;
use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\Relation;
use Illuminate\Http\Request;

class EmployeeService implements ListsRecords
{
    public function list(Model|string|Relation $model, Request $request): ListConfig
    {
        return (new ListConfig)
            ->baseQuery(fn (Builder $query) => $query->with(['position', 'position.department']))
            ->tabs([
                'default'  => ['countKey' => 'defaultCount'],
                'archived' => ['countKey' => 'archivedCount', 'scope' => fn ($q) => $q->onlyTrashed()],
            ])
            ->filters([
                'position' => fn ($query, $value) => $query->whereIn('position_id', $value),
                'status'   => fn ($query, $value) => $query->whereIn('status', $value),
            ])
            ->sorts([
                'name'    => 'first_name',
                'created' => 'created_at',
            ])
            ->range([
                'created' => 'created_at',
            ]);
    }
}
```

## Migration Steps

For each service implementing `ListsRecords`:

1. **Add import**: `use PiaCore\Actions\Options\ListConfig;`
2. **Change return type**: `: array` → `: ListConfig`
3. **Replace array return** with fluent chain:
   - `'baseQuery' => fn(...)` → `->baseQuery(fn(...))`
   - `'tabs' => [...]` → `->tabs([...])`
   - `'filters' => [...]` → `->filters([...])`
   - `'sorts' => [...]` → `->sorts([...])`
   - `'range' => [...]` → `->range([...])`
4. Remove trailing commas and close the chain with `;`

## Available Fluent Methods

All methods on `PiaCore\Actions\Options\ListConfig`:

| Method        | Signature                                  | Maps to array key |
|---------------|--------------------------------------------|-------------------|
| `baseQuery()` | `(callable $scope): self`                  | `baseQuery`       |
| `tabs()`      | `(array $tabs): self`                      | `tabs`            |
| `filters()`   | `(array $filters): self`                   | `filters`         |
| `sorts()`     | `(array $sorts): self`                     | `sorts`           |
| `range()`     | `(array $range): self`                     | `range`           |

All methods are optional — call only the ones you need.

## Interface

```php
namespace PiaCore\Contracts\CrudService;

interface ListsRecords
{
    public function list(Model|string|Relation $model, Request $request): ListConfig;
}
```

## Examples from the Codebase

### Minimal (application)

```php
public function list(Model|string|Relation $model, HttpRequest $request): ListConfig
{
    return (new ListConfig)
        ->baseQuery(fn (Builder $query) => $query->with(['career']))
        ->tabs([
            'default'  => ['countKey' => 'defaultCount'],
            'archived' => ['countKey' => 'archivedCount', 'scope' => fn (Builder $query) => $query->onlyTrashed()],
        ])
        ->filters([
            'status'   => fn (Builder $query, $value) => $query->whereIn('status', $value),
            'position' => fn (Builder $query, $value) => $query->whereIn('career_id', $value),
        ])
        ->sorts(['created' => 'created_at'])
        ->range(['created' => 'created_at']);
}
```

### Rich tabs (payroll)

```php
public function list(...): ListConfig
{
    return (new ListConfig)
        ->baseQuery(function (Builder $query): Builder {
            return $query->with(['employee', 'employee.position', 'employee.position.department']);
        })
        ->tabs([
            'default'   => ['countKey' => 'defaultCount'],
            'pending'   => ['countKey' => 'pendingCount',   'scope' => fn ($q) => $q->where('status', PayrollStatus::PENDING)],
            'approved'  => ['countKey' => 'approvedCount',  'scope' => fn ($q) => $q->where('status', PayrollStatus::APPROVED)],
            'disbursed' => ['countKey' => 'disbursedCount', 'scope' => fn ($q) => $q->where('status', PayrollStatus::DISBURSED)],
            'rejected'  => ['countKey' => 'rejectedCount',  'scope' => fn ($q) => $q->where('status', PayrollStatus::REJECTED)],
        ])
        ->filters([
            'status'   => fn (Builder $query, $value) => $query->whereIn('status', $value),
            'employee' => fn (Builder $query, $value) => $query->whereIn('employee_id', $value),
        ])
        ->sorts([
            'created'      => 'created_at',
            'period_start' => 'pay_period_start',
            'period_end'   => 'pay_period_end',
            'net_pay'      => 'net_pay',
        ])
        ->range([
            'created' => 'created_at',
            'period'  => ['startColumn' => 'pay_period_start', 'endColumn' => 'pay_period_end'],
        ]);
}
```
