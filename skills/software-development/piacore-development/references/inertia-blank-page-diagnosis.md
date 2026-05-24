# Inertia Blank Page — Diagnosis & Fix

## Symptom Checklist

| Symptom | Likely Cause |
|---------|-------------|
| `Cannot read properties of null (reading 'component')` at `createInertiaApp` | `createInertiaApp` init rejection (see below) |
| `Cannot read properties of null (reading 'component')` at `setup` function | Page resolution returned null |
| Empty `<div id="app"></div>` (no children) | Vue never mounted |
| `[PiaCore] Inertia page not found` error | Page name / key mismatch |
| Blank page + no console errors | `public/hot` pointing to dead Vite dev server |
| Vite HMR URLs in page source (`[::1]:5175`) | Stale `public/hot` file |
| 404 for chunk files (`Login-*.js`, `AuthLayout-*.js`) | Stale build artifacts |
| Duplicate `./pages/Auth/Login.vue` entries in built JS | Vendor glob collision |

## Diagnosis Flow

### 1. Check the HTML response
```bash
curl -s http://project.test/login | head -20
```
- Look for `data-page` attribute — if present, Inertia is responding
- Look for `src="build/assets/app-*.js"` — production build; or `src="[::1]:5175/..."` — Vite dev server

### 2. Check for stale `public/hot`
```bash
ls public/hot && echo "STALE — delete it"
```
If `public/hot` exists after the dev server has stopped, delete it.

### 3. Determine if error is from `createInertiaApp` init
```ts
// Add to app.ts:
createInertiaApp({ ... }).catch(e => {
    document.body.textContent = 'Init error: ' + (e?.message || e?.toString() || 'unknown');
});
```
If the page shows an error message instead of blank, the bug is in `createInertiaApp` itself.

### 4. Check duplicate page entries
```bash
grep -oP '\.\/pages\/Auth\/Login\.vue' public/build/assets/app-*.js | sort | uniq -c
```
Count > 1 means the vendor glob conflicts with the app glob on Windows case-insensitive FS.

### 5. Check dependency chunks
```bash
grep -oP '\./[a-zA-Z0-9_.-]+\.js' public/build/assets/Login-*.js | sort -u
# Verify each file exists:
for f in $(grep -oP '\./[a-zA-Z0-9_.-]+\.js' public/build/assets/Login-*.js | sed 's|\./||'); do
    ls "public/build/assets/$f" >/dev/null 2>&1 || echo "MISSING: $f"
done
```

## Quick Fixes

### Blank + `public/hot` stale
```bash
rm public/hot
```

### Blank + stale build artifacts
```bash
rm -rf public/build && npm run build
```

### Blank + `createInertiaApp` rejection
Replace `createInertiaApp` with manual init (see SKILL.md section "createInertiaApp init rejection → blank page").

### Duplicate page entries
Avoid overriding PiaCore's built-in pages. If unavoidable, clean-build after changes.

## Environment-specific

- **Windows**: Glob patterns in both app.ts and PiaCore's resolve-pages.ts produce overlapping keys because NTFS is case-insensitive. `./pages/**/*.vue` from vendor ALSO matches `./Pages/**/*.vue` (app dir).
- **Linux/Mac**: No case-insensitivity issues, but stale build artifacts can still cause dependency chunk 404s.
