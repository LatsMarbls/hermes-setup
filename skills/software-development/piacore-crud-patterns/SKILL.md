---
name: piacore-crud-patterns
description: >-
  PiaCore CRUD implementation patterns for the HRIS project — modal-based Create/Edit, custom table actions,
  polymorphic SeoMeta integration, salary fields with Fixed/Range toggle, and route organization.
---

# PiaCore CRUD Patterns

This skill covers recurring implementation patterns for the HRIS project's PiaCore-based CRUD modules. Refer to the `references/` directory for session-specific detail.

## Modal-Based CRUD (Replace Separate Create/Edit Pages)

For simple entities (1-3 fields), use a Dialog modal on the Index page instead of separate Inertia pages.

### Pattern

1. **Index.vue**: Add `Dialog` + `DialogContent` from `@/components/ui/dialog`
2. **State**: `showModal` ref + `editingItem` ref (null = create mode, object = edit mode)
3. **Form**: Use Inertia `useForm`. On edit, pre-fill from the resource; on create, start blank
4. **Table actions**: Replace `editRoute` with a `customActions` entry using `onClick` to open the modal
5. **Add button**: Replace `<Link :href="create()">` with `<Button @click="openCreateModal">`
6. **Submit**: `form.post(store().url)` for create, `form.patch(update({ id }).url)` for edit — both with `onSuccess: () => closeModal()`
7. **Controller**: Redirect `create()` and `edit()` methods to the index route with `Redirect::route('{resource}.index')`
8. **Cleanup**: Delete `Create.vue` and `Edit.vue` view files

### When to use
- Entities with 1-5 form fields
- No activity log or complex per-record tabs needed
- Simple name/value CRUD (departments, positions, categories)

## Custom Table Actions

Use `DataTableActionsConfig.customActions` for actions that aren't just edit/delete/restore.

### Publish/Draft Toggle Pattern

```typescript
customActions: [
    {
        key: 'publish',
        label: '',
        icon: Globe,
        onClick: (row) => router.post(publishRoute({ career: row.id }).url, {}, { preserveScroll: true }),
        showWhen: (row) => (row as CareerIndexResource).status?.label === 'Draft' && !archivedTab,
    },
    {
        key: 'draft',
        label: '',
        icon: Lock,
        onClick: (row) => router.post(draftRoute({ career: row.id }).url, {}, { preserveScroll: true }),
        showWhen: (row) => (row as CareerIndexResource).status?.label === 'Published' && !archivedTab,
    },
]
```

Key points:
- Use TWO actions with opposite `showWhen` conditions for toggles with different icons
- `showWhen` can be a function receiving the row — compare against `status?.label` (string) or `status_value` (number)
- Use `onClick` for custom logic, `route` + `method` for simple POST navigations
- Include `status_value` in the API/TS resource so the frontend knows the current state
- **Route name aliasing**: when the route helper (`publish`) clashes with the component function name, use aliased imports: `import { publish as publishRoute } from '@/routes/...'`

### Table Actions as Dropdown Menu

Set `variant: 'menu'` in `DataTableActionsConfig` to render all actions in a 3-dot dropdown instead of inline icon buttons:

```typescript
const tableActions = computed<DataTableActionsConfig | undefined>(() => ({
    variant: 'menu',
    editRoute: ...,
    deleteRoute: ...,
    customActions: [...],
}));
```

Use `variant: 'menu'` when:
- There are 3+ actions per row (edit, publish/draft, delete)
- The column would be crowded with inline icons
- Archived tab: show only restore in menu

## Status Enum + Publish/Draft (Backend)

Replace boolean fields (e.g. `is_active`) with a proper int enum for status toggling.

### Enum pattern

```php
enum CareerStatus: int
{
    use HasMeta;
    use HasOptions;

    case DRAFT = 0;
    case PUBLISHED = 1;

    protected static function metaMap(): array
    {
        return [
            self::DRAFT->value => ['label' => 'Draft', 'variant' => 'badge-draft'],
            self::PUBLISHED->value => ['label' => 'Published', 'variant' => 'badge-active'],
        ];
    }
}
```

