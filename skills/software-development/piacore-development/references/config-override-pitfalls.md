# PiaCore Config Override Pitfalls

When a PiaCore-based project has its own config file in `config/`, that file **completely takes priority** over the package's config. `mergeConfigFrom()` in the service provider cannot merge into a key already defined by a project-level file.

## The problem

The package's `PiaCoreServiceProvider::register()` does:

```php
$this->mergeConfigFrom(__DIR__.'/../../config/notifications.php', 'notifications');
```

This uses `array_replace_recursive()` to merge package defaults with project values. But if the project has `config/notifications.php`, the config system loads it as a standalone key — the merge does NOT add missing sub-keys from the package config.

**Example**: Package adds `import_failed` route to its `config/notifications.php`. Project has an older `config/notifications.php` with only 4 routes. The merged result still only has 4 routes — `import_failed` is silently dropped. Any code that tries to `config('notifications.routes.import_failed')` gets `null`, and the Notifier throws `"Notification route 'import_failed' not found"`.

## Detection

When a config route/feature works in tinker against the package copy but not at runtime:

```bash
php artisan tinker --execute="print_r(array_keys(config('notifications.routes')));"
```

If the output is missing routes that exist in `Package/piacore/config/notifications.php`, you have a project-level override blocking the merge.

Check for project `config/` files:

```bash
ls config/notifications.php 2>/dev/null && echo "OVERRIDE EXISTS"
```

## Fix

Update the project's config file directly to include whatever the package config has:

1. Copy new routes/keys from `Package/piacore/config/notifications.php` into `config/notifications.php`
2. Run `php artisan config:cache`
3. Restart the queue worker: `php artisan queue:restart`

The project config must be the **complete, authoritative source** — it replaces the package version entirely.

## The `stubParser()` trap

The package config uses `stubParser('database/import_completed')` calls in its `stubs` arrays. This function is defined via `require_once` in `PiaCoreServiceProvider::register()`. When `config:cache` runs, it loads config files before all providers are fully registered — so `stubParser()` is **not available** during config cache build.

**Symptom**: `php artisan config:cache` fails with:
```
Call to undefined function stubParser()
```

**Fix in project-level config**: Use plain strings instead of `stubParser()` calls:

```php
// ❌ Will crash during config:cache
'database' => stubParser('database/import_completed'),

// ✅ Works during config:cache
'database' => 'database/import_completed',
```

The `BaseNotification::getStub()` method resolves the path string the same way regardless — `stubParser()` just returns its input unchanged.

## Affected configs

| Config key | Project override? | Risk |
|---|---|---|
| `notifications` | `config/notifications.php` exists | Missing routes silently dropped |
| `cms` | `config/cms.php` exists | Missing field types silently dropped |
| `piacore` | `config/piacore.php` exists | Missing features silently disabled |
| `piapermission` | `config/piapermission.php` exists | Missing permissions cause 403 on new features |

If the project has any of these files, every new route/feature/permission added to the package must also be added to the project's copy.

## Prevention checklist

When adding a new notification route, config key, or permission to the PiaCore package:

1. Check if the project has a corresponding `config/<key>.php`
2. If yes → add the new entry to BOTH the package config AND the project config
3. Run `php artisan config:cache` and verify with tinker
4. Restart the queue worker if the new config is used by queue jobs
