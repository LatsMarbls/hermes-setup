# New PiaCore Project Gotchas

Collected from Piana Trader bootstrap sessions — check these when setting up a new project on PiaCore.

## 1. AUTH_ADMIN_MODEL env var

The auth config (`config/auth.php`) defaults to `PiaCore\Models\Admin::class` for the `admins` provider:

```php
'admins' => [
    'driver' => 'eloquent',
    'model' => env('AUTH_ADMIN_MODEL', PiaCore\Models\Admin::class),
],
```

This means `auth('admin')->user()` returns the **PiaCore** model, NOT `App\Models\Admin`. If `App\Models\Admin` extends the PiaCore one and adds relationships (alerts, watchlists, portfolios), those won't work.

**Fix:** Set in `.env`:
```
AUTH_ADMIN_MODEL=App\Models\Admin
```

## 2. Admin role defaults to NULL

The `admins` table `role` column allows NULL. PiaCore's `isSuperAdmin()` normalizes the role and compares against `AdminRoles::SUPER_ADMIN`. When role is NULL, it returns false, so `hasPermission()` also returns false for ALL permissions.

**Fix in seeder:**
```php
Admin::create([
    'email' => 'admin@example.com',
    'password' => bcrypt('password'),
    'role' => AdminRole::SUPER_ADMIN,  // NOT null!
]);
```

## 3. Permission middleware registration

Admin routes use `can-*` middleware strings. These need aliases in `bootstrap/app.php`:

```php
use App\Http\Middleware\CheckAdminPermission;

->withMiddleware(function (Middleware $middleware): void {
    $middleware->alias([
        'can-view-dashboard' => CheckAdminPermission::class.':view-dashboard',
        'can-search-stocks' => CheckAdminPermission::class.':search-stocks',
        // ... one per permission in your routes
    ]);
})
```

Middleware class:
```php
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

Permissions defined in `config/piapermission.php`:
```php
return [
    'view-dashboard' => ['roles' => [AdminRole::SUPER_ADMIN->value, AdminRole::TRADER->value]],
    // ...
];
```

## 4. Inertia v3 Form Component (PiaCore Login)

Inertia v3's `<Form>` component uses **DOM-based form data collection**. It reads input values via `FormData` on submit using the `name` attribute.

**CORRECT pattern:**
```vue
<Form
    :action="store.form().action"
    :method="store.form().method"
    v-slot="{ errors, processing }"
>
    <Input name="email" />
    <Input name="password" type="password" />
</Form>
```

**WRONG pattern (v-bind leaks data as HTML attrs):**
```vue
<Form v-bind="store.form()" v-slot="{ errors, processing }">
```

Store shape:
```ts
export const store = {
    form: () => ({ action: '/login', method: 'post' }),
};
```

The Form slot exposes: `errors`, `hasErrors`, `processing`, `progress`, `wasSuccessful`, `recentlySuccessful`, `isDirty`, `reset`, `clearErrors`, `setError`, `submit`, `defaults`, `getData`. Note: `data` and `setData` are from `useForm()` composable, NOT from the `<Form>` component slot.

## 5. Frontend components

Use shadcn/vue Reka UI components from `@/components/ui/` for all Vue pages. Available: Button, Input, Label, Card, Badge, Checkbox, Select, Dialog, DropdownMenu, Separator, Spinner, Sidebar. Always prefer these over raw HTML or custom CSS wrappers.
