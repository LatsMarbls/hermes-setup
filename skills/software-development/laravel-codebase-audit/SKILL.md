---
name: laravel-codebase-audit
description: "Systematic audit and improvement of Laravel/PHP codebases — security, architecture, schema, testing, and CI review."
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [laravel, php, audit, security, codebase-review, testing]
    related_skills: [codebase-inspection, systematic-debugging, test-driven-development]
---

# Laravel Codebase Audit

## Overview

A systematic, layered review workflow for Laravel projects. Catches security issues, schema drift, bloated classes, missing test coverage, and CI pipeline gaps — in a reproducible order that prevents you from missing anything.

Use when the user asks to "analyze and improve" a Laravel codebase, "review the project for issues", "find security problems", or "help me clean up this Laravel app".

## Workflow: Five Layers

Always proceed in this order. Each layer feeds context into the next.

---

### Layer 1: Project Discovery

Get the lay of the land first.

```bash
# Use codegraph if installed for instant structure overview
codegraph init /path/to/project
codegraph index /path/to/project
codegraph status /path/to/project
codegraph files  # from project root
```

Also check:
- `composer.json` — Laravel version, packages, scripts
- `package.json` — frontend tooling, scripts
- `.env.example` — documented config vars
- `phpunit.xml` — test config, DB connection
- `README.md` — project purpose and setup

**Output:** Language breakdown, file count, key directories, framework version, and dependency list.

---

### Layer 2: Model Security & Schema Review

Models are the core — vulnerabilities here affect everything.

**Checklist (in order):**

1. **Mass assignment audit** — Check `$fillable` / `$guarded` on every model:
   - Remove `'password'` from `$fillable` — set passwords via dedicated methods only
   - Watch for sensitive fields in `$fillable`: `role`, `is_admin`, `permissions`, `api_token`
   - Prefer explicit `$fillable` (whitelist) over `$guarded = []` (blacklist)

2. **Cast completeness** — Every column that should be cast (enum, date, decimal, boolean, array) should have an entry in `$casts`:
   - Enum columns → `StatusEnum::class` cast
   - `password` → `'hashed'`
   - Monetary values → `'decimal:2'`
   - Date columns → `'date'` or `'datetime'`

3. **Hidden properties** — Check `$hidden` array for secrets: `password`, `remember_token`, `two_factor_secret`, `two_factor_recovery_codes`

4. **Relation declarations** — Verify `BelongsTo` / `HasMany` / `HasOne` relationships exist for every foreign key column

**Schema completeness check:**

For every model, compare what columns the migration creates vs what the model's `$fillable` and `$casts` expect:

```php
// If the model has 'status' in fillable but the migration
// doesn't have a 'status' column — that's a bug.
// The column was intended but never added to the schema.
```

**Common finds:**
- Missing columns that the code references but the migration never added
- `$fillable` entries that don't match any migration column
- Enums used in code but not cast in the model

---

### Layer 3: Architecture & Service Health

Check for classes that violate SRP (Single Responsibility Principle).

**Thresholds:**
- **> 300 lines** — worth investigating
- **> 500 lines** — almost certainly doing too much
- **> 800 lines** — must be decomposed (this is a hard finding)

**Extraction pattern for bloated services:**

When a service has too many responsibilities:

1. Identify cohesive clusters of methods (e.g., "contribution calculations", "attendance filtering", "holiday bonus logic")
2. Create a dedicated service class for each cluster
3. Inject the new service into the original class via constructor
4. Keep the public API of the original class unchanged at first
5. Delete the now-duplicated methods from the original class

```php
// Before: 860-line PayrollGenerationService with tax, SSS, PagIBig, PhilHealth inline
// After: PayrollGenerationService depends on PayrollContributionService

class PayrollGenerationService
{
    public function __construct(
        protected PayrollContributionService $contributions
    ) {}
}
```

**Route file health:**
- Are routes grouped logically? (admin, api, web)
- Consistent middleware usage? (auth guard, permissions)
- Consistent `->name()` and `->prefix()` patterns?

**Controller health:**
- Thin controllers (delegate to services) = good
- Fat controllers with inline business logic = bad
- Consistent return types? (avoid mixing `JsonResponse` and `Responsable` without union types)

---

### Layer 4: Test Coverage & CI

**Coverage gaps to flag:**
- Which modules have **no feature tests at all**?
- Financial/billing logic without tests = critical gap
- API endpoints without tests
- Auth flows without tests

