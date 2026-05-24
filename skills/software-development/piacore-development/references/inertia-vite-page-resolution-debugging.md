# Inertia + Vite Page Resolution Debugging on Windows

## Symptom
Blank page, no rendered content. Console error: `Cannot read properties of null (reading 'component')` at `app.ts:N:1`.

## Root Cause Triaging

### 1. Stale `public/hot` file (most common)
When Vite dev server crashes or is killed, `public/hot` persists. Laravel's `@vite()` keeps injecting dev server script tags → JS never loads → app never mounts.

**Check**: View page source — if you see `<script src="http://[::1]:5175/..."` then the Vite dev server URL is being used.
**Fix**: Delete `public/hot`. Verify with `curl -s http://site.test/login | grep -o 'src="[^"]*"'` — should show `build/assets/app-*.js`.

### 2. PiaCore page resolution case mismatch
Windows creates `Pages/` (uppercase P), but PiaCore's resolver expects `./pages/` (lowercase). JavaScript `in` operator is case-sensitive.

**Check**: Console shows `[PiaCore] Inertia page not found: "auth/Login"`.
**Fix**: Use Approach C (mutate `appPages` directly) in `app.ts`.

### 3. Minifier variable inlining (Approach B silent failure)
If using a separate `pageIndex` object for alias keys, Rolldown may inline the wrong variable into the resolve closure.

**Check**: Look at compiled `app-*.js` — does the resolve function reference the same variable name as the alias loop? If it uses a different name, the aliases are lost.

**Compiled code analysis**:
```bash
# Check what the resolve function references
grep -oP 'resolve:e=>{let t=\[.{0,400}' public/build/assets/app-*.js
```

- ✅ **Correct**: `for(let e of t){let t=yf[e];if(t)return t()}` — same `yf` in both loop and resolve
- ❌ **Wrong**: `for(let e of t)if(bf[n])...` — `bf` is original glob (no aliases), lookup fails silently

**Fix**: Mutate `appPages` directly instead of creating a separate alias object (Approach C).

### 4. Component dynamic import failure
If the resolve function finds the page but the `.vue` file has a broken import, the dynamic import Promise rejects → Inertia catches it → `App` is null.

**Check**: Test with a bare-minimum Login.vue (`<template><h1>Hello</h1></template>`).
**Fix**: Strip the component to minimal, then add imports back one by one.

## Compiled Code Verification

After `npm run build`, check the output:

```bash
# Verify page keys exist
grep -oP '\.\/Pages\/[A-Za-z/]+\.vue' public/build/assets/app-*.js | sort -u

# Verify resolve function structure
grep -oP 'resolve:e=>{let t=\[.{0,400}' public/build/assets/app-*.js

# Verify alias keys are added (lowercase variants)
grep -oP 'pages/auth/login\.vue' public/build/assets/app-*.js
```

## Prevention

1. Add `public/hot` to `.gitignore`
2. Remove `php artisan pail` from `composer.json` dev script (Windows + pcntl issue)
3. Use Approach C for all new PiaCore projects
4. Verify compiled output after every `npm run build` during development

## Duplicate Login Chunks — Windows Case-Insensitive Glob Collision

### Symptom
Blank page with `Uncaught (in promise) TypeError: Cannot read properties of null (reading 'component')`. The compiled app JS has TWO entries for `./pages/Auth/Login.vue` pointing to different chunk names.

### Root Cause
`vendor/latsmarbls/piacore/resources/js/resolve-pages.ts` contains `import.meta.glob('./pages/**/*.vue')`. On Windows (case-insensitive NTFS), this glob resolves against BOTH:
- The vendor's own `pages/` directory (PiaCore's built-in Login.vue)
- The app's `Pages/` directory (the user's override)

Both produce the key `./pages/Auth/Login.vue` in Vite's module graph. Vite creates separate chunk files for each, with different content hashes. Each chunk imports its own set of dependency chunks by hash. When the browser dynamically imports one Login chunk, its dependency references point to hash names from a DIFFERENT build iteration — these files don't exist → 404s → import rejects → `createInertiaApp` never calls setup → blank page.

### Diagnosis Steps

```bash
# 1. Check for duplicate page keys
grep -oP '\\./pages/Auth/Login\\.vue' public/build/assets/app-*.js | sort | uniq -c
# Expected: 1
# Actual (broken): 2

# 2. Check what Login chunks the app references
grep -oP 'Login-[a-zA-Z0-9]+\\.js' public/build/assets/app-*.js | sort -u
# Expected: 1 Login-[hash].js
# Actual (broken): 2 (Login-XXXX.js and Login-YYYY.js)

# 3. Check what dependency chunks the Login files import
grep -oP '\\./[a-zA-Z0-9_.-]+\\.js' public/build/assets/Login-*.js | sort -u
# Verify each file exists
for f in button input label InputError AuthLayout spinner TextLink password; do
  ls public/build/assets/$f-*.js 2>/dev/null || echo "MISSING: $f"
done

# 4. Verify the app file that the Login chunk imports from
head -c 200 public/build/assets/Login-*.js
# Both should import from the SAME app-*.js file
```

### Fix

Clean build directory entirely — orphaned chunks from previous builds have mismatched hashes:

```powershell
# Windows
Remove-Item -Recurse -Force public\build
npm run build
```

```bash
# Linux/Mac/git-bash
rm -rf public/build && npm run build
```

### Why Clean Works

A fresh `rm -rf public/build && npm run build` forces Vite to:
1. Re-evaluate ALL `import.meta.glob` calls from scratch
2. Create a SINGLE chunk per page (deduplicating the two source files)
3. Generate ALL dependency chunks with consistent, matching content hashes
4. Write a fresh manifest mapping the correct hashes

Repeated `npm run build` without cleaning APPENDS to the existing output. Old chunks from previous builds remain on disk. If the content hash of a dependency changes in the new build (which happens on every build because the Vite/Rolldown version string or module graph order changes), the new Login chunk references a hash that the old dependency chunk doesn't match → 404.

### Prevention

- Don't override PiaCore's built-in pages (`Auth/Login.vue`, `Dashboard.vue`, `Profile/*.vue`, `Admin/Admins/*.vue`) unless strictly necessary. Each override creates duplicate glob entries.
- When you must override, always clean-build afterward.
- Add `public/build` to things-to-clean when diagnosing page-load failures.