### Migration

```php
// Drop old boolean
$table->dropColumn('is_active');
// Add new status
$table->unsignedTinyInteger('status')->default(0)->after('...');
```

### Model

```php
protected $fillable = ['status'];
protected $casts = ['status' => CareerStatus::class];
```

### Request validation

```php
'status' => ['nullable', 'integer', Rule::enum(CareerStatus::class)],
```

### Controller toggle methods

```php
public function publish(Career $career): RedirectResponse
{
    $career->update(['status' => CareerStatus::PUBLISHED]);
    return Redirect::back()->with('success', '...');
}

public function draft(Career $career): RedirectResponse
{
    $career->update(['status' => CareerStatus::DRAFT]);
    return Redirect::back()->with('success', '...');
}
```

### Routes

```php
Route::post('/{career}/publish', 'publish')->middleware('can-update-career')->name('publish');
Route::post('/{career}/draft', 'draft')->middleware('can-update-career')->name('draft');
```

### Resources

- **IndexResource**: return `$this->status?->badge()` (gives `{label, variant}` for DataBadge)
- **EditResource**: return both `$this->status?->badge()` and `$this->status?->value` as `status_value`

### Default to Published on create

In service `extractModelData`:

```php
'status' => $data['status'] ?? CareerStatus::PUBLISHED->value,
```

Status is not shown in the Create form at all — new records default to Published. Toggling is done via publish/draft buttons only.

## Publish/Draft Switch Toggle (Native HTML)

For the Index page, use a **native `role="switch"` button** instead of the shadcn-vue Switch component. The Reka UI Switch has unreliable `checked` prop binding in `h()` render functions — the native approach always reflects the correct state and works in both dark/light mode.

### No Switch component needed

Do NOT create or import a Switch component. Use a plain `<button>` with `role="switch"`:

```ts
{
    key: 'published',
    label: 'Toggle',
    headerClass: 'text-center',   // center the column header
    cellClass: 'text-center',     // center the cell content
    cell: ({ row }) => {
        const page = row as PageIndexResource;
        const isPublished = page.status_value === 1;
        const isArchived = activeTab.value === 'archived';

        return h('div', { class: 'flex justify-center' }, [
            h('button', {
                type: 'button',
                role: 'switch',
                disabled: isArchived,
                'aria-checked': isPublished,
                onClick: () => togglePageStatus(page),
                class: isArchived
                    ? 'inline-flex h-5 w-9 items-center rounded-full border-2 border-transparent opacity-50 cursor-not-allowed bg-input'
                    : `inline-flex h-5 w-9 items-center rounded-full border-2 border-transparent transition-colors cursor-pointer focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 focus-visible:ring-offset-background ${
                        isPublished ? 'bg-primary' : 'bg-input'
                    }`,
            }, [
                h('span', {
                    'aria-hidden': 'true',
                    class: `pointer-events-none block h-4 w-4 rounded-full bg-background shadow-lg ring-0 transition-transform ${
                        isPublished ? 'translate-x-4' : 'translate-x-0'
                    }`,
                }),
            ]),
        ]);
    },
},
```

## Column layout convention (Pages Index)

Keep the original `Status` DataBadge column AND add a separate `Toggle` column with the native switch:

```
Title → Template → Status (DataBadge) → Created → Toggle (switch) → Actions
```

The `key: 'status'` column renders `DataBadge` with the badge object for visual status indication.  
The `key: 'published'` column (labeled `'Toggle'`) renders only the native switch. Header is centered via `headerClass: 'text-center'`, cell via `cellClass: 'text-center'`.

### Dark/light mode

The native toggle uses `bg-primary` / `bg-input` CSS variables which automatically adapt. The `focus-visible:ring-ring` and `focus-visible:ring-offset-background` ensure proper focus indicators in both themes.

### When to use native toggle vs dropdown menu actions

| Approach | Where | Why |
|----------|-------|-----|
| **Native toggle in separate column** | Pages Index | Single clear 1-click toggle, always visible, separate from status display |
| **Globe/Lock custom actions in menu** | Careers Index | When status toggle is one of several row actions, fits naturally in the ⋮ menu |
| **Header dropdown** | Edit pages (2+ actions only) | Keeps header clean |

