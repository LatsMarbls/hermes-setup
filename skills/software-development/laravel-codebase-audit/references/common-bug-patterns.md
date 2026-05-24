# Common Bug Patterns Found During Laravel Audits

## 1. Model-Schema Drift

A column referenced throughout the codebase (models, services, controllers, tests) but missing from the migration.

**Symptoms:**
- Tests fail with `SQLSTATE[HY000]: General error: 1 table X has no column named Y`
- `$fillable` has fields not in the migration
- `$casts` references enums for columns that don't exist

**Example:**
```php
// app/Models/Attendance.php — has 'status' in $fillable
protected $fillable = ['employee_id', 'status', ...];

// But the migration never added a 'status' column:
Schema::create('attendances', function (Blueprint $table) {
    // ... no status column ...
    $table->timestamps();
});
```

**Fix:** Add the missing column to the migration. The column type should match the enum backing type (`int` for `: int` enums, `string` for `: string` enums).

```php
$table->integer('status')->nullable(); // for int-backed enums
// or
$table->string('status')->nullable();  // for string-backed enums
```

**Why it happens:** Developer added the column concept to the model/code first, then forgot to update the migration after testing against an existing database.

---

## 2. Mass Assignment via $fillable

Sensitive fields included in `$fillable` that should only be set through dedicated methods.

**Common offenders:**
- `'password'` — should NEVER be in `$fillable`. Use a dedicated `setPasswordAttribute()` or explicit `update()` call.
- `'role'`, `'is_admin'`, `'permissions'` — privilege escalation risk
- `'api_token'`, `'remember_token'` — should be managed by auth system

**Fix:** Remove the field from `$fillable` and use explicit assignment:

```php
// BAD
$employee->update(['password' => bcrypt($request->password)]);

// GOOD
$employee->password = bcrypt($request->password);
$employee->save();
```

---

## 3. Return Type Mismatch in Controllers

Controller methods annotated with a return type hint that doesn't match what the service actually returns.

**Symptoms:**
- Runtime error: `Return value must be of type X, Y returned`
- Only happens at specific code paths (service returns different types conditionally)
- Often only caught in tests because dev testing hits the "happy path"

**Common pattern:**
```php
// Controller declares Responsable
public function list(Request $request): Responsable
{
    return $this->service->list($request);
    // But service->list() returns JsonResponse on error paths
}
```

**Fix:** Use union types or remove the too-strict hint:
```php
public function list(Request $request): JsonResponse|Responsable
```

---

## 4. Test Assertions Drifting from Implementation

Tests written against an earlier version of error message formatting, then the service was refactored to change message format but tests weren't updated.

**Example:**
- Service originally prefixed all errors: `"Failed to record time in: You already have ..."`
- Refactored to return bare message for known error types: `"You already have ..."`
- Test still asserts the old prefixed format

**Bad:** `$response->assertJsonPath('error', 'Failed to record time in: You already have...')`
**Good:** `$response->assertJsonPath('error', 'You already have...')`

**Prevention:** When refactoring error messages, search for test assertions that reference the old format.

---

## 5. Financial Bracket Boundary Test Failures

Tests fail because the expected value calculation doesn't match the bracket logic at boundary points.

**Example — SSS brackets:**
```php
// Bracket: from=0, to=5000, contribution=200
// Bracket: from=5000, to=7500, contribution=350

// Code checks: $basicSalary < $row['to']
// For salary=5000: 5000 < 5000 is FALSE
// So salary=5000 matches the SECOND bracket (5000-7500), not the first
// Contribution = 350/2 = 175, not 200/2 = 100
```

**Fix:** Test with values clearly inside brackets, not at boundaries. If boundary behavior matters, document the expected boundary (inclusive lower, exclusive upper) clearly.

**Better test values:**
```php
$this->assertEquals(100.00, $this->service->calculateSSS(4500));  // clearly in 0-5000
$this->assertEquals(675.00, $this->service->calculateSSS(30000)); // clearly in 25000+
```

---

## 6. Pag-IBIG / PhilHealth Calculation Errors

Floating-point rounding and salary base cap cause unexpected values.

