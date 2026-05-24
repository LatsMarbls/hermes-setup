---
name: documentation-sync
description: Systematic audit and sync of project documentation against codebase state. Cross-references code (models, routes, controllers, services, enums, tests) against docs/ to find undocumented features, stale content, and outdated counts.
---

# Documentation Sync

## When to Use

Use this skill when:
- Asked to "update docs" or "check if docs are up to date"
- Asked "what's missing in the docs"
- Features were added and need documenting
- Test counts, routes, models, or architecture have changed

## Approach

### 1. Inventory the Codebase

Map everything that exists in code:

| What | Command |
|------|---------|
| Models | `search_files(target='files', pattern='*.php', path='app/Models')` |
| Controllers | `search_files(target='files', pattern='**/*Controller.php', path='app/Http/Controllers')` |
| Services | `search_files(target='files', pattern='**/*.php', path='app/Services')` |
| Routes | Read `routes/web.php` and `routes/api/v1.php` |
| Enums | `search_files(target='files', pattern='*.php', path='app/Enums')` |
| Notifications | `search_files(target='files', pattern='*.php', path='app/Notifications')` |
| Tests | `search_files(target='files', pattern='**/*Test.php', path='tests')` |

### 2. Inventory the Docs

List `docs/` directory, read README.md for index, then read each doc file.

### 3. Cross-Reference

Compare code against docs by category:

| Category | Code Source | Doc File |
|----------|-------------|----------|
| Models | `app/Models/*` | `docs/domain-model.md` |
| Routes/Features | `routes/web.php` | `docs/admin-panel.md` |
| API | `routes/api/v1.php` | `docs/api.md` |
| Controllers+Services | Controller files | `docs/architecture.md` |
| Enums | `app/Enums/**/*.php` | `docs/domain-model.md` |
| Notifications | `app/Notifications/*` | `docs/notifications.md` |
| Tests | `tests/**/*Test.php` | `docs/testing.md` |
| Improvement plan | All of the above | `docs/improvement-plan.md` |

### 4. Track Findings Live

Maintain a running checklist as you audit. Write discrepancies directly into `docs/improvement-plan.md` (or a notes file) as you find them:

- What doc is wrong → what the code actually shows
- Missing features that need a new doc or section
- Stale counts (tests, models) with before/after values
- Non-existent file references

This keeps you from having to re-read a file you already checked. Pattern: **read one doc → verify against code → log what's wrong → patch → move to next doc**.

Use `docs/improvement-plan.md` as the single source of truth for tracking — patch it as you go, mark items DONE immediately after patching the corresponding doc file.

### 5. Identify Gap Types

- **Undocumented features** — Code exists but no doc mentions it (e.g., import/export module)
- **Stale content** — Doc says X but code says Y (e.g., "19 tests" when there are 60)
- **Missing doc files** — New module needs its own file
- **Outdated improvement-plan** — Items marked "remaining" that are actually done
- **Wrong references** — Doc references a file/class that doesn't exist (e.g., `ImportCompleted` notification referenced but never created)

### 6. Update Systematically

- **New doc files** for wholly undocumented modules
- **Patch existing docs** — targeted find-and-replace for stale sections
- **Update `docs/improvement-plan.md`** — mark completed items DONE, add new ones
- **Update `docs/README.md`** — add new modules to Quick Facts table
- **Update `docs/domain-model.md`** — fix model count, add missing models

### Pitfalls

- Code is truth, not docs — always verify against actual source files
- `improvement-plan.md` is the most stale file; its "remaining" section is often wrong
- Test counts published in docs are almost always behind real counts — search for `assert[A-Z]` and `function test_` to get real numbers
- Not all controllers have routes wired — check `routes/web.php`, not just the controller directory
- Import/export routes may be centralized (`/import-export/*`) OR per-resource (`/employees/export`) — check the actual route file, don't assume
- Referenced classes in imports may not exist — verify each notification/controller reference
- Don't assume a feature is undocumented just because there's no dedicated doc file — check the admin-panel.md or api.md for brief mentions
- Polymorphic models (like `SeoMeta` for both Page and Career) are easy to miss in domain docs
- When PiaCore is present, check package routes too (`Package/piacore/routes/`) — CMS routes and other package-owned features may not appear in the project's route files
- Models, enums, controllers, and services may live in `Package/piacore/src/` under `PiaCore\\` namespace — don't assume all code is in `app/`
- **Must update `Package/piacore/KNOWLEDGE.md`** on any PiaCore package change — this is the canonical reference for all PiaCore patterns, contracts, commands, and conventions. If the package changed and KNOWLEDGE.md didn't, it's wrong.
- When features move from project to package, delete the project files afterward — stale project files with the old namespace cause autoloader confusion

### Verification

1. Re-read each modified file for formatting errors
2. Verify cross-references between docs (markdown links)
3. Confirm doc file count matches any aggregation in README.md or improvement-plan.md
4. Quick sanity: run `ls docs/ | wc -l` to confirm file tally

---

## Reference: HRIS-Specific Doc Patterns

See `references/hris-doc-architecture.md` for the detailed mapping of each doc file to the codebase features it should cover.
