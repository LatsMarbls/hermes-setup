---
name: import-export-standard
description: Standard structure for Import, Manifest, Export — display-name headers, PiaCore contracts, ExportType-driven MIME/extension. Exports use JsonResource classes directly.
---

# Import / Export Standard

## File Structure per Entity

```
app/Imports/{Entity}Import.php                                     → ImportHandler (prepareRow + importRow)
app/Manifests/{Entity}Manifest.php                                 → ManifestStructure (name, headers, example, columnOptions)
app/Http/Requests/Admin/{Entity}/{Entity}ImportRequest.php         → extends PiaCore\Http\Requests\ImportRequest
```

**No `app/Exports/`** — exports use existing JsonResource classes directly.

## ExportType enum — single source of MIME/extension

MIME and extension come ONLY from `ExportType` enum in the controller:

```
ExportType::CSV  → 'csv', 'text/csv; charset=utf-8'
ExportType::XLSX → 'xlsx', 'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet'
```

No `extension()/filename()/mimeType()` on any class. No `config/exports.php`.

## Package-level ImportRequest

`PiaCore\Http\Requests\ImportRequest` extends `Request`, **not** `FormRequest`.

Why: FormRequest resolution triggers `createFrom()` → `validationData()` → `allFiles()` → `convertUploadedFiles()` → `UploadedFile::createFromBase()` which calls `is_file()` on PHP temp paths. On Windows+Herd the temp reference can get invalidated, causing a cryptic `FileNotFoundException`.

ImportRequest is a plain `Request` — no auto-validation, no FormRequest callbacks. ImportAction handles ALL file validation.

### 🚨 CRITICAL: ImportRequest resolving callback

When the controller type-hints `ImportRequest`, the container creates a **brand new empty instance** with no request data. Since ImportRequest extends `Request` (not `FormRequest`), the `FormRequestServiceProvider` callback (which copies data from the actual HTTP request) never fires.

**You MUST register a `resolving` callback** in `PiaCoreServiceProvider::boot()`:

```php
use PiaCore\Http\Requests\ImportRequest;

public function boot(): void
{
    // ... other boot code ...

    // Populate ImportRequest instances with the current request data
    $this->app->resolving(ImportRequest::class, function ($request, $app) {
        $current = $app['request'];
        if ($current && get_class($request) !== get_class($current)) {
            $request->initialize(
                $current->query->all(),
                $current->request->all(),
                $current->attributes->all(),
                $current->cookies->all(),
                $current->files->all(),
                $current->server->all(),
                $current->getContent()
            );
            $request->headers->replace($current->headers->all());
        }
    });
}
```

Without this, `$request->files->count()` returns `0` — no file, no import, no error (silent failure).

Project subclasses add only `rowRules()` / `rowMessages()`:

```php
class DepartmentImportRequest extends ImportRequest
{
    public function rowRules(): array { return ['name' => ['required', 'string', 'max:255']]; }
    public function rowMessages(): array { return ['name.required' => 'Name is required.']; }
}
```

## ImportAction file handling

Always use `$request->files->get('file')` — NOT `$request->file('file')`:

```php
$file = $options->request->files->get('file');

if (! $file instanceof UploadedFile) {
    return back()->with('error', 'No file was uploaded.');
}

if (! $file->isValid()) {
    return back()->with('error', 'Upload failed or the file is invalid.');
}

$extension = strtolower($file->getClientOriginalExtension());
if (! in_array($extension, ['csv', 'xlsx'], true)) {
    return back()->with('error', 'File must be a CSV or XLSX file.');
}
```

`$request->files->get('file')` grabs from the raw ParameterBag, avoiding the `convertUploadedFiles()` → `createFromBase()` → `File::__construct($path, true)` → `is_file()` crash.

## Queue dispatch — standard ImportJob::dispatch()

```php
ImportJob::dispatch(
    filePath: $filePath,
    handlerClass: get_class($handler),
    rules: $rules,
    messages: $messages,
    adminId: $adminId,
);
```

Standard Laravel pattern. If the jobs table stays at 0 after dispatch, see `references/import-queue-debugging.md` for troubleshooting.

## ManifestStructure

Only `name()`, `headers()`, `exampleRow()`, `columnOptions()`:

```php
class DepartmentManifest implements ManifestStructure
{
    public function name(): string { return 'Department Import Template'; }
    public function headers(): array { return ['Name']; }
    public function exampleRow(): array { return ['Name' => 'Human Resources']; }
    public function columnOptions(): array { return []; }
}
```

## Export — mirrors index with ListConfig (no source/with params)

Export works the **same way as the index** — `ExportAction` auto-resolves the `ListConfig` from the service (via `ListsRecords::list()`), applies filters/sorts/tabs/baseQuery, and silently applies search via `QueryModifier`. The only differences vs index: no pagination (`->get()`), returns `StreamedResponse` (file download).

### Controller wiring — no source, no with

```php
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
```

That's it. No `source:`, no `->with()`, no `$source` param. The model class comes from `$this->modelClass` on the controller, passed automatically by `ResourceController::exportOptions()`. Relations eager loading comes from the service's `ListConfig->baseQuery()`.

### How scoping works

1. `ExportOptions::resolveSource()` does `$this->modelClass::query()` — simple fresh query
2. `ExportAction::applyScopes()` is called:
   - Resolves `ListConfig` from service (`$service->list($modelClass, $request)`)
   - Applies `baseQuery` (which handles `->with()` and custom scoping)
   - Applies active tab scope
   - Applies filters from query params
   - Applies sorts from query params
   - Applies `QueryModifier` silently (search via `?search=`, range filtering)
3. Calls `->get()` (unpaginated) → streams as CSV/XLSX

This means **the same service list config powers both index AND export**:

```php
// Service defines once
class EmployeeService implements ListsRecords
{
    public function list(...): ListConfig
    {
        return (new ListConfig)
            ->baseQuery(fn ($q) => $q->with(['position.department']))
            ->filters([...])
            ->sorts([...]);
    }
}

// Index uses it
public function index(Request $request, ListAction $action) { ... }

// Export uses the SAME config automatically — no source, no with needed
public function export(Request $request, ExportAction $action): StreamedResponse
{
    return $action(
        $this->exportOptions(
            resource: EmployeeIndexResource::class,
            filename: 'employees-...',
            type: ExportType::XLSX,
            request: $request,
        ),
    );
}
```

### Export headers — Title Case from snake_case

Resource `toArray()` keys are auto-converted from `snake_case` to **Title Case** for human-readable column headers:

| Resource key      | CSV/XLSX header     |
|-------------------|---------------------|
| `full_name`       | `Full Name`         |
| `mobile_number`   | `Mobile Number`     |
| `created_at`      | `Created At`        |
| `hired_date`      | `Hired Date`        |

This happens in `ExportAction::__invoke()` via `Str::of($key)->replace('_', ' ')->title()`.

### ExportAction::flattenValue() — handling non-scalar data

Resources sometimes return nested arrays/objects in `toArray()`:

```php
// PerformanceReviewIndexResource
'employee' => $this->employee ? [
    'id' => $this->employee->id,
    'name' => $this->employee->full_name,
] : null,
```

When XlsxWriter tries `(string) $value` on these, it crashes with:
```
Object of class stdClass could not be converted to string
```

**Fix:** `ExportAction::flattenValue()` converts non-scalar values to JSON strings:

```php
public static function flattenValue(mixed $value): string
{
    if ($value === null || $value === '') return '';
    if (is_scalar($value)) return (string) $value;
    if (is_array($value) || is_object($value))
        return json_encode($value, JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES);
    return (string) $value;
}
```

This is applied to every row value before passing to XlsxWriter/CSV writer.

### Date-range export with validation (Payroll, AttendanceLog)

For exports that need user-provided date ranges, validate in the controller method, then let the service's `baseQuery()` handle the filtering:

```php
// Controller
public function export(Request $request, ExportAction $action): StreamedResponse
{
    $request->validate([
        'start_date' => ['required', 'date'],
        'end_date'   => ['required', 'date', 'after_or_equal:start_date'],
    ]);

    return $action(
        $this->exportOptions(
            resource: PayrollIndexResource::class,
            filename: 'payroll-'.today()->format('Y-m-d'),
            type: ExportType::CSV,
            request: $request,
        ),
    );
}

// Service handles the filtering — works for BOTH index and export
public function list(...): ListConfig
{
    return (new ListConfig)
        ->baseQuery(fn (Builder $query, Request $request) => $query
            ->when($request->filled('start_date'), fn ($q) => $q->where('pay_period_start', '>=', $request->input('start_date')))
            ->when($request->filled('end_date'), fn ($q) => $q->where('pay_period_end', '<=', $request->input('end_date')))
        )
        ->tabs([...])
        ->filters([...])
        ->sorts([...]);
}
```