**Common issues:**
- `min($basicSalary, $maxSalaryBase)` — caps the base before applying rate
- Wrong test values because the cap was applied differently than expected
- `assertEquals` on floats without delta tolerance when rounding differs

**Fix:**
```php
// Use assertEqualsWithDelta for float monetary values
$this->assertEqualsWithDelta(5.0, $result, 0.01);

// Or cast to match how the code rounds:
$this->assertEquals(round(5.0, 2), $result);
```

---

## 7. CI Skips Lint

The CI pipeline runs `./vendor/bin/phpunit` directly instead of `composer test`, bypassing lint checks.

**Bad CI:**
```yaml
- name: Tests
  run: ./vendor/bin/phpunit
```

**Good CI:**
```yaml
- name: Run Lint Check
  run: composer lint:check

- name: Run Tests
  run: php artisan test
```

Also checks:
- `npm i` vs `npm ci` (prefer `ci` for deterministic in CI)
- Missing dependency caching
- Using `cp .env.example .env` without checking if env vars are documented

---

## 8. Phantom Method Calls (Non-Existent Scopes)

A method called on a query builder that doesn't exist as a local scope, global scope, or macro.

**Symptoms:**
- `BadMethodCallException` at runtime: "Call to undefined method ... search()"
- Test returns HTTP 500 with generic error message
- Only happens on specific code paths (the ones that call the phantom method)
- The method name looks like it should work (e.g. `->search()`) but was never registered

**Root cause:**
The method was cargo-culted from a different project, tutorial, or package that was never installed. Common culprits:
- `$query->search($term)` — Laravel Scout provides this via `Searchable` trait, but only if Scout is installed
- `$query->filter($filters)` — from spatie/laravel-query-builder or a custom macro
- `$query->autocomplete($term)` — from a search package

**Example:**
```php
// In AttendanceApiService::list()
$data = $query
    ->search($search)     // ← No scopeSearch, Scout not installed → 500 error
    ->orderByDesc('date')
    ->paginate($perPage);
```

**How to find it:**
```bash
# Search for scope methods in the codebase
grep -r "->search(" app/ | grep -v "::search" | grep -v "->searchable"
# Then verify: grep -r "scopeSearch\|Builder::macro('search'\|SearchConfig" .

# Better: just run the test and watch it fail
vendor/bin/phpunit --filter="test_that_calls_list"
# Check for "Call to undefined method" in the output
```

**Fix options (choose one):**

Option A — If search isn't needed, remove the call:
```php
$data = $query
    ->orderByDesc('date')
    ->paginate($perPage);
```

Option B — If the model uses a custom SearchConfig / Scout wrapper trait that lacks `scopeSearch`, add it to the trait. This keeps the call working and leverages the existing search infrastructure:

```php
// In the SearchConfig trait (Package/piacore/src/Search/SearchConfig.php)
public function scopeSearch(Builder $query, ?string $searchTerm = null): Builder
{
    if ($searchTerm === null || $searchTerm === '') {
        return $query;
    }

    // When Scout is installed and driver is 'scout', delegate to Scout
    $driver = app(SearchManager::class)->driver();
    if ($driver->getName() === 'scout') {
        return $driver->search($query, $searchTerm, static::class);
    }

    // LIKE fallback: search across $searchable columns
    $columns = SearchableField::normalize((new static)->searchableColumns());
    if (empty($columns)) return $query;

    $escapedTerm = '%'.str_replace(['\\', '%', '_'], ['\\\\', '\\%', '\\_'], $searchTerm).'%';

    return $query->where(function (Builder $q) use ($columns, $escapedTerm): void {
        foreach ($columns as $field) {
            $parsed = SearchableField::parse($field);
            if ($parsed['type'] === 'relation') {
                $q->orWhereHas($parsed['relation'], function ($rq) use ($parsed, $escapedTerm): void {
                    $rq->where($parsed['column'], 'LIKE', $escapedTerm);
                });
            } else {
                $q->orWhere($parsed['column'], 'LIKE', $escapedTerm);
            }
        }
    });
}
```

Remember: if this is a local package (`Package/piacore/`), you need to edit BOTH the source in `Package/` AND the installed copy in `vendor/` for the change to take effect immediately.

