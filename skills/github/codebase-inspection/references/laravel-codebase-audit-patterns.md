# Laravel Codebase Audit Patterns

> Concrete anti-patterns and bugs discovered during a real Laravel + Vue 3 HRIS audit.  
> Add to this file as new patterns emerge.

## 1. Mass Assignment: `password` in `$fillable`

**Problem:** The `$fillable` array on an Authenticatable model included `'password'`, allowing any mass-assignment call (e.g., `Employee::create($request->all())`) to overwrite the password.

**Fix:**
```php
// BAD
protected $fillable = [
    'password',  // never put password in fillable
];

// GOOD
protected $fillable = [
    // all safe fields, no password
];
protected $casts = [
    'password' => 'hashed',  // cast is fine, keeps hashing on explicit sets
];
```
Password should only be set via explicit methods (`forceFill()`, dedicated auth flows), never mass-assignment.

## 2. Migration Column Missing Despite Code References

**Problem:** The `attendances` table migration created columns `employee_id`, `time_in`, `time_out`, `late_minutes`, `overtime_minutes`, `date` — but **not** `status`. Every controller, service, factory, and test referenced `$attendance->status` and `'status' => AttendanceStatus::PRESENT` in mass-creation. The column simply didn't exist in the schema.

**Root cause:** The migration was written first, then `status` was added to the model and code later, and no update migration was created.

**Detection:** Cross-reference every key in every `$fillable`/`$casts` array against the corresponding `Schema::create()` migration. If a column is in fillable/casts but missing from the migration, the code will crash when writing to that column.

**Fix:** Add the column to the original migration (for fresh installs) AND create a new migration (for existing databases). In test environments using `:memory:` SQLite, only the original migration matters — add it there.

```php
// In the create migration:
$table->integer('status')->nullable();

// OR a new migration:
Schema::table('attendances', function (Blueprint $table) {
    $table->integer('status')->nullable();
});
```

## 3. Return Type Mismatch Causing 500 Errors

**Problem:** A controller method declared `: Responsable` return type but the underlying service method could return `JsonResponse` (which does not implement `Responsable`).

```php
// BAD — JsonResponse is not Responsable
public function list(Request $request): Responsable
{
    return $this->service->list($request);  // returns JsonResponse sometimes
}
```

**Root cause:** The return type was too narrow. The service had two code paths — one returning `CollectionResponse` (Responsable) and another returning `JsonResponse` (error path).

**Fix:** Use a union type or remove the overly specific return type:
```php
public function list(Request $request): JsonResponse|\Illuminate\Contracts\Support\Responsable
```

**Prevention:** When a controller delegates to a service that has multiple return paths, check the service's return types. If they differ from the controller's type hint, the type hint is wrong.

## 4. Service Layer SRP Violation (The 700+ Line Service)

**Problem:** `PayrollGenerationService` was 860 lines handling: attendance retrieval, working-day calculations, holiday detection, overtime pay, late deductions, SSS, Pag-IBIG, PhilHealth, BIR tax, assumed-day projections, payroll approval/rejection, bonus saving. These are at least 4 distinct responsibilities.

**Fix pattern — Extract Service:**

```php
// 1. Create the extracted service
class PayrollContributionService
{
    public function calculateAll(float $basicSalary, float $grossPay, ...): array { ... }
    public function calculateTax(float $taxable): float { ... }
    public function calculateSSS(float $salary): float { ... }
    // ... Pag-IBIG, PhilHealth
}

// 2. Inject into parent
class PayrollGenerationService
{
    public function __construct(
        protected PayrollContributionService $contributions
    ) {}
}
```

**Reduction:** 860 → ~620 lines. All contribution logic moved to a testable standalone service.

**Benefits:** 
- Each service is testable in isolation
- ContributionService has no DB dependencies — pure math
- Changes to tax rates don't require touching payroll generation

## 5. CI Skips Quality Gates

**Problem:** CI ran `./vendor/bin/phpunit` directly, bypassing the `composer test` script which runs `lint:check` first.

