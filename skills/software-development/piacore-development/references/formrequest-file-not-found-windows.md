# FormRequest FileNotFoundException on Windows/Herd

## Symptom

`FileNotFoundException: The file "C:\Users\latre\AppData\Local\Temp\phpXXXX.tmp" does not exist` when using any FormRequest subclass as a controller type-hint.

## Stack trace

```
File.php:36           → is_file() check fails
UploadedFile.php:75   → parent::__construct($path, \UPLOAD_ERR_OK === $this->error)
UploadedFile.php:134  → createFromBase()
InteractsWithInput.php:205 → convertUploadedFiles()
InteractsWithInput.php:187 → allFiles()
InteractsWithInput.php:88  → all()
FormRequest.php:143  → validationData() = $this->all()
FormRequest.php:121  → createDefaultValidator()
```

## Root cause

When a FormRequest subclass is resolved from the container:

1. `FormRequestServiceProvider::boot()` registers two callbacks:
   - `resolving(FormRequest::class)` → calls `FormRequest::createFrom($app['request'], $request)` which copies ALL data (including files) from the original request to the new FormRequest instance.
   - `afterResolving(ValidatesWhenResolved::class)` → calls `validateResolved()` which triggers validation.

2. `validateResolved()` → `createDefaultValidator()` → `validationData()` → `all()` → `allFiles()` → `convertUploadedFiles()` → `UploadedFile::createFromBase($file)`

3. `createFromBase($file)` creates a NEW `Illuminate\Http\UploadedFile` from the Symfony `UploadedFile`. It calls `new static($file->getPathname(), ..., $test=false)` which passes `$checkPath=true` → `is_file($path)`.

4. On Windows/Herd, the PHP temp file (`phpXXXX.tmp`) no longer exists when this check runs. This may be caused by:
   - PHP cleaning up the temp file between request creation and FormRequest resolution
   - Herd's PHP process managing temp files differently than expected
   - The `createFrom()` copying files to a new instance causing the temp reference to become stale

## Fix

**Use `$request->files->get('file')` instead of `$request->file('file')`**

- `$request->files->get('file')` reads from the raw `ParameterBag` without triggering `convertUploadedFiles()`.
- `$request->file('file')` calls `allFiles()` → `convertUploadedFiles()` which can crash.

**Use a plain `Request` subclass as the controller type-hint**

Create a base ImportRequest that extends `Illuminate\Http\Request` (NOT `FormRequest`):

```php
class ImportRequest extends Request
{
    //
}
```

This avoids the FormRequest resolution callbacks entirely. File validation is handled manually in the action.

## Background

This issue is specific to Windows with Herd (or similar PHP-for-Windows setups). On Linux/Mac with PHP-FPM or similar, the temp files persist correctly and this crash doesn't occur. The `$request->files->get('file')` workaround is safe to use everywhere.

The file validation rules (`required`, `file`, `mimes`, `max`) are handled by ImportAction:
- `$file instanceof UploadedFile` — checks that a file was uploaded
- `$file->isValid()` — checks for upload errors
- Extension check — validates csv/xlsx
