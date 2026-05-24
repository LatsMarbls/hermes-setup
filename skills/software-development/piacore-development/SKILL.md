---
name: piacore-development
category: software-development
description: Patterns, conventions, and workflows for developing PiaCore-based projects (HRIS, Piana Trader, etc.) — Laravel + Vue 3 + Inertia.
triggers:
  - import/export architecture
  - ImportRequest
  - exportOptions resource source
  - notification stub
  - databasechannel
  - rowrules rowmessages
  - row validation import
  - inertia v3 form
  - permission middleware
  - piacore resolve pages
  - shadcn components
  - auth admin model
  - hris project
  - piacore
  - crud page
  - inertia vue
  - migrate column
  - external api service
  - yahoo finance
  - yahoo finance api v5
  - alpha vantage
  - stock data
  - stock seeder
  - render deployment
  - deploy laravel
  - vite build error
  - frontend setup
  - piacore install
  - xlsx import
  - composer update
  - vcs repo
  - pacakge sync
  - vendor sync
  - migration conflict
  - inertia 3 form component
  - inertia v3 breaking
  - debug blank inertia page
  - windows dev environment
  - windows powershell php
  - config override gotchas
  - inertia props optional
  - withdefaults vue
  - xlsxwriter
---

# PiaCore HRIS Development

Class-level reference for building on the PiaCore CRUD framework. Covers the full stack: PHP enums → migrations → models → controllers → services → Inertia Vue pages.

**Reference files:**
- `references/render-deployment.md` — Deploy PiaCore projects to Render (free tier, PostgreSQL, cron jobs)
- `references/frontend-build-gotchas.md` — Vite build errors, Inertia v3.2.0 crash workaround, Windows case-insensitive duplicate chunks, pcntl/pail issues, resolve-pages.ts patching
- `references/package-migration-conflicts.md` — Migration name collisions when extracting features into the package, hasTable guards, local package dev sync
- `references/yahoo-finance-api.md` — Yahoo Finance API v5 integration (method mapping, error handling patterns, PH stock `.PS` suffix, rate limiting, Alpha Vantage secondary source)

**Reference files:**
- `references/frontend-build-gotchas.md` — Vite build errors, Inertia v3.2.0 crash workaround, Windows case-insensitive duplicate chunks, pcntl/pail issues, resolve-pages.ts patching
- `references/package-migration-conflicts.md` — Migration collision patterns when extracting features into PiaCore (hasTable guards, detection flow, composer vendor sync, VCS URL mismatch)
- `references/piacore-admin-permission-middleware.md` — Can-* middleware alias registration pattern for new PiaCore projects

**Guard:** Only apply PiaCore-specific patterns (ResourceController, Actions, Contracts) when the `latsmarbls/piacore` package is actually present in the project (check `composer.json` or `Package/piacore/` directory). Otherwise use vanilla Laravel patterns.

Before creating any file, always check for `AGENTS.md` in the target directory — it documents local conventions for folder structure, file naming, and coding standards that take precedence over general rules.

> **Import/Export reference:** `references/import-export-architecture.md` — ExportType, ManifestOptions/ExportOptions, XlsxWriter/XlsxReader, ImportJob, config/exports.php, rowRules()/rowMessages() pattern, and pitfall list.

## Conventions

### Folder & File Naming

| Layer | Pattern | Example |
|-------|---------|---------|
| Admin Controllers | `Admin/[Entity]/[Entity]Controller` | `Admin/Employee/EmployeeController.php` |
| Admin Services | `Admin/[Entity]/[Entity]Service` | `Admin/Employee/EmployeeService.php` |
| Admin Resources | `Admin/[Entity]/[Entity][Type]Resource` | `Admin/Employee/EmployeeIndexResource.php` |
| Admin Requests | `Admin/[Entity]/[Entity]Request` | `Admin/Employee/EmployeeRequest.php` |
| API v1 Controllers | `Api/V1/[Entity]/[Entity]Controller` | `Api/V1/Attendance/AttendanceController.php` |
| API v1 Services | `Api/V1/[Entity]/[Entity]ApiService` | `Api/V1/Attendance/AttendanceApiService.php` |
| API v1 Requests | `Api/V1/[Entity]/[Entity]Request` | `Api/V1/Auth/AuthRequest.php` |
| Enums | `Enums/Status/[Entity]Status` or `Enums/Type/[Entity]Type` | `Enums/Status/CareerStatus.php` |
| Manifests (admin-only) | `Manifests/[Entity]Manifest` (flat) | `Manifests/EmployeeManifest.php` |
| Exports (admin-only) | `Exports/[Entity]Export` (flat) | `Exports/EmployeeExport.php` |
| Imports (admin-only) | `Imports/[Entity]Import` (flat) | `Imports/EmployeeImport.php` |

Admin-only Import/Manifest/Export classes use flat `[Entity][Type]` naming without `Admin/` prefix — they can't be anything but admin, so the prefix is redundant.

### AGENTS.md First

Every directory that has an `AGENTS.md` file contains authoritative local conventions. Read it before adding or modifying files in that directory. This is not optional — the AGENTS.md defines class structure, method signatures, import styles, and other project-specific rules.

## PiaCore Commands

| Command | Description |
|---------|-------------|
| `php artisan piacore:install {--create-admin} {--force}` | Full PiaCore setup — publishes config, auth, Fortify, sets up frontend, runs migrations. `--create-admin` creates a super admin interactively. |
| `php artisan piacore:publish-agents {--admin} {--api} {--force}` | Publish AGENTS.md coding standard stubs into the host application. `--admin` = only admin stubs, `--api` = only API stubs. |
| `php artisan piacore:sync-cms` | Publish CMS config (if missing), sync pages from `config/cms.php` into the database. First run publishes `config/cms.php` + frontend assets. Idempotent. |
| `php artisan payroll:process {--action=generate\|disburse}` | Generate or disburse payrolls for active payout configurations. |
| `php artisan api:generate-key` | Generate a new API key for Sanctum employee authentication. |
| `php artisan piacore:sync-notification {--force}` | Publish notification stub templates from package into project. First run also publishes `config/notifications.php`. Idempotent. |

## KNOWLEDGE.md — MANDATORY Update Rule

The PiaCore package root (`Package/piacore/KNOWLEDGE.md`) is the canonical source of truth for all PiaCore patterns, contracts, actions, conventions, and commands. **Update it on EVERY PiaCore change** — new contracts, new actions, changed patterns, removed features. If the package changed and KNOWLEDGE.md didn't, the file is wrong. This is not optional.

## CMS Module

PiaCore ships with a CMS module (enabled by default via `config('piacore.cms.enabled', true)`). The module includes:

- **Models**: `PiaCore\Models\Page`, `PiaCore\Models\SeoMeta`, `PiaCore\Models\Concerns\HasSeoMeta`
- **Enums**: `PiaCore\Enums\Status\PageStatus` (DRAFT=0, PUBLISHED=1, ARCHIVED=2)
- **Admin Controller**: `PiaCore\Http\Controllers\Admin\PageController` — index, edit, update, publish, draft
- **API Controller**: `PiaCore\Http\Controllers\Api\V1\CmsPageController` — public page rendering
- **Services**: `PiaCore\Services\Admin\PageService`, `PiaCore\Services\Api\V1\CmsPageService`
- **Route files**: `routes/cms-admin.php` (admin CRUD), `routes/cms-api.php` (public page display)
- **Database migrations**: 2 clean migrations (guarded with `hasTable` checks for existing-install compatibility)
- **Frontend assets**: published via `vendor:publish --tag=piacore-cms-frontend`
- **`BuildsApiResponses` trait**: `PiaCore\Traits\BuildsApiResponses` — provides `successResponse()`, `errorResponse()`, `unauthorizedResponse()`

### Setup

```bash
# First run: publishes config/cms.php + frontend + syncs pages
php artisan piacore:sync-cms

# Subsequent runs: just syncs pages from config to DB
php artisan piacore:sync-cms
```

The `piacore:sync-cms` command is idempotent. On first run it publishes `config/cms.php` (with instructions and example page definitions) and the CMS Vue components. On every run it syncs page definitions from config into the `pages` table using `updateOrCreate` by slug.

### Config structure

Define pages in `config/cms.php`. Only `title`, `slug`, and `template` — status is NOT in config, model defaults to draft (0):

```php
'pages' => [
    'about-us' => [
        'title'    => 'About Us',
        'slug'     => 'about-us',
        'template' => 'default',
    ],
],
'globals' => [
    '_footer' => [
        'title'    => 'Footer',
        'slug'     => '_footer',
        'template' => 'footer',
    ],
],
```

Templates define fields and frontend rendering component. Form building docs are IN `config/cms.php` itself — field types (text, textarea, select, file, repeater), file `accept` MIME types, select options, and repeater sub-fields are all documented inline with examples. No free-form block editor — all templates use defined fields only.

### Select Field Options

Select options are **managed by the admin directly in the UI** as a simple add/remove list. The CMS config just defines the field type and label — no hardcoded options:

```php
'fields' => [
    'category' => [
        'type' => 'select',
        'label' => 'Category',
        // Options managed by admin in the admin panel — nothing in config
    ],
]
```

### File Field — MIME Type Restriction

Use `'accept'` to restrict which file types can be uploaded:

```php
'photo'    => ['type' => 'file', 'label' => 'Photo',    'accept' => 'image/*'],
'document' => ['type' => 'file', 'label' => 'Document', 'accept' => '.pdf,.doc,.docx'],
```

Common MIME types: `image/*`, `image/jpeg`, `image/png`, `image/gif`, `image/webp`, `application/pdf`, `text/plain`, `text/csv`, `video/mp4`, `audio/mpeg`.

### Repeater Field Purpose

Repeatable group of structured sub-fields. Use this for lists where each item has multiple fields (e.g. team members with name + photo, FAQ items with question + answer, timeline events with date + text). Each item is a mini-form, not just a single value.

```php
'fields' => [
    'faq' => [
        'type'   => 'repeater',
        'label'  => 'FAQ Items',
        'fields' => [
            'question' => ['type' => 'text',     'label' => 'Question', 'required' => true],
            'answer'   => ['type' => 'textarea',  'label' => 'Answer',   'required' => true],
        ],
    ],
]
```

### PageEditResource — Response Drives the Form

The `PageEditResource` includes the field definitions from `cms.php` template config directly in its response. The `fields` key contains the full field schema from the template's `fields` definition. The frontend `Edit.vue` reads `pageData.fields` and renders the form dynamically via `DynamicForm` — no separate `templateConfigs` prop needed for edit mode.

Response shape:
```json
{
  "id": 1,
  "title": "About Us",
  "content": {"hero_heading": "Our Story", "body": "..."},
  "fields": {
    "hero_heading": {"type": "text", "label": "Hero Heading", "required": true},
    "body": {"type": "textarea", "label": "Body Content", "required": true},
    "team": {
      "type": "repeater",
      "label": "Team Members",
      "fields": {
        "name": {"type": "text", "label": "Name", "required": true}
      }
    }
  },
  "template_label": "About Us",
  "meta": {...}
}
```

Frontend reads:
```ts
const fields = computed(() => (pageData.value?.fields ?? {}) as Record<string, any>);
```

### Pitfalls