**Testing financial calculations:**
- Extract calculations into a dedicated service (see Layer 3)
- Unit-test the service with exact expected values
- Use `assertEqualsWithDelta` for float comparisons (monetary rounding)
- Test bracket boundaries for tax/contribution tables

```php
// Good: test exact bracket math
public function test_it_calculates_tax_for_taxable_income(): void
{
    // Monthly taxable = 30000 * 2 = 60000 (semi-monthly)
    // Bracket: 33333 - 66667, base=1875, rate=0.20
    // Monthly: 1875 + (60000 - 33333) * 0.20 = 1875 + 5333.40 = 7208.40
    // Per period: 7208.40 / 2 = 3604.20
    $tax = $this->service->calculateTax(30000);
    $this->assertEquals(3604.20, $tax);
}

// For floats sensitive to rounding:
$this->assertEqualsWithDelta(5.0, $result, 0.01);
```

**CI pipeline review:**
- Does the CI run lint *before* tests? (Catches style issues fast)
- Does CI use `composer test` or raw `./vendor/bin/phpunit`? (Should use the script so lint runs too)
- Is there PHPStan / static analysis?
- Dependencies cached between runs? (speeds up CI by 60-80%)
- `npm ci` vs `npm i`? (prefer `ci` for deterministic installs in CI)

---

### Layer 5: Implement & Verify

**Priority order for fixes:**

1. **Critical security** — mass assignment, missing auth guards, exposed secrets
2. **Schema bugs** — missing columns that break at runtime
3. **Architecture debt** — bloated classes, missing service extraction
4. **Test coverage** — critical paths first (payroll, auth, financial)
5. **CI improvements** — lint gates, caching, script consistency

**Verification:**
```bash
# Run specific tests first
vendor/bin/phpunit --filter="test_name"

# Then full suite
vendor/bin/phpunit

# Then lint (if CI runs it)
composer lint:check
```

**Pitfalls**

1. **Don't assume the migration is correct** — always cross-reference migration columns against model `$fillable` and `$casts`. Missing columns are more common than you'd expect.
2. **Always run tests in-memory SQLite first** — it catches schema issues fast. Set `DB_CONNECTION=sqlite` and `DB_DATABASE=:memory:` in `phpunit.xml`.
3. **Monetary tests need exact expected values** — write out the math in comments above the assertion so future readers (and you) can verify it.
4. **Check .env.example** after adding new config keys — undocumented env vars rot quickly.
5. **Service extraction isn't just splitting files** — the new service must have a clear contract (public methods, single responsibility). A split that still requires callers to know internal details is just moving code around.
6. **PHPStan level 6 is a good starting point** for Laravel apps — level 9+ requires extensive generics annotations that may not match the PiaCore/Custom package patterns.
7. **"Phantom method calls" are a real pattern** — `$query->search($term)` with no `scopeSearch` or `Builder::macro` registered will throw `BadMethodCallException` at runtime. Fix options (choose one based on context):
   - **Remove the call** if the search param is never passed or the endpoint works fine without it.
   - **Add `scopeSearch` to the custom SearchConfig/Scout wrapper trait** if the codebase has a search infrastructure that's just missing the scope method. This is common with local packages like `Package/piacore/`. Edit both the `Package/` source and `vendor/` copy.
   - **Add a simple local scope** on the model if you need quick model-specific search without infrastructure.
   Don't just delete the call without checking whether search is a feature users rely on.
