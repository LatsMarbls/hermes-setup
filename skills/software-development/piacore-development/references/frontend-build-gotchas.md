# PiaCore Frontend Build Gotchas

## The piacore:install .ts trap

`php artisan piacore:install`'s `configureFrontend()` silently skips ALL frontend config if the project uses `.js` files instead of `.ts`. Every `patch*` method checks `if (! File::exists($path)) { return; }` — so `vite.config.ts`, `app.ts`, `ssr.ts`, `tsconfig.json`, `types/auth.ts` must all exist or nothing happens.

**Solution**: Create `.ts` files manually (renaming `.js` is fine on Windows — vite doesn't care about extension).

## The stub avalanche

PiaCore's Vue pages import heavily from project-level files (`@/components/ui/*`, `@/routes/*`, `@/layouts/*`). These are NOT included in the PiaCore package. The full dependency graph:

```
resources/js/
├── app.ts                        # Inertia bootstrap (must call setAppPages)
├── ssr.ts                        # SSR mirror
├── lib/utils.ts                  # cn() helper
├── types/auth.ts                 # User, Auth, AuthRole types
├── types/index.ts                # PageProps, BreadcrumbItem
├── routes/
│   ├── index.ts                  # dashboard, login, logout
│   ├── login.ts                  # store
│   ├── password.ts               # request, update, email
│   ├── password/confirm.ts       # store
│   ├── admins.ts                 # list, create, edit, index, resetPassword, store
│   ├── profile.ts                # edit, update, appearance, password, changePassword
│   ├── verification.ts           # send
│   ├── reset-password.ts         # reset
│   ├── settings.ts               # appearance
│   └── two-factor/login.ts       # store
├── layouts/
│   ├── AuthLayout.vue
│   └── AppLayout.vue             # sidebar nav + slot
├── components/
│   ├── InputError.vue
│   ├── TextLink.vue
│   ├── Heading.vue
│   ├── AppearanceTabs.vue
│   ├── AppShell.vue
│   ├── AppContent.vue
│   ├── AppSidebar.vue
│   ├── AppSidebarHeader.vue
│   ├── NavUser.vue
│   └── ui/
│       ├── button/  (index.ts + Button.vue)
│       ├── input/
│       ├── label/
│       ├── card/
│       ├── badge/
│       ├── spinner/
│       ├── checkbox/
│       ├── dialog/
│       ├── dropdown-menu/
│       ├── select/
│       ├── sidebar/
│       ├── avatar/
│       ├── separator/
│       └── input-otp/
```

## Efficient stub creation pattern

Use execute_code to bulk-create stubs. The `defineProps` in `<script setup>` without `lang="ts"` must use the options-object form, not type-based:

```vue
<!-- ❌ Won't compile without lang="ts" -->
<script setup>
defineProps<{ message?: string }>()
</script>

<!-- ✅ Works without lang="ts" -->
<script setup>
defineProps({ message: { type: String, default: '' } })
</script>
```

## Build error quick reference

- `[UNLOADABLE_DEPENDENCY]` → missing file at the import path
- `[MISSING_EXPORT]` → file exists but doesn't export the named symbol
- `[UNRESOLVED_IMPORT]` → .vue file referenced by index.ts doesn't exist
- `Failed to load TypeScript` → `npm install -D typescript`
- `Failed to resolve import source "reka-ui"` → `npm install reka-ui`
- `View [app] not found` → missing `resources/views/app.blade.php` **OR stale view cache** (if file was created after first request, `php artisan view:clear` fixes it)

## Inertia v3.2.0 createInertiaApp crash on Windows

`createInertiaApp` in v3.2.0 has a code path that calls `Promise.all([resolveComponent(componentName), decryptHistory()])`. If `resolveComponent(name)` resolves to `null` or `undefined`, the `.component` access on line ~212960 crashes with `Cannot read properties of null (reading 'component')`. This happens BEFORE `setup()` is called, so the page is totally blank — no JS errors in console.

**Fix**: Always wrap resolveComponent to return a fallback:
```ts
const safeResolve = async (name) => {
  try {
    const page = await resolvePage(name);
    if (!page || !page.default) {
      return { default: { template: '<div>Page not found: ' + name + '</div>' } };
    }
    return page;
  } catch {
    return { default: { template: '<div>Page error: ' + name + '</div>' } };
  }
};
```

**Root cause**: The `p(m.component, m)` call in Inertia's internal code doesn't guard against null/undefined from resolve. The `.catch` handler on `createInertiaApp()` can catch this, but by then `setup()` was never called — nothing mounts.

## Windows case-insensitive FS → duplicate JS chunks

On Windows, `import.meta.glob('./pages/**/*.vue')` also matches `./Pages/**/*.vue` because the filesystem is case-insensitive. If:
- Your app has `resources/js/Pages/Auth/Login.vue` (uppercase P)
- PiaCore vendor has `resources/js/pages/Auth/Login.vue` (lowercase p)

Then BOTH glob patterns capture the SAME file on disk, producing TWO Login-*.js chunks (same source, different dep hashes). The first chunk's dependency refs may be stale.

**Fix options**:
1. **Delete the app's override** — removes the duplicate entirely (PiaCore's version serves)
2. **Use consistent casing** — keep `pages/` (lowercase) to match PiaCore's convention
3. **Rename the app dir** — `mv Pages pages` on Windows, then update all imports