## DataHeader Actions Slot

Use the `#actions` slot instead of the `:actions` prop when you need custom header layouts instead of generic inline buttons.

### Three patterns for `#actions` slot

#### Pattern A: Create/edit navigation (single action)
```vue
<Button as-child><Link :href=\"create().url\">Add Employee</Link></Button>
```

#### Pattern B: Inline buttons (good for 1-2 actions)

```vue
<DataHeader variant=\"form\" :title=\"...\" :subtitle=\"...\" :use-avatar=\"false\">
    <template #badge\">...</template>
    <template #actions\">
        <Button variant=\"default\" size=\"sm\" @click=\"isEditing = true\">
            <Pencil class=\"mr-1.5 size-4\" /> Edit
        </Button>
    </template>
</DataHeader>
```
### Import/Export/Manifest in Bulk Actions

Import/export/manifest buttons go on each resource's Index page. See `piacore-development` → `references/import-export-architecture.md` for the full backend architecture (ExportType, ManifestOptions/ExportOptions, XlsxWriter/XlsxReader, ImportJob, config/exports.php, rowRules/rowMessages pattern).

**Frontend pattern** (use wayfinder routes, never hardcoded URLs):

```vue
<template #actions>
    <!-- Import button opens a dialog that dispatches a background job -->
    <Button v-if="canImport" variant="outline" @click="showImportDialog = true">
        <Upload class="mr-2 h-4 w-4" /> Import
    </Button>

    <!-- Export uses <a download> with wayfinder route -->
    <Button v-if="canExport" variant="outline" as-child>
        <a :href="exportMethod().url" download>
            <Download class="mr-2 h-4 w-4" /> Export
        </a>
    </Button>

    <Button v-if="canCreate" as-child>
        <Link :href="create().url">Add New</Link>
    </Button>
</template>
```

**Import dialog** (simplified — import is queued, no inline result display):

```vue
<Dialog :open="showImportDialog" @update:open="showImportDialog = $event">
    <DialogContent>
        <DialogHeader>
            <DialogTitle>Import Employees</DialogTitle>
            <DialogDescription>Upload a .csv or .xlsx file.</DialogDescription>
        </DialogHeader>
        <div class="space-y-4">
            <div v-if="importQueued" class="rounded-lg border border-blue-200 bg-blue-50 p-4">
                <p class="text-sm font-medium text-blue-800">
                    Import queued! You'll receive a notification when it's done.
                </p>
            </div>
            <div v-if="Object.keys(validationErrors).length && !importQueued" class="...">
                <!-- FormRequest validation errors displayed here -->
            </div>
            <div class="rounded-lg border border-dashed p-6 text-center">
                <input type="file" accept=".csv,.xlsx" @change="onImportFileChange" />
                <a :href="manifest().url" download>Download template (.xlsx)</a>
            </div>
        </div>
        <DialogFooter>
            <Button variant="outline" @click="showImportDialog = false">Cancel</Button>
            <Button :disabled="!importFile || importing" @click="submitImport">
                {{ importing ? 'Importing...' : 'Import' }}
            </Button>
        </DialogFooter>
    </DialogContent>
</Dialog>
```

Key frontend rules:
- Use wayfinder routes: `importMethod().url`, `exportMethod().url`, `manifest().url` (never hardcoded `/employees/import`)
- Import result errors come via notification (bell + email), not inline in the dialog
- Validation errors from FormRequest show in the dialog as Inertia `page.props.errors`
- `importFile` is a `ref<File | null>`, `importQueued` ref goes true on successful POST

### Two patterns for Edit/Show pages

#### Pattern A: Inline buttons (good for 1-2 actions)

```vue
<DataHeader variant="form" :title="..." :subtitle="..." :use-avatar="false">
    <template #badge">
        <DataBadge :badge="data?.status" />
    </template>
    <template #actions">
        <Button variant="default" size="sm" @click="isEditing = true">
            <Pencil class="mr-1.5 size-4" />
            Edit
        </Button>
    </template>
</DataHeader>
```