8. **Response envelope mismatch is common** — The `list()` endpoint may use `CollectionResponse` (output: `{'data': [...]}`) while other endpoints use `BuildsApiResponses` (output: `{'success': true, 'data': ...}`). Always inspect the endpoint's response format before asserting `assertJsonPath('success', true)`. Check the return type of the service method.
9. **When tests return 500, look at three things first** — (a) non-existent scope/method calls, (b) return type mismatches between declared and actual, (c) missing `$fillable` entries causing mass-assignment failures that silently dropped data.
10. **Local package edits must hit both copies** — When fixing a trait/class in a local package at `Package/<name>/`, the change also needs to be applied to `vendor/<org>/<name>/` to take effect immediately. Or set up a symlink: `rm -rf vendor/<org>/<name> && ln -s ../../../Package/<name> vendor/<org>/<name>`.
11. **CRUD module re-rooting under Settings** — Moving a module from standalone prefix to `/settings/{module}` requires 7 coordinated changes: route grouping, `$routeBase`, `$viewBase`, Vue page imports, Vue layout swap, sidebar nav, and Wayfinder regeneration. See `references/common-bug-patterns.md` bug #12 for the full checklist.
12. **HasNotificationRoutes trait** — When building a custom notification system alongside Laravel's built-in `Notifiable` trait, don't define a `notifications()` morphMany in your custom trait — Laravel's `Notifiable` already provides that relation pointing to `Illuminate\\Notifications\\DatabaseNotification`. Instead, create a lightweight trait with only `routeNotificationForMail()`, `routeNotificationForSms()`, and convenience methods like `unreadNotificationCount()`. Name it `HasNotificationRoutes` to signal it's a routing helper, not a replacement.
13. **Vite dynamic import failures — two most common causes:** When an Inertia page shows `Failed to fetch dynamically imported module` in the browser console:
   - **Broken import path** — A Vue file imports from a path that doesn't exist (e.g., `import X from '@/Http/Resources/...'` when the resource is actually in a local `./index.ts`). Fix: change to the correct local import path.
   - **Value import of type-only module** — `import { Option } from 'piacore/Interface/Selector'` when `Option` is only an `export interface` (no runtime value). Fix: change to `import type { Option }`. Vite tries to resolve the value at runtime and the module fails to load entirely.
   These errors cascade — if one module in the import tree fails, other unrelated modules may also show the same error because the chunk fails. Fix the broken import first, then clear Vite cache (`rm -rf node_modules/.vite` if needed).

14. **HasSeoMeta trait is only for public-facing models** — Only add `HasSeoMeta` to models that have public-facing pages (Page, Career). Private models like Application (job applications) should NOT get it — there's no SEO purpose and the `getSeoMeta()` fallback tries to read `$this->title` which doesn't exist on models like Application. If a model doesn't have a `title` or `description` column, the fallback returns empty strings.

15. **Modals over separate pages for 1-3 field CRUD** — For models with only a name and maybe one or two additional fields (Department, Position), use a Dialog modal on the Index page instead of Create/Edit pages. Pattern: `openCreateModal()` / `openEditModal()` functions toggle a Dialog, use `useForm` from Inertia, submit via `form.post(store().url)` for create or `form.patch(update({ id }).url)` for edit, and `closeModal()` on success. Remove the old Create.vue and Edit.vue files and redirect the controller's `create()` and `edit()` methods to `Redirect::route('{model}.index')`. This applies to any model where the form has ≤3 fields and doesn't need activity logs on the edit page.

16. **View mode label+value grid wrapping** — When fixing view mode display (replacing `<Label>` with `<p>` descriptor tags), always check whether the pairs are inside a `grid-cols-*` container. If they are, each label+value pair must be wrapped in its own `<div>` so the pair occupies one grid cell and the label stacks vertically above the value. Leaving label and value as direct grid children puts them in separate columns (side-by-side), which is wrong. This is the #1 mistake automated fixes make — always verify the wrapping after a view mode label fix.

17. **Publish/draft toggle belongs on Index, not Edit page** — For models with DRAFT/PUBLISHED status, the toggle (role="switch" button or customActions with Globe/Lock icons) should be on the Index page table, NOT inside the Edit page headerActions. The Edit page should only have Edit Information and optionally a Publish button as secondary action. The index toggle is more accessible and matches user expectations from the Pages module.

18. **Using native role="switch" over shadcn Switch in h() render functions** — When rendering a toggle switch inside a DataTable cell (which uses `h()` render functions), prefer a native `<button role="switch">` over the shadcn Switch component. The Switch component (backed by Reka UI) has controlled-component issues with `onUpdate:checked` in render functions — the `checked` prop doesn't reliably reflect re-rendered row data after Inertia visits. A native button with `role="switch"`, `aria-checked`, and `onClick` avoids these issues completely and always reflects the current row state.

## Common Improvement Patterns

### Config-Driven CMS (Not CRUD)

**Context:** The user corrected that free-form block editors with arbitrary JSON are too hard to maintain. The frontend can't reliably render unpredictable block structures. Solution: pages should be **seeded from config**, not created/deleted by admins.

**Architecture:**
```
config/cms.php defines:
├── pages[]         — Which pages exist (about-us, contact, etc.) + their template
├── globals[]       — Global content (footer, header) stored in same table with reserved slugs
└── templates[]     — Each template's typed fields + which Vue component renders it

php artisan cms:sync → seeds/updates pages in DB from config
Admin → edits field values (not structure)
Public → template reads its known fields and renders
```

