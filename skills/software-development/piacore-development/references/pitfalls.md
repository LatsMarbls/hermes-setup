# PiaCore Import/Export Pitfalls

## FormRequest FileNotFoundException on Windows/Herd
See `references/formrequest-file-not-found-windows.md`. Always use `$request->files->get('file')` instead of `$request->file('file')` to avoid the `convertUploadedFiles()` → `createFromBase()` crash. The package `ImportRequest` extends `Request` not `FormRequest`.

## ImportJob skip check is entity-agnostic
The empty-row check uses `array_filter($data, fn($v) => $v !== null && $v !== '')` — NOT hardcoded employee fields like `first_name`/`last_name`/`email`.

## Export uses JsonResource directly
No separate Export classes. `exportOptions(resource: XResource::class, query: $query, ...)`. ExportStructure was removed.

## Always pass ExportType explicitly
`manifestOptions()` and `exportOptions()` require ExportType::XLSX or ExportType::CSV as their respective argument — never rely on defaults.

## Sync both package copies
Changes to `Package/piacore/src/` must be mirrored to `vendor/latsmarbls/piacore/src/`. The second vendor copy at `vendor/latsmarbls/piacore/piacore/src/` may also need updating.

## Queue dispatch on Windows
`ImportJob::dispatch()` uses `PendingDispatch::__destruct()` which may not work correctly on some environments. If the job never appears in the `jobs` table, try `Bus::dispatch()` or `app('queue')->connection()->push()` as alternatives. Always dd() first to confirm the request has the file.
