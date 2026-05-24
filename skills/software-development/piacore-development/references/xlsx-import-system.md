# XLSX Import System

## XLSX Reader Bugs Fixed

The `XlsxReader` silently returned 0 rows due to 3 SimpleXML bugs:

### 1. foreach key = element tag name
```php
// WRONG — $rowIndex is 'row', not 0 or 1
foreach ($xml->sheetData->row as $rowIndex => $row) {
    if ($rowIndex == 0) { /* headers only */ }
}
```
PHP loose comparison: `'row' == 0` is `true`. ALL rows hit headers branch.
**Fix**: manual counter + `===`.

### 2. Namespace required
OOXML has `xmlns="http://schemas.openxmlformats.org/spreadsheetml/2006/main"`.
```php
// WRONG
foreach ($xml->sheetData->row as $row) { }
// FIX
$sheetData = $xml->children($ns)->sheetData;
foreach ($sheetData->children($ns)->row as $row) { }
```

### 3. Attributes break after children()
```php
// WRONG — $cell['r'] returns ""
$ref = (string) $cell['r'];
// FIX
$attrs = $cell->attributes();
$ref = (string) ($attrs['r'] ?? '');
```

### Shared strings also need namespace
```php
foreach ($xml->children($ns)->si as $si) {
    $strings[] = (string) $si->children($ns)->t;
}
```

## XLSX Data Validation Dropdowns

`XlsxWriter` accepts `$columnOptions` (3rd constructor param) to generate Excel dropdowns:

```php
$writer = new XlsxWriter($headers, [$dataRow], $options);
```

Each option key that matches a `headers()` entry generates Excel data validations.

### Quote wrapping (WRONG vs RIGHT)

```php
// ❌ WRONG — wraps each item individually, htmlspecialchars with ENT_QUOTES encodes "
$items = implode(',', array_map(
    fn ($label) => '"' . str_replace('"', '""', $label) . '"',
    array_keys($options),
));
// Produces: "Option1","Option2" → entities get mangled

// ✅ RIGHT — whole list in one set of quotes, no ENT_QUOTES
$items = array_map(fn ($label) => (string) $label, array_keys($options));
$list = '"' . implode(',', $items) . '"';
// Uses htmlspecialchars($list, ENT_XML1, 'UTF-8') — NOT ENT_QUOTES
```

Excel expects the ENTIRE list in one set of quotes, not each item individually.

### Pitfalls
- **Excel 255-char limit**: Excel's inline list validation has 255-char limit per formula1. Use hidden sheet range for large option sets (e.g., positions with 100+ entries).
- **Column option keys must match** `headers()` exactly (case-sensitive). If headers are `Position` then columnOptions key must be `Position`.
- **CSV manifests** still use `# column: opt1, opt2, ...` hint rows instead of data validation.
- **ImportJob: prepareRow() must run before skip-empty-row check**. The data has display-name keys (`First Name`) before prepareRow, not DB keys (`first_name`). Checking `$data['first_name']` before the mapping would be empty for ALL rows.

## Display Names → DB Field Mapping

The import handler's `prepareRow()` must map display headers to DB keys using an **explicit array literal** (no loops/match):

```php
public function prepareRow(array $row): array
{
    $data = [
        'first_name' => $row['First Name'] ?? '',
        'last_name' => $row['Last Name'] ?? '',
        'email' => $row['Email'] ?? '',
        'mobile_number' => $row['Mobile Number'] ?? '',
        'birthdate' => $row['Birthdate'] ?? '',
        'position' => $row['Position'] ?? '',
        'type' => $row['Type'] ?? '',
        'status' => $row['Status'] ?? '',
    ];
    // ... then transform values
}
```

## Import Handler Pattern

Standard handler has only TWO public methods:

```php
class XImport implements ImportHandler
{
    public function prepareRow(array $row): array    // display→DB mapping + transforms
    public function importRow(array $data): array     // store to database
}
```

- **NO `notify()`** — package ImportJob handles that.
- **NO class property caching** — use `static $var` inside methods.
- **Enum mapping** via `resolveEnum($value, EnumClass::class, $default)` (uses `static $maps` for caching).
- **Position resolution** with `resolvePositionId()` using `static $positions`.

## Import Log Channel

Errors during import processing go to `storage/logs/imports/imports.log`. The channel is registered in `PiaCoreServiceProvider::boot()`:

```php
// PiaCoreServiceProvider::boot() — NOT via mergeConfigFrom
config()->set('logging.channels.imports', [
    'driver' => 'daily',
    'path' => storage_path('logs/imports/imports.log'),
    'level' => env('LOG_LEVEL', 'debug'),
    'days' => 30,
    'replace_placeholders' => true,
]);
```

ImportJob uses `Log::channel('imports')->error(...)` for all import-related errors.

## Config Override Gotcha

**Project `config/notifications.php` completely overrides the package config.** The package's `mergeConfigFrom()` cannot retroactively add routes the project file doesn't have.

**Fix**: Keep the project config in sync with the package. Use plain strings for stubs paths (not `stubParser()`) in project config since `stubParser()` isn't available during `config:cache`.

## Notification Stubs

Project-specific stubs (new_request_submitted, payroll_generated, payroll_failed) go in:
```
resources/views/vendor/piacore/notifications/{database,mail}/{route_key}.stub
```

Package stubs (import_completed, import_failed, admin_reset_password) stay in:
```
Package/piacore/stubs/notifications/{database,mail}/{route_key}.stub
```

Resolution order in `BaseNotification::getStub()`:
1. Project published path
2. Package default path
