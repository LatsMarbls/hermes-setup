# PiaCore Admin Permission Middleware

## Problem

PiaCore admin routes use string middleware like `can-view-dashboard`, `can-search-stocks`, `can-create-watchlist`, etc. These need to be registered as middleware aliases in `bootstrap/app.php` or they'll cause `BindingResolutionException: Target class [can-view-dashboard] does not exist.`

## Solution

### 1. Create the permission middleware

`app/Http/Middleware/CheckAdminPermission.php`:

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

class CheckAdminPermission
{
    public function handle(Request $request, Closure $next, string $permission): Response
    {
        $admin = $request->user('admin');
        abort_unless($admin && $admin->hasPermission($permission), 403);
        return $next($request);
    }
}
```

### 2. Register all can-* aliases

In `bootstrap/app.php`, inside the `withMiddleware` callback:

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->alias([
        'can-view-dashboard' => CheckAdminPermission::class.':view-dashboard',
        'can-search-stocks' => CheckAdminPermission::class.':search-stocks',
        'can-view-stock' => CheckAdminPermission::class.':view-stock',
        'can-list-watchlists' => CheckAdminPermission::class.':list-watchlists',
        'can-create-watchlist' => CheckAdminPermission::class.':create-watchlist',
        'can-update-watchlist' => CheckAdminPermission::class.':update-watchlist',
        'can-delete-watchlist' => CheckAdminPermission::class.':delete-watchlist',
        'can-view-portfolio' => CheckAdminPermission::class.':view-portfolio',
        'can-create-transaction' => CheckAdminPermission::class.':create-transaction',
        'can-update-transaction' => CheckAdminPermission::class.':update-transaction',
        'can-delete-transaction' => CheckAdminPermission::class.':delete-transaction',
        'can-list-alerts' => CheckAdminPermission::class.':list-alerts',
        'can-create-alert' => CheckAdminPermission::class.':create-alert',
        'can-update-alert' => CheckAdminPermission::class.':update-alert',
        'can-delete-alert' => CheckAdminPermission::class.':delete-alert',
        'can-run-screening' => CheckAdminPermission::class.':run-screening',
        'can-save-criteria' => CheckAdminPermission::class.':save-criteria',
        'can-view-reports' => CheckAdminPermission::class.':view-reports',
        'can-generate-reports' => CheckAdminPermission::class.':generate-reports',
        'can-export-data' => CheckAdminPermission::class.':export-data',
        'can-import-data' => CheckAdminPermission::class.':import-data',
        'can-manage-notifications' => CheckAdminPermission::class.':manage-notifications',
        'can-manage-settings' => CheckAdminPermission::class.':manage-settings',
    ]);
})
```

The `ClassName:param` pattern passes `param` as the first argument after `$next` to the `handle()` method. This avoids needing 23 separate middleware classes.

### 3. Configure permissions

Permissions are defined in `config/piapermission.php`:

```php
return [
    'view-dashboard' => ['roles' => ['super_admin', 'admin']],
    'search-stocks' => ['roles' => ['super_admin', 'admin']],
    // ...
];
```

## Difference from Laravel's built-in `can` middleware

Laravel's `can:ability` middleware checks Gates/Policies via `Gate::authorize()`. PiaCore's permission system checks against the `config('piapermission')` role-based config via `Admin::hasPermission()`. They're different systems — use the `can-*` alias pattern for PiaCore admin permissions.
