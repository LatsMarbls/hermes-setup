# Package Migration Conflicts

When extracting features from a project into the PiaCore package, migration overlaps are the #1 source of test-time breakage.

## The Problem

You end up with **two or more migrations** that try to `Schema::create()` the same table:

```
database/migrations/                           Package/piacore/database/migrations/
├── 2026_05_19_000001_create_pages_table.php   ├── 2026_05_24_000001_create_pages_table.php
                                                └── 2026_06_01_000001_create_cms_pages_table.php
```

- The **project copy** already ran in a previous batch (e.g. batch 4) on the real DB.
- The **package copy** is `Pending` — never ran because the table already exists.
- But **tests use SQLite `:memory:`** and run ALL migrations from scratch in timestamp order. The package migration hits `table "pages" already exists` and crashes.

## Expected error pattern

```
SQLSTATE[HY000]: General error: 1 table "pages" already exists
```

## Root cause branches

### Branch A — Old project migration + new package migration (this session)
The table was originally created by a project migration. When you move the feature into PiaCore, the package's migration tries to `create` it again.

### Branch B — Superceded package migrations (also this session)
You iterate on the package's own migrations (v1 then v2). Both create the same table but the older one lacks a guard. In tests (full migration run from scratch), the older one crashes before the newer guarded one ever runs.

## Fix pattern: hasTable guard

Every package migration that creates a table should guard with `Schema::hasTable()`:

```php
public function up(): void
{
    if (Schema::hasTable('pages')) {
        return;
    }

    Schema::create('pages', function (Blueprint $table) {
        // ...
    });
}
```

Apply to each migration in the chain — the oldest one runs first, so it needs the guard most.

## Detection flow

After any extraction or new package migration:

```bash
php artisan migrate:status
```

Look for **Pending** migrations whose table name already exists in the **Ran** list. Those will crash on fresh test DBs.

Also test with in-memory SQLite early:

```bash
php artisan test --filter=ExampleTest
```

If it fails with `table "X" already exists`, you've got a migration collision.

## Prevention checklist

When adding a new migration to the PiaCore package:

1. Check if any **previous** migration (project or package) already creates that table.
2. If yes → add `Schema::hasTable('table_name')` guard AND `Schema::hasColumns()` guard if altering.
3. If the table is new → still consider adding the guard for forward-compatibility when this migration eventually coexists with a project-level copy.

## Composer / vendor sync for local package development

You develop in `Package/piacore/` but PHP runs from `vendor/latsmarbls/piacore/`. Two approaches to keep them in sync:

### Option A — Path repository (preferred)

In the project's `composer.json`:

```json
"repositories": [
    {
        "type": "vcs",
        "url": "https://github.com/LatsMarbls/piacore.git"
    },
    {
        "type": "path",
        "url": "Package/piacore",
        "options": {
            "symlink": true
        }
    }
],
"require": {
    "latsmarbls/piacore": "*"
}
```

Then `composer update latsmarbls/piacore` links the local directory. The `*` constraint ensures the path repo matches.

### Option B — Manual sync (fallback)

```bash
cp -r Package/piacore/src/* vendor/latsmarbls/piacore/src/
cp -r Package/piacore/config/* vendor/latsmarbls/piacore/config/
cp -r Package/piacore/database/* vendor/latsmarbls/piacore/database/
# etc. for stubs, routes, resources
```

Then clear and rediscover:

```bash
rm -f bootstrap/cache/packages.php bootstrap/cache/services.php bootstrap/cache/*.tmp
php artisan package:discover
```

### VCS URL mismatch

If the project's `composer.json` `repositories[].url` points to the wrong GitHub account (e.g. `Havennnn/piacore` instead of `LatsMarbls/piacore`), `composer update` fetches stale code. Always verify the VCS URL matches your package's actual GitHub remote (`git remote -v`).

## Verification

After syncing and before committing:

```bash
diff -rq Package/piacore/src/ vendor/latsmarbls/piacore/src/
# Should show no differences (or only expected ones)
```

## Pre-existing test failure verification

When tests fail after a change, confirm the failures are YOUR regression vs pre-existing:

```bash
# 1. Stash your changes
git stash

# 2. Run the failing tests on original code
php artisan test --filter="FailingTestName"

# 3. Pop changes back
git stash pop

# 4. Run the same tests again
php artisan test --filter="FailingTestName"
```

If the same tests fail BEFORE and AFTER your changes, they're pre-existing — not your regression. Don't chase them. Document that you verified them and move on.

This avoids wasting time fixing auth/2FA/Fortify config tests that were broken before you touched anything.