**Key principle:** The config defines both THE STRUCTURE and THE EXISTENCE of pages. Admins fill values, they don't create/delete pages. This means:
- Routes have NO create/store/destroy/restore — only index, edit, update
- Admin index page shows a simple list (no "Create" button)
- Template fields use a DynamicForm generated from config
- Each template has its own Vue component that knows its own fields

**Config structure:**
```php
'pages' => [
    'about-us' => [
        'title' => 'About Us',
        'slug' => 'about-us',
        'template' => 'about',
        'status' => 1,
    ],
],
'templates' => [
    'about' => [
        'label' => 'About Us',
        'component' => 'Cms/Templates/About',
        'use_block_editor' => false,  // true = old free-form blocks
        'fields' => [
            'hero_heading' => ['type' => 'text', 'label' => 'Hero Heading', 'required' => true],
            'hero_image' => ['type' => 'file', 'label' => 'Hero Image', 'required' => true],
            'body' => ['type' => 'textarea', 'label' => 'Body Content'],
            'team' => [
                'type' => 'repeater',
                'label' => 'Team Members',
                'fields' => [
                    'name' => ['type' => 'text', 'label' => 'Name'],
                    'photo' => ['type' => 'file', 'label' => 'Photo'],
                ],
            ],
        ],
    ],
],
```

**The `cms:sync` command** (App\Console\Commands\SyncCmsPages) reads config('cms.pages') and config('cms.globals'), then updateOrCreates each page in the database. It builds default content from template field defaults (empty strings for text fields, empty arrays for repeaters). Safe to run repeatedly — only creates/updates, never deletes.

### Upload-Only File Fields in CMS Editors

**Context:** The user corrected that image fields in a block editor should be **upload-only** — no URL text input alternative. A text input + upload button combo is confusing and the user wants click-to-upload exclusively.

**Implementation pattern (BlockEditor.vue / DynamicForm.vue):**
- File `type` fields render as a full-width dashed-border button: "Click to upload image"
- While uploading: shows a spinner + "Uploading..." text
- After upload: shows a compact preview card with thumbnail, "Image uploaded" text, and a remove (trash) button
- NO text input for pasting URLs
- NO placeholder about URLs
- Removed entirely: the URL text field

```vue
<!-- GOOD — upload-only -->
<button @click="handleFileUpload(fieldKey)" class="border-dashed">
    <Upload /> Click to upload image
</button>
<div v-if="value" class="flex items-center gap-2 rounded-md border p-2">
    <img :src="value" class="h-12 w-12 rounded object-cover" />
    <span>Image uploaded</span>
    <button @click="clearField(fieldKey)"><Trash2 /></button>
</div>
```

This pattern applies to both standalone file fields and file fields inside repeaters.

### Config-Driven CMS

See `references/cms-architecture.md` for the full pattern. Key points:

- Pages are **seeded from config**, not CRUD-created by admins
- Each template defines typed fields (text, textarea, select, file, repeater)
- Route implications: no create/store/destroy — only index, edit, update, publish, draft, upload
- View mode uses `ViewFields.vue` (read-only field renderer), not public template components
- Edit mode uses `DynamicForm.vue` auto-generated from template config
- Publish/draft are separate POST endpoints, not a form field. The toggle should be on the **Index page** (as custom table actions with Globe/Lock icons), not inside the Edit page.
- Images are upload-only (no URL text inputs)

### Use the Project's Design System (shadcn-vue)

**Context:** User got frustrated when raw HTML elements were used instead of the project's shadcn-vue components. Every Vue 3 + Inertia project that has a `resources/js/components/ui/` directory with shadcn components expects you to use them.

**Always check `resources/js/components/ui/` first** for available components before writing any Vue template with raw elements.

**Common shadcn-vue import patterns:**
```vue
import { Badge } from '@/components/ui/badge';
import { Button } from '@/components/ui/button';
import { Input } from '@/components/ui/input';
import { Label } from '@/components/ui/label';
import {
    Select, SelectContent, SelectItem, SelectTrigger, SelectValue,
} from '@/components/ui/select';
```

**Rule:** If the ui component exists, USE IT. Raw `<button>`, `<input>`, `<select>`, `<label>`, `<span class="badge">` are last resorts only when no shadcn equivalent exists.