Option C — Implement it as a simple local scope on the model:
```php
public function scopeSearch($query, $term)
{
    if (empty($term)) return $query;
    return $query->where(function ($q) use ($term) {
        $q->where('date', 'LIKE', "%{$term}%")
          ->orWhere('status', 'LIKE', "%{$term}%");
    });
}
```

**How to choose:**
- Option A if the search param is never passed or the endpoint works fine without it
- Option B if the codebase has a custom search infrastructure (SearchConfig trait, SearchManager) that should handle it
- Option C if you need a quick, model-specific search without building infrastructure

**Why you need this pattern:** The phantom call is silent on the happy path (if search is null and the `scopeSearch` simply returns the query unchanged), but blows up if search has a non-null value. It's a landmine.

---

## 9. Response Envelope Mismatch

Different endpoints in the same API use different response structures, causing test assertions to fail intermittently.

**Symptoms:**
- `assertJsonPath('success', true)` fails with "null is not identical to true"
- Status code is 200 but the JSON doesn't match expected structure
- Endpoints that worked before the refactor broke

**Common pattern — two response builders:**
```php
// Builder A: Simple success/error pattern
trait BuildsApiResponses {
    protected function successResponse($data): JsonResponse {
        return response()->json(['success' => true, 'data' => $data]);
    }
    protected function errorResponse($msg, $code): JsonResponse {
        return response()->json(['error' => $msg, 'status' => $code], $code);
    }
    protected function buildResponse($data, $meta): Responsable {
        return new CollectionResponse(data: $data, meta: $meta);
    }
}

// CollectionResponse only adds 'data' and 'meta' — NO 'success' key!
class CollectionResponse implements Responsable {
    public function toResponse($request): JsonResponse {
        $data = ['data' => $this->data];
        if ($this->meta !== null) $data['meta'] = $this->meta;
        return new JsonResponse($data, ...);
    }
}
```

**Fix — check the response format before asserting:**
```php
// DON'T blindly assert:
$response->assertJsonPath('success', true);

// DO: check what format the endpoint actually uses
// Endpoints using buildResponse(): { "data": [...], "meta": {...} }
// Endpoints using successResponse(): { "success": true, "data": {...} }

// For CollectionResponse endpoints:
$response->assertOk();
$response->assertJsonCount(1, 'data');
$response->assertJsonPath('data.0.id', 1);

// For successResponse endpoints:
$response->assertOk();
$response->assertJsonPath('success', true);
$response->assertJsonPath('data.id', 1);
```

**Prevention — response envelope contract:** Define a single response envelope in the API and stick to it. If you must maintain two formats, document which endpoints use which.

---

## 10. Local Package Edit Drift

A local package exists in both `Package/<name>/` (source) and `vendor/<org>/<name>/` (installed copy). Edits applied to one copy don't affect the other, causing confusing "worked on my machine" behavior.

**Symptoms:**
- You fix a trait/class in `Package/piacore/` but tests still fail
- You edit the vendor copy and the fix works locally, but doesn't persist after `composer install`
- CI uses the installed version, which doesn't have your fix

**Why it happens:**
The project has a `repositories` entry in `composer.json` pointing to the local package, but during development you may need to test changes in vendor before they're committed to the package source. Or conversely, you edit the package source but forget that the autoloader uses the vendor copy.

**Fix — edit both copies during development:**

```bash
# 1. Edit the source (Package/)
# 2. Mirror changes to the installed copy (vendor/)
#    (or use symlink: `composer link` or make the repository path absolute)
# 3. Run tests to verify
vendor/bin/phpunit --filter="test_name"

# For permanent fix: ensure the package's composer.json autoload
# configuration is correct, then commit the source and either:
# - Run `composer update <package>` to pull latest
# - Or symlink: remove vendor/<org>/<name> and ln -s ../../../Package/<name>
```

**Prevention:**
- Use `composer config repositories.<name> path Package/<name>` for local development — this creates a symlink in vendor/ pointing to Package/, so edits in Package/ take effect immediately.
- Or set up a dev-time post-autoload-dump script that copies Package/ → vendor/.

---

## 11. Boilerplate Test Rot