## Controller wiring (Import)

```php
use App\\Http\\Requests\\Admin\\Employee\\EmployeeImportRequest;
use App\\Imports\\EmployeeImport;
use PiaCore\\Http\\Requests\\ImportRequest;

// Import — handler is stateless, no $request in constructor
public function import(ImportRequest $request): RedirectResponse
{
    return app(ImportAction::class)($this->importOptions(
        request: $request,
        handler: new EmployeeImport(),
        rule: EmployeeImportRequest::class,
    ));
}

// Manifest
public function manifest(ManifestAction $action): StreamedResponse
{
    return $action($this->manifestOptions(
        EmployeeManifest::class,
        'employee-manifest-'.today()->format('Y-m-d'),
        ExportType::XLSX,
    ));
}

// Export — mirrors index, ListConfig auto-resolved from service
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
```

## Options DTOs

| DTO | Constructor params |
|-----|--------------------|
| `ImportOptions` | `$request`, `$handler` (stateless), `$rule` (class-string for rowRules) |
| `ManifestOptions` | `$structure`, `$filename`, `$type` |
| `ExportOptions` | `$resource`, `$filename`, `$type`, `$request` (optional), `$service` (auto-resolve), `$modelClass` (from controller), `$listConfig` (override) |

No `$source` param. No `$with` param. No `->with()` fluently. Everything comes from the service's `ListConfig`.

## Rules

- **Always pass ExportType** as 3rd arg to `manifestOptions()` / 4th arg to `exportOptions()`
- **Always import** handler and rule classes — never inline FQCNs like `new \\App\\Imports\\...`
- **Controller type-hints** `ImportRequest` (package) — entity-specific goes as `$rule`
- **$request->files->get('file')** — NOT `$request->file('file')`
- **Handler is stateless** — `new EmployeeImport()`, NOT `new EmployeeImport($request)`
- **No `$source` param on exportOptions()** — model comes from `$this->modelClass` on the controller
- **No `$with` or `->with()`** — relations handled by service's ListConfig `baseQuery()`

## Pitfalls

- **No `app/Exports/`** — deleted. Use resource+query
- **No `ExportStructure`** — deleted. ManifestStructure is the only remaining import contract
- **No `config/exports.php`** — deleted. ExportType enum is the only MIME/extension source
- **ImportAction** accepts only `ImportOptions`, not bare `(Request, ImportHandler)`
- **ImportJob skip check** must be entity-agnostic — never hardcode `first_name`/`last_name`/`email`. Use:
  ```php
  if (empty(array_filter($data, fn ($v) => $v !== null && $v !== ''))) { continue; }
  ```
- **Resources with nested arrays/objects in toArray()** crash XlsxWriter with `Object of class stdClass could not be converted to string`. Fix: `ExportAction::flattenValue()` handles this.
- **No `$source` param on `exportOptions()`** — don't pass it. The model comes from `$this->modelClass`.
- **No `$with` / `->with()`** — don't add it. Relations go in the service's `ListConfig->baseQuery()`.
- **No `$request` in handler constructor** — handlers are stateless. `new EmployeeImport()` only.
- **Keep resource keys scalar** in resources used for export — avoid nested arrays like `'employee' => ['id' => 1, 'name' => 'John']`. Flat values avoid the flattenValue fallback.
- **Date-range validation** stays in the controller method. The actual `whereBetween` filtering lives in the service's `baseQuery()` so it works for BOTH index and export.
- **Sync BOTH** `Package/piacore` AND `vendor/latsmarbls/piacore` on package changes (3 locations: `src/`, `vendor/src/`, `vendor/piacore/src/`)
- **Restart queue** after editing PiaCore notification/queue code
- **Clean breaks preferred** over backward compat. When refactoring, remove old code entirely — no fallback paths.

## Reference files

- `references/controller-import-export-wiring.md` — copy-paste examples for all three patterns
- `references/import-queue-debugging.md` — queue not working? Debug steps here
- `references/export-datatype-flattening.md` — non-scalar values from toArray() crashing XlsxWriter
