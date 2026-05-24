# Windows/Herd PHP Setup

## PHP Binary Location

On this Windows machine, PHP is NOT in PATH. The Herd-managed PHP is at:

```
C:\Users\latre\.config\herd\bin\php84\php.exe
```

## Running Artisan Commands

Git-bash (MSYS) does not run `.bat` files. Use a `.sh` wrapper:

```bash
#!/usr/bin/env bash
exec "C:/Users/latre/.config/herd/bin/php84/php.exe" "$@"
```

Save as `php.sh` in the project root, `chmod +x php.sh`, then:

```bash
./php.sh artisan migrate
./php.sh artisan route:list
```

Or use the full inline path:

```bash
"C:/Users/latre/.config/herd/bin/php84/php.exe" artisan migrate
```

## Case-Insensitive Filesystem Quirks

Windows NTFS is case-insensitive but case-preserving. `resources/js/pages` and `resources/js/Pages` are the SAME directory (same inode). This means:

- `import.meta.glob('./pages/**/*.vue')` and `import.meta.glob('./Pages/**/*.vue')` find the same files
- But the glob KEY is whatever case the directory was created with (Vite preserves the on-disk case)
- If the directory was created as `Pages` (uppercase P), the key will be `./Pages/Admin/Dashboard/Index.vue`
- PiaCore's `resolvePage` checks for `./pages/Admin/Dashboard/Index.vue` (lowercase) — **case mismatch!**

### Fix: Lowercase key aliases in app.ts / ssr.ts

Using lowercase `pages/` in the glob pattern alone is NOT sufficient on Windows. The filesystem returns keys with whatever case the directory was created with. The belt-and-suspenders fix is to add lowercase aliases for every key:

```ts
const rawPages = import.meta.glob<DefineComponent>('./Pages/**/*.vue');

const appPages: Record<string, () => Promise<DefineComponent>> = {};
for (const [key, loader] of Object.entries(rawPages)) {
    appPages[key] = loader;                      // keep original (./Pages/...)
    appPages[key.toLowerCase()] = loader;        // lowercase alias (./pages/...)
    const withPages = key.replace(/^\.\/Pages\//, './pages/');
    if (withPages !== key) {
        appPages[withPages] = loader;             // ./pages/{rest} alias
    }
}
setAppPages(appPages);
```

**TypeScript note**: `import.meta.glob` types are complex. Don't use `ReturnType<typeof import.meta.glob<DefineComponent>>[string]` — Rolldown won't parse it (`Expected '(' but found '.'`). Use `Record<string, () => Promise<DefineComponent>>` instead.

### Fix: Patch vendor resolve-pages.ts for case-insensitive fallback

Even with key aliases, the PiaCore `findBySuffix` function does `key.endsWith(suffix)` which is case-sensitive. Patch it:

```ts
function findBySuffix(pages: PageMap, suffix: string): PageModule | undefined {
    const lowerSuffix = suffix.toLowerCase();
    const match = Object.entries(pages).find(([key]) => key.toLowerCase().endsWith(lowerSuffix));
    return match?.[1];
}
```

Apply this to `vendor/latsmarbls/piacore/resources/js/resolve-pages.ts`. Since PiaCore is a VCS repo (`composer.json` → `repositories.vcs.url`), vendor patches persist across `composer update` only if the source package also receives them.

## Debugging Inertia page errors

| Error | Cause | Fix |
|-------|-------|------|
| `Cannot read properties of null (reading 'component')` | `resolvePage` returned null because glob key case didn't match resolver key case | Add lowercase key aliases in app.ts (see above) |

## Running npm dev

Always use `npm run dev` (not just `npm run build`) to see frontend changes. Vite dev mode provides HMR.