**Detection**: After `npm run build`, check `ls public/build/assets/Login-*.js` — if 2+ files exist, you have duplicates.

## `composer run dev` kills vite on Windows (`pcntl` required)

`php artisan pail` requires the `pcntl` PHP extension, which is NOT available on Windows. When `composer.json` has a dev script like:
```json
"dev": [
    "npm run dev",
    "php artisan pail --kill-others"
]
```
pail crashes immediately, and with `--kill-others`, it kills the concurrently-managed vite process too. Leaves `public/hot` pointing to a dead server.

**Fix**: Remove pail from the dev script. Run vite separately:
```json
"dev": "npm run dev"
```
Then run `npm run dev` directly (or `php artisan serve` separately if needed).

**Stale `public/hot`**: If vite/hot crashed, delete `public/hot` before next build — otherwise the browser tries to connect to a dead HMR server and fails silently.

## Inertia v3.2.0 `getInitialPageFromDOM` returns null (blank page crash)

Inertia v3's JS client reads the initial page from a `<script>` tag, but the Laravel server defaults to the old `<div data-page="...">` format. When the `inertia.use_script_element_for_initial_page` config is NOT set to `true`:

```
// Inertia JS v3.2.0 looks for:
document.querySelector(`script[data-page="app"][type="application/json"]`)

// But Laravel renders (when config is false):
<div id="app" data-page="..."></div>
```

This makes `getInitialPageFromDOM('app')` return `null`, which causes:

```
Promise.all([
    resolveComponent(initialPage.component, initialPage),  // initialPage is null!
    decryptHistory()
])
// → Cannot read properties of null (reading 'component')
```

**Result**: Totally blank page with no rendered content. Empty JS errors show up in `browser_console()` that read `{"message": "", "source": "exception"}` — they are `TypeError: Cannot read properties of null` but the serialized message is blank.

**Fix**: Set the env variable or publish config:
```env
INERTIA_USE_SCRIPT_ELEMENT_FOR_INITIAL_PAGE=true
```
```bash
# Or publish the config and change it there:
php artisan vendor:publish --tag=inertia-config
# Then edit config/inertia.php: set 'use_script_element_for_initial_page' => true,
```

**Detection**: The first sign is a blank page with `<title inertia>App Name</title>` visible but no content in `<div id="app">`. Check if `curl -s http://example.test/login | grep -o data-page` returns `data-page` (old format, BAD) or if the page JSON is embedded in a `<script>` tag (new format, GOOD).

## Debugging blank Inertia pages (empty JS errors)