A Laravel starter kit ships with boilerplate tests (auth, profile settings, password confirmation, etc.) that reference the default `User` model and its routes. When the project customizes auth to use a different model (e.g., `Employee` for API, `Admin` for panel), these tests break silently and are never updated.

**Symptoms:**
- `Route [register] not defined` — the starter kit tests expect `/register` route, but it was removed
- `Route [user-password.edit] not defined` — profile settings route doesn't exist
- `Route [two-factor.show] not defined` — 2FA settings route doesn't exist
- `Route [profile.destroy] not defined` — account deletion route doesn't exist
- Tests pass on fresh install, fail after auth customization
- Developers ignore them because "they always fail"

**Fix — quarantine or delete:**
The safest approach is to remove or skip these tests since they test functionality that no longer exists:

```bash
# Option A: Delete the boilerplate test directory
rm -rf tests/Feature/Auth/ tests/Feature/Settings/

# Option B: Mark as skipped with a clear reason
public function test_registration_screen_can_be_rendered(): void
{
    $this->markTestSkipped('Custom auth: registration uses Employee API, not web routes.');
}
```

**Why it's important:** CI runs ALL tests. If 11 tests are always red, developers learn to ignore red CI and will miss real failures.

---

## 12. CRUD Module Re-rooting (Moving Under Settings)

When moving a CRUD module from a standalone route prefix to nested under `/settings/`, several things must change in concert or the module breaks silently.

**Things to update (all are required):**

1. **Web routes** — Move the route group inside the `settings` prefix group. All route names gain a `settings.` prefix.
   ```php
   // Before: Route::prefix('kpis')->name('kpis.')
   // After:  Route::prefix('kpis')->name('kpis.') — inside settings group
   //         Result: full name = 'settings.kpis.index'
   ```

2. **Controller `$routeBase`** — Must include the full prefix chain for Wayfinder/action resolvers.
   ```php
   protected ?string $routeBase = 'settings.kpis';  // NOT just 'kpis'
   ```

3. **Controller `$viewBase`** — Vue page directory path must match the new location.
   ```php
   protected ?string $viewBase = 'Admin/Settings/Kpis';  // NOT 'Admin/Kpis'
   ```

4. **Vue page imports** — Wayfinder auto-generates routes under `@/routes/settings/kpis` after route name change.
   ```diff
   - import { index, create, store } from '@/routes/kpis';
   + import { index, create, store } from '@/routes/settings/kpis';
   ```

5. **Vue page layout** — Switches from `AppLayout` to `AdminSettingsLayout` to show the settings sub-navigation sidebar.
   ```diff
   - <AppLayout :breadcrumbs="breadcrumbs">
   + <AdminSettingsLayout :breadcrumbs="breadcrumbs">
   ```

6. **Sidebar navigation** — Remove from old section, add to settings layout's `settingsNavItems` array.
   ```diff
   - // Remove from Performance section in AppSidebar.vue
   - { title: 'KPIs', href: '/kpis', icon: ClipboardList, roles: [...] },
   + // Add to settings/Layout.vue
   + const settingsNavItems: NavItem[] = [
   +     { title: 'KPIs', href: '/settings/kpis', icon: ClipboardList, description: '...' },
   +     ...
   + ];
   ```

7. **Regenerate Wayfinder routes** — Run `php artisan wayfinder:generate` after changing route names so the TypeScript route imports resolve correctly.

   **Note:** `resources/js/routes` is typically gitignored (Wayfinder auto-generates it). After renaming routes, old import paths (`@/routes/kpis`) will 404 in the browser and new paths (`@/routes/settings/kpis`) won't exist in the file system until Wayfinder is regenerated. Regenerate immediately after changing route names, before testing in the browser.

---

## 13. Missing `use` Import for Related Models

A model defines a `BelongsTo` / `HasOne` / `HasMany` relationship that references another model class but forgets to add the corresponding `use` import at the top of the file.

**Symptoms:**
- Runtime error: `Class "App\Models\Admin" not found`
- The model referenced in the relationship is from a different namespace (e.g. `PiaCore\Models\Admin`, not `App\Models\Admin`)
- PHP falls back to assuming `App\Models\Admin` (current namespace) which doesn't exist
- Error happens at runtime when the relationship is accessed, not at parse time — can go unnoticed until someone visits the page

