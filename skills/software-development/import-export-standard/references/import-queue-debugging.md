# Import Queue Debugging

## Symptom: jobs table stays at 0 after dispatch

`ImportJob::dispatch(...)` returns "Import queued" but nothing appears in the `jobs` table.

**Checklist:**

1. **Restart the worker** — every time you change package code (ImportAction, ImportJob, etc.), the running worker needs to be restarted:
   ```bash
   php artisan queue:restart
   php artisan queue:work
   ```

2. **Clear caches** — Laravel's optimized classmap may have stale references:
   ```bash
   php artisan optimize:clear
   ```

3. **Check the jobs table** exists:
   ```bash
   php artisan tinker
   >>> Schema::hasTable('jobs')
   ```

4. **Test with a minimal job** to isolate your queue config from our code:
   ```bash
   php artisan tinker
   >>> Bus::dispatch(new class implements ShouldQueue { use Dispatchable, InteractsWithQueue, Queueable, SerializesModels; public function handle() { info('queue works'); } });
   >>> DB::table('jobs')->count();
   ```
   If this produces 0, the issue is your Laravel queue configuration — not this package.

5. **Check `.env` values:**
   - `QUEUE_CONNECTION=database`
   - `DB_QUEUE_CONNECTION` (optional, defaults to default DB)

## Why not Bus::dispatch()?

`Bus::dispatch()` was tried as an alternative to `ImportJob::dispatch()` because both `BusServiceProvider` and `QueueServiceProvider` are `DeferrableProvider`. The theory was that `PendingDispatch::__destruct()` fires during script shutdown when deferred providers might not resolve. **But standard `ImportJob::dispatch()` is what we ship.** If the queue doesn't work on your environment, debug the queue setup separately — the package code is correct Laravel.

## Symptom: FileNotFoundException for PHP temp file

```
The file "C:\Users\latre\AppData\Local\Temp\phpXXXX.tmp" does not exist
```

**Root cause:** This happens when ANY FormRequest subclass is resolved by the container. The
`FormRequestServiceProvider` fires `createFrom()` which creates a new request instance
with a fresh FileBag, THEN auto-validation calls `allFiles()` → `convertUploadedFiles()` →
`UploadedFile::createFromBase($file)` → `new UploadedFile(path, ..., $test=false)` →
`File::__construct(path, $checkPath=true)` → `is_file()`.

On Windows+Herd the PHP temp file reference can become stale between request creation and
FormRequest resolution. The exact mechanism is environment-specific but the fix is:

**Fix:** `ImportRequest` extends `Request` (not `FormRequest`) and ImportAction uses
`$request->files->get('file')` to grab the file from the raw ParameterBag without
triggering the conversion chain.

## Symptom: ImportRequest is empty (files_count = 0)

When `dd()` shows `files_count => 0` and `file => null`, the ImportRequest is a brand new empty instance — the container created it via reflection and never populated it with the current HTTP request data.

**Root cause:** `ImportRequest` extends `Request` (not `FormRequest`). The `FormRequestServiceProvider` only fires `resolving(FormRequest::class)` callbacks, not `Request` ones. So `createFrom()` is never called.

**Fix:** Register a `resolving(ImportRequest::class)` callback in `PiaCoreServiceProvider::boot()`:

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

## Debugging checklist

When "Import queued" shows but nothing happens:

1. **DD the request** — verify the file actually arrives:
   ```php
   dd([
       'request_class' => get_class($options->request),
       'files_count' => $options->request->files->count(),
       'file' => $options->request->files->get('file'),
   ]);
   ```

2. **Test with `QUEUE_CONNECTION=sync`** — bypasses the queue entirely. If it still fails, the issue is in handle() or the request data, not the dispatch.

3. **Check ImportJob skip logic** — the row-skip check was historically hardcoded for Employee fields only. Verify it uses:
   ```php
   if (empty(array_filter($data, fn ($v) => $v !== null && $v !== ''))) { continue; }
   ```

4. **Check `storage/logs/laravel.log`**:
   ```bash
   grep "ImportJob\|ImportAction" storage/logs/laravel.log | tail -20
   ```

5. **Dump `handle()` directly** — bypasses queue entirely:
   ```php
   (new ImportJob(filePath: $filePath, handlerClass: ..., rules: ..., messages: ..., adminId: ...))->handle();
   ```
   If it throws, you'll see the error on the page.

6. **Restart worker after every package code change**:
   ```bash
   php artisan queue:restart
   php artisan queue:work
   ```

7. **Clear caches** after changing package files:
   ```bash
   php artisan optimize:clear
   ```