- Old CMS migrations already ran — package migrations have `hasTable()` guards so they skip existing installs
- The project's original `app/Models/Page.php` etc. should be deleted after moving to PiaCore — the package provides them via `PiaCore\\Models\\Page`
- `Career` model that used `App\\Models\\Concerns\\HasSeoMeta` must be updated to `PiaCore\\Models\\Concerns\\HasSeoMeta`
- Admin page routes in `routes/web.php` must be removed — package loads from `routes/cms-admin.php`
- Public CMS page routes in `routes/api/v1.php` must be removed — package loads from `routes/cms-api.php`
- When migrating SeoMeta: `og_image` changed from a string URL to FK `og_image_id` referencing `uploaded_files` table. Update `getSeoMeta()` to use `$meta->ogImage?->preview()` instead of raw URL. Model `$fillable` uses `og_image_id`, not `og_image`.
- Composer update may time out on slow connections — manually copy files to vendor as fallback (`rsync -a Package/piacore/src/ vendor/latsmarbls/piacore/src/`)
- **`cp -r` skips autoload regeneration**: Manually copying files does NOT update `vendor/composer/autoload_files.php`. If you added new files to `autoload.files` in `composer.json`, the helpers won't be loaded at runtime. Fix: run `composer dump-autoload`, or fall back to `require_once` in the service provider's `register()` method.
- `laravel-pail` on Windows crashes `composer run dev` → remove pail from the dev script or use `npm run dev` directly
- **PiaCore install must run first** — running manual scaffolding before `piacore:install` leaves the project partially configured (the install's `if (! File::exists($path)) { return; }` guard skips steps for files that already exist)
- **`createInertiaApp` can reject silently** — if nothing else works (resolution correct, chunks exist, no stale artifacts), try manual initialization bypassing `createInertiaApp` (see section above)

---

## Config Helpers Load Order Pitfall

When you add a helper function (e.g. `stubParser()`) to `autoload.files` in `composer.json` AND reference it in a config file that gets loaded via `mergeConfigFrom()`, there's a timing issue:

```
ServiceProvider::register()
  ├── mergeConfigFrom()     ← parses config, calls stubParser()
  └── ...                   ← helpers.php hasn't been loaded yet!
  (Composer autoload.files happen BEFORE register() in theory,
   but cp -r / manual sync skips autoload regeneration)
```

**Symptoms**: `Call to undefined function stubParser()` when running `php artisan config:clear` or any command that reloads config.

**Fix — `require_once` in the service provider**:

```php
public function register(): void
{
    // MUST be before any mergeConfigFrom() that uses helpers
    require_once __DIR__.'/../Notifications/helpers.php';

    $this->mergeConfigFrom(__DIR__.'/../../config/notifications.php', 'notifications');
    // ...
}
```

This guarantees the function exists regardless of autoload state. Works with both `composer dump-autoload` and `cp -r` sync.

**Root cause**: When you manually copy files with `cp -r Package/piacore/ vendor/latsmarbls/piacore/`, Composer's generated `vendor/composer/autoload_files.php` doesn't include the new `helpers.php` entry. Running `composer dump-autoload` fixes it properly, but if Composer times out in the agent sandbox, `require_once` is the safe belt-and-suspenders approach.

---

## Notification System

PiaCore ships with a notification system: multi-channel delivery (database, mail, SMS), route-based config, smart tag templates, and a `piacore:sync-notification` command.

### Config

Route-based in `config/notifications.php`. Each notification is a "route":

```php
'routes' => [
    'import_completed' => [
        'label'    => 'Import Completed',
        'channels' => ['database', 'mail'],  // database, mail, sms
        'tags'     => ['success_count'],     // {{tag}} smart tags
        'stubs'    => ['database' => null, 'mail' => null], // null = package default
    ],
],
```

Available routes: `import_completed`, `import_failed`, `new_request_submitted`, `payroll_generated`, `payroll_failed`, `admin_reset_password`.

### Stub Template Design Split (`.stub` vs `.blade.php`)

Notification templates use a **content/design split**:

| Extension | Purpose | Editable by admin? | Example |
|-----------|---------|-------------------|---------|
| `.stub` | Editable **content** only — the message body with `{{tag}}` placeholders | ✅ Yes — admin edits the message text | `mail/payroll_generated.stub` |
| `.blade.php` | **Design/layout** — the HTML wrapper, styles, branding | ❌ No — managed in project code | `mail/layout.blade.php` |

**How it works:**
- `mail_template` in config points to a Blade view (e.g. `emails.notifications.layout`) that renders the full email design
- The `.stub` file content is injected as `{!! $content !!}` inside that layout
- `stubParser('mail/payroll_generated')` resolves the stub path automatically
- The `layout.blade.php` ships with the package as the default design; projects can override it by creating their own view at the `mail_template` path

**Config example:**
```php
'payroll_generated' => [
    'channels' => ['mail', 'database'],
    'tags'     => ['employee_name', 'payroll_period', 'net_pay'],
    'mail_template' => 'emails.notifications.layout',  // overrides default
    'stubs' => [
        'database' => stubParser('database/payroll_generated'),
        'mail'     => stubParser('mail/payroll_generated'),
    ],
],
```

Use `'mail_template' => null` (or omit it) to use the package's built-in `mail/layout.blade.php`.

### API

```php
Notifier::to($employee)->route('payroll_generated')->smartTags([...])->send();
Notifier::to(Admin::class)->route('import_completed')->smartTags([...])->send();
Notifier::notify($user, new PayrollGenerated($payroll)); // legacy
```

### Stubs & Fallbacks

Package stubs → `resources/views/vendor/piacore/notifications/` via `piacore:sync-notification`.
Channel fallbacks: database → `notifications` table, mail → `storage/logs/email/`, sms → `storage/logs/sms/`.

MailChannel checks for `$mailData['html']` first — if present, sends HTML via `Mail::send()->html()`. Falls back to `Mail::raw()` with `$mailData['body']` for plain text. Always set both `'body'` and `'html'` in `toMail()` return arrays for best display.

### Important: Smart tag rendering with arrays

`renderStub()` does `str_replace("{{tag}}", (string) $value, $stub)`. **Array values become the literal string "Array"** — there is no recursive or join rendering. If you need to pass structured data (row errors, multi-line content), pre-format it as a single string in the notification class before passing to `smartTags()`. The dedicated `ImportFailed` class demonstrates this: `toMail()` builds the error table HTML directly, bypassing stub rendering entirely.

### Dedicated notification classes

Use dedicated classes when you need structured data stored in the database or complex mail formatting. The route-based `Notify::to()->route()` approach is for simple text-only notifications.

**Conditional notifications (ImportCompleted vs ImportFailed)**: The handler's `notify()` method should check for errors and send the appropriate class — `ImportCompleted` when all rows are clean, `ImportFailed` when there are row errors. Don't always send `ImportCompleted`. `ImportFailed` accepts a `$source` param (`'validation'`, `'file'`, `'logic'`) that renders as a colored badge in the email body.

**HTML email support**: Both dedicated notification classes return `'html'` in their `toMail()` return array. `MailChannel` checks for `$mailData['html']` first and sends HTML via `Mail::send()->html()` with the layout template, falling back to `Mail::raw()` with plain text `body`.

### Project notifications

Extend `PiaCore\Notifications\BaseNotification`, implement `toDatabase()`.

Key files: `PiaCore\Notifications\{Notifier,BaseNotification,Channels\*,Concerns\*,Contracts\*}`.
Command: `PiaCore\\Commands\\Notifications\\SyncNotificationsCommand`.

## Notification Bell Integration

For adding a real-time-ish notification bell to the admin header (between search button and avatar dropdown), see `references/notification-bell-integration.md`. Pattern: `NotificationController` (JSON API with 3 endpoints) + `NotificationBell.vue` (polling Vue component) + Inertia shared unread count.

---

## Enum Conventions

```php
namespace App\Enums\Status;

use PiaCore\Concerns\HasOptions;
use PiaCore\Enums\Concerns\HasMeta;

enum CareerStatus: int
{
    use HasMeta;
    use HasOptions;

    case DRAFT = 0;
    case PUBLISHED = 1;

    protected static function metaMap(): array
    {
        return [
            self::DRAFT->value => [
                'label' => 'Draft',
                'variant' => 'badge-draft',
            ],
            self::PUBLISHED->value => [
                'label' => 'Published',
                'variant' => 'badge-active',
            ],
        ];
    }
}
```

**Available methods** (from traits): `::options()`, `::optionsForSelect()`, `->label()`, `->variant()`, `->badge()`, `->value`, `->name`.

**Validation in FormRequest:**
```php
'status' => ['required', 'integer', Rule::enum(CareerStatus::class)],
```

**Casting in Model:**
```php
protected $casts = [
    'status' => CareerStatus::class,
];
```

**Resource output:**
```php
'status' => $this->status?->badge(),
'status_value' => $this->status?->value,
```

## Migration Patterns

### Naming
```
YYYY_MM_DD_HHMMSS_create_{table}.php        # new table
YYYY_MM_DD_HHMMSS_add_{column}_to_{table}.php # add column
YYYY_MM_DD_HHMMSS_replace_{old}_with_{new}_in_{table}.php # replace
YYYY_MM_DD_HHMMSS_drop_{column}_from_{table}.php  # drop
YYYY_MM_DD_HHMMSS_rename_{table}_to_{new}.php  # rename
```

### Drop + add in same migration (separate Schema::table calls to avoid "column count" errors)
```php
Schema::table('careers', function (Blueprint $table) {
    $table->dropColumn('is_active');
});

Schema::table('careers', function (Blueprint $table) {
    $table->unsignedTinyInteger('status')->default(0)->after('salary');
});
```

### Polymorphic table
```php
Schema::create('seo_metas', function (Blueprint $table) {
    $table->id();
    $table->morphs('metaable');
    $table->string('meta_title')->nullable();
    // ...
    $table->unique(['metaable_id', 'metaable_type']);
});
```

### Rename table
```php
Schema::rename('old_name', 'new_name');
```

## Controller Conventions

### Admin CRUD — uses PiaCore ResourceController
```php
final class CareerController extends ResourceController
{
    protected string $modelClass = Career::class;
    protected ?string $serviceClass = CareerService::class;
    protected ?string $routeBase = 'careers';
    protected ?string $viewBase = 'Admin/Careers';
}
```

### PiaCore Namespace Reference — CORRECT Imports

The PiaCore package uses these exact namespaces. The `PiaCore\Controllers` path DOES NOT EXIST — it is always `PiaCore\Http\Controllers`:

| What | Wrong import (common error) | Correct import |
|------|---------------------------|----------------|
| Base Controller | `PiaCore\Controllers\Controller` | `PiaCore\Http\Controllers\Controller` |
| Resource Controller | `PiaCore\Controllers\ResourceController` | `PiaCore\Http\Controllers\ResourceController` |
| ListsRecords contract | `PiaCore\Contracts\ListsRecords` | `PiaCore\Contracts\CrudService\ListsRecords` |
| StoresRecords contract | `PiaCore\Contracts\StoresRecords` | `PiaCore\Contracts\CrudService\StoresRecords` |
| UpdatesRecords contract | `PiaCore\Contracts\UpdatesRecords` | `PiaCore\Contracts\CrudService\UpdatesRecords` |
| DeletesRecords contract | `PiaCore\Contracts\DeletesRecords` | `PiaCore\Contracts\CrudService\DeletesRecords` |

DeletesRecords signature: `public function delete(Model $record, Request $request): void` — NOT `destroy(Model $record, ?Request $request = null): bool`. The return type is `void`, method name is `delete`, and `$request` is required (not nullable).

**SILENT FALLBACK PITFALL**: If your service implements `DeletesRecords` but uses `destroy()` instead of `delete()`, PHP's interface conformance check fails silently at runtime — the service's `implements DeletesRecords` declaration passes (because the interface exists), but the class doesn't actually match. When `DeleteAction` calls `if ($options->service instanceof DeletesRecords)`, this returns `false`, and **the action falls through to its default delete logic (`performDelete`) without calling your service method at all**. No error, no warning, no log — your custom delete logic is silently dead code. Always verify the exact method signature from the interface.

Also correct: `Illuminate\Database\Eloquent\Relations\Relation` with plural "s" — NOT `Illuminate\Database\Eloquent\Relation`.

### PiaCore Vue Page Resolution — Case-Sensitivity Fix

**The problem**: PiaCore's `resolvePage` function matches keys in `./pages/{name}.vue` format, but on Windows the Laravel skeleton creates the directory as `Pages/` (uppercase P). Vite's glob produces keys like `./Pages/Auth/Login.vue`, but the resolver looks for `./pages/auth/Login.vue`. JavaScript's `in` operator is always case-sensitive, so every page lookup fails → `App` is null → blank page + `Cannot read properties of null (reading 'component')`.

**Three fix approaches, from simplest to most robust:**

#### Approach A: Key aliasing (legacy, simpler but fragile)

Add lowercase + `./pages/` aliases in `app.ts`:

```ts
const rawPages = import.meta.glob<DefineComponent>('./Pages/**/*.vue');
const appPages: Record<string, () => Promise<DefineComponent>> = {};
for (const [key, loader] of Object.entries(rawPages)) {
    appPages[key] = loader;                      // keep original
    appPages[key.toLowerCase()] = loader;        // all-lowercase alias
    const withPages = key.replace(/^\.\/Pages\//, './pages/');
    if (withPages !== key) appPages[withPages] = loader;
}
setAppPages(appPages);
```

Also patch `vendor/latsmarbls/piacore/resources/js/resolve-pages.ts` with case-insensitive fallback for both app pages (`appPagesLower` map) and package pages (`packageLowerMap`). This approach works when PiaCore's resolver is the primary resolver but needs the vendor patched, which gets overwritten on composer update.

#### Approach B: Custom resolver with PiaCore fallback ✅ (recommended)

**Bypass PiaCore's resolver entirely** for app pages, use it only as fallback:

```ts
import type { DefineComponent } from 'vue';
import { createApp, h } from 'vue';
import { createInertiaApp } from '@inertiajs/vue3';
import { resolvePage as piaCoreResolve, setAppPages } from 'piacore/resolve-pages';
import '../css/app.css';

// Load app pages and register them with PiaCore's resolver
const appPages = import.meta.glob<DefineComponent>('./Pages/**/*.vue');
setAppPages(appPages);

// Build a case-insensitive lookup index for app pages
// Catches the case mismatch between ./Pages/ (disk) and ./pages/ (PiaCore expected)
const appPageIndex: Record<string, () => Promise<DefineComponent>> = {};
for (const [key, loader] of Object.entries(appPages)) {
    // Extract page name from paths like:
    //   ./Pages/Admin/Dashboard/Index.vue   → Admin/Dashboard/Index
    //   ./Pages/Auth/Login.vue              → Auth/Login
    const match = key.match(/(?:^|[\\/])pages[\\/](.+)\.vue$/i);
    if (match) {
        appPageIndex[match[1].toLowerCase()] = loader as () => Promise<DefineComponent>;
    }
}

createInertiaApp({
    resolve: (name: string) => {
        // 1. Try our case-insensitive app page index first
        const appLoader = appPageIndex[name.toLowerCase()];
        if (appLoader) return appLoader();
        // 2. Fall back to PiaCore's resolver for its own pages
        //    (Auth/Login, Auth/ForgotPassword, Admin/Admins, etc.)
        return piaCoreResolve(name);
    },
    setup({ el, App, props, plugin }) {
        createApp({ render: () => h(App, props) }).use(plugin).mount(el);
    },
});
```

**How it works**:
- `import.meta.glob('./Pages/**/*.vue')` loads ALL app pages (the glob handles case-insensitive FS on Windows)
- Regex `/(?:^|[\\/])pages[\\/](.+)\.vue$/i` extracts just the page name from any path prefix (e.g. `Auth/Login` from `./Pages/Auth/Login.vue`)
- Stored in lowercase → `appPageIndex['auth/login']`
- On resolve: `name.toLowerCase()` lookup matches regardless of Inertia's casing
- Falls back to `piaCoreResolve(name)` for pages the app doesn't override

**Same fix in `ssr.ts`** — identically structured but using `createSSRApp` instead of `createApp`.

**MINIFIER PITFALL (Approach B)**: If you use a separate `pageIndex` object for aliases, Vite/Rolldown's minifier may inline the WRONG variable reference into the resolve closure — the compiled code ends up checking the original `appPages` (`bf[n]`) instead of the alias map (`xf[n]`). Since `./Pages/auth/Login.vue` (lowercase 'auth') doesn't match `./Pages/Auth/Login.vue` (uppercase 'A'), every lookup fails silently → blank page. **No console warning, no error message** — the app simply never renders.

**When to use which**:

| Approach | When | Tradeoff |
|----------|------|----------|
| **A** — key aliasing + vendor patch | Existing project using PiaCore resolver | Vendor patches overwritten on `composer update` |
| **B** — custom resolver + PiaCore fallback | New projects, works when minifier behaves | **Can silently break** due to minifier variable inlining |
| **C** — mutate appPages directly (below) | **Recommended** | No minifier risk, no PiaCore dep, simplest |

#### Approach C: Mutate appPages directly ✅ (most robust — survives minifier)

Bypass PiaCore's resolver entirely and avoid the separate-variable minifier bug:

```ts
import { createApp, h } from 'vue';
import { createInertiaApp } from '@inertiajs/vue3';
import '../css/app.css';

const appPages = /** @type {Record<string, () => Promise<any>>} */
    (import.meta.glob('./Pages/**/*.vue'));

// Add alias keys DIRECTLY to appPages — one variable, no minifier confusion.
for (const [key, loader] of Object.entries(appPages)) {
    appPages[key.toLowerCase()] = loader;
    appPages['/' + key.replace(/^\.\//, '')] = loader;
    appPages['/' + key.replace(/^\.\//, '').toLowerCase()] = loader;
    appPages['resources/js/' + key.replace(/^\.\//, '')] = loader;
    appPages['resources/js/' + key.replace(/^\.\//, '').toLowerCase()] = loader;
}

createInertiaApp({
    resolve: (name) => {
        const keys = [
            `./pages/${name}.vue`,
            `./Pages/${name}.vue`,
            `./pages/${name.toLowerCase()}.vue`,
            `./Pages/${name.toLowerCase()}.vue`,
            `/pages/${name}.vue`,
            `/Pages/${name}.vue`,
            `resources/js/pages/${name}.vue`,
            `resources/js/Pages/${name}.vue`,
        ];
        for (const k of keys) {
            const loader = appPages[k];
            if (loader) return loader();
        }
        throw new Error(`Page not found: ${name}`);
    },
    setup({ el, App, props, plugin }) {
        createApp({ render: () => h(App, props) })
            .use(plugin)
            .mount(el);
    },
});
```

Verification: after `npm run build`, check that the resolve function references the SAME variable as the alias loop:
```bash
grep -oP 'resolve:e=>{let t=\\[.{0,400}' public/build/assets/app-*.js
# Should show: for(let e of t){let t=yf[e];if(t)return t()}
# yf should be the same variable used in the alias-assignment loop above
```

### `createInertiaApp` init rejection → blank page (last-resort fix)

**Symptom**: Page is blank even after all resolution fixes. Browser console shows `Uncaught (in promise) TypeError: Cannot read properties of null (reading 'component')` at the `createInertiaApp` internal function. The `.catch()` on `createInertiaApp()` catches the error, proving the rejection comes from Inertia's async init BEFORE the `setup` callback is called. No `console.log` in `setup` ever fires. The `#app` div never gets rendered content.

**Root cause**: `createInertiaApp` internally calls `await Promise.all([resolveComponent(page.component), ...])`. If `resolveComponent` rejects (due to a stale dynamic-import chunk, circular dependency, or dependency 404), the `await` propagates the rejection. Inertia v2/v3 has a code path where this rejection is not handled — `App` remains null, and the error surfaces at `vf()` (the Inertia component) which tries to access `.component` on it.

**Fix — bypass `createInertiaApp` entirely**:

```ts
import { createApp, h } from 'vue';
import { router } from '@inertiajs/vue3';
import { resolvePage, setAppPages } from 'piacore/resolve-pages';
import type { DefineComponent } from 'vue';
import '../css/app.css';

const appPages = import.meta.glob<DefineComponent>('./pages/**/*.vue');
setAppPages(appPages);

const el = document.getElementById('app');
const page = JSON.parse(el.getAttribute('data-page'));

resolvePage(page.component)
    .then(component => {
        const app = createApp({
            render: () => h(component.default || component, page.props),
        });
        app.use(router);
        app.mount(el);
    })
    .catch(e => {
        el.innerHTML = '<pre>ERROR: ' + (e?.message || e) + '\n\n' + (e?.stack || '') + '</pre>';
    });
```

This:
1. Reads the initial page data directly from the DOM (`data-page` attribute)
2. Calls PiaCore's `resolvePage()` to get the component
3. Creates a Vue app with `h(component, page.props)` and mounts it
4. Uses Inertia's `router` as a Vue plugin (supports navigation, form handling)
5. Shows errors directly on the page if resolution fails

**Known limitation**: This bypass loses `createInertiaApp`'s title management, progress bar, and head update features. For production, add them manually or test if a newer Inertia version fixes the init bug.

**Diagnosis** — before reaching for this fix, confirm the rejection:
```ts
// Add .catch() to createInertiaApp to see if it's the init that's failing
createInertiaApp({ ... }).catch(e => {
    document.body.textContent = 'Init error: ' + e.message;
});
```
If the page shows "Init error: ...", the bug is in `createInertiaApp` itself — not in page resolution, chunk loading, or Vue components.

#### Verifying the fix in compiled output

After `npm run build`, check `public/build/assets/app-*.js`:

```bash
# Verify custom resolver is compiled (look for the regex and index)
grep -oP 'entries\(lg\).{0,300}' public/build/assets/app-*.js

# Should show something like:
# entries(lg){let n=e.match(/(?:^|[\\/])pages[\\/](.+)\\.vue$/i);n&&(ug[n[1].toLowerCase()]=t)}
# Rh({resolve:e=>{let t=ug[e.toLowerCase()];return t?t():cg(e)},...}}

# ug = appPageIndex, lg = rawPages glob, cg = piaCoreResolve
```

**TypeScript note**: `ReturnType<typeof import.meta.glob<DefineComponent>>[string]` fails as a type annotation — Rolldown gives `Expected '(' but found '.'`. Use `Record<string, () => Promise<DefineComponent>>` instead. TS lint errors for `import.meta.glob` and `'piacore/resolve-pages'` are pre-existing — they don't affect Vite bundling.

#### Vendor glob collision — duplicate page chunks on Windows

PiaCore's `resolve-pages.ts` has `import.meta.glob('./pages/**/*.vue')` (relative to the vendor file). On Windows case-insensitive NTFS, this glob ALSO matches the app's `Pages/` directory (uppercase P) because the filesystem treats `./pages/` and `./Pages/` as the same path. The result: **two entries for the same key** `./pages/Auth/Login.vue` — one from the vendor (PiaCore's built-in page) and one from the app (the override). Vite creates separate chunk files for each, each with different dependency hashes.

**Symptoms**: Blank page, `Uncaught (in promise) TypeError: Cannot read properties of null (reading 'component')`. The browser loads one Login chunk, which imports dependency chunks (button, input, AuthLayout, etc.) by stale hash names that no longer exist → 404s → dynamic import rejects → Inertia never mounts.

**Diagnosis**: Check for duplicate entries in the compiled output:
```bash
grep -oP '\\./pages/Auth/Login\\.vue' public/build/assets/app-*.js | sort | uniq -c
# Count >1 means duplicate keys exist
```

Check that all referenced dependency chunks exist:
```bash
grep -oP '\\./[a-zA-Z0-9_.-]+\\.js' public/build/assets/Login-*.js | sort -u
# Verify each file exists in public/build/assets/
```

**Fix**: Clean the build directory entirely and rebuild from scratch:
```bash
rm -rf public/build && npm run build
```
This forces Vite to regenerate ALL chunks with consistent content hashes. Repeated `npm run build` without cleaning accumulates orphaned chunks with mismatched hashes.

**Prevention**: Avoid overriding PiaCore's built-in pages unless strictly necessary. Each override creates duplicate glob entries. When you must override, always clean-build afterward.

#### Stale build artifact cleanup

Multiple `npm run build` calls without cleaning `public/build/` leaves orphaned chunk files from previous builds. New builds may reference old dependency chunk hashes that no longer exist (the old chunks were overwritten or renamed).

**Rule**: Always run `rm -rf public/build && npm run build` (or `del /s /q public\build && npm run build` on Windows) when:
- Duplicate Login/page chunks appear in the compiled output
- You've modified a page that PiaCore also provides (e.g., `Auth/Login.vue`)
- Dependency chunks referenced by Login/page files return 404s
- You see `Module not found` for `./AuthLayout-XXXX.js` or similar chunk imports

**Verification after clean-build**:
```bash
grep -oP 'Login-[a-zA-Z0-9]+\.js' public/build/assets/app-*.js | sort -u
# Should show only ONE Login chunk per page, not two
```

#### Stale `public/hot` file — blank page after Vite dev server crash

The Vite dev server creates `public/hot` containing the dev server URL (e.g. `http://[::1]:5175`). Laravel's `@vite()` directive checks for this file — if it exists, it injects Vite HMR script tags instead of the production build.

**Problem**: If the dev server crashes or is killed, `public/hot` persists. Laravel keeps pointing to the dead server, JS never loads, and the page is blank with no rendered content.

**Fix**: 
```bash
rm public/hot
```
Then `@vite()` falls back to `public/build/`. Add `public/hot` to `.gitignore` to prevent accidental commits.

**Verification**: The HTML should reference `build/assets/app-*.js` (production build), not `[::1]:5175/...` (Vite dev server).

### Custom action methods (toggle status, publish/draft)
```php
public function publish(Career $career): RedirectResponse
{
    $career->update(['status' => CareerStatus::PUBLISHED]);
    return Redirect::back()->with('success', 'Career published successfully.');
}
```

### API v1 controllers — placed under `App\\Http\\Controllers\\Api\\V1\\`
```php
namespace App\\Http\\Controllers\\Api\\V1;

use App\\Http\\Controllers\\Controller;
```

Reference in routes/api/v1.php — public routes use `->withoutMiddleware('valid.api.key')`:
```php
Route::prefix('pages')
    ->name('api.v1.pages.')
    ->withoutMiddleware('valid.api.key')
    ->controller(\\App\\Http\\Controllers\\Api\\V1\\CmsPageController::class)
    ->group(function (): void {
        Route::get('/{slug}', 'show')->name('show');
    });
```

## API v1 Service Pattern

Self-contained service classes for API v1 endpoints. Services live in `App\\Services\\Api\\V1\\` and are injected into thin controllers.

### Pattern

```php
namespace App\\Services\\Api\\V1;

use App\\Services\\Api\\V1\\Concerns\\BuildsApiResponses;
use App\\Models\\Concerns\\HasSeoMeta;

class CmsPageService
{
    use BuildsApiResponses;

    public function show(string $slug): JsonResponse
    {
        $page = Page::with('seoMeta')
            ->where('slug', $slug)
            ->where('status', PageStatus::PUBLISHED->value)
            ->first();

        if (!$page) {
            return $this->errorResponse('Page not found.', 404);
        }

        $template = $this->resolveTemplate($page->template);
        $footer = $this->resolveTemplate('_footer');

        return $this->successResponse([
            'page' => new PageShowResource($page),
            'meta' => $page->getSeoMeta(),
            'template' => $template,
            'footer' => $footer,
        ]);
    }

    private function resolveTemplate(?string $template): ?array
    {
        if (!$template) return null;
        $templates = config('cms.templates', []);
        return $templates[$template] ?? null;
    }
}
```

### Rules

1. **Thin controller** — one or two lines, delegates immediately to the service
2. **BuildsApiResponses trait** — provides `successResponse()`, `errorResponse()`, `paginatedResponse()` returning `JsonResponse`
3. **Self-contained** — service handles DB queries, template resolution, resource formatting, and response building
4. **Config-driven content** — templates read from `config/cms.php`, not the database (for non-CRUD display content like CMS pages)
5. **No inheritance** — services are plain classes, not extending anything. They're injected via constructor

### Thin controller

```php
namespace App\\Http\\Controllers\\Api\\V1;

class CmsPageController extends Controller
{
    public function __construct(
        private readonly CmsPageService $cmsPageService,
    ) {}

    public function show(string $slug): JsonResponse
    {
        return $this->cmsPageService->show($slug);
    }
}
```

### Route file organization

```php
// routes/api.php — only the middleware-protected group
Route::prefix('v1')
    ->middleware(['api', 'valid.api.key'])
    ->name('api.v1.')
    ->group(function (): void {
        require base_path('routes/api/v1.php');
    });

// routes/api/v1.php — all v1 routes, including public ones
// Public routes opt out of the auth middleware inline:
Route::prefix('pages')
    ->name('pages.')
    ->withoutMiddleware('valid.api.key')
    ->controller(CmsPageController::class)
    ->group(function (): void {
        Route::get('/{slug}', 'show')->name('show');
    });

// Authenticated routes inherit the middleware from api.php:
Route::middleware('auth:sanctum')
    ->name('auth.')
    ->group(function (): void {
        // ...
    });
```

This keeps all v1 routes in one file and makes the middleware exclusion explicit per group rather than having separate prefix blocks in api.php.

## PiaCore Frontend Setup & Build

### The .ts vs .js trap

`php artisan piacore:install` calls `configureFrontend()` which patches `vite.config.ts`, `resources/js/app.ts`, `resources/js/ssr.ts`, etc. **BUT** every one of these methods checks `if (! File::exists($path)) { return; }` — if your Laravel starter kit created `.js` files instead of `.ts`, the install command silently skips ALL frontend config with a green "DONE" for each step while actually doing nothing.

**Fix**: Create the `.ts` files manually before running piacore:install, or create them yourself after (faster). Minimum files needed:
- `vite.config.ts` — with Vue plugin, piacore plugin, `@` alias for `/resources/js`
- `resources/js/app.ts` — Inertia bootstrap with `resolvePage` + `setAppPages` from `piacore/resolve-pages`
- `resources/js/ssr.ts` — SSR bootstrap (mirror of app.ts)

### Required npm packages

```bash
npm install vue @inertiajs/vue3 lightweight-charts axios reka-ui
npm install -D @vitejs/plugin-vue typescript
```

`reka-ui` is required by PiaCore's DataBadge component. TypeScript is required by Vue compiler-sfc for resolving imported types in `<script setup lang="ts">`.

### Required app.blade.php

Create `resources/views/app.blade.php` — the root Inertia template. Without it, you get `View [app] not found`:

```html
<!DOCTYPE html>
<html lang="{{ str_replace('_', '-', app()->getLocale()) }}">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title inertia>{{ config('app.name', 'Piana Trader') }}</title>
    @vite('resources/js/app.ts')
    @inertiaHead
</head>
<body class="font-sans antialiased">
    @inertia
</body>
</html>
```

### Required HandleInertiaRequests middleware

Create `app/Http/Middleware/HandleInertiaRequests.php` that shares `auth.user`, `auth.role`, and `auth.permissions`. PiaCore's Vue components (sidebar, header, etc.) depend on these:

```php
public function share(Request $request): array
{
    return [
        ...parent::share($request),
        'auth' => [
            'user' => $request->user('admin') ? [
                'id' => $request->user('admin')->id,
                'name' => $request->user('admin')->name,
                'email' => $request->user('admin')->email,
            ] : null,
            'role' => $request->user('admin')?->role,
            'permissions' => $this->getPermissions($request),
        ],
    ];
}
```

Register it in `bootstrap/app.php`:
```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->web(append: [
        HandleInertiaRequests::class,
    ]);
})
```

### Required CSS setup

`resources/css/app.css` must use `@source` to include PiaCore's Vue files in Tailwind's scan:

```css
@import 'tailwindcss';
@source '../../vendor/latsmarbls/piacore/resources/js/**/*.{vue,js,ts}';
```

### Windows-specific pitfalls

#### `composer run dev` crashes — `pcntl` not available

The `composer.json` `dev` script runs `php artisan pail` which requires the `pcntl` PHP extension — **not available on Windows**. When pail fails, `concurrently --kill-others` kills ALL processes (including Vite), leaving a stale `public/hot` file that points to a dead dev server.

**Fix**: Remove `pail` from the dev script in `composer.json`:

```json
"dev": [
    "Composer\\Config::disableProcessTimeout",
    "npx concurrently -c \"#93c5fd,#c4b5fd,#fb7185,#fdba74\" \"php artisan serve\" \"php artisan queue:listen --tries=1 --timeout=0\" \"npm run dev\" --names=server,queue,vite --kill-others"
]
```

Or just run `npm run dev` directly instead of `composer run dev`.

#### Stale `public/hot` file after dev server crash

When Vite's dev server dies (or is killed), the `public/hot` file remains. Laravel's `@vite()` directive checks this file — if it exists, it injects Vite HMR script tags instead of the production build, pointing to a dead server. The page serves HTML with `<script src="http://[::1]:5175/...">` that never loads.

**Fix**: Delete the stale hot file:
```bash
rm public/hot
```
Add `public/hot` to `.gitignore` to prevent accidental commits. After deletion, `@vite()` falls back to the production build in `public/build/`. Verify with:
```bash
# Should show build/assets/app-*.js — NOT [::1]:5175/...
curl -s http://project.test/login | grep -o 'src="[^"]*"'
```

### UI component stubs

PiaCore's Vue pages import from `@/components/ui/*` (shadcn-vue style components) and `@/components/*`. These ARE NOT provided by the PiaCore package — they must exist in the project. The full list of imports PiaCore pages make:

**UI components** (each needs an `index.ts` + `.vue` stub):
- `@/components/ui/button` — Button
- `@/components/ui/input` — Input
- `@/components/ui/label` — Label
- `@/components/ui/card` — Card, CardContent, CardHeader, CardTitle, CardDescription, CardFooter
- `@/components/ui/checkbox` — Checkbox
- `@/components/ui/badge` — Badge
- `@/components/ui/spinner` — Spinner
- `@/components/ui/dialog` — Dialog, DialogContent, DialogHeader, DialogFooter, DialogTitle, DialogDescription
- `@/components/ui/dropdown-menu` — DropdownMenu, DropdownMenuTrigger, DropdownMenuContent, DropdownMenuItem, DropdownMenuSeparator
- `@/components/ui/select` — Select, SelectTrigger, SelectValue, SelectContent, SelectItem
- `@/components/ui/sidebar` — Sidebar, SidebarTrigger, SidebarContent, SidebarGroup, SidebarMenu, SidebarMenuItem, SidebarMenuButton
- `@/components/ui/avatar` — Avatar, AvatarImage, AvatarFallback
- `@/components/ui/separator` — Separator
- `@/components/ui/input-otp` — InputOTP, InputOTPGroup, InputOTPSlot

**App components** (each needs a minimal `.vue` file):
- `@/components/InputError.vue`
- `@/components/TextLink.vue`
- `@/components/Heading.vue`
- `@/components/AppearanceTabs.vue`
- `@/components/AppShell.vue`
- `@/components/AppContent.vue`
- `@/components/AppSidebar.vue`
- `@/components/AppSidebarHeader.vue`
- `@/components/NavUser.vue`

**Route stubs** — PiaCore's auth/profile/admin pages import route helpers:
- `@/routes/login.ts` — exports `store`
- `@/routes/password.ts` — exports `request`, `update`, `email`
- `@/routes/password/confirm.ts` — exports `store`
- `@/routes/verification.ts` — exports `send`
- `@/routes/reset-password.ts` — exports `reset`
- `@/routes/profile.ts` — exports `edit`, `update`, `appearance`, `password`, `changePassword`
- `@/routes/admins.ts` — exports `list`, `create`, `edit`, `index`, `resetPassword`, `store`
- `@/routes/settings.ts` — exports `appearance`
- `@/routes/two-factor/login.ts` — exports `store`
- `@/routes/index.ts` — exports `dashboard`, `login`, `logout`

**Layout files**:
- `@/layouts/AuthLayout.vue`
- `@/layouts/AppLayout.vue`

**Utility**:
- `@/lib/utils.ts` — exports `cn()` function

### Quick fix: Override PiaCore pages

Instead of creating all stubs, override specific PiaCore pages by creating matching paths in the project. PiaCore's `resolvePage()` checks project pages first. For example, a simple `resources/js/Pages/Auth/Login.vue` without shadcn-vue imports lets you skip creating all UI stubs, but the build will still fail if other PiaCore pages (Profile, Dashboard, Admins) are loaded by Vite's glob scan.

### Build error diagnosis

| Error | Cause | Fix |
|-------|-------|-----|
| `View [app] not found` | Missing `resources/views/app.blade.php` | Create root Inertia template |
| `Could not load /resources/js/components/ui/X` | Missing UI component at `@/components/ui/X` | Create stub or install shadcn-vue |
| `Could not load /resources/js/routes/X` | Missing route file at `@/routes/X` | Create stub exporting required names |
| `Failed to resolve import source "reka-ui"` | `reka-ui` not in `node_modules` | `npm install reka-ui` |
| `Failed to load TypeScript` | TypeScript not installed | `npm install -D typescript` |
| `MISSING_EXPORT "X" is not exported by "routes/Y.ts"` | Route stub exists but doesn't export `X` | Add the missing export |

### Stale `public/hot` file — blank page after dev server crash

See the **Stale `public/hot` file** section under *PiaCore Vue Page Resolution — Case-Sensitivity Fix* above. (Content is identical — this section keeps the pointer in one place.)

---

## New Project Bootstrap Flow

When starting a fresh Laravel + PiaCore project (not extending an existing one like HRIS):

### ⚠️ CRITICAL: Run `piacore:install` FIRST

Before ANY manual scaffolding, run PiaCore's install command. It properly configures auth guard, Fortify, bootstrap providers, middleware, web routes, settings routes, `vite.config.ts`, `app.ts`, `ssr.ts`, `tsconfig.json`, `app.css`, `app.blade.php`, `HandleInertiaRequests.php`, and cleans up stock Laravel files. Running it late causes conflicts — the install's `if (! File::exists($path)) { return; }` guard skips steps that were already manually created, leaving the project in a partially-configured state.

```bash
php artisan piacore:install --create-admin --force
```

- `--create-admin`: creates a super admin interactively (email/password)
- `--force`: overwrites existing config files (safe — the install only modifies files it knows about)

**If the install times out** on `composer dump-autoload` (Windows file I/O), run it manually after:
```bash
composer dump-autoload
php artisan package:discover
```

After install, verify:
- `resources/views/app.blade.php` exists (the Inertia root template)
- `resources/js/app.ts` uses `import.meta.glob('./pages/**/*.vue')` (lowercase `pages/`)
- `resources/css/app.css` has `@source` directive for PiaCore's Vue files
- `bootstrap/app.php` registers `HandleInertiaRequests` middleware
- Login page at `/login` renders (no blank page)

### Step 1: Install core deps
```bash
composer require latsmarbls/piacore scheb/yahoo-finance-api
npm install vue @inertiajs/vue3 lightweight-charts axios
```

### Step 2: Publish PiaCore config + auth
```bash
php artisan vendor:publish --provider="PiaCore\Providers\PiaCoreServiceProvider"
```
This creates `config/piacore.php`, `config/piapermission.php`, `config/auth.php`, `config/fortify.php`.

### Step 3: Create local Admin model
PiaCore provides `PiaCore\Models\Admin`. Create a local model so `Admin::class` references work everywhere:

```php
<?php
namespace App\Models;
use PiaCore\Models\Admin as PiaCoreAdmin;
class Admin extends PiaCoreAdmin {}
```

### Step 4: Create AdminRole enum
PiaCore's config references `App\Enums\AdminRole`. Create it:

```php
<?php
namespace App\Enums;
use PiaCore\Concerns\HasOptions;
use PiaCore\Enums\Concerns\HasMeta;

enum AdminRole: string
{
    use HasMeta, HasOptions;
    case SUPER_ADMIN = 'super_admin';
    case TRADER = 'trader';
    // metaMap() with label + variant per case
}
```

### Step 5: Register admin routes in bootstrap/app.php

**PITFALL**: Laravel 11+ uses `bootstrap/app.php` for routing — you MUST add your admin routes file there. PiaCore loads its own routes via the service provider, but your custom routes need explicit registration.

```php
// bootstrap/app.php
return Application::configure(basePath: dirname(__DIR__))
    ->withRouting(
        web: __DIR__.'/../routes/web.php',
        commands: __DIR__.'/../routes/console.php',
    )
    ->withRouting(  // ← second block for admin routes
        web: __DIR__.'/../routes/admin.php',
    )
    ->withMiddleware(function (Middleware $middleware): void {
        // Register PiaCore middleware aliases if needed
    })
    ->withExceptions(...)->create();
```

### Step 6: Admin routes file pattern

Use the same middleware structure PiaCore uses (`$dashboardMiddleware` blends `['web']` with `auth:admin`):

```php
<?php
use Illuminate\Support\Facades\Route;

$dashboardMiddleware = array_values(array_unique(array_merge(
    ['web'],
    (array) config('piacore.admin_ui.dashboard_middleware', ['auth:admin']),
)));

Route::middleware($dashboardMiddleware)
    ->group(function (): void {
        Route::prefix('my-resource')
            ->name('my-resource.')
            ->controller(MyController::class)
            ->group(function (): void {
                Route::get('/', 'index')->middleware('can-list-my-resource')->name('index');
                Route::post('/', 'store')->middleware('can-create-my-resource')->name('store');
                Route::get('/{id}', 'show')->middleware('can-view-my-resource')->name('show');
            });
    });
```

### Step 7: Build order

Follow this sequence for each feature module:
1. **Migrations** — create table(s) with proper indices, unique constraints
2. **Models** — fillable, casts, relationships (belongsTo, hasMany)
3. **Enums** — with HasMeta + HasOptions for badges/selects
4. **Config** — `config/stock.php` style, plus permissions in `config/piapermission.php`
5. **Services** — implement PiaCore contracts (ListsRecords, StoresRecords, etc.)
6. **Controllers** — ResourceController for CRUD, plain Controller for custom actions
7. **Routes** — admin.php with permission middleware
8. **Vue pages** — resources/js/Pages/Admin/

### Step 8: Run migrations
```bash
php artisan migrate
```

### Step 9: Add scheduling (Laravel 13+)
In Laravel 13, schedules go in `routes/console.php` (no Kernel class):

```php
<?php
use Illuminate\Support\Facades\Schedule;

Schedule::command('app:my-command')->dailyAt('08:00')->timezone('Asia/Manila');
Schedule::command('app:check-something')->everyFiveMinutes();
Schedule::command('app:refresh-data')->hourly();
Schedule::command('app:cleanup')->daily();
```

Register commands via `php artisan make:command` or create them manually in `app/Console/Commands/`.

### Step 10: Notification model with UUIDs
When creating a `notifications` table with UUID primary keys, the model needs `HasUuids` trait:

```php
use Illuminate\Database\Eloquent\Concerns\HasUuids;
use Illuminate\Database\Eloquent\Model;

class Notification extends Model
{
    use HasUuids;

    public $incrementing = false;
    protected $keyType = 'string';
}
```

The `HasUuids` trait auto-generates UUIDs on create. The migration should use `$table->uuid('id')->primary()`.

### Step 11: PiaPermission config
The `config/piapermission.php` file uses `AdminRole` enum from the app. Add permission entries for each resource:

```php
'can-list-resource' => ['label' => 'List Resource', 'roles' => [AdminRole::SUPER_ADMIN, AdminRole::TRADER]],
'can-create-resource' => ['label' => 'Create Resource', 'roles' => [AdminRole::SUPER_ADMIN, AdminRole::TRADER]],
'can-update-resource' => ['label' => 'Update Resource', 'roles' => [AdminRole::SUPER_ADMIN, AdminRole::TRADER]],
'can-delete-resource' => ['label' => 'Delete Resource', 'roles' => [AdminRole::SUPER_ADMIN]],
```

Use these permissions as middleware on routes: `->middleware('can-list-resource')`.

### Step 12: Build order for each feature module
Follow this sequence for each feature module:
1. **Config** — stock.php style config, plus permissions in piapermission.php
2. **Migrations** — create table(s) with proper indices, unique constraints
3. **Models** — fillable, casts, relationships (belongsTo, hasMany)
4. **Enums** — with HasMeta + HasOptions for badges/selects
5. **Services** — implement PiaCore contracts (ListsRecords, StoresRecords, etc.)
6. **Controllers** — ResourceController for CRUD, plain Controller for custom actions
7. **Routes** — admin.php with permission middleware
8. **Vue pages** — resources/js/Pages/Admin/...

See `references/windows-herd-php-setup.md` for Windows/Herd PHP binary path, case-insensitive filesystem quirks, and npm dev workflow.
See `references/external-api-service-integration.md` for Yahoo Finance and Alpha Vantage API integration details.
See `references/inertia-vite-page-resolution-debugging.md` for blank-page diagnosis steps, compiled code verification, and the stale `public/hot` + minifier variable inlining fixes documented in this session.

## Admin Routes — `routes/admin.php`

For PiaCore admin features, use a dedicated `routes/admin.php` file with this middleware structure instead of mixing admin routes into `routes/web.php`:

```php
<?php
use Illuminate\Support\Facades\Route;

$dashboardMiddleware = array_values(array_unique(array_merge(
    ['web'],
    (array) config('piacore.admin_ui.dashboard_middleware', ['auth:admin']),
)));

Route::middleware($dashboardMiddleware)
    ->group(function (): void {
        // All admin routes here
        Route::prefix('my-resource')
            ->name('my-resource.')
            ->controller(MyController::class)
            ->group(function (): void {
                Route::get('/', 'index')->middleware('can-list-my-resource')->name('index');
                Route::post('/', 'store')->middleware('can-create-my-resource')->name('store');
                Route::get('/{id}', 'show')->middleware('can-view-my-resource')->name('show');
            });
    });
```

Register in `bootstrap/app.php`:

```php
->withRouting(
    web: __DIR__.'/../routes/web.php',
    commands: __DIR__.'/../routes/console.php',
)
->withRouting(
    web: __DIR__.'/../routes/admin.php',
)
```

## Internal JSON API Routes

For auto-refresh widgets and cron-triggered endpoints, add a JSON API prefix inside the admin route group:

```php
Route::prefix('api')->group(function (): void {
    Route::get('/dashboard/widgets', [DashboardController::class, 'widgets']);
    Route::get('/notifications/unread-count', [NotificationController::class, 'unreadCount']);
});
```

These stay under the `auth:admin` middleware so they don't need separate auth handling.


## External API Service Pattern (Non-CRUD)

Not all services implement PiaCore contracts. For external API wrappers (Yahoo Finance, Alpha Vantage, etc.), use this pattern:

### Structure
```php
<?php
namespace App\Services;

use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Http;

class ExternalApiService
{
    private ApiClient $client;

    public function __construct()
    {
        $this->client = ApiClientFactory::createApiClient(
            retries: config('stock.data_sources.my_source.retries', 3),
            retryDelay: config('stock.data_sources.my_source.retry_delay', 1000),
        );
    }
}
```

### Cache strategy
Every external call gets a cache key + TTL. Never call the API without caching:

```php
public function getQuote(string $symbol): ?array
{
    $cacheKey = 'api_quote_' . $symbol;
    return Cache::remember($cacheKey, now()->addMinutes(5), function () use ($symbol) {
        try {
            $response = $this->client->getQuote($symbol);
            if (!$response) return null;
            return [
                'price' => $response->getRegularMarketPrice(),
                'change' => $response->getRegularMarketChange(),
                // ...
            ];
        } catch (\Exception $e) {
            return null;
        }
    });
}
```

### Pitfalls
- **Always try/catch external calls** — APIs go down, rate limits hit, timeouts happen. Return null gracefully.
- **PH stocks use `.PS` suffix** — e.g. `JFC.PS` for Jollibee on Yahoo Finance. Strip/append based on `stock.market`.
- **Alpha Vantage free tier**: 5 calls/min, 500 calls/day. Cache aggressively (1h+ TTL for indicators).
- **Config-driven credentials** — keep API keys in `config/stock.php` reading from `.env`:
  ```php
  'api_key' => env('ALPHA_VANTAGE_API_KEY', ''),
  ```

See `references/cms-migration-guide.md` for the full step-by-step of moving the CMS module from project to package (files created, deleted, SeoMeta FK change, ServiceProvider updates, pitfalls).
See `references/external-api-service-integration.md` for full API docs (Yahoo Finance fields, Alpha Vantage functions, cache TTL table).
See `references/admin-auth-permissions.md` for admin auth config, role seeding, permission middleware pattern, and shadcn frontend conventions.

---

## Service Patterns

### Implement contracts for CRUD operations
```php
use PiaCore\Contracts\CrudService\ListsRecords;
use PiaCore\Contracts\CrudService\StoresRecords;
use PiaCore\Contracts\CrudService\UpdatesRecords;

class CareerService implements ListsRecords, StoresRecords, UpdatesRecords
```

**`list()` returns:** `baseQuery`, `tabs`, `filters`, `sorts`, `range`

**`store()` / `update()`:** Extract model data via `extractModelData()`, then call `syncSeoMeta($record, $payload)` for relationship saves.

**`delete()` — DeletesRecords interface:**
```php
public function delete(Model $record, Request $request): void
{
    $record->delete();
}
```
Note: method name is `delete` (not `destroy`), parameter `$request` is required (not nullable), return type is `void` (not `bool`).

### Pitfall: Service must not lose fields
When adding fields to `extractModelData()`, include them explicitly:
```php
protected function extractModelData(Model $record, array $data): array
{
    return [
        'position_id' => $data['position_id'] ?? $record->position_id,
        'status' => $data['status'] ?? $record->status,
    ];
}
```

## Route Definitions

### Import/Export — Three-Layer Architecture

Import/export uses a clean three-layer pattern: **PiaCore actions** (the engine) → **project structure/handler classes** (business logic) → **controllers** (one-liner delegation via Options DTOs).

No centralized `ImportExportController`. Each resource handles its own routes.

### ExportType Enum

`PiaCore\Enums\ExportType` defines supported export formats:

```php
enum ExportType: string
{
    case CSV = 'csv';
    case XLSX = 'xlsx';

    public function mimeType(): string
    {
        return match ($this) {
            self::CSV  => 'text/csv; charset=utf-8',
            self::XLSX => 'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet',
        };
    }

    public function extension(): string { return $this->value; }
    public function label(): string { /* CSV / Excel (XLSX) */ }
}
```

### Options DTOs

`ManifestOptions` and `ExportOptions` in `PiaCore\Actions\Import\` encapsulate structure, filename, and format:

```php
new ManifestOptions(
    structure: EmployeeManifest::class,           // class-string or instance
    filename: 'employee-manifest-2026-05-23',      // WITHOUT extension
    type: ExportType::CSV,                         // defaults to CSV
);

new ExportOptions(
    structure: EmployeeExport::class,
    filename: 'employees-2026-05-23',
    type: ExportType::CSV,
);
```

Both DTOs auto-resolve: `fullFilename()` appends extension from ExportType, `mimeType()` checks `config/exports.php` first then ExportType default, `resolveStructure()` calls `app($class)` for class-strings.

### ResourceController Helper Methods

**`manifestOptions()`** and **`exportOptions()`** are available on `ResourceController` (all admin CRUD controllers extend this), same pattern as `listOptions()`, `restoreOptions()`, etc.:

```php
// In any controller extending ResourceController:
public function manifest(): StreamedResponse
{
    return app(ManifestAction::class)(
        $this->manifestOptions(EmployeeManifest::class, 'employee-manifest-'.today()->format('Y-m-d')),
    );
}

public function export(): StreamedResponse
{
    return app(ExportAction::class)(
        $this->exportOptions(EmployeeExport::class, 'employees-'.today()->format('Y-m-d')),
    );
}
```

For exports with constructor params, pass an **instance** instead:

```php
$this->exportOptions(
    new PayrollExport($startDate, $endDate),
    'payroll-report',
    ExportType::XLSX,
);
```

### Config-Driven Filename & MIME Type Override

Create `config/exports.php` with per-entity overrides. The config key is auto-derived from the class basename:

| Class | Config key |
|-------|-----------|
| `EmployeeManifest` | `exports.manifests.employee` |
| `PayrollExport` | `exports.exports.payroll` |
| `AttendanceLogExport` | `exports.exports.attendance_log` |
| `AttendanceLogExport` | `exports.exports.attendance_log` |

```php
return [
    'manifests' => [
        'employee' => [
            'filename'  => 'employee-import-template.csv',
            'mime_type' => 'text/csv; charset=utf-8',
        ],
    ],
    'exports' => [
        'employee' => [ 'filename' => 'employees.csv' ],
        'payroll'  => [ 'filename' => 'payroll-export.csv' ],
        'attendance_log' => [
            'filename'  => 'attendance-logs.csv',
            'mime_type' => 'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet',
        ],
    ],
];
```

**Resolution order**: Config → Options DTO (ExportType) → Structure default. If config exists for the entity's key, it wins.

### FormRequest Row Validation in ImportAction

`ImportAction` validates each CSV row against FormRequest rules when one is passed:

```php
public function import(EmployeeImportRequest $request): RedirectResponse
{
    return app(ImportAction::class)(
        request: $request,       // FormRequest — rules() validates each row
        handler: new EmployeeImport(),
    );
}
```

Flow per row: read → prepareRow() → **validate against `$request->rules()`** → if valid, use `validated()` data → importRow(). Validation failures skip importRow() and collect as row errors.

Example FormRequest (include both file and row rules):

```php
class EmployeeImportRequest extends FormRequest
{
    public function rules(): array
    {
        return [
            // File validation (validates before ImportAction runs)
            'file' => ['required', 'file', 'mimes:csv,xlsx', 'max:5120'],

            // Per-row validation (applied by ImportAction to each CSV row)
            'first_name' => ['required', 'string', 'max:255'],
            'email'      => ['required', 'email'],
            'position_id' => ['nullable', 'exists:positions,id'],
            'type'   => ['nullable', 'integer', 'in:1,2,3,4'],
            'status' => ['nullable', 'integer', 'in:1,2,3,4'],
        ];
    }

    public function messages(): array
    {
        return [
            'file.mimes' => 'The file must be a CSV or Excel (.xlsx) file.',
            'email.email' => 'Invalid email format.',
        ];
    }
}
```

### XlsxWriter — Lightweight XLSX Generator

`PiaCore\\Support\\XlsxWriter` generates real `.xlsx` files using PHP's built-in `ZipArchive` — no third-party dependencies needed. Instantiate with headers, add rows, call `output()`:

```php
$writer = new XlsxWriter(['Name', 'Email']);
$writer->addRow(['Juan', 'juan@test.com']);
$content = $writer->output(); // returns XLSX binary string
```

Used internally by `ManifestAction` and `ExportAction` when `ExportType::XLSX` is selected. The header row is bold.

### ImportJob — Queue-Based Background Processing

`PiaCore\\Jobs\\ImportJob` handles all import processing in the background. The controller dispatches it and returns immediately.

**Constructor params:**

| Param | Type | Description |
|-------|------|-------------|
| `filePath` | `string` | Storage-relative path (e.g. `'imports/abc.csv'`) |
| `handlerClass` | `class-string` | FQCN of the ImportHandler implementation |
| `rules` | `array` | Row validation rules (file rules already excluded) |
| `messages` | `array` | Validation messages |
| `adminId` | `int` | Who to notify on completion |
| `disk` | `string` | Storage disk (`'local'`) |
| `chunkSize` | `int` | Rows per chunk (default: 1000) |

**Processing flow:**
1. Resolves handler via `app(handlerClass)`
2. Reads file (CSV or XLSX — auto-detected by extension)
3. For each row: `trim()` → skip empty required-field rows → `$handler->prepareRow()` → validate against rules → buffer into chunks of `chunkSize`
4. Each chunk goes through `$handler->importRow()`
5. On completion: sends `ImportCompleted` or `ImportFailed` notification to admin via the package notification system (uses anonymous classes extending `BaseNotification`, not project notification classes — no dependency on `App\\Notifications\\`)
6. Cleans up the temp file

**Error handling:** Exceptions during `importRow()` are caught and logged as row errors with the exception message. The job has `$tries = 1` (retrying would cause duplicate records).

**The `ImportHandler::notify()` method is no longer called** — the job handles notification internally. The method remains on the interface for backward compatibility but is dead code.

### XlsxReader — Lightweight XLSX Importer

`PiaCore\\Support\\XlsxReader` reads `.xlsx` files using PHP's built-in `ZipArchive`. Parses shared strings and sheet XML:

```php
$reader = new XlsxReader('/path/to/file.xlsx');
$rows = $reader->read();  // [['Header1' => 'val1', ...], ...]
$headers = $reader->headers();  // column header names
```

Skips completely empty rows (all fields blank). Used by `ImportJob` for XLSX imports.

### MIME Type Priority Pitfall

When `ExportType` is explicitly set to a non-default format (e.g. `ExportType::XLSX`), `ManifestOptions::mimeType()` and `ExportOptions::mimeType()` **skip the config override** and return the ExportType's native MIME type directly:

```php
if ($this->type !== ExportType::CSV) {
    return $this->type->mimeType();  // ← skips config
}
```

**Why**: The config's `mime_type` (e.g. `'text/csv; charset=utf-8'`) is meant for CSV overrides only. When you set `ExportType::XLSX`, the config CSV mime should NOT override the XLSX mime — otherwise the response sends a `.xlsx` file with `text/csv` Content-Type, confusing the browser into downloading as `.htm`.

### Backward Compatibility

Legacy calls still work — both actions accept raw structures too:

```php
app(ManifestAction::class)(new EmployeeManifest());
app(ExportAction::class)(new EmployeeExport());
app(ImportAction::class)(request: $request, handler: new EmployeeImport());
```

#### Route structure

Routes live under each resource's prefix:

```php
// In Employee routes group:
Route::get('/export', 'export')->middleware('can-export-data')->name('export');
Route::get('/manifest', 'manifest')->middleware('can-import-employees')->name('manifest');
Route::post('/import', 'import')->middleware('can-import-employees')->name('import');

// In Payroll routes group:
Route::get('/export', 'export')->middleware('can-export-data')->name('export');

// In Attendance Logs routes group:
Route::get('/export', 'export')->middleware('can-export-data')->name('export');
```

Resulting URLs: `/employees/export`, `/employees/manifest`, `/employees/import`, `/payrolls/export`, `/attendance-logs/export`.

#### Permissions

```php
// config/piapermission.php
'can-import-employees' => [...],    // Upload CSV (employees only)
'can-export-data' => [...],         // Download any export (employees, payrolls, attendance logs)
```

#### Layer 1: PiaCore Contracts (in PiaCore package)

Three contracts define what each project-level class must provide.

**`PiaCore\\Contracts\\Import\\ManifestStructure`** — defines the CSV template shape:

```php
interface ManifestStructure
{
    public function name(): string;            // "Employee Import Template"
    public function extension(): string;       // "csv" (or "xlsx" for future)
    public function headers(): array;          // Column display names
    public function exampleRow(): array;       // Example data keyed by header
    public function columnOptions(): array;    // [header => [display => value, ...]] for select columns
    public function filename(): string;        // Default: name() + '.' + extension()
    public function mimeType(): string;         // Default: 'text/csv; charset=utf-8'
}

`columnOptions()` maps user-friendly display names to DB values for select columns. Rendered as `#` comments above the CSV header.

**`PiaCore\\Contracts\\Import\\ExportStructure`** — defines what gets exported and how:

```php
interface ExportStructure
{
    public function name(): string;            // "Employee Directory Export"
    public function extension(): string;       // "csv"
    public function headers(): array;          // CSV column headers
    public function collection(): mixed;       // Data source (Eloquent collection, array, etc.)
    public function toRow(mixed $record): array; // Transform one record to CSV row
    public function filename(): string;        // Default: name() + '.' + extension()
    public function mimeType(): string;         // Default: 'text/csv; charset=utf-8'
}

**`PiaCore\Contracts\Import\ImportHandler`** — defines import logic and notification (NO rules — FormRequest handles validation):
**`PiaCore\\Contracts\\Import\\ImportHandler`** — defines import logic and notification (NO rules — FormRequest handles validation):

```php
interface ImportHandler
{
    public function prepareRow(array $row): array;  // Transform display→DB values
    public function importRow(array $data): array;  // Process one row: ['success' => bool, 'message' => ?string]
    public function notify(Request $request, array $result): void;  // Notify acting admin
}
```

Key: `prepareRow()` transforms CSV display values to DB values (e.g. "Active" → 1, "Software Engineer" → position_id). `notify()` targets `$request->user('admin')` so the admin who triggered the import gets the result. Validation rules go in a FormRequest, NOT in ImportHandler.

#### Layer 2: PiaCore Actions (in PiaCore package)

Three invokable action classes consume the contracts and handle all CSV boilerplate. **All accept both Options DTOs and raw structures** for backward compatibility:

**`PiaCore\Actions\Import\ManifestAction`** — generates CSV template with option hints. Accepts `ManifestStructure|ManifestOptions`.

**`PiaCore\Actions\Import\ExportAction`** — queries data, streams CSV. Accepts `ExportStructure|ExportOptions`.

**`PiaCore\\Actions\\Import\\ImportAction`** — **dispatches a queued `ImportJob`** instead of processing inline. Stores the uploaded file to disk, extracts FormRequest row rules (excluding `file` rules), and dispatches the job in the background. Accepts `Request + ImportHandler`. Returns immediately with "Import queued" flash message. The admin is notified via the package notification system (`import_completed` / `import_failed` routes) when the job finishes.

#### Layer 3: Project-Level Classes

The project creates one class per contract per entity.

**EmployeeManifest** (implements ManifestStructure):

```php
// app/Manifests/EmployeeManifest.php
class EmployeeManifest implements ManifestStructure
{
    public function name(): string
    {
        return 'Employee Import Template';
    }

    public function extension(): string
    {
        return 'csv';
    }

    public function headers(): array
    {
        return ['first_name', 'last_name', 'email', 'mobile_number', 'position', 'type', 'status'];
    }

    public function exampleRow(): array
    {
        return [
            'first_name' => 'Juan',
            'last_name' => 'Dela Cruz',
            'email' => 'juan@example.com',
            // ...
        ];
    }

    public function columnOptions(): array
    {
        // Display name → DB value mapping for select columns
        // Use options() from HasOptions trait — NOT optionsForSelect() (doesn't exist)
        return [
            'position' => ['Software Engineer (Engineering)' => '1', /* ... */],
            'type' => collect(EmployeeType::options())->mapWithKeys(
                fn (array $o) => [$o['label'] => (string) $o['value']],
            )->all(),
            'status' => collect(EmployeeStatus::options())->mapWithKeys(
                fn (array $o) => [$o['label'] => (string) $o['value']],
            )->all(),
        ];
    }

    public function filename(): string
    {
        return $this->name() . '.' . $this->extension();
    }

    public function mimeType(): string
    {
        return 'text/csv; charset=utf-8';
    }
}

**EmployeeExport** (implements ExportStructure):

```php
// app/Exports/EmployeeExport.php
class EmployeeExport implements ExportStructure
{
    public function name(): string
    {
        return 'Employee Directory Export';
    }

    public function extension(): string
    {
        return 'csv';
    }

    public function headers(): array { /* ... */ }

    public function collection(): mixed
    {
        return Employee::with('position.department')->get();
    }

    public function toRow(mixed $record): array { /* map record to CSV row */ }

    public function filename(): string
    {
        return $this->name() . '.' . $this->extension();
    }

    public function mimeType(): string
    {
        return 'text/csv; charset=utf-8';
    }
}
}
```

**EmployeeImport** (implements ImportHandler — NO rules, FormRequest handles validation):

```php
// app/Imports/EmployeeImport.php
class EmployeeImport implements ImportHandler
{
    public function prepareRow(array $row): array
    {
        // Map display names to DB IDs
        // e.g. "Software Engineer (Engineering)" → position_id = 5
        //      "Active" → status = 1
        if (! empty($row['position'])) {
            $row['position_id'] = $this->resolvePositionId($row['position']);
        }
        unset($row['position']);
        // ...more mappings...
        return $row;
    }

    public function importRow(array $data): array
    {
        try {
            Employee::updateOrCreate(['email' => $data['email']], $data);
            return ['success' => true];
        } catch (\Exception $e) {
            return ['success' => false, 'message' => $e->getMessage()];
        }
    }

    public function notify(Request $request, array $result): void
    {
        $admin = $request->user('admin');
        if (! $admin) return;

        if (! empty($result['errors'])) {
            $admin->notify(new ImportFailed(
                errorCount: count($result['errors']),
                errors: $result['errors'],
                source: 'logic',  // 'validation' | 'file' | 'logic'
            ));
        } else {
            $admin->notify(new ImportCompleted(
                success: $result['success'],
                errors: [],
            ));
        }
    }
}
```

#### Controllers (preferred: DI pattern matching CRUD style)

Use **Laravel dependency injection** for action classes, same as `ListAction`, `StoreAction`, etc. Use the Options DTOs via `manifestOptions()` / `exportOptions()` helpers from `ResourceController`:

```php
use App\Exports\EmployeeExport;
use App\Imports\EmployeeImport;
use App\Manifests\EmployeeManifest;
use App\Http\Requests\Admin\Employee\EmployeeImportRequest;
use PiaCore\Actions\Import\ExportAction;
use PiaCore\Actions\Import\ImportAction;
use PiaCore\Actions\Import\ManifestAction;

// Manifest — download import template
public function manifest(ManifestAction $action): StreamedResponse
{
    return $action(
        $this->manifestOptions(EmployeeManifest::class, 'employee-manifest-'.today()->format('Y-m-d')),
    );
}

// Import — FormRequest validates file + CSV rows
public function import(EmployeeImportRequest $request): RedirectResponse
{
    return app(ImportAction::class)(
        request: $request,
        handler: new EmployeeImport(),
    );
}

// Export — Options DTO with filename + format
public function export(ExportAction $action): StreamedResponse
{
    return $action(
        $this->exportOptions(EmployeeExport::class, 'employees-'.today()->format('Y-m-d')),
    );
}
```

For exports with date ranges (pass instance, not class-string):

```php
public function export(HttpRequest $request, ExportAction $action): StreamedResponse
{
    $request->validate([
        'start_date' => ['required', 'date'],
        'end_date' => ['required', 'date', 'after_or_equal:start_date'],
    ]);

    return $action(
        $this->exportOptions(
            new PayrollExport($request->input('start_date'), $request->input('end_date')),
            'payroll-'.today()->format('Y-m-d'),
        ),
    );
}
```

**Legacy** `app(ManifestAction::class)(new EmployeeManifest())` still works but is deprecated — use DI for consistency with CRUD pattern.

#### Vue pattern — Import dialog (queue-based, no inline result)

Since imports are processed in the background via `ImportJob`, the dialog no longer displays inline `importResult`. After submission it shows a blue "Import queued!" message and the admin receives a notification (bell + email) when done.

```vue
<script setup lang="ts">
import { create, destroy, edit, exportMethod, index, importMethod, manifest, restore } from '@/routes/employees';
import { ref } from 'vue';
import { router, usePage } from '@inertiajs/vue3';

const page = usePage();
const showImportDialog = ref(false);
const importFile = ref<File | null>(null);
const importing = ref(false);
const importQueued = ref(false);
const validationErrors = computed(() => (page.props as any).errors ?? {});

function onImportFileChange(event: Event): void {
    importFile.value = (event.target as HTMLInputElement).files?.[0] ?? null;
    importQueued.value = false;
}

async function submitImport(): Promise<void> {
    if (!importFile.value) return;
    importing.value = true;
    importQueued.value = false;
    router.post(importMethod().url, { file: importFile.value }, {
        preserveState: true,
        onSuccess: () => { importQueued.value = true; importFile.value = null; },
        onError: () => { /* FormRequest errors handled by Inertia */ },
        onFinish: () => { importing.value = false; },
    });
}
</script>

<template>
    <Button v-if="canImport" variant="outline" @click="showImportDialog = true">
        <Upload class="mr-2 h-4 w-4" /> Import
    </Button>

    <Dialog :open="showImportDialog" @update:open="showImportDialog = $event">
        <DialogContent>
            <DialogHeader>
                <DialogTitle>Import Employees</DialogTitle>
                <DialogDescription>Upload a .csv or .xlsx file...</DialogDescription>
            </DialogHeader>
            <div class="space-y-4">
                <!-- Import queued message (no inline result — background job) -->
                <div v-if="importQueued" class="rounded-lg border border-blue-200 bg-blue-50 p-4">
                    <p class="text-sm font-medium text-blue-800">
                        Import queued! You'll receive a notification when it's done.
                    </p>
                </div>

                <!-- Validation errors from FormRequest (file-level) -->
                <div v-if="Object.keys(validationErrors).length && !importQueued"
                    class="rounded-lg border border-red-200 bg-red-50 p-4">
                    <p class="text-sm font-medium text-red-800">Validation errors:</p>
                    <ul class="mt-1 list-inside list-disc space-y-0.5">
                        <li v-for="(msgs, field) in validationErrors" class="text-xs text-red-700">
                            {{ Array.isArray(msgs) ? msgs.join(', ') : msgs }}
                        </li>
                    </ul>
                </div>

                <div class="rounded-lg border border-dashed p-6 text-center">
                    <p class="mb-1 text-sm font-medium">Choose a CSV or Excel file</p>
                    <p class="mb-3 text-xs text-muted-foreground">.csv or .xlsx, max 5MB</p>
                    <input type="file" accept=".csv,.xlsx" @change="onImportFileChange" />
                </div>

                <div class="text-center">
                    <a :href="manifest().url" download class="text-sm text-primary underline-offset-4 hover:underline">
                        Download template (.xlsx)
                    </a>
                </div>
            </div>
</template>
```

Export buttons on other pages (no dialog):

```vue
<Button variant="outline" as-child>
    <a :href="exportMethod().url" download>
        <Download class="mr-2 h-4 w-4" /> Export
    </a>
</Button>
```

#### Pitfalls

- No `route()` global helper in Vue (ziggy not installed). Use hardcoded URLs or wayfinder-generated imports.
- **Two notification classes**: `ImportCompleted` (all clean) and `ImportFailed` (has errors). The handler's `notify()` must decide which to send — don't always send `ImportCompleted`.
- `ImportFailed` accepts a `$source` param (`'validation'`, `'file'`, `'logic'`) that renders as a colored badge in the email body — use it to help admins understand where the error originated.
- Export routes that need date ranges (`/payrolls/export`, `/attendance-logs/export`) validate `start_date` and `end_date` query params — use a date range picker before firing the download.
- Always sync changes to **both** `Package/piacore/` (source) and `vendor/latsmarbls/piacore/` (runtime) when modifying the PiaCore package.
- `ManifestAction` writes option hints as `# Comments` above the header row so users see the valid values for select columns. **CSV only** — XLSX manifests skip hint rows (they'd be read as real data rows during import, causing bogus validation errors).
- `ImportAction` handles CSV parsing, header matching, and row iteration automatically — the handler only deals with transformed data.
- PiaCore contracts are in `Package/piacore/src/Contracts/Import/`. Add new contracts there, then sync to vendor.
- `ImportHandler` does NOT have a `rules()` method. File validation rules belong in a `FormRequest` — `ImportAction` accepts `Request` (which `FormRequest` extends).
- `ManifestStructure` and `ExportStructure` both require `name()` and `extension()` — use the default `filename()` return `$this->name() . '.' . $this->extension()` unless custom naming is needed.
- `columnOptions()` in `ManifestStructure` maps display names to DB values. The options are rendered as hints — they don't enforce values. Data validation happens in `ImportHandler::prepareRow()`.
- When creating a new PiaCore-enhanced module, check if `can-export-data` and `can-import-employees` permissions already exist in `config/piapermission.php`. Add them if missing.
- **ParseError on config files**: `syntax error, unexpected token ",", expecting ";"` at a config file line often means an extra `],` closes the return array prematurely, leaving subsequent keys outside the `return []`. The error message points to the line AFTER the extra bracket.
- **Options DTO class-string vs instance**: `ManifestOptions` / `ExportOptions` accept both. Use class-strings for simple cases (auto-resolved via `app()`), pass instances when the structure needs constructor params like date ranges.
- **DI preference**: Always inject `ManifestAction` / `ExportAction` via constructor or method DI (`public function manifest(ManifestAction $action)`) instead of `app()->make()` — consistent with the CRUD action pattern (`ListAction`, `StoreAction`, etc.).
- **`optionsForSelect()` DOES NOT EXIST**: The `HasOptions` trait only provides `options()`, not `optionsForSelect()`. Calling `EmployeeType::optionsForSelect()` or `EmployeeStatus::optionsForSelect()` in `columnOptions()` throws a fatal error when the manifest route is hit. The browser then downloads the HTML error page as `manifest.htm`. Always use `collect(EnumType::options())->mapWithKeys(fn(array $o) => [$o['label'] => (string) $o['value']])->all()` for the `[display => value]` format that `columnOptions()` needs.
- **`file` rules excluded from row validation**: When using a FormRequest with both file rules and row rules (e.g. `'file' => ['required', 'file', 'mimes:csv,xlsx']` AND `'first_name' => ['required']`), `ImportAction` filters out the `file` key before validating CSV rows. Without this, every row would fail with "file is required" because CSV row data has no `file` key.
- **CSV `#` comment lines + BOM**: The ManifestAction writes `# position: ...` comment hints above the CSV header. `fgetcsv` reads these as data rows. Without the `#` prefix check, they become rows with `first_name = '# position: ...'` and all other fields empty → validation errors. Also, `fputcsv` writes a UTF-8 BOM (`\\xEF\\xBB\\xBF`) before the header — `fgetcsv` includes it in the first header column. Both are now stripped/handled in `ImportJob::parseCsv()`.
- **Empty required-field rows skipped**: The import loop skips rows where `first_name`, `last_name`, AND `email` are all empty. This catches edge cases like XLSX blank rows or malformed CSV lines that somehow survive the pre-parsing.
- **Manifest hint rows excluded from XLSX**: The CSV manifest includes `# Comment` lines for option hints and BOM markers. XLSX manifests **skip hint rows entirely** (they'd be read as real data rows during import, causing bogus validation errors). The XLSX manifest uses `XlsxWriter` which writes headers + one example row only.
- **Queued import has no inline result**: Since `ImportAction` now dispatches a background `ImportJob`, the controller returns "Import queued" immediately. The import result (success/error counts, row-level failures) arrives later via the notification system (bell + email). The frontend import dialog no longer tracks `importResult` — it only shows a blue queued message. Row errors from the job are shown in the notification, not on the upload page.
- **`ImportHandler::notify()` is dead code**: The `notify()` method on the `ImportHandler` interface is no longer called by `ImportAction`. The `ImportJob` handles notification internally using the package notification system (anonymous `BaseNotification` subclasses). The method remains on the interface for backward compatibility but is not invoked.

### Admin routes — web.php
```php
Route::prefix('careers')
    ->name('careers.')
    ->controller(CareerController::class)
    ->group(function (): void {
        Route::get('/', 'index')->middleware('can-list-careers')->name('index');
        Route::post('/', 'store')->middleware('can-create-career')->name('store');
        Route::get('/{career}/edit', 'edit')->middleware('can-update-career')->name('edit');
        Route::patch('/{career}', 'update')->middleware('can-update-career')->name('update');
        Route::post('/{career}/publish', 'publish')->middleware('can-update-career')->name('publish');
        Route::post('/{career}/draft', 'draft')->middleware('can-update-career')->name('draft');
        Route::delete('/{career}', 'destroy')->middleware('can-archive-career')->name('destroy');
        Route::patch('/{career}/restore', 'restore')->middleware('can-restore-career')->name('restore')->withTrashed();
    });
```

## Vue Page Conventions

### Index.vue — DataTablePanel

Pattern: `DataHeader` (card variant) → `DataTablePanel` with `tabs`, `filters`, `sorts`, `columns`, `actions`.

**Columns with DataBadge for enums:**
```ts
{
    key: 'status',
    label: 'Status',
    cell: ({ row }) => h(DataBadge, {
        badge: (row as SomeResource).status,
    }),
}
```

**Custom actions** (when edit is a modal instead of separate page):
```ts
const tableActions = computed<DataTableActionsConfig>(() => ({
    customActions: [
        {
            key: 'edit',
            label: '',
            icon: Pencil,
            onClick: (row) => openEditModal(row as SomeResource),
            showWhen: (row) => activeTab.value !== 'archived',
        },
    ],
}));
```

### Edit.vue — View/Edit toggle pattern

#### View mode (when not editing)

Labels must be **visually distinct** from values. Do NOT use `<Label>` component in view mode:

```html
<!-- ✅ Correct -->
<p class="text-xs font-medium text-muted-foreground mb-1">Position</p>
<p class="text-sm">{{ data?.position ?? '-' }}</p>

<!-- ❌ Wrong — label and value look identical -->
<Label>Position</Label>
<div class="py-1 text-sm">{{ data?.position }}</div>
```

Label: `text-xs font-medium text-muted-foreground` (small, muted descriptor)  
Value: `text-sm` (normal content)

#### Header actions

No Back button on edit/show pages — breadcrumbs handle navigation. Keep Back only on Create pages.

Rule: 1-2 actions → inline buttons | 3+ actions → `⋮` dropdown menu

Use `#actions` slot on DataHeader, not `:actions` prop:

```vue
<DataHeader variant="form" :title="..." :use-avatar="false">
    <template #badge"><DataBadge :badge="data?.status" /></template>
    <template #actions">
        <!-- Inline buttons for 1-2 actions -->
        <div v-if="!isEditing" class="flex items-center gap-2">
            <Button variant="outline" size="sm" @click="isEditing = true">
                <Pencil class="mr-1.5 size-4" /> Edit Information
            </Button>
            <Button variant="outline" size="sm" @click="handleToggleStatus">
                <component :is="isPublished ? X : Send" class="mr-1.5 size-4" />
                {{ isPublished ? 'Move to Draft' : 'Publish' }}
            </Button>
        </div>
        <!-- OR: DropdownMenu for 3+ actions -->
    </template>
</DataHeader>
```

#### Action naming

Use descriptive labels: "Edit Information", "Edit Device", "Edit Contact", "Send Reset Password", "Edit Content". Format: "Edit {Noun}" for edit actions, verb phrase for state-changing actions.

### Create.vue modal pattern (for simple CRUD like Departments/Positions)
```ts
const showModal = ref(false);
const editingItem = ref<Resource | null>(null);
const isEditing = computed(() => editingItem.value !== null);

const form = useForm({ ... });

function openCreateModal(): void {
    editingItem.value = null;
    form.reset();
    form.clearErrors();
    showModal.value = true;
}

function submitForm(): void {
    if (isEditing.value) {
        form.patch(updateRoute({ id: editingItem.value!.id }).url, {
            onSuccess: () => closeModal(),
        });
    } else {
        form.post(storeRoute().url, { onSuccess: () => closeModal() });
    }
}
```

### Salary field (fixed vs range toggle)
Store as a single string: `"15000"` or `"12000-15000"`. Frontend has Fixed/Range toggle buttons.

### Wayfinder route imports
Imported from `@/routes/module` e.g. `@/routes/pages`, `@/routes/careers`, `@/routes/departments`.
Use aliases (`import { draft as draftRoute }`) if route name clashes with a local variable.

## SeoMeta Polymorphic Pattern

### Model
```php
namespace App\Models;

class SeoMeta extends Model
{
    protected $fillable = [
        'meta_title', 'meta_description', 'og_title', 'og_description', 'og_image',
    ];

    public function metaable(): MorphTo
    {
        return $this->morphTo();
    }
}
```

### Trait on parent models
```php
use App\Models\Concerns\HasSeoMeta;

class Page extends Model
{
    use HasSeoMeta;
    // ...
}
```

### Sync in service (updateOrCreate by polymorphic keys)
```php
protected function syncSeoMeta(Model $record, array $data): void
{
    $seoFields = ['meta_title', 'meta_description', 'og_title', 'og_description', 'og_image'];
    $seoData = [];
    foreach ($seoFields as $field) {
        if (array_key_exists($field, $data['meta'] ?? [])) {
            $seoData[$field] = $data['meta'][$field];
        }
    }
    if (empty($seoData)) return;

    $record->seoMeta()->updateOrCreate(
        ['metaable_id' => $record->id, 'metaable_type' => get_class($record)],
        $seoData
    );
}
```

### Resource loading
```php
'og_title' => $this->seoMeta?->og_title,
```

---

## Package Migration Workflow (Project → PiaCore)

When moving a feature module from the project into the PiaCore package (e.g. the CMS module migration):

### 1. Create package counterparts

For each project file, create a PiaCore equivalent under `Package/piacore/src/`. Keep the same logic but namespace under `PiaCore\`. Examples:
- `App\Models\Page` → `PiaCore\Models\Page`
- `App\Http\Controllers\Admin\Page\PageController` → `PiaCore\Http\Controllers\Admin\PageController`

### 2. Create clean migrations (2 max)

Don't carry over cleanup/rename/replace migrations. Create 2 clean migrations (table + relations). If old project migrations already ran, add `Schema::hasTable()` guards to the package migrations so they skip on existing installs.

### 3. Handle FK references

Always use package namespace for model references in relations (e.g. `PiaCore\Models\UploadedFile` in BelongsTo). When changing a field type (e.g. `og_image` string → FK `og_image_id`), update both the migration and the model/trait that accesses it.

### 4. Update ServiceProvider

- **register()**: `$this->mergeConfigFrom()` for any new config files
- **boot()**: Register new commands in `registerCommands()`, load route files conditionally guarded by a config flag, add new `vendor:publish` tags

### 5. Route files

Create route files under `Package/piacore/routes/`. Match the middleware structure the project used. Load conditionally in ServiceProvider.

### 6. Sync source → vendor → push

```bash
rsync -a Package/piacore/src/ vendor/latsmarbls/piacore/src/
cd Package/piacore && git add -A && git commit -m "Add [module]" && git push origin dev
```

On the main project: `composer update latsmarbls/piacore`.

### 7. Delete project files + update references

Remove old models, enums, controllers, services, requests, resources, commands, and route references. Search for old namespace imports across the project and update to package paths (e.g. `App\Models\Concerns\HasSeoMeta` → `PiaCore\Models\Concerns\HasSeoMeta`).

### 8. Update KNOWLEDGE.md

Add the new module to `Package/piacore/KNOWLEDGE.md` with all component namespaces, setup instructions, and pitfalls.

### Pitfalls

- **Admin model override**: Set `AUTH_ADMIN_MODEL=App\Models\Admin` in `.env` so the App Admin model (with app-specific relationships like `alerts()`, `watchlists()`) is used instead of `PiaCore\Models\Admin`. Without this, `auth('admin')->user()` returns the base PiaCore model and custom relationships fail.
- **Admin role must be set**: Admin users created via seeders/migrations must have their `role` column set (e.g. `'super_admin'`). A NULL role causes `isSuperAdmin()` to return false and `hasPermission()` to return false for all permissions, resulting in 403 on every protected route.
- **Permission middleware aliases**: Register route-level `can-X` middleware aliases in `bootstrap/app.php` using parameterized syntax:
  ```php
  $middleware->alias([
      'can-view-dashboard' => CheckAdminPermission::class.':view-dashboard',
  ]);
  ```
  The middleware (in `app/Http/Middleware/CheckAdminPermission.php`) checks `$request->user('admin')->hasPermission($permission)` via PiaCore's HasPermissions trait.
  
- Old project migrations already ran — package migrations need `hasTable()` guards or they error on existing tables
- Route collisions: project routes and package routes define the same named routes — delete project routes before package routes load
- Composer update may time out on slow connections — manually copy files to vendor as fallback
- When migrating SeoMeta: changing `og_image` string to FK `og_image_id` requires updating both migration and `getSeoMeta()` to use `$meta->ogImage?->preview()` instead of the raw URL