**Example:**
```php
// app/Models/Page.php — NO import for Admin
namespace App\Models;

use ...;  // ← missing: use PiaCore\Models\Admin;

class Page extends Model
{
    public function publishedBy(): BelongsTo
    {
        return $this->belongsTo(Admin::class, 'published_by');
        // PHP resolves this to App\Models\Admin, which doesn't exist!
    }
}
```

**Fix:** Add the correct use statement:
```php
use PiaCore\Models\Admin;
```

**Why it happens:** The developer wrote `Admin::class` assuming it would resolve relative to the current namespace (`App\Models`), but the Admin model lives in the PiaCore package (`PiaCore\Models\Admin`). IDEs may not flag this if the class name is common.

**How to find it:**
```bash
# Search BelongsTo/HasMany declarations with short class names
grep -rn "belongsTo.*::class\\|hasOne.*::class\\|hasMany.*::class\\|morphTo.*::class" app/Models/ \
    | grep -v "//" \
    | grep -v "^.*use "
# Then cross-reference each result against the file's use statements
```

**Prevention:** When writing relationship methods, always verify the referenced class has a proper `use` import. If the class is from a package, the fully qualified namespace won't match the model's namespace. PHP resolves unqualified class names relative to the current namespace — silent wrong resolution if the import is missing.

---

## 14. CMS: Free-Form Block Editor vs Config-Driven Templates

**The wrong approach:** Building a CMS where pages store arbitrary JSON arrays of blocks and the frontend dynamically resolves component types at runtime. This is fragile — the frontend can't reliably render unpredictable block structures, and the admin has too much freedom to create broken pages.

**The right approach:** Pages are **seeded from config**, not CRUD-created by admins. Each template in `config/cms.php` defines its own typed fields. The admin simply fills in values via a DynamicForm generated from the template's field definitions.

**Symptoms you're doing it wrong:**
- A `content` column storing JSON array of `{id, type, data}` objects
- The frontend has a `resolveBlock(type)` function that maps type strings to components
- Admins can create/delete pages freely (CRUD routes for pages)
- Template switching is allowed (user picks template when creating)
- The admin editor shows a drag-and-drop block interface

**Fix — restructure to config-driven:**

1. Define pages in `config/cms.php`:
```php
'pages' => [
    'about-us' => [
        'title' => 'About Us',
        'slug' => 'about-us',
        'template' => 'about',
        'status' => 1,
    ],
],
```

2. Define templates with fields:
```php
'templates' => [
    'about' => [
        'label' => 'About Us',
        'component' => 'Cms/Templates/About',
        'use_block_editor' => false,
        'fields' => [
            'hero_heading' => ['type' => 'text', 'label' => 'Hero Heading', 'required' => true],
            'hero_image' => ['type' => 'file', 'label' => 'Hero Image'],
            'body' => ['type' => 'textarea', 'label' => 'Body Content'],
        ],
    ],
],
```

3. Create `php artisan cms:sync` command that reads config and `updateOrCreate`s pages.

4. Remove CRUD routes: no `create`, `store`, `destroy`, `restore` — only `index`, `edit`, `update`.

5. Admin index shows a simple list (no "Create" button), admin edit uses Dual-Mode View/Edit pattern (see the Config-Driven CMS section in SKILL.md).

6. Each template has its own Vue component that renders its known fields.

---

## 15. Upload-Only File Fields (No URL Input)

**The wrong approach:** Showing a text input + upload button for image fields. Users get confused about whether to paste a URL or upload a file.

**Signal:** User says "image should also uploaded file instead of link bro what the hell"

**The fix:** File type fields should be upload-only. No URL text input. Implementation:

```vue
<!-- BAD: text input + upload button -->
<div class="flex gap-1.5">
    <Input v-model="value" placeholder="Image URL or upload" />
    <Button @click="upload">Upload</Button>
</div>

<!-- GOOD: upload-only -->
<button type="button" class="border-dashed w-full" @click="handleUpload">
    <Upload /> Click to upload image
</button>
<div v-if="value" class="flex items-center gap-2 rounded-md border p-2">
    <img :src="value" class="h-12 w-12 shrink-0 rounded object-cover" />
    <span class="text-xs text-muted-foreground">Image uploaded</span>
    <button @click="clearField" class="text-destructive"><Trash2 /></button>
</div>
```

**Key details:**
- Upload button is full-width dashed border, says "Click to upload image"
- While uploading: shows spinner + "Uploading..."
- After upload: thumbnail preview + "Image uploaded" label + remove (trash) button
- No URL input at all
- Applied to both standalone file fields and file fields inside repeaters

---

**For the PiaCore DataTablePanel/DataHeader/DataBadge/DataSelector patterns, see the separate reference file `references/pia-core-patterns.md`.**

---

## 17. Content Format Change Breaks Save (Three-Bug Sync Failure)

When changing how CMS content is stored — e.g., from block array `[{id, type, data}]` to key-value object `{field: value}` — three things must change in lockstep or the save silently breaks.

**Symptoms:**
- Form submits (200 response) but content doesn't persist or resets
- Fields silently revert to defaults on every save
- No error messages — validation quietly fails without feedback
- Or: validation errors for fields that are no longer in the form

**The three breakpoints:**

```
Frontend (DynamicForm.vue / form)
Content shape changes, form fields change
├─ Backend validation (FormRequest / Request::validate)
│  └── Bug #1: rules still validate old shape (content.*.id, content.*.type, content.*.data)
│      → Validator silently strips all content, passes empty validated data
│
├─ Service data extraction (extractModelData / update logic)
│  └── Bug #2: hardcoded defaults overwrite existing values for fields not in payload
│      → template='default', status=0, etc.
│
└── Controller route signature / form fields
   └── Bug #3: validation requires a field that was removed from the form
       → Form can't be submitted, validation always fails
```

**Root cause:** The frontend form format changed but the backend expectations weren't updated in all three places. Each place silently fails differently, making it look like nothing works.

**Fix checklist (use when changing content storage format):**

```
□ 1. FormRequest::rules() — update to match new content shape
    - If content changed from array to object, remove rules like:
      'content.*.id'   → DELETE
      'content.*.type' → DELETE
      'content.*.data' → DELETE
    - Keep root-level rules for the new shape:
      'content' => ['required', 'array'],     // key-value object
      'meta' => ['nullable', 'array'],

□ 2. FormRequest — remove required rules for fields removed from form
    - 'template' → remove required rule (set via config, not form)
    - 'status'   → remove required rule (set via publish/draft endpoints)

□ 3. Service extractModelData() — never hardcode defaults for update
    - Accept existing record as parameter:
      extractModelData(Record $record, array $form): array
    - Fall back to record values for missing fields:
      'template' => $record->template,
      'status'   => $record->status,
      'content'  => $form['content'] ?? $record->content,
      'meta'     => $form['meta'] ?? $record->meta,

□ 4. Controller — clean up removed methods and imports
    - Remove upload(), create(), store(), destroy(), restore() methods
    - Remove related use statements (Storage, UploadedFile, etc.)

□ 5. Routes — remove unused endpoints
    - POST /pages/upload  → DELETE
    - POST /pages         → DELETE (no more create)
    - DELETE /pages/{id}  → DELETE (no more destroy)
```

**Example — before (broken):**

```php
// Bug #1: validation still expects blocks
public function rules(): array
{
    return [
        'title' => ['required', 'string', 'max:255'],
        'slug' => ['required', 'string', 'max:255'],
        'template' => ['required', 'string'],            // Bug #3: removed from form
        'status' => ['sometimes', 'integer'],             // Bug #3: removed from form
        'content.*.id' => ['sometimes', 'string'],        // ← old block format
        'content.*.type' => ['sometimes', 'string'],      // ← old block format
        'content.*.data' => ['sometimes'],                // ← old block format
        'meta' => ['nullable', 'array'],
    ];
}

// Bug #2: extractModelData hardcodes defaults
protected function extractModelData(array $form): array
{
    return [
        'title' => $form['title'],
        'template' => 'default',  // ← overwrites every time!
        'status' => 0,            // ← sets to draft every time!
        'content' => $form['content'] ?? [],
    ];
}
```