```yaml
# BAD — skips lint
- name: Tests
  run: ./vendor/bin/phpunit

# GOOD — runs full quality gate
- name: Run Lint Check
  run: composer lint:check
- name: Run Tests
  run: php artisan test
```

## 6. Test Assertions Mismatching Actual Response

**Problem:** Tests asserted error messages with prefixes like `'Failed to record time in: You already have...'` but the actual service returned just `'You already have...'` for certain error types (the prefix logic only applied to 500-level errors, not 422-level).

**Fix:** Read the actual service code to determine the exact response format, then update the test assertion:

```php
// Service code path:
if (str_contains($message, 'already') || str_contains($message, 'No active')) {
    return $this->errorResponse($message, 422);  // bare message
}
return $this->errorResponse('Failed to record time in: '.$message, 500);  // prefixed

// Test assertion should match the actual format:
$response->assertJsonPath('error', 'You already have a time in record for today.');
// NOT:
$response->assertJsonPath('error', 'Failed to record time in: ...');
```

## 7. Static Analysis Configuration

Add PHPStan for catching type issues early:

```neon
# phpstan.neon (Level 6)
parameters:
    level: 6
    paths:
        - app
    excludePaths:
        - app/Providers
```

Consider adding a `composer script` entry for it:
```json
"scripts": {
    "analyse": "vendor/bin/phpstan analyse",
    "test": ["@lint:check", "@analyse", "@php artisan test"]
}
```

## 8. CMS Architecture: Config-Driven Pages Over Free-Form CRUD

**Problem:** Building a CMS where admins create/delete arbitrary pages with free-form blocks leads to unpredictable content structures the frontend can't reliably render, complex block editors that are hard to maintain, and no type safety on what content goes where.

**Better approach — Config-driven templates with typed fields:**

```
config/cms.php defines:
  pages:       Which pages exist (slug, template, status) — seeded from config, no CRUD
  templates:   What fields each template has — the source of truth for form generation
  globals:     Global content (footer, header) stored alongside pages

Database:      Pages table stores content as key-value pairs matching the template
Frontend:      DynamicForm generates inputs from template field definitions
               Template Vue components know exactly what fields to render
```

**Key design rules:**
- Pages are **seeded from config** (`php artisan cms:sync`), not created or deleted by admins
- Each template defines its own fields: `text`, `textarea`, `select`, `file`, `repeater`
- The admin editor is a **dynamic form** generated from the template's field definitions
- Preview mode renders the actual template component (About.vue, Location.vue) — WYSIWYG
- No free-form block JSON — structure is defined by the template, not by the user

**Sync command pattern:**
```php
// Artisan command: cms:sync
Page::withTrashed()->updateOrCreate(
    ['slug' => $definition['slug']],
    ['title' => $definition['title'], 'template' => $template, 'content' => $defaultContent]
);
```

**Routes should match:**
```php
// Seeded pages — no create/destroy/restore routes
Route::get('/pages', 'index');
Route::get('/pages/{page}/edit', 'edit');
Route::patch('/pages/{page}', 'update');
Route::post('/pages/upload', 'upload');  // file uploads only
```

## 9. Use the Project's Established Design System (shadcn-vue)

**Problem:** When working on a Laravel + Vue 3 project that already has shadcn-vue components installed, using raw HTML elements (`<input>`, `<select>`, `<button>`, `<label>`) instead of the project's shadcn components results in inconsistent styling, broken UX, and frustrated users.

**Check `resources/js/components/ui/` first** to see what shadcn components are available.

**Common set for Laravel/Inertia projects:**
```
alert, avatar, badge, breadcrumb, button, card, checkbox, collapsible,
dialog, dropdown-menu, input, input-otp, label, navigation-menu,
select, separator, sheet, sidebar, skeleton, spinner, table, tabs, tooltip
```

**Patterns:**

