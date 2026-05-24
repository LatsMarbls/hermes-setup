# Admin Auth & Permissions Setup

## Auth Model Override
Set in `.env` to use the App Admin model (which extends PiaCore\Admin) so app-specific relationships work:
```
AUTH_ADMIN_MODEL=App\Models\Admin
```
Without this, `auth('admin')->user()` returns `PiaCore\Models\Admin` — missing `alerts()`, `watchlists()`, `portfolios()` etc.

## Admin Role Must Be Set
Admins without a role get NULL after cast → `isSuperAdmin()` false → all `hasPermission()` calls false → 403 on every route.
```php
$admin->update(['role' => 'super_admin']);
```
Or set in the seeder/migration.

## Permission Middleware Pattern
Create `app/Http/Middleware/CheckAdminPermission.php`:
```php
class CheckAdminPermission
{
    public function handle(Request $request, Closure $next, string $permission): Response
    {
        abort_unless($request->user('admin')?->hasPermission($permission), 403);
        return $next($request);
    }
}
```

Register parameterized aliases in `bootstrap/app.php`:
```php
$middleware->alias([
    'can-view-dashboard' => CheckAdminPermission::class.':view-dashboard',
    'can-search-stocks' => CheckAdminPermission::class.':search-stocks',
    // ... one per route permission
]);
```

Route usage:
```php
Route::get('/dashboard', [DashboardController::class, 'index'])
    ->middleware('can-view-dashboard')
    ->name('dashboard');
```

## Permission Definitions
Create `config/piapermission.php`:
```php
return [
    'view-dashboard' => ['roles' => [AdminRole::SUPER_ADMIN->value, AdminRole::TRADER->value], 'label' => 'View Dashboard'],
    // ... per application feature
];
```

## Frontend Conventions (shadcn)
- All Vue pages use shadcn/vue components from `@/components/ui/`
- Authenticated pages use `AppLayout` from `@/layouts/AppLayout.vue`
- Pages at `resources/js/pages/Admin/{Feature}/{View}.vue` (lowercase `pages/`)
- Import pattern: `import { Card, CardContent, CardTitle } from '@/components/ui/card'`
- Stock charts use Lightweight Charts: `npm install lightweight-charts`
```ts
import { createChart, ColorType } from 'lightweight-charts';
const chart = createChart(container, { layout: { background: { type: ColorType.Solid, color: '#ffffff' } } });
chart.addCandlestickSeries({ upColor: '#22c55e', downColor: '#ef4444' }).setData(history);
```