#### Pattern B: Dropdown menu (preferred — matches index table menu)

Use when there are 2+ actions (Edit + Publish/Draft toggle). Requires `DropdownMenu` from `@/components/ui/dropdown-menu`:

```vue
<template #actions">
    <DropdownMenu>
        <DropdownMenuTrigger as-child>
            <Button variant="outline" size="sm">
                <MoreHorizontal class="size-4" />
            </Button>
        </DropdownMenuTrigger>
        <DropdownMenuContent align="end" class="min-w-40">
            <DropdownMenuItem @click="isEditing = true">
                <Pencil class="mr-2 size-4" />
                Edit
            </DropdownMenuItem>
            <DropdownMenuSeparator />
            <DropdownMenuItem @click="handleToggleStatus">
                <component :is="isPublished ? X : Send" class="mr-2 size-4" />
                {{ isPublished ? 'Move to Draft' : 'Publish' }}
            </DropdownMenuItem>
        </DropdownMenuContent>
    </DropdownMenu>
</template>
```

**Imports needed:**
```ts
import { MoreHorizontal, Pencil, Send, X } from 'lucide-vue-next'
import {
    DropdownMenu,
    DropdownMenuContent,
    DropdownMenuItem,
    DropdownMenuSeparator,
    DropdownMenuTrigger,
} from '@/components/ui/dropdown-menu'
```

### Convention

| Page type | Have Back button? | Actions style |
|-----------|-------------------|--------------|
| **Create** pages | ✅ Yes (back to index) | Inline Back button via `#actions` slot or `:actions` prop |
| **Edit** pages (1-2 actions) | ❌ No (breadcrumbs suffice) | Inline buttons in `#actions` slot |
| **Edit** pages (3+ actions) | ❌ No | `⋮` Dropdown menu in `#actions` slot |
| **Show** pages | ❌ No | Follow same rule as Edit |

**The 1-2 vs 3+ rule:**
- 1-2 actions → render as inline buttons side by side (e.g. Page Edit: single "Edit Content" button; Career Edit: "Edit Information" + "Publish")
- 3+ actions → wrap in a `⋮` DropdownMenu (e.g. Employee Edit: Edit Information, Edit Device, Edit Contact, Send Reset Password)

**Remove Back buttons from all edit/show pages.** Breadcrumbs already provide navigation back to the index. Keep Back only on Create pages.

### Remove headerActions computed

When using the `#actions` slot, the `headerActions` computed is no longer needed — delete it entirely. The slot content replaces the prop.

### Action label naming

Use **descriptive, understandable** labels. The icon supplements but doesn't replace the text:

| Page | Button/Dropdown labels |
|------|----------------------|
| **Career Edit** | Edit Information, Publish / Move to Draft |
| **Page Edit** | Edit Content |
| **Employee Edit** (dropdown) | Edit Information, Edit Device, Edit Contact, Send Reset Password |

Format: "Edit {Noun}" for edit actions, verb phrase for actions ("Publish", "Move to Draft", "Send Reset Password").

### View Mode Label Hierarchy

In ALL edit/show view modes (when NOT editing), labels must be visually distinct from values:

**✅ Correct pattern:**
```html
<p class="text-xs font-medium text-muted-foreground mb-1">Position</p>
<p class="text-sm">{{ data?.position ?? '-' }}</p>
```

**❌ Wrong pattern (do NOT use):**
```html
<Label>Position</Label>
<div class="py-1 text-sm">{{ data?.position }}</div>
```

Rules:
- **Labels:** `text-xs font-medium text-muted-foreground` — small, muted, acts as a descriptor
- **Values:** `text-sm` — normal size, the main content
- Remove `<Label>` component usage from ALL view mode sections (it makes labels look like form fields)
- `<Label>` should only appear in edit mode form sections where `for="..."` binding is needed
- Apply this to ALL edit/show pages: Career, Employee, Holiday, KPI, Performance Review, Application Show, Payroll Show, Request Show