**Example — after (fixed):**

```php
// Fixed: validate current content shape, relaxed template/status
public function rules(): array
{
    return [
        'title' => ['required', 'string', 'max:255'],
        'slug' => ['required', 'string', 'max:255'],
        'content' => ['required', 'array'],      // key-value object
        'meta' => ['nullable', 'array'],
    ];
}

// Fixed: preserves existing values, accepts record for fallback
protected function extractModelData(Page $page, array $form): array
{
    return [
        'title' => $form['title'],
        'slug' => $form['slug'],
        'template' => $page->template,    // ← preserve existing
        'status' => $page->status,        // ← preserve existing
        'content' => $form['content'],
        'meta' => $form['meta'] ?? $page->meta,
    ];
}
```

**Why it happens:** The developer updates the DynamicForm/BlockEditor Vue component (frontend) and the PageService/PageController (backend) independently, forgetting that the FormRequest validation is a middle layer that must also be updated. The three layers each validate differently, so the bug appears as "save doesn't work" with no clear error.

**Prevention:** When touching a CMS save flow, always audit all three layers:
1. FormRequest rules (what gets validated)
2. Service extractor/dto builder (what gets persisted)
3. Form fields (what actually gets sent)

Any change to the content shape in any one layer must be propagated to all three.

---

## 18. MySQL Sort Buffer Error on Activity Log Query

A Laravel app using Spatie Activitylog throws `SQLSTATE[HY001]: Memory allocation error: 1038 Out of sort memory` when viewing a record's activity logs.

**Symptom:**
```
SQLSTATE[HY001]: Memory allocation error: 1038 Out of sort memory,
consider increasing server sort buffer size
(Connection: mysql, ... SQL: select * from `activity_log`
where `subject_type` = App\Models\X and `subject_id` = N
order by `created_at` desc limit 15 offset 0)
```

**Root cause:** The query selects ALL columns (`select *`), including the large `properties` JSON field, and sorts by `created_at`. The existing morph index `(subject_type, subject_id)` handles the WHERE clause but MySQL still needs a full filesort of the result rows. When rows have large JSON content, the sort buffer overflows.

**The migration that creates the table** (from Spatie's package or the install step):

```php
Schema::create('activity_log', function (Blueprint $table) {
    $table->bigIncrements('id');
    $table->string('log_name')->nullable();
    $table->text('description');
    $table->nullableMorphs('subject', 'subject');  // index on (subject_type, subject_id)
    $table->nullableMorphs('causer', 'causer');    // index on (causer_type, causer_id)
    $table->json('properties')->nullable();         // ← large JSON column
    $table->timestamps();
    $table->index('log_name');
});
```

Note: `nullableMorphs('subject', 'subject')` creates an index named `subject` on `[subject_type, subject_id]` — this covers the WHERE condition but NOT the ORDER BY.

**Fix — Add a composite index that covers both WHERE and ORDER BY:**

```php
// New migration
use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::connection(config('activitylog.database_connection'))
            ->table(config('activitylog.table_name'), function (Blueprint $table) {
                $table->index(
                    ['subject_type', 'subject_id', 'created_at'],
                    'activity_log_subject_type_subject_id_created_at_index'
                );
            });
    }

    public function down(): void
    {
        Schema::connection(config('activitylog.database_connection'))
            ->table(config('activitylog.table_name'), function (Blueprint $table) {
                $table->dropIndex('activity_log_subject_type_subject_id_created_at_index');
            });
    }
};
```

The new index allows MySQL to resolve `WHERE ... AND ... ORDER BY created_at DESC` entirely from the index — no filesort needed, no sort buffer used.

**Alternative (less effective):** Increase MySQL's `sort_buffer_size`. This masks the problem rather than fixing it — the sort still happens in memory, just with a larger budget. Bad for large tables.

**Prevention:** When adding Spatie Activitylog to a project or creating any polymorphic log table, always add a composite index on `(subject_type, subject_id, created_at)` as a standard optimization. The stock migration only covers the WHERE clause.
