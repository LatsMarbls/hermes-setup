# HRIS Doc Architecture Reference

This file maps each doc in `docs/` to the codebase features it should document. Use when auditing docs for completeness.

## Doc File → Feature Mapping

| Doc File | Covers | Common Gaps to Check |
|----------|--------|----------------------|
| `README.md` | System overview, quick facts table | Missing modules in quick facts |
| `quickstart.md` | Setup instructions | Usually stable |
| `architecture.md` | Stack, dual-guard auth, route structure, frontend layout | Missing new service classes, controllers |
| `domain-model.md` | 28 models across 8 domains | Missing models (SeoMeta is often overlooked since it's polymorphic), stale model count |
| `admin-panel.md` | All admin modules | Missing Import/Export, Career salary format (Fixed/Range), CareerStatus enum, SEO metadata scope |
| `api.md` | Employee API V1 endpoints | Missing endpoints (holidays, attendance logs, KPI, payout configs) |
| `payroll.md` | Payroll engine, contributions, lifecycle | Missing `is_paid` holiday field impact on calculations |
| `cms.md` | CMS blocks, templates, adding blocks | Usually thorough, check file paths mentioned match actual code |
| `search.md` | SearchConfig trait, scopeSearch | Usually stable |
| `testing.md` | Test suite guide | Stale test counts! Always re-scan tests/ |
| `notifications.md` | Notifier pattern, channels | Missing new notification types (PayrollFailed, NewRequestSubmitted) |
| `improvement-plan.md` | Completed/remaining work | Most stale file — items marked "remaining" may be done, counts outdated |
| `import-export.md` | CSV import/export module | New file — check route structure (should be per-resource like `/employees/export`, not centralized `/import-export/*`). Verify `ImportCompleted` notification class exists. |

## Last Full Audit

Last systematic audit: **May 24, 2026** — all docs cross-referenced against codebase. See `docs/improvement-plan.md` for detailed findings.

## Known Staleness Indicators (check these first)

1. **testing.md** — test counts drift with every new feature. Re-scan `tests/` directory for `assert[A-Z]` (assertions) and `function test_|#[Test]` (test methods)
2. **improvement-plan.md** — "Remaining" section is frequently wrong. Cross-check every item against actual code state.
3. **domain-model.md** — most likely to be missing new models/enums, especially polymorphic ones (SeoMeta)
4. **admin-panel.md** — import/export routes should be per-resource (`/employees/export`), not centralized
5. CMS docs — CMS module now lives in PiaCore package, not the project. Check `Package/piacore/routes/` and `Package/piacore/src/` for module state

## Quick Audit Script

To check for stale test counts:
```
tests/ — search for `assert[A-Z]` (assertions) and `function test_|#\[Test\]` (test methods)
```

To find undocumented models:
```
app/Models/*.php — compare list against domain-model.md tables
```

To find undocumented routes:
```
routes/web.php — compare resource groups against admin-panel.md sections
```
