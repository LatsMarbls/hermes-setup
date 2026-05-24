# Laravel Codebase Audit Checklist

## Layer 1: Project Discovery
- [ ] `composer.json` — version, packages, scripts
- [ ] `package.json` — frontend tooling
- [ ] `.env.example` — documented variables
- [ ] `phpunit.xml` — DB connection, test config
- [ ] `README.md` — project purpose
- [ ] codegraph initialized and indexed (if available)
- [ ] Language breakdown & file counts

## Layer 2: Model Security & Schema
- [ ] No sensitive fields in `$fillable` (password, role, is_admin, permissions)
- [ ] `$hidden` covers password, remember_token, two_factor_secret
- [ ] `password` cast is `'hashed'`
- [ ] Enums have correct cast in `$casts`
- [ ] Monetary columns use `'decimal:2'` cast
- [ ] Every fillable column exists in migration schema
- [ ] Every foreign key has a relationship method
- [ ] Soft deletes have `$casts['deleted_at' => 'datetime']` or trait

## Layer 3: Architecture
- [ ] No service classes > 300 lines (examine > 500)
- [ ] Controllers are thin (delegate to services)
- [ ] Consistent route middleware and naming conventions
- [ ] Consistent return types on controller methods
- [ ] Route files grouped logically (admin, api, web)
- [ ] No boilerplate test rot (starter kit tests that reference removed routes)

## Layer 4: Test Coverage
- [ ] Critical modules have feature tests
- [ ] Financial/billing calculations have unit tests
- [ ] Floats use assertEqualsWithDelta for monetary values
- [ ] Bracket boundary tests use values clearly inside ranges
- [ ] Auth flows have integration tests
- [ ] Test assertions match actual response envelope (`success` key present? Different between endpoints?)
- [ ] No test asserts `assertJsonPath('success', true)` on endpoints that return CollectionResponse (no `success` key)

## Layer 5: Implementation Discovery
- [ ] No phantom method calls: `->search()`, `->filter()`, etc. that call non-existent scopes
- [ ] All `->search()` calls have a corresponding `scopeSearch` or `Builder::macro`
- [ ] CI uses `composer test` or equivalent script (not raw `./vendor/bin/phpunit`)
- [ ] Lint runs before tests in CI
- [ ] npm/composer dependencies cached between CI runs
- [ ] `npm ci` for deterministic installs (not `npm i`)
- [ ] Static analysis step (PHPStan, Psalm) configured
- [ ] `.env.example` is source of truth for all required config vars
- [ ] PHP 8.4/8.5 matrix strategy if applicable
