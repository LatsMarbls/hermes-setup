# Controller Import / Export Wiring — Quick Reference

## Import

```php
use App\Http\Requests\Admin\Employee\EmployeeImportRequest;
use App\Imports\EmployeeImport;
use PiaCore\Http\Requests\ImportRequest;

public function import(ImportRequest $request): RedirectResponse
{
    return app(ImportAction::class)($this->importOptions(
        request: $request,
        handler: new EmployeeImport($request),
        rule: EmployeeImportRequest::class,
    ));
}
```

- **Type-hint** `ImportRequest` (package) — NOT the entity-specific ImportRequest. That goes as `$rule`.
- **$handler** — ImportHandler instance (e.g. `new EmployeeImport($request)`)
- **$rule** — entity-specific ImportRequest class (for rowRules/rowMessages extraction in ImportAction)
- **Always import** handler and rule at the top — never inline FQCNs (`\App\Imports\...`)

## Manifest

```php
use App\Manifests\EmployeeManifest;
use PiaCore\Enums\ExportType;

public function manifest(ManifestAction $action): StreamedResponse
{
    return $action($this->manifestOptions(
        EmployeeManifest::class,
        'employee-manifest-'.today()->format('Y-m-d'),
        ExportType::XLSX,
    ));
}
```

## Export (resource+source pattern)

```php
use App\Http\Resources\Admin\Employee\EmployeeIndexResource;
use App\Models\Employee;
use PiaCore\Enums\ExportType;

public function export(ExportAction $action): StreamedResponse
{
    return $action(
        $this->exportOptions(
            resource: EmployeeIndexResource::class,
            source: Employee::query()->with(['position.department'])->orderBy('first_name'),
            filename: 'employees-'.today()->format('Y-m-d'),
            type: ExportType::XLSX,
        ),
    );
}
```

## Date-range export

```php
public function export(Request $request, ExportAction $action): StreamedResponse
{
    $request->validate([
        'start_date' => ['required', 'date'],
        'end_date' => ['required', 'date', 'after_or_equal:start_date'],
    ]);

    return $action(
        $this->exportOptions(
            resource: PayrollIndexResource::class,
            source: Payroll::query()->with(['employee'])
                ->whereBetween('pay_period_start', [$request->start_date, $request->end_date])
                ->orderBy('pay_period_start'),
            filename: 'payroll-'.today()->format('Y-m-d'),
            type: ExportType::CSV,
        ),
    );
}
```

## Export-only entities

Application, Request, PerformanceReview, AttendanceLog, Payroll — wire `export()` only. No import/manifest/ImportRequest.

## Common mistakes

| Mistake | Fix |
|---------|-----|
| `public function import(EmployeeImportRequest $request)` | Type-hint `ImportRequest` (package), entity class goes as `$rule` |
| `handler: new \App\Imports\...` | Import the class at top, use short name |
| `$request->file('file')` | Use `$request->files->get('file')` |
| Separate `app/Exports/*.php` | Use resource+query pattern |
| `extension()`/`filename()`/`mimeType()` on classes | Removed from contracts — use ExportType |
| `config/exports.php` | Deleted — ExportType enum is the source |