### Dark/Light mode

The `DropdownMenuItem` uses `text-popover-foreground` from CSS variables, which automatically handles both themes. If text appears invisible, check that custom actions have non-empty `label` values — empty labels cause the menu item to render without text content.

## Polymorphic SeoMeta

Create a `seo_meta` table with `morphs('metaable')` and a `HasSeoMeta` trait.

### Migration fields (research-backed, see references/)
### Migration fields (research-backed, see references/)
meta_title         → Google search result title (strongest ranking signal)
meta_description   → snippet text under title (drives CTR)
og_title           → social share title override (FB/LinkedIn)
og_description     → social share description override
og_image_id        → FK to `uploaded_files` table (1200×630 preview image via `$meta->ogImage->preview()`)
```

**Fields explicitly NOT included** (rationale):
- `keywords` — Google dropped it in 2009 due to spam, Bing/Yahoo ignore it too
- `robots` — unnecessary for CMS pages that should always be indexed
- `canonical_url` — only matters for duplicate content, irrelevant in this setup
- `og_type` — barely affects how link previews render
- `twitter_card` — only matters if sharing on Twitter/X

### Integration
- Add `HasSeoMeta` trait to the model (provides `seoMeta()` morphOne + `getSeoMeta()` with fallback)
- In the **service**: call `$record->seoMeta()->updateOrCreate(...)` after save — iterating over field keys with `array_key_exists` to only set provided fields
- In the **resource**: `$this->seoMeta?->meta_title` etc. — eager-load `seoMeta` on the query
- In the **form**: `form.meta.meta_title` (when meta is a nested object like Page) or `form.meta_title` (flat like Career)
- Only add to **public-facing** models (Page, Career). Skip private models (Application).
- For the CMS API endpoint, `CmsPageController::show` returns `$page->getSeoMeta()` as the `meta` key

## Salary Fixed/Range Toggle

Store as a single nullable string: `"15000"` or `"12000-15000"` or `null`.

### Frontend
- `salaryType` ref: `'fixed' | 'range'`
- Two hidden input fields `salary_fixed` / `salary_min` + `salary_max`
- On submit, format before sending: `form.salary = form.salary_fixed` or `form.salary = \`${form.salary_min}-${form.salary_max}\``
- On load, parse: if `val` contains `-`, range mode; else fixed mode
- Toggle buttons: Fixed / Range / Clear with active styling
- Display as `₱15,000` or `₱12,000 - ₱15,000`

### Backend (validation)
```php
'salary' => ['nullable', 'string', 'max:50'],
```

## Route Organization

Admin CRUD routes stay in `routes/web.php` under `auth:admin` middleware. Public/API routes go to:
- `routes/api.php` for public or API-key-protected endpoints
- `routes/api/v1.php` for authenticated Sanctum routes

When moving a web route (Inertia) to API, update the controller to return `response()->json()` instead of `inertia()`.

### Public CMS Route to API

Move public CMS endpoints from web.php into `routes/api/v1.php` with `->withoutMiddleware('valid.api.key')` so they stay public while living in the same route file as authenticated v1 endpoints:

```php
// routes/api/v1.php
use Illuminate\\Support\\Facades\\Route;
use App\\Http\\Controllers\\Api\\V1\\CmsPageController;

// Public routes — no API key needed
Route::prefix('pages')
    ->name('api.v1.pages.')
    ->withoutMiddleware('valid.api.key')
    ->controller(CmsPageController::class)
    ->group(function (): void {
        Route::get('/{slug}', 'show')->name('show');
    });

// Authenticated routes — inherit middleware from api.php's group
Route::middleware('auth:sanctum')->group(function (): void {
    // ...
});
```

This keeps all v1 routes in one file (`api/v1.php`) and makes middleware exclusion explicit per group via `->withoutMiddleware()`. Do NOT use separate prefix blocks in `api.php` — that scatters route definitions across files.

## Vite Dynamic Import Debugging

When Inertia pages fail with `Failed to fetch dynamically imported module`, the cause is usually a broken import in the Vue file.

### Common causes

