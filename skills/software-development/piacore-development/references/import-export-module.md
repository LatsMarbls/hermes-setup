# Import/Export Module — Architecture Reference

## Three-Layer Pattern

```
PiaCore Package (engine)
  ├── ManifestAction      → accepts ManifestStructure (headers, options, examples)
  ├── ExportAction        → accepts ExportStructure (headers, data, row mapping)
  └── ImportAction        → accepts ImportHandler (rules, row transform, processing, notify)

Project Level (business logic)
  ├── App\Manifests\EmployeeManifest   → defines CSV columns, dropdown options, example
  ├── App\Exports\EmployeeExport       → defines what to export and how to map rows
  ├── App\Exports\PayrollExport
  ├── App\Exports\AttendanceLogExport
  └── App\Imports\EmployeeImport       → validation rules, name→ID mapping, processing
```

## PiaCore Contracts

### ManifestStructure
```php
interface ManifestStructure {
    public function name(): string;            // "Employee Import Template"
    public function extension(): string;       // "csv"
    public function headers(): array;          // Column display names
    public function exampleRow(): array;       // Example data keyed by header
    public function columnOptions(): array;    // [header => [display => value, ...]]
    public function filename(): string;        // Default: name() + '.' + extension()
}
```
`columnOptions()` provides the mapping of user-friendly display names → DB values for select/option columns. These are rendered as `#` comments above the CSV header.

### ExportStructure
```php
interface ExportStructure {
    public function name(): string;            // "Employee Directory Export"
    public function extension(): string;       // "csv"
    public function headers(): array;          // CSV column headers
    public function collection(): mixed;       // Data source
    public function toRow(mixed $record): array; // One record → CSV row
    public function filename(): string;        // Default: name() + '.' + extension()
}
```

### ImportHandler
```php
interface ImportHandler {
    public function prepareRow(array $row): array;      // Display→DB value mapping
    public function importRow(array $data): array;      // Process: ['success' => bool, 'message' => ?string]
    public function notify(Request $request, array $result): void;  // Notify acting admin
}
```
Key: `prepareRow()` transforms CSV display values to DB values. `notify()` targets `$request->user('admin')`. Validation rules go in a FormRequest, NOT in ImportHandler — `rules()` was removed from the contract.

## Project Classes

| Class | Contract | Location |
|-------|----------|----------|
| EmployeeManifest | ManifestStructure | `app/Manifests/EmployeeManifest.php` |
| EmployeeExport | ExportStructure | `app/Exports/EmployeeExport.php` |
| PayrollExport | ExportStructure | `app/Exports/PayrollExport.php` |
| AttendanceLogExport | ExportStructure | `app/Exports/AttendanceLogExport.php` |
| EmployeeImport | ImportHandler | `app/Imports/EmployeeImport.php` |

## Routes

Each resource owns its own routes:

| URL | Method | Permission | Controller Method |
|-----|--------|------------|-------------------|
| `/employees/import` | POST | can-import-employees | EmployeeController@import |
| `/employees/manifest` | GET | can-import-employees | EmployeeController@manifest |
| `/employees/export` | GET | can-export-data | EmployeeController@export |
| `/payrolls/export` | GET | can-export-data | PayrollController@export |
| `/attendance-logs/export` | GET | can-export-data | AttendanceLogController@export |

Payroll and Attendance Log exports require `start_date` + `end_date` query params.

## Controller Pattern

```php
public function manifest(): StreamedResponse
{
    return app(ManifestAction::class)(new EmployeeManifest());
}

public function import(Request $request): RedirectResponse
{
    return app(ImportAction::class)(
        request: $request,
        handler: new EmployeeImport(),
    );
}

public function export(): StreamedResponse
{
    return app(ExportAction::class)(new EmployeeExport());
}
```

For exports with date ranges:

```php
public function export(Request $request): StreamedResponse
{
    $request->validate(['start_date' => 'required|date', 'end_date' => 'required|date|after_or_equal:start_date']);
    return app(ExportAction::class)(new PayrollExport($request->start_date, $request->end_date));
}
```

## Notification Pattern

Conditional notification based on import result:

```php
// In ImportHandler::notify()
if (! empty($result['errors'])) {
    $admin->notify(new ImportFailed(
        errorCount: count($result['errors']),
        errors: $result['errors'],     // [row_number => error_message]
        source: 'logic',               // 'validation' | 'file' | 'logic'
    ));
} else {
    $admin->notify(new ImportCompleted(
        success: $result['success'],
        errors: [],
    ));
}
```

- **`ImportCompleted`** — sent when all rows process without errors. Channels: database + mail. Mail includes a summary card (green success / red error count) and an error table if any row-level warnings exist.
- **`ImportFailed`** — sent when one or more rows fail. Mail includes a source badge (validation/file/logic), a table of failed rows with per-row error messages, and a red banner to re-upload.

The `$source` parameter helps admins distinguish between validation errors (bad format), file errors (corrupt CSV), and logic errors (business rule violations).

### Mail HTML support

Both notification classes return HTML in `toMail()` via a `'html'` key. The `MailChannel` prefers HTML over plain text. The layout wraps it using `mail/layout.blade.php`.

## Frontend

- No `route()` helper (no ziggy) — use hardcoded URLs
- Import button opens a Dialog with file upload + "Download template CSV" link
- Export buttons directly fire download via `<a href="/resource/export" download>`
- Permissions checked via `hasPermission('can-import-employees')` / `hasPermission('can-export-data')`

## Key Files

| File | Purpose |
|------|---------|
| `Package/piacore/src/Contracts/Import/ManifestStructure.php` | Manifest contract |
| `Package/piacore/src/Contracts/Import/ExportStructure.php` | Export contract |
| `Package/piacore/src/Contracts/Import/ImportHandler.php` | Import handler contract |
| `Package/piacore/src/Actions/Import/ManifestAction.php` | CSV template generator |
| `Package/piacore/src/Actions/Import/ExportAction.php` | CSV export streamer |
| `Package/piacore/src/Actions/Import/ImportAction.php` | CSV import processor |
| `config/piapermission.php` | `can-import-employees`, `can-export-data` |
| `app/Notifications/ImportCompleted.php` | Success notification (database + mail) |
| `app/Notifications/ImportFailed.php` | Failure notification with row-level errors (database + mail) |

## Syncing PiaCore Changes

Changes to `Package/piacore/` must be synced to `vendor/latsmarbls/piacore/` for runtime. After git push, run `composer update latsmarbls/piacore` on the main project.

---

## Config-Driven Filename & MIME Type

Both `ManifestAction` and `ExportAction` look up `config/exports.php` before falling back to the structure's defaults. This lets you change filenames and Content-Type headers without touching any class.

### Config File

Create `config/exports.php`:

```php
return [
    'manifests' => [
        'employee' => [
            'filename'  => 'employee-import-template.csv',
            'mime_type' => 'text/csv; charset=utf-8',
        ],
    ],
    'exports' => [
        'employee' => [
            'filename'  => 'employees.csv',
            'mime_type' => 'text/csv; charset=utf-8',
        ],
        'payroll' => [
            'filename'  => 'payroll-export.csv',
        ],
        'attendance_log' => [
            'filename'  => 'attendance-logs.csv',
            'mime_type' => 'text/csv; charset=utf-8',
        ],
    ],
];
```

### Key Derivation Rule

The config key is derived automatically from the structure class basename:

| Class | Suffix Stripped | Snake Case | Config Path |
|-------|----------------|------------|-------------|
| `EmployeeManifest` | `Manifest` | `employee` | `exports.manifests.employee` |
| `EmployeeExport` | `Export` | `employee` | `exports.exports.employee` |
| `PayrollExport` | `Export` | `payroll` | `exports.exports.payroll` |
| `AttendanceLogExport` | `Export` | `attendance_log` | `exports.exports.attendance_log` |

### Resolution Order

1. `config("exports.manifests.{key}.filename")` (exists?) → use it
2. Fallback: `$structure->filename()` (class default)
3. If still empty: `name() + '.' + extension()`

Same for `mime_type` / `mimeType()`.

### Contract Changes

Both `ManifestStructure` and `ExportStructure` now require `mimeType(): string`. All implementations must add it:

```php
public function mimeType(): string
{
    return 'text/csv; charset=utf-8';
}
```

### Implementation Details

```php
// In ExportAction::resolveConfig():
$key = preg_replace('/Export$/i', '', class_basename($structure));
$key = Str::snake($key);
$config = config("exports.exports.{$key}", []);
```
