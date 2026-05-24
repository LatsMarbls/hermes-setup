# Windows Dev Environment Patterns

Quirks and workarounds for developing PiaCore Laravel apps on Windows (git-bash/MSYS).

## PHP is NOT in git-bash PATH

The `terminal` tool runs bash (git-bash) on Windows. PHP from Laragon/Herd is NOT in bash's PATH. Use PowerShell to run PHP/Composer commands:

```bash
# ❌ WON'T WORK in git-bash terminal:
php artisan migrate

# ✅ WORKS — call PowerShell from bash:
powershell.exe -Command "cd D:\Herd\Project; php artisan migrate 2>&1"
```

### Why git-bash doesn't have PHP

Laragon/Herd adds PHP to the Windows system PATH, but git-bash starts with a clean minimal PATH that doesn't inherit Windows environment variables reliably. PowerShell does inherit the system PATH.

## Running background processes

PHP's `artisan serve` or `schedule:work` need to run as background processes. In git-bash, `&` backgrounding doesn't survive tool boundaries. Use PowerShell's `Start-Process`:

```bash
powershell.exe -Command "Start-Process -WindowStyle Hidden -FilePath 'php' -ArgumentList 'artisan schedule:work'"
```

- `-WindowStyle Hidden` — no console window pops up
- `-FilePath 'php'` — finds PHP from system PATH
- `-ArgumentList` — the artisan command (no need to `cd`, use `-WorkingDirectory` if needed)

To start with a specific working directory:

```bash
powershell.exe -Command "Start-Process -WindowStyle Hidden -FilePath 'php' -ArgumentList '-d short_open_tag=Off artisan schedule:work' -WorkingDirectory 'D:\Herd\Project'"
```

## Windows reserved filenames

Windows reserves these DOS device names as filesystem entries — they CANNOT be deleted, renamed, or created as regular files:

- `nul`, `con`, `prn`, `aux`
- `lpt1`–`lpt9`, `com1`–`com9`

### The `nul` file problem

If a file named `nul` exists in a git repository (e.g., from a previous `rmdir` command output that got redirected):

```bash
# This accidentally creates a file called 'nul' (which is actually /dev/null on MSYS):
some_command > nul
```

On MSYS/git-bash, `nul` maps to `/dev/null`, so the file appears in `ls` but can't be interacted with as a real file.

**Symptoms:**
- `git add -A` fails with: `error: short read while indexing nul`
- `ls -la /path/nul` shows a regular file but it's actually /dev/null
- PowerShell `Remove-Item -LiteralPath 'D:\path\nul'` appears to succeed but the file "reappears"

**Permanent fix:** Add `/nul` to `.gitignore`:

```gitignore
# Windows reserved device name (breaks git add -A)
/nul
```

This is the ONLY reliable fix — the file physically can't be deleted on Windows.

**To check if `nul` exists:**
```bash
# In git-bash — will always show something because MSYS maps it to /dev/null
ls -la /path/to/project/nul

# In PowerShell — actually checks Windows filesystem for the literal file
powershell -Command "if (Test-Path 'D:\path\nul') { echo 'EXISTS' } else { echo 'GONE' }"
```

## Vite builds

- Run `npm run build` from git-bash terminal (Node.js IS in git-bash PATH via nvm/nvm-windows typically)
- The `INVALID_ANNOTATION` warning from `@vueuse/core` is harmless — it's a Rolldown warning about `#__PURE__` comment position
- If frontend builds but pages are blank, check for duplicate JS chunks (see `references/frontend-build-gotchas.md` → Windows case-insensitive FS)