- **Non-existent path alias**: imports like `@/Http/Resources/...` where the path doesn't exist under `@/` (maps to `resources/js/`)
- **Value import of type-only export**: `import { Option }` instead of `import type { Option }` when the module only exports types

### Fix pattern
- Use local imports: `import type { Foo } from './index'`
- Always use `import type` for interfaces/types
- Verify the imported module exports the symbol as a runtime value, not just a type

## Activity Log Performance

The Spatie activitylog table's morphs index (`subject_type, subject_id`) omits `created_at`, causing MySQL filesort on ORDER BY with large JSON rows → error `SQLSTATE[HY001]: 1038 Out of sort memory`.

### Fix
Add a composite index on `(subject_type, subject_id, created_at)`:

```php
$table->index(
    ['subject_type', 'subject_id', 'created_at'],
    'activity_log_subject_type_subject_id_created_at_index'
);
```

## Service Pattern — ListConfig (Fluent API)

Since **PiaCore v3.x**, the `list()` method should return a `ListConfig` object instead of a plain array. The `ListsRecords` interface now declares `list(...): ListConfig`.

### Before (old array pattern)

```php
use PiaCore\Contracts\CrudService\ListsRecords;

class EmployeeService implements ListsRecords
{
    public function list(Model|string|Relation $model, Request $request): array
    {
        return [
            'baseQuery' => fn (Builder $query) => $query->with(['position']),
            'tabs' => [
                'default' => ['countKey' => 'defaultCount'],
                'archived' => ['countKey' => 'archivedCount', 'scope' => fn ($q) => $q->onlyTrashed()],
            ],
            'filters' => [
                'status' => fn ($q, $v) => $q->whereIn('status', $v),
            ],
            'sorts' => [
                'name' => 'first_name',
                'created' => 'created_at',
            ],
            'range' => [
                'created' => 'created_at',
            ],
        ];
    }
}
```

### After (new ListConfig fluent pattern)

```php
use PiaCore\Actions\Options\ListConfig;
use PiaCore\Contracts\CrudService\ListsRecords;

class EmployeeService implements ListsRecords
{
    public function list(Model|string|Relation $model, Request $request): ListConfig
    {
        return (new ListConfig)
            ->baseQuery(fn (Builder $query) => $query->with(['position']))
            ->tabs([
                'default' => ['countKey' => 'defaultCount'],
                'archived' => ['countKey' => 'archivedCount', 'scope' => fn ($q) => $q->onlyTrashed()],
            ])
            ->filters([
                'status' => fn ($q, $v) => $q->whereIn('status', $v),
            ])
            ->sorts([
                'name' => 'first_name',
                'created' => 'created_at',
            ])
            ->range([
                'created' => 'created_at',
            ]);
    }
}
```

### Migration steps

1. Add `use PiaCore\Actions\Options\ListConfig;` to imports
2. Change return type from `: array` to `: ListConfig`
3. Replace `return [...]` array with `return (new ListConfig)->baseQuery(...)->tabs(...)->filters(...)->sorts(...)->range(...)`
4. Remove any `@return array{...}` PHPDoc docblock (redundant with explicit return type)

### Available ListConfig methods

| Method | Required | Description |
|--------|----------|-------------|
| `baseQuery(callable)` | No | Set base query builder (eager loads, scopes) |
| `tabs(array)` | Yes | Define tabs with `countKey` and optional `scope` |
| `filters(array)` | Yes | Define filter callbacks keyed by query param name |
| `sorts(array)` | Yes | Define sortable columns mapped to DB columns |
| `range(array)` | No | Define date range filters |

### Pitfalls

- When a service has **no `baseQuery`**, simply omit the `->baseQuery()` call (e.g., DepartmentService). Do not pass a pass-through `fn ($q) => $q` — it's unnecessary.
- The `ListsRecords` interface **requires** `ListConfig` as return type. If you see ``: array`` in the signature, the interface was from an older PiaCore version — upgrade the contract or update the service.
- Docblock `@return array{...}` should be removed when migrating — the explicit return type `: ListConfig` is clearer and checked by the interface.
