# Export Datatype Flattening — XlsxWriter Crash Fix

## Symptom

When exporting, this error appears in `laravel.log`:

```
Object of class stdClass could not be converted to string
  at D:/Herd/HRIS/vendor/latsmarbls/piacore/src/Support/XlsxWriter.php:202
```

## Root cause

A resource's `toArray()` returned a nested array or object that can't be cast to a string. The XlsxWriter calls `(string) $value` on line 202, which fails on non-scalar types.

## Common triggers

Resources that return relationship data as nested arrays:

```php
// PerformanceReviewIndexResource
'employee' => $this->employee ? [
    'id' => $this->employee->id,
    'name' => $this->employee->full_name,
] : null,

'reviewer' => $this->reviewer ? [
    'id' => $this->reviewer->id,
    'name' => $this->reviewer->full_name,
] : null,
```

When `array_values()` is called on `toArray()`, these nested arrays are passed as row values to XlsxWriter → crash.

## Fix

`ExportAction::flattenValue()` is applied to every row value before writing:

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

This converts nested arrays to JSON strings. The same handler is used for both XLSX and CSV output.

## Prevention

Resources used for export should return scalar values where possible instead of nested arrays:

```php
// ❌ Avoid — nested array for export
'employee' => $this->employee ? ['id' => $this->employee->id, 'name' => $this->employee->full_name] : null,

// ✅ Prefer — scalar string values
'employee_name' => $this->employee?->full_name,
'employee_id' => $this->employee?->id,
```

But since the same resources are often used for JSON API responses AND exports, the `flattenValue()` fallback handles it transparently.