```vue
<!-- Instead of raw <button> -->
<Button variant="outline" size="sm">Click</Button>
<!-- Variants: default, destructive, outline, secondary, ghost, link -->
<!-- Sizes: default, sm, lg, icon -->

<!-- Instead of raw <input> -->
<Input v-model="field" />

<!-- Instead of raw <select>/<option> (uses Reka UI) -->
<Select v-model="value">
    <SelectTrigger><SelectValue placeholder="Pick one" /></SelectTrigger>
    <SelectContent>
        <SelectItem value="1">Option 1</SelectItem>
    </SelectContent>
</Select>

<!-- Instead of badge spans -->
<Badge :variant="status.variant">{{ status.label }}</Badge>
<!-- Variants: default, secondary, destructive, outline, plus badge-* variants -->

<!-- Instead of raw <label> -->
<Label for="field">Field Name</Label>
```

## 10. File Upload Fields: Upload-Only, No URL Inputs

**Problem:** Image fields in admin forms that show both a text input (for URL pasting) and an upload button confuse users. They expect upload-only behavior.

**Fix:** Remove the URL text input entirely. Show only:
- A dashed-border upload button ("Click to upload image")
- A loading spinner during upload
- A preview card after upload with thumbnail + remove button

**Standalone field pattern:**
```vue
<div class="flex flex-col gap-2">
    <button type="button" class="border-dashed ..." @click="openFilePicker">
        <Upload /> Click to upload image
    </button>
    <div v-if="value" class="flex ... border bg-muted/20 p-3">
        <img :src="value" class="h-16 w-16 rounded object-cover" />
        <span>Uploaded image</span>
        <button @click="value = ''"><Trash2 /></button>
    </div>
</div>
```

**Repeater item pattern (e.g., list items with images):**
Same concept but add `v-show="has_image === 'yes'"` to conditionally show the upload field based on a toggle select.

## 11. Phantom Method Call: `$query->search()` Without `scopeSearch`

**Problem:** Calling `$query->search($term)` on an Eloquent Builder requires a `scopeSearch` method on the model. When the model uses a custom SearchConfig/Scout wrapper trait that provides Scout-compatible methods but NOT `scopeSearch`, the call throws `BadMethodCallException` at runtime.

**Fix:** Add `scopeSearch` to the search trait. When Scout isn't installed, fall back to LIKE queries on `$searchable` columns:

```php
public function scopeSearch(Builder $query, ?string $searchTerm = null): Builder
{
    if ($searchTerm === null || $searchTerm === '') return $query;
    $columns = (new static)->searchableColumns();
    if (empty($columns)) return $query;
    $escaped = '%'.str_replace(['\\', '%', '_'], ['\\\\', '\\%', '\\_'], $searchTerm).'%';
    return $query->where(function (Builder $q) use ($columns, $escaped): void {
        foreach ($columns as $field) {
            $parsed = SearchableField::parse($field);
            if ($parsed['type'] === 'relation') {
                $q->orWhereHas($parsed['relation'], fn($rq) => $rq->where($parsed['column'], 'LIKE', $escaped));
            } else {
                $q->orWhere($parsed['column'], 'LIKE', $escaped);
            }
        }
    });
}
```

## 12. CRUD Module Re-Rooting Under Settings (Full Checklist)

When moving a standalone CRUD module (e.g., KPIs) under `/settings/`:

1. **Routes** — Move route group inside the existing settings prefix; sub-name stays the same but gets `settings.` prefix (`kpis.index` → `settings.kpis.index`)
2. **Controller** — Update `$routeBase` (`'kpis'` → `'settings.kpis'`) and `$viewBase` (`'Admin/Kpis'` → `'Admin/Settings/Kpis'`)
3. **Vue pages** — Move directory to `Admin/Settings/Kpis/`, update all `@/routes/kpis` → `@/routes/settings/kpis`
4. **Vue layout** — Change wrapper from `AppLayout` to `AdminSettingsLayout` (settings sidebar with sub-nav)
5. **Sidebar** — Remove from old section in `AppSidebar.vue`; add to settings layout's `settingsNavItems[]`
6. **Regenerate Wayfinder:** `php artisan wayfinder:generate`