When Inertia crashes silently during initialization, `browser_console()` often returns JS errors with empty `message` fields. These are uncaught exceptions whose error objects don't serialize cleanly via CDP. To see the real error text:

**Fix**: Add a DOM-based error interceptor to the root Blade view BEFORE the Inertia JS bundle loads:

```blade
{{-- In resources/views/app.blade.php, add before @vite(...) --}}
<script>
    window.addEventListener('error', function(e) {
        var div = document.createElement('div');
        div.style.cssText = 'position:fixed;top:0;left:0;right:0;padding:20px;background:#fee;color:#c00;z-index:9999;font-family:monospace;white-space:pre-wrap';
        div.textContent = e.message || e.error?.message || e.error?.stack || 'Unknown error: ' + JSON.stringify(e);
        document.body.prepend(div);
    });
    window.addEventListener('unhandledrejection', function(e) {
        var div = document.createElement('div');
        div.style.cssText = 'position:fixed;top:40px;left:0;right:0;padding:20px;background:#ffe;color:#c00;z-index:9999;font-family:monospace;white-space:pre-wrap';
        div.textContent = e.reason?.message || e.reason?.stack || 'Unhandled rejection: ' + JSON.stringify(e.reason);
        document.body.prepend(div);
    });
</script>
```

The error message appears as a red bar at the top of the page. Remove this after debugging.

## Inertia v3 Form component: slot API and DOM-based form submission

In Inertia v3, the `<Form>` component does NOT expose `data` / `setData` in its scoped slot. Those are from the `useForm()` composable only. The `<Form>` component collects form data from the DOM using `new FormData(el)` on submit — it reads input values by `name` attribute, not from reactive state.

**Slot scope** in `<Form>` v3 provides:
- `errors`, `hasErrors`, `processing`, `progress`, `wasSuccessful`, `recentlySuccessful`
- `clearErrors`, `reset`, `submit`, `defaults`, `isDirty`
- `setError`, `getData`, `getFormData`, `touch`, `valid`, `invalid`, `touched`, `validate`, `validator`
- ❌ NO `data` or `setData` — destructuring these will produce `undefined` and crash on access (`data.email` → TypeError)

### ❌ BROKEN patterns

```vue
<!-- Pattern 1: v-bind with data props — props leak as HTML attrs on <form> -->
<Form v-bind="store.form()" v-slot="{ errors, processing }">
  <!-- store.form() returns { email: '', password: '', remember: false }
       These become <form email="" password=""> — invalid HTML attrs -->
</Form>

<!-- Pattern 2: Destructuring data/setData from slot — CRASHES -->
<Form action="/login" method="post" v-slot="{ data, setData, errors, processing }">
  <!-- data is undefined → data.email throws TypeError at runtime -->
  <Input v-model="data.email" />
</Form>
```

### ✅ CORRECT pattern: name-based DOM submission

```vue
<Form
  :action="'/login'"
  :method="'post'"
  :reset-on-success="['password']"
  v-slot="{ errors, processing }"
  class="flex flex-col"
>
  <Input id="email" type="email" name="email" required autofocus autocomplete="email" placeholder="email@example.com" />
  <InputError :message="errors.email" />

  <Input id="password" type="password" name="password" required autocomplete="current-password" placeholder="Password" />
  <InputError :message="errors.password" />

  <Checkbox id="remember" name="remember" />
  <span>Remember me</span>

  <Button type="submit" :disabled="processing">Log in</Button>
</Form>
```

Key rules:
- Input `name` attributes are REQUIRED — Form reads FormData from the DOM by these
- `action` and `method` MUST be set as direct props (not via `v-bind` data spread)
- Only Form-defined props should be passed (action, method, reset-on-success, etc.)
- Don't spread data fields as `v-bind` — they leak as invalid HTML attributes
- The slot provides form state, NOT form data — inputs bind to DOM naturally

### Login store pattern

```ts
// resources/js/routes/login.ts — clean Inertia v3 form store
export const store = {
  form: () => ({
    action: '/login',
    method: 'post',
  }),
}
```