### Docs Must Lead With Purpose, Not Stack

**Context:** The user explicitly corrected that documentation should describe WHAT THE SYSTEM DOES from a business perspective, not what tech stack it uses. Opening a README with "Laravel 12 + Vue 3 + Inertia" is wrong if the user asked for what the project is.

**Pattern for opening paragraphs:**
- README: "HRIS is a complete HR management platform for Philippine companies that replaces spreadsheets with automated employee records, attendance, payroll, and performance reviews."
- cms.md: "Every company needs to publish content. Instead of maintaining a separate website, the CMS lets you create and manage pages directly within the HRIS."
- payroll.md: "Every pay period, someone has to calculate what each employee earns — and for Philippine companies, that means navigating SSS, Pag-IBIG, PhilHealth, and BIR tax tables. The payroll engine automates this entirely."

**Bad openers:** "This module uses ResourceController with ListAction..."
**Good openers:** A plain-language statement of what problem this solves for which users.

### Multi-Channel Notification System

When building a notification system for Laravel that supports SMS + email + database:

```
config/notifications.php          # Channel routing per notification class
BaseNotification                  # Abstract: toDatabase(), toMail(), toSms(), channels()
├── Channels/MailChannel          # Mail::raw() with HTML body
├── Channels/SmsChannel           # Log / Twilio / Vonage drivers
├── Channels/DatabaseChannel      # Custom notifications table
Notifier                          # Entry point: Notifier::to($user)->send(new X())
Concerns/HasNotificationRoutes    # Trait: routeNotificationForMail(), routeNotificationForSms()
```

Key design decisions:
- **Config-driven channel routing** — map each notification class to its channels in `config/notifications.php`
- **Each channel has a single `send()` method** — receives `BaseNotification` and the notifiable entity
- **Notification tracks delivery** — database channel records status (pending/sent/failed)
- **Separate type-to-action mapping** — type is the FQCN, used for config lookup and storage
- **Don't conflict with Laravel's built-in Notifiable trait** — use a lightweight `HasNotificationRoutes` trait instead of redefining the `notifications()` morphMany that Laravel's `Notifiable` already provides. Name it `HasNotificationRoutes` to signal it's purely a routing helper (routeNotificationForMail, routeNotificationForSms, unreadNotificationCount).

### Documentation Suite Structure

**CRITICAL: Always lead with business purpose, not code structure.**

This was a hard-earned correction from a real session. When a user asks you to "describe the system" or writes documentation, the #1 mistake is leading with tech stack ("Laravel 12 + Vue 3 + Inertia with 27 Eloquent models...") instead of purpose ("HR system for Philippine companies that automates payroll and attendance...").

**RULE: Every document's first paragraph must answer "what is this for?" — not "here's the stack."**

If you open a doc with file paths, package versions, or database columns, you're doing it wrong. The user will correct you. Start with the problem, the users, the outcomes. Technical details go in sections below.

Write each doc with its target reader in mind, and verify by checking: "would the first paragraph make sense to someone who doesn't know code?"

| Document | Primary Audience | First Paragraph Should Answer |
|----------|----------------|-------|
| README.md | Everyone (HR, managers, devs) | What problem does this system solve? Who uses it? |
| quickstart.md | Developers | What do I need to run this? |
| architecture.md | Developers | How is this system structured? |
| domain-model.md | Developers | What data does this system manage? |
| api.md | Employees + Devs | What can I do from my phone? |
| admin-panel.md | HR Admins + Devs | What can I achieve as an admin? |
| payroll.md | HR + Devs | How does payroll get calculated? (plain terms first) |
| notifications.md | Developers | How do notifications reach users? |
| search.md | Developers | How does search work? |
| testing.md | Developers | Why do these tests matter? (real stakes) |
| cms.md | Content Managers | What can I do with the CMS? |
| improvement-plan.md | Project Lead | What's been done and what's next? |

**Pattern for each doc:**
1. One-paragraph purpose statement (plain language, no code)
2. Who it's for
3. What they can do / achieve
4. Then technical details in sections below

**Bad opener:** "This module uses ResourceController with ListAction, StoreAction..."
**Good opener:** "Every company needs to publish content. Instead of maintaining a separate website, the CMS lets you create and manage pages directly within the HRIS."

