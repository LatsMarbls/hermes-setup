---
name: piacore-import-handler-pattern
description: Standard pattern for PiaCore import handlers — thin classes with prepareRow() + importRow() only, plus controller wiring via importOptions()
---

# PiaCore Import Handler Pattern

## Structure

Import handlers implement `PiaCore\Contracts\Import\ImportHandler` with exactly **two public methods**:

```php
class EmployeeImport implements ImportHandler
{
    public function prepareRow(array $row): array      // transform display→DB values
    public function importRow(array $data): array       // store to database
}
```

## Rules

- **NO `notify()`** — package ImportJob handles notifications via Notifier (import_completed/failed)
- **NO class property caching** — use `static $var` inside methods instead
- **NO `$request` in constructor** — handlers are stateless. The request data is handled by ImportAction; handlers receive raw arrays via `prepareRow()` and `importRow()`
- **Enum mapping** via `resolveEnum($value, EnumClass::class, $default)` pattern
- **Handler is instantiated WITHOUT arguments:** `new EmployeeImport()` — no `$request` needed

## Controller Wiring

Handler is passed to `importOptions()` as the `$handler` param. The controller type-hints the **package-level ImportRequest**, not the entity-specific one:

```php
use App\\Http\\Requests\\Admin\\Employee\\EmployeeImportRequest;
use App\\Imports\\EmployeeImport;
use PiaCore\\Http\\Requests\\ImportRequest;

public function import(ImportRequest $request): RedirectResponse
{
    return app(ImportAction::class)($this->importOptions(
        request: $request,
        handler: new EmployeeImport(),           // stateless — no $request
        rule: EmployeeImportRequest::class,      // entity ImportRequest = row rules source
    ));
}
```

- **Type-hint**: `ImportRequest` (package) — avoids FormRequest resolution crash
- **$handler**: `new EmployeeImport()` — handler is stateless, no constructor args
- **$rule**: `EmployeeImportRequest::class` — class-string for rowRules/rowMessages extraction
- **Import handler and rule MUST be imported at top** of the controller file — never inline FQCNs like `\\App\\Imports\\...`

## resolveEnum() Pattern

```php
private function resolveEnum(mixed $value, string $enumClass, int $default): int
{
    if ($value === null || $value === '') return $default;
    if (is_int($value) || (is_numeric($value) && (int) $value > 0)) return (int) $value;

    static $maps = [];
    if (! isset($maps[$enumClass])) {
        $maps[$enumClass] = collect($enumClass::options())
            ->mapWithKeys(fn (array $o) => [strtolower($o['label']) => $o['value']])
            ->all();
    }
    return $maps[$enumClass][strtolower(trim((string) $value))] ?? $default;
}
```

## Position Resolution Pattern

```php
private function resolvePositionId(string $displayName): ?int
{
    static $positions = [];
    if (empty($positions)) {
        $positions = Position::query()->with('department')->get()
            ->mapWithKeys(fn ($p) => [
                $p->name . ($p->department ? " ({$p->department->name})\" : '') => $p->id,
            ])->all();
    }
    return $positions[$displayName] ?? null;
}
```

## importRow() defaults

Always use `??` with enum value constants for fallbacks:
```php
'type' => $data['type'] ?? EmployeeType::REGULAR->value,
'status' => $data['status'] ?? EmployeeStatus::ACTIVE->value,
'position_id' => ! empty($data['position_id']) ? (int) $data['position_id'] : null,
```

## Stubs

Project-specific notification stubs go in `resources/views/vendor/piacore/notifications/{channel}/{route_key}.stub`, not in the package.

## Common pitfalls

- **Don't type-hint entity-specific ImportRequest** in the controller method — use the package `ImportRequest`
- **Don't use inline FQCNs** for handler/rule — import them at the top
- **Don't pass `$request` to handler** — handlers are stateless (`new EmployeeImport()`, not `new EmployeeImport($request)`)

## Package-level ImportRequest extends Request, not FormRequest

`PiaCore\Http\Requests\ImportRequest` extends `Illuminate\Http\Request` (NOT `FormRequest`). This is deliberate:

- **FormRequest triggers resolving callbacks**: When a FormRequest subclass is resolved, `FormRequestServiceProvider` fires `resolving(FormRequest::class)` which calls `createFrom()` + `afterResolving(ValidatesWhenResolved::class)` which calls `validateResolved()`. These can crash (`FileNotFoundException`) on Windows/Herd because `convertUploadedFiles()` → `createFromBase()` checks `is_file()` on a stale PHP temp file path.

- **File validation handled by ImportAction**: ImportAction does its own file checks (`$file instanceof UploadedFile`, `$file->isValid()`, extension check, `$file->move()`). No FormRequest rules needed.

- **File access**: Always use `$request->files->get('file')` instead of `$request->file('file')`:
  ```php
  $file = $options->request->files->get('file');
  ```
  `$request->file('file')` triggers `convertUploadedFiles()` → `createFromBase()` which creates a NEW `UploadedFile` from a Symfony one, calling `is_file()` on the temp path. `$request->files->get('file')` reads from the raw ParameterBag without triggering this chain.

- **🚨 Resolving callback required**: Since ImportRequest extends `Request` (not `FormRequest`), the container creates a fresh empty instance when the controller type-hints it. The `FormRequestServiceProvider`'s `createFrom()` callback never fires. You MUST register this in `PiaCoreServiceProvider::boot()`:
  ```php
  $this->app->resolving(ImportRequest::class, function ($request, $app) {
      $current = $app['request'];
      if ($current && get_class($request) !== get_class($current)) {
          $request->initialize(
              $current->query->all(), $current->request->all(),
              $current->attributes->all(), $current->cookies->all(),
              $current->files->all(), $current->server->all(),
              $current->getContent()
          );
          $request->headers->replace($current->headers->all());
      }
  });
  ```

- **Row rules come from `$rule` param**: The entity-specific ImportRequest is passed as `$rule` in `importOptions()`. ImportAction instantiates it via `app()` and calls `rowRules()`/`rowMessages()`.

## Debugging silent failures

When the import appears to succeed ("Import queued") but nothing is processed:

1. **Check `ImportJob::handle()` skip logic**: The skip check was originally hardcoded for Employee fields (`first_name`/`last_name`/`email`). This caused ALL rows to be skipped for Department, Position, Holiday, Career imports. Use the generic check:
   ```php
   if (empty(array_filter($data, fn ($v) => $v !== null && $v !== ''))) {
       continue;
   }
   ```

2. **Queue dispatch not working**: If `ImportJob::dispatch()` silently fails (no job in `jobs` table, no error in log), the `PendingDispatch::__destruct()` destructor may be firing when deferred service providers aren't fully available. Debug with `dd()` at the top of ImportAction to verify the request has the file:
   ```php
   dd([
       'request_class' => get_class($options->request),
       'files_count' => $options->request->files->count(),
       'files_keys' => array_keys($options->request->files->all()),
       'file' => $options->request->files->get('file'),
   ]);
   ```

3. **Synchronous test**: Set `QUEUE_CONNECTION=sync` and call `$job->handle()` directly in ImportAction to isolate whether the issue is in queue dispatching or import processing.
