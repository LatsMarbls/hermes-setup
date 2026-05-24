# CMS Module Migration — Project to PiaCore

Session: May 24, 2026
Project: HRIS at D:\Herd\HRIS

## What moved

20 project files deleted → 25 package files created.

### Files created in `Package/piacore/`

| File | Namespace |
|------|-----------|
| `src/Models/Page.php` | `PiaCore\Models\Page` |
| `src/Models/SeoMeta.php` | `PiaCore\Models\SeoMeta` |
| `src/Models/Concerns/HasSeoMeta.php` | `PiaCore\Models\Concerns\HasSeoMeta` |
| `src/Enums/Status/PageStatus.php` | `PiaCore\Enums\Status\PageStatus` |
| `src/Http/Controllers/Admin/PageController.php` | `PiaCore\Http\Controllers\Admin\PageController` |
| `src/Http/Controllers/Api/V1/CmsPageController.php` | `PiaCore\Http\Controllers\Api\V1\CmsPageController` |
| `src/Services/Admin/PageService.php` | `PiaCore\Services\Admin\PageService` |
| `src/Services/Api/V1/CmsPageService.php` | `PiaCore\Services\Api\V1\CmsPageService` |
| `src/Http/Requests/Admin/PageRequest.php` | `PiaCore\Http\Requests\Admin\PageRequest` |
| `src/Http/Resources/Admin/PageIndexResource.php` | `PiaCore\Http\Resources\Admin\PageIndexResource` |
| `src/Http/Resources/Admin/PageEditResource.php` | `PiaCore\Http\Resources\Admin\PageEditResource` |
| `src/Commands/Cms/SyncCmsPagesCommand.php` | `piacore:sync-cms` |
| `config/cms.php` | Published on first `piacore:sync-cms` |
| `database/migrations/..._create_pages_table.php` | Auto-loaded |
| `database/migrations/..._create_seo_metas_table.php` | Auto-loaded |
| `routes/cms-admin.php` | Admin CRUD routes |
| `routes/cms-api.php` | Public page routes |

### SeoMeta changes

`og_image` changed from string URL → FK `og_image_id` to `uploaded_files`:

```php
// Before
protected $fillable = ['og_image'];
// getSeoMeta returned string URL

// After  
protected $fillable = ['og_image_id'];
public function ogImage(): BelongsTo
{
    return $this->belongsTo(UploadedFile::class, 'og_image_id');
}
// getSeoMeta returns $meta->ogImage?->preview() → {name, url, size}
```

### ServiceProvider updates

In `PiaCoreServiceProvider`:
- `register()`: added `$this->mergeConfigFrom(cms.php, 'cms')`
- `boot()`: CMS routes conditionally loaded (already existed), CMS command registered in `registerCommands()`, CMS frontend publish tag added

### Route files

Admin routes (cms-admin.php) — inside auth:admin middleware:
```php
Route::middleware(['auth:admin'])->prefix('pages')->name('pages.')
    ->controller(PageController::class)->group(function () {
        Route::get('/', 'index')->middleware('can-list-pages')->name('index');
        Route::get('/{page}/edit', 'edit')->middleware('can-update-page')->name('edit');
        Route::patch('/{page}', 'update')->middleware('can-update-page')->name('update');
        Route::post('/{page}/publish', 'publish')->middleware('can-update-page')->name('publish');
        Route::post('/{page}/draft', 'draft')->middleware('can-update-page')->name('draft');
    });
```

API routes (cms-api.php) — public:
```php
Route::prefix('pages')->name('pages.')
    ->controller(CmsPageController::class)->group(function () {
        Route::get('/{slug}', 'show')->name('show');
    });
```

### Config/cms.php conventions

- No `blocks` section — user rejected free-form block editor entirely
- No `use_block_editor` flag in template definitions
- `file` fields support `accept` for MIME type restriction: `'accept' => 'image/*,.pdf'`
- `select` fields need `options` array: `['value' => 'company', 'label' => 'Company']`
- `repeater` fields define `fields` sub-array with same field types
- `name()` + `extension()` on ManifestStructure/ExportStructure → `filename()` defaults to `name(). '.' . extension()`
- Config file itself contains full documentation (field types, MIME types, examples) — users learn from the config

### Frontend

CMS Vue components are published via `vendor:publish --tag=piacore-cms-frontend`. The project can then customize them.

Vite dynamic import errors for CMS pages after migration → verify project routes/web.php no longer has duplicate page routes (will clash with package's cms-admin.php routes).
