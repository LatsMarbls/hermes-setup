# PiaCore Config Override Gotchas

## Project-level config files take full priority

When the project has its own copy of a config file (e.g. `config/notifications.php`, `config/cms.php`, `config/piacore.php`, `config/piapermission.php`), that file **completely owns the entire config key**. The package's `mergeConfigFrom()` in `PiaCoreServiceProvider::register()` can only merge into the key — it **cannot add missing sub-keys** when the project already defines the top-level key.

### How `mergeConfigFrom` works

```php
// In PiaCoreServiceProvider::register():
$this->mergeConfigFrom(__DIR__.'/../../config/notifications.php', 'notifications');
```

This calls:
```php
$config = $this->app['config']->get('notifications', []);      // project's config
$this->app['config']->set('notifications', array_replace_recursive(
    require $path,   // package's config
    $config          // project's config — wins on all existing keys
));
```

`array_replace_recursive` does carry over keys from the first array (package) that don't exist in the second array (project). **BUT** — during `config:cache`, the project file is loaded before providers register. The merge **does happen**, but the result is then cached. If the function `stubParser()` (used in the package config) isn't available during `config:cache` (because helpers.php is loaded in `register()`, not before config file parsing), the merge silently fails.

### Practical consequence

If you add a new route to the **package's** `config/notifications.php`:

```php
// Package/piacore/config/notifications.php
'import_failed' => [
    'label' => 'Import Failed',
    // ...
],
```

The project's `config/notifications.php` **must also be updated** with the same route. Otherwise:

```
InvalidArgumentException: Notification route 'import_failed' not found in config/notifications.php
```

### What to do

**Always update the project's copy** when you add/change routes in the package config. The project-level `config/` files are the source of truth at runtime.

**Don't use `stubParser()` in project config files** — the function is defined in the package's `helpers.php` (loaded in `register()`), but `config:cache` parses config files from disk before `register()` runs. Use plain strings instead:

```php
// ❌ Will crash during config:cache
'database' => stubParser('database/import_completed'),

// ✅ Works everywhere
'database' => 'database/import_completed',
```

The `stubParser()` function just returns its argument unchanged anyway — it's a documentation hint, not a transformation.

### Affected config files

| File | Package source | Project copy |
|------|---------------|--------------|
| `notifications.php` | `Package/piacore/config/notifications.php` | `config/notifications.php` |
| `piacore.php` | `Package/piacore/config/piacore.php` | `config/piacore.php` |
| `piapermission.php` | `Package/piacore/config/piapermission.php` | `config/piapermission.php` |
| `cms.php` | `Package/piacore/config/cms.php` | `config/cms.php` |
| `auth.php` | `Package/piacore/config/auth.php` (publishable) | `config/auth.php` |
| `fortify.php` | `Package/piacore/config/fortify.php` (publishable) | `config/fortify.php` |

### Detection

After adding a new key to a package config:

```bash
php artisan tinker --execute="print_r(array_keys(config('notifications.routes')));"
```

If the new key doesn't appear, the project config is overriding without the new entry.

### Verification after syncing

```bash
diff -rq Package/piacore/config/ vendor/latsmarbls/piacore/config/
```

Then cache fresh:

```bash
php artisan optimize:clear
php artisan config:cache
```

## Mail layout Blade variable gotcha

The mail layout template (`stubs/notifications/mail/layout.blade.php`) is rendered with:

```php
view()->file($mailTemplate, ['content' => $body, 'tags' => $this->smartTags])
```

The variables `$content` and `$tags` are available in Blade as `$content` and `$tags`.

### ❌ Wrong: treats `tags` as a PHP constant

```blade
<h1>{{tags.subject ?? 'Notification'}}</h1>
```

This tries to access the constant `tags` (undefined) and crashes with:

```
Undefined constant "tags" (View: .../layout.blade.php)
```

Blade's `{{ }}` compiles to `<?php echo ... ?>`. Without `$`, PHP looks for a constant.

### ✅ Correct: use `$` prefix with array syntax

```blade
<h1>{{ $tags['subject'] ?? 'Notification' }}</h1>
```

The `$tags` array contains the smart tags passed from `BaseNotification::toMail()`.

### Rule of thumb

In any Blade file rendered within the notification system:

- `$tags` = smart tags array (subject, body, first_name, etc.)
- `$content` = rendered stub body HTML
- Always use `$tags['key']` syntax, never `tags.key` or `$tags->key`

---

See also: [import-export-architecture.md](./import-export-architecture.md) for the reusable ImportExportDialog component and entity import/export setup.

## Notification sync caveat

After updating `config/notifications.php` (either project or package) with new routes:

```bash
php artisan piacore:sync-notification
```

This publishes stubs from the package to `resources/views/vendor/piacore/notifications/`. If a route doesn't have a stub file in the package's `stubs/notifications/` directory, the sync creates a placeholder. Make sure both the route config AND the stub file exist in the package before syncing.

## Queue worker after notification changes

After modifying any notification or queue code, restart the worker:

```bash
php artisan queue:restart
php artisan optimize:clear
```

Without this, the worker holds stale class definitions in memory (OPcache) and may fail with config-not-found errors or use old anonymous class definitions.
