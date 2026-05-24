# Export + ListConfig Pattern (Updated 2026-05-24)

## Key principles

- **Export mirrors index.** `ExportAction` works like `ListAction` — auto-resolves `ListConfig` from the service, applies baseQuery → tabs → filters → sorts → QueryModifier. Differs only in being unpaginated (`->get()`) and returning `StreamedResponse`.
- **No `$source` param.** Model comes from `$this->modelClass` on the controller, passed automatically by `ResourceController::exportOptions()`.
- **No `$with` or `->with()`.** Relations go in the service's `ListConfig->baseQuery()`. The service's `list()` defines what both index and export use.
- **Handler is stateless.** `new EmployeeImport()`, not `new EmployeeImport($request)`. No constructor args.
- **Clean breaks, no backward compat.** When refactoring, remove old code entirely. No fallback paths.

## Controller wiring

```php
// Export — clean, 4 params on exportOptions()
public function export(Request $request, ExportAction $action): StreamedResponse
{
    return $action(
        $this->exportOptions(
            resource: EmployeeIndexResource::class,
            filename: 'employees-'.today()->format('Y-m-d'),
            type: ExportType::XLSX,
            request: $request,
        ),
    );
}

// Import — handler is stateless
public function import(ImportRequest $request): RedirectResponse
{
    return app(ImportAction::class)($this->importOptions(
        request: $request,
        handler: new EmployeeImport(),
        rule: EmployeeImportRequest::class,
    ));
}

// Manifest — unchanged
public function manifest(ManifestAction $action): StreamedResponse
{
    return $action($this->manifestOptions(
        EmployeeManifest::class,
        'employee-manifest-'.today()->format('Y-m-d'),
        ExportType::XLSX,
    ));
}
```

## Service pattern

```php
class EmployeeService implements ListsRecords
{
    public function list(Model|string|Relation $model, Request $request): ListConfig
    {
        return (new ListConfig)
            ->baseQuery(fn (Builder $query): Builder =>
                $query->with(['position', 'position.department', 'device'])
            )
            ->tabs([
                'default'  => ['countKey' => 'defaultCount'],
                'archived' => ['countKey' => 'archivedCount', 'scope' => fn ($q) => $q->onlyTrashed()],
            ])
            ->filters([
                'position' => fn ($q, $v) => $q->whereIn('position_id', $v),
                'status'   => fn ($q, $v) => $q->whereIn('status', $v),
            ])
            ->sorts([
                'name'    => 'first_name',
                'created' => 'created_at',
            ]);
    }
}
```

## ExportAction flow

1. `$options->resolveSource()` → `$this->modelClass::query()` (always Builder)
2. `$options->resolveListConfig()` → calls `$service->list($modelClass, $request)` if service implements `ListsRecords`
3. Applies: baseQuery → active tab → filters → sorts → QueryModifier (search silently)
4. `->get()` → Title Case headers → `flattenValue()` on rows → StreamedResponse

## Date-range exports

Validation in controller, filtering in service's `baseQuery()`:

```php
// Controller validates
$request->validate(['start_date' => ['required', 'date'], ...]);

// Service handles it — works for both index and export
->baseQuery(fn (Builder $query, Request $request) => $query
    ->when($request->filled('start_date'), fn ($q) => $q->where('date', '>=', $request->input('start_date')))
)
```

## ResourceController::exportOptions() helper

```php
protected function exportOptions(
    string $resource,
    string $filename,
    ExportType $type = ExportType::CSV,
    ?Request $request = null,
): ExportOptions {
    return new ExportOptions(
        resource: $resource,
        filename: $filename,
        type: $type,
        request: $request,
        service: $this->service(),
        modelClass: $this->modelClass,
    );
}
```

4 params only. No `$source`. No `$with`. No backward compat.