**Migration path for PiaCore packages**: The vendor's `Auth/Login.vue` still uses `v-bind="store.form()"`. Projects need to:
1. Fix `resources/js/routes/login.ts` — remove data fields, only return `{ action, method }`
2. Fix `Auth/Login.vue` — remove `v-bind`, use direct `action`/`method` props, keep `name` attrs on inputs

## Inertia page props: withDefaults for optional data

When a controller's `inertia()` response may omit a prop (e.g., API data that failed to fetch), the Vue component MUST mark it as optional with a default. Use `withDefaults` with type-based props:

```vue
<script setup lang="ts">
interface ChartCandle {
    time: number;
    open: number;
    high: number;
    low: number;
    close: number;
    volume: number;
}

const props = withDefaults(defineProps<{
    stock: { id: number; symbol: string; name: string; };
    quote: { price: number } | null;       // ← nullable
    chartData: ChartCandle[];              // ← may be empty
    indicators: { indicator: string; value: number }[];  // ← may be empty
}>(), {
    // MUST use factory functions for objects/arrays (not shared refs)
    indicators: () => [],
    chartData: () => [],
    quote: null,
});
</script>
```

**⚠️ Pitfalls:**
- ❌ Mixing `defineProps<Type>()` (type-based) with `defineProps({ ... })` (runtime) in the same declaration causes build error: `SyntaxError: Unexpected token, expected ","`
- ❌ `defineProps<{ x: string[] }>()` without `withDefaults` compiles but `x` is `undefined` when not passed, so `x.length` crashes
- ✅ Always use `withDefaults` for Inertia page props that might not be sent by the controller
- ✅ Object/array defaults MUST use factory functions (`() => []`, `() => ({})`) — sharing a single mutable default between instances causes Vue mutation warnings
- ✅ Primitives (strings, numbers, booleans) can use bare values: `quote: null`

## Manual Inertia init doesn't wire Form reactive context

If `createInertiaApp` crashes and you fall back to manual initialization:
```ts
import { createApp, h, markRaw, reactive, ref } from 'vue'
import { createInertiaApp, router } from '@inertiajs/vue3'
import App from './App.vue'

let component = ref(null)
let page = reactive({})
let key = ref(0)

router.init({
  page: initialPage,
  resolveComponent: safeResolve,
  swapComponent: (options) => {
    component.value = markRaw(options.component)
    page.value = options.page
    key.value++
  }
})
```

Without `swapComponent` properly setting `component.value`, `page.value`, and `key.value`, the `<Form>` component from `@inertiajs/vue3` cannot access the reactive router context it needs for `v-bind` / `v-slot` rendering. Form fields (email, password, remember, buttons) will not mount even though the parent layout renders.

**Alternative**: Instead of manual init, wrap `createInertiaApp` with a safe resolve that always returns a component (see the Inertia v3.2.0 fix above). That preserves the full reactive context.

## The resolve-pages.ts case-insensitive patch

When the vendor's `resolve-pages.ts` builds page lookups from `import.meta.glob`, the glob keys preserve filesystem casing (e.g. `./Pages/Admin/...` on Windows). But downstream resolvers may check for lowercase keys (`./pages/Admin/...`).

**Fix**: Patch `vendor/latsmarbls/piacore/resources/js/resolve-pages.ts` to add case-insensitive matching:

```ts
// Build lowercase fallback maps
const appPagesLower = Object.fromEntries(
  Object.entries(appPages).map(([k, v]) => [k.toLowerCase(), v])
)
const packageLowerMap = Object.fromEntries(
  Object.entries(packagePages).map(([k, v]) => [k.toLowerCase(), v])
)

// In resolvePage, try lowercase as fallback
const lower = name.toLowerCase()
const page = appPages[`./pages/${name}.vue`]
  || appPages[`./Pages/${name}.vue`]
  || appPagesLower[`./pages/${name}.vue`.toLowerCase()]
  || packagePages[`./pages/${name}.vue`]
  || packageLowerMap[`./pages/${name}.vue`.toLowerCase()]
```
