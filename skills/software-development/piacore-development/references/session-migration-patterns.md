# Session-Specific Migration & Refactor Patterns

Recorded 2026-05-23. These are concrete recipes encountered during development —
use the SKILL.md umbrella for the general pattern, these files for session-level detail.

## is_active → status enum (careers table)

1. Created `App\Enums\Status\CareerStatus` with `DRAFT=0, PUBLISHED=1`
2. Migration: `Schema::table` dropColumn, then separate `Schema::table` addColumn — MySQL fails if you drop and add in the same call
3. Updated `$fillable`, `$casts` on model
4. Updated `FormRequest::rules()` — replaced `'boolean'` with `Rule::enum(CareerStatus::class)`
5. Updated service `extractModelData` to return `status` instead of `is_active`
6. Added `publish()` and `draft()` controller methods (same pattern as PageController)
7. Added routes: `POST /{career}/publish`, `POST /{career}/draft`
8. Updated resources: IndexResource returns `status` badge, EditResource returns `status` + `status_value`
9. Frontend: Index.vue uses `DataBadge`, Edit.vue has publish/draft toggle in headerActions

## Polymorphic SeoMeta

1. Created `seo_metas` table with `morphs('metaable')` + unique index on `(metaable_id, metaable_type)`
2. Created `SeoMeta` model with `metaable(): MorphTo`
3. Created `HasSeoMeta` trait with `seoMeta(): MorphOne` + `getSeoMeta()` fallback method
4. Added trait to `Page` and `Career` models (NOT Application)
5. Service `syncSeoMeta` uses `updateOrCreate` with polymorphic keys
6. Resources load via `$this->seoMeta?->field_name` (null-safe, works when no record exists)
7. **Table naming:** Laravel pluralizes `SeoMeta` to `seo_metas` — must match. Use `Schema::rename()` if original table name was wrong.

## Salary field (careers)

Single nullable string column. Frontend toggle between:
- **Fixed mode** → stores `"15000"`
- **Range mode** → stores `"12000-15000"`
- **Clear** → stores empty string (saves as `null`)

## Table rename migration

When renaming `seo_meta` to `seo_metas`:
```php
Schema::rename('seo_meta', 'seo_metas');
```

## Moving controller to API namespace

1. Create new file at `app/Http/Controllers/Api/V1/CmsPageController.php`
2. Update namespace to `App\Http\Controllers\Api\V1`
3. Delete old file
4. Update route reference in `routes/api.php`
