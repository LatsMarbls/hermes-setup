# Import/Export Architecture (PiaCore)

## Where import/export buttons go

Import/export buttons belong in the **DataHeader `#actions` slot**, NOT inside DataTablePanel.

### ❌ Old pattern (removed)
DataTablePanel used to have built-in Template/Import/Export buttons beside the filters area. This was removed — those buttons are no longer rendered by DataTablePanel.

### ✅ Correct pattern
Use the `ImportExportDialog` component from `piacore/components/ImportExportDialog.vue` in the DataHeader `#actions` slot:

```vue
<template #actions>
    <ImportExportDialog />
    <Button as-child>
        <Link :href="create().url">Add Record</Link>
    </Button>
</template>
```

The component auto-detects available routes (exportUrl/manifestUrl/importUrl) from Inertia page props, which are injected automatically by `ResourceController::importExportProps()`.

### Permission control
Pass `canImport` and `canExport` props to gate button visibility (the route middleware also enforces server-side):

```vue
<ImportExportDialog
    :can-import="hasPermission('can-import-employees')"
    :can-export="hasPermission('can-export-data')"
/>
```

Defaults to `true` for both — the component shows buttons based on route existence when permissions aren't passed.

## What the component shows

| Route exists | Button(s) shown |
|---|---|
| exportUrl only | Export |
| manifestUrl + importUrl | Template + Import |
| exportUrl + manifestUrl + importUrl | Template + Import + Export |
| none | nothing (component renders empty) |

The Import button opens a dialog with:
- File upload (.csv / .xlsx, with size hint)
- Validation error display
- "Import queued!" success banner
- Link to download the template (if manifestUrl exists)

## Backend setup

Each entity controller needs three methods:

```php
public function manifest(ManifestAction $action): StreamedResponse
{
    return $action(
        $this->manifestOptions(EntityManifest::class, 'entity-manifest-...', ExportType::XLSX),
    );
}

public function import(ImportRequest $request): RedirectResponse
{
    return app(ImportAction::class)($this->importOptions(
        request: $request,
        handler: new EntityImport(),
        rule: EntityImportRequest::class,
    ));
}

public function export(Request $request, ExportAction $action): StreamedResponse
{
    return $action(
        $this->exportOptions(
            resource: EntityExportResource::class,
            filename: 'entity-export-...',
            type: ExportType::XLSX,
            request: $request,
        ),
    );
}
```

And routes:

```php
Route::get('/export', 'export')->middleware('can-export-data')->name('export');
Route::get('/manifest', 'manifest')->middleware('can-import-...')->name('manifest');
Route::post('/import', 'import')->middleware('can-import-...')->name('import');
```

The ResourceController's `importExportProps()` auto-detects these route names and injects the URLs into Inertia page props under `importExport`.

## Required files per entity

When adding import/export for a new entity, create:

| File | Implements | Purpose |
|---|---|---|
| `app/Manifests/EntityManifest.php` | `ManifestStructure` | Column headers, example row, column dropdown options |
| `app/Imports/EntityImport.php` | `ImportHandler` | `prepareRow()` (transform CSV→DB) + `importRow()` (store logic) |
| `app/Http/Requests/Admin/Entity/EntityImportRequest.php` | extends `ImportRequest` | `rowRules()` + `rowMessages()` for per-row validation |
| `app/Http/Resources/Admin/Entity/EntityExportResource.php` | extends `JsonResource` | `toArray()` keys become CSV/XLSX column headers (Title Case) |

## Testing import/export

```bash
# Quick manifest check
curl -o /dev/null -w "%{http_code}" http://hris.test/admin/employees/manifest

# Quick export check
curl -o /dev/null -w "%{http_code}" http://hris.test/admin/employees/export

# Import (replace with actual CSV)
curl -X POST -F "file=@test.csv" http://hris.test/admin/employees/import
```