Add `/docs` to `.gitignore` if docs are auto-generated and regenerated each session.
docs/
├── README.md               # Main hub, quick reference, enums
├── architecture.md          # Stack layers, auth guards, routes, frontend tree, packages
├── quickstart.md            # Setup, env vars, commands
├── domain-model.md          # ERD, models, relationships by domain
├── api.md                   # REST endpoint reference (method + URI + params + response shape)
├── admin-panel.md           # Admin modules, permissions, frontend conventions
├── payroll.md               # Financial computation flow, contribution tables, lifecycle
├── notifications.md         # Multi-channel notifier (SMS/Email/DB), channel routing
├── search.md                # scopeSearch, LIKE/Scout drivers, searchable columns
├── testing.md               # Test structure, factories, CI, code quality commands
├── cms.md                   # Config-driven CMS module (block types, templates, revision model)
├── improvement-plan.md      # Analysis, goals, completed/remaining work, architecture decisions
```

Add `/docs` to `.gitignore` if docs are auto-generated.

### CI Caching (GitHub Actions)

```yaml
- name: Get composer cache directory
  id: composer-cache
  run: echo "dir=$(composer config cache-files-dir)" >> $GITHUB_OUTPUT

- name: Cache composer dependencies
  uses: actions/cache@v4
  with:
    path: ${{ steps.composer-cache.outputs.dir }}
    key: ${{ runner.os }}-composer-${{ hashFiles('**/composer.lock') }}
    restore-keys: |
      ${{ runner.os }}-composer-

- name: Setup Node
  uses: actions/setup-node@v4
  with:
    cache: 'npm'
```

Use `npm ci` instead of `npm i` in CI for deterministic, reproducible installs.

### CRUD Module Re-rooting (Move Under Settings)

When a standalone CRUD module (e.g., KPIs) should live under `/settings/kpis/` instead of `/kpis/`:

**Route change** — Move the route group inside the existing settings prefix group. Route names keep their sub-name but get the `settings.` prefix (e.g., `kpis.index` → `settings.kpis.index`).

**Controller change** — Two properties must update:
```php
protected ?string $routeBase = 'settings.kpis';  // Full chain
protected ?string $viewBase = 'Admin/Settings/Kpis';  // Vue page dir
```

**Vue page changes** — Three things per page file:
1. Change route imports: `@/routes/kpis` → `@/routes/settings/kpis`
2. Change layout import: `AppLayout` → `AdminSettingsLayout`
3. Change layout wrapper in template: `<AppLayout>` → `<AdminSettingsLayout>`

**Sidebar changes** — Two places:
1. Remove from old section in `AppSidebar.vue`
2. Add to `settingsNavItems[]` in `layouts/admin/settings/Layout.vue`

**Regenerate Wayfinder:** `php artisan wayfinder:generate`

The full checklist with code examples is in `references/common-bug-patterns.md` bug #12.

## Reference Files

This skill ships with reference files under `references/`:

- **`references/audit-checklist.md`** — A compact, print-ready checklist for all five layers. Run through each item during an audit.
- **`references/common-bug-patterns.md`** — Thirteen specific bug patterns found during real audits, including missing `use` imports for package models, phantom `scopeSearch` calls, CMS config-driven architecture, and shadcn design system usage. Each has symptoms, example code, and the fix.
- **`references/pia-core-patterns.md`** — PiaCore frontend conventions for index/list and edit/show pages. Covers the exact import patterns, template structure, DataTablePanel usage, shadcn-vue component rules, header actions, tabs, filters, and form submission patterns used by the admin panel. **ALWAYS load this file when building or fixing admin pages** — deviating from these patterns will be corrected.

- **`references/cms-architecture.md`** — Config-driven CMS architecture: config structure, route implications, seeder command, view/edit mode patterns, upload-only file fields, template component patterns.
- **`references/seo-meta-architecture.md`** — Research-backed SEO meta fields (Google, Open Graph), polymorphic SeoMeta model with morphOne relationship, migration from JSON column, public API endpoint pattern for CMS pages, and Salary field Fixed/Range toggle pattern for Careers.

Cross-reference: `codebase-inspection` skill's `references/laravel-codebase-audit-patterns.md` has the same patterns organized under the codebase-inspection workflow (pygount → codegraph → systematic audit).
## See Also

- `systematic-debugging` — for debugging specific test failures found during audit
- `test-driven-development` — RED-GREEN-REFACTOR workflow for adding regression tests
- `codebase-inspection` — LOC metrics and language breakdown (good early-grokking tool)
