# Inertia v3 Form Component & PiaCore Integration

## Key Inertia v3 `<Form>` Behavior

Inertia v3's `<Form>` component uses **DOM-based data collection** via `FormData`, NOT scoped-slot `data`/`setData` like `useForm()` composable.

The slot provides: `{ errors, processing, hasErrors, progress, wasSuccessful, recentlySuccessful, isDirty, reset, submit, clearErrors, setError, touch, valid, invalid, touched, validate }`

**NO `data` or `setData` in the slot scope.** Those belong to `useForm()` only.

## Correct Pattern

```vue
<Form
    :action="'/login'"
    :method="'post'"
    :reset-on-success="['password']"
    v-slot="{ errors, processing }"
>
    <!-- Inputs MUST have 'name' attributes — Form collects via FormData -->
    <input name="email" type="email" required />
    <input name="password" type="password" required />
    <InputError :message="errors.email" />
    <button type="submit" :disabled="processing">Log in</button>
</Form>
```

## Common Mistakes

### ❌ WRONG: `v-bind="store.form()"` leaking data as HTML attrs
```vue
<Form v-bind="store.form()" v-slot="{ errors, processing }">
```
This spreads `{ email, password, remember }` as HTML attributes on `<form>`:
`<form email="" password="" remember="false">` — breaks submission.

### ✅ CORRECT: Explicit `:action` / `:method` props
```vue
<Form :action="store.form().action" :method="store.form().method" v-slot="{ errors, processing }">
```

### `store.form()` should only return action/method
```ts
export const store = {
    form: () => ({ action: '/login', method: 'post' }),
};
```

## PiaCore Page Resolution (resolve-pages.ts)

Located in `vendor/latsmarbls/piacore/resources/js/resolve-pages.ts`.

Resolution order:
1. App pages (`resources/js/pages/`) — `setAppPages()` via `import.meta.glob`
2. Case-insensitive lookups on app pages
3. Package pages (`vendor/latsmarbls/piacore/resources/js/pages/`)
4. Case-insensitive lookups on package pages
5. Suffix matching as fallback
6. Throws `[PiaCore] Inertia page not found`

### Setting Up in app.ts
```ts
const appPages = import.meta.glob<DefineComponent>('./pages/**/*.vue');
setAppPages(appPages);

createInertiaApp({
    resolve: resolvePage,
    setup({ el, App, props, plugin }) {
        createApp({ render: () => h(App, props) })
            .use(plugin)
            .mount(el);
    },
});
```

## Permission Middleware for Piana Trader

In Laravel 13, middleware aliases go in `bootstrap/app.php`:

```php
$middleware->alias([
    'can-view-dashboard' => CheckAdminPermission::class.':view-dashboard',
    // ...
]);
```

The middleware receives the permission as a parameter:

```php
public function handle(Request $request, Closure $next, string $permission): Response
{
    $admin = $request->user('admin');
    abort_unless($admin && $admin->hasPermission($permission), 403);
    return $next($request);
}
```

### Required Config
- `config/piapermission.php` — maps permission names to admin roles
- `config/stock.php` — stock data sources, indices, cache TTLs
- `.env` — `AUTH_ADMIN_MODEL=App\Models\Admin` so custom relationships (alerts, watchlists, etc.) work on the authenticated admin

### shadcn Components Available
Components in `resources/js/components/ui/`:
avatar, badge, button, card, checkbox, dialog, dropdown-menu, input, input-otp, label, select, separator, sidebar, spinner
