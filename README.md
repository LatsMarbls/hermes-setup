# Hermes Agent Setup

Personal Hermes Agent configuration, skills, and cron jobs.

## Structure

```
hermes-setup/
├── config/          # Main Hermes configuration (safe to share)
│   ├── config.yaml          # All settings: model, provider, tools, agents, gateway, etc.
│   ├── SOUL.md              # Personality/persona file
│   ├── channel_directory.json  # Discord/Telegram channel registry
│   └── gateway_state.json   # Gateway runtime state
├── skills/          # Installed skills (organized by category)
│   ├── autonomous-ai-agents/
│   ├── creative/
│   ├── devops/
│   ├── github/
│   ├── software-development/
│   └── ...                  # All skill categories
├── cron/            # Scheduled cron job definitions
│   └── jobs.json            # HRIS-Auto-Attack (8AM & 1PM daily)
├── gateway/         # Gateway platform state
│   └── discord_command_sync_state.json
├── env/             # ⚠️ SECRETS - DO NOT COMMIT
│   ├── .env                 # API keys (OPENCODE_GO_API_KEY, etc.)
│   └── auth.json            # OAuth tokens & credential pool
├── .gitignore       # Ignores secrets, runtime state, caches
└── README.md        # This file
```

## What's Safe vs Sensitive

| Folder | Contains Secrets? | Safe to Commit? |
|--------|:-:|:-:|
| `config/` | No | ✅ Yes |
| `skills/` | No | ✅ Yes |
| `cron/` | No (job IDs only) | ✅ Yes |
| `gateway/` | No | ✅ Yes |
| `env/` | **API keys, tokens** | ❌ NO |

## Handling Secrets

The `env/` folder is gitignored by default. Options for managing secrets:

1. **Manual copy** - Keep env/ locally, copy .env values to your deployment separately
2. **git-crypt** - Encrypt env/ for private repos: `git-crypt init && git-crypt add-gpg-user ...`
3. **SOPS** - Encrypt individual files with age/gpg/kms
4. **GitHub Secrets** - Store values as repo secrets, inject via CI/CD
5. **Private repo + .gitignore** - env/ stays local, everything else is versioned

## Restoring

```bash
# Copy config back to Hermes
cp config/config.yaml ~/AppData/Local/hermes/config.yaml
cp config/SOUL.md ~/AppData/Local/hermes/SOUL.md

# Copy skills back
cp -r skills/* ~/AppData/Local/hermes/skills/

# After manually recreating .env:
cp env/.env ~/AppData/Local/hermes/.env
```

## Setup

- **Provider:** OpenCode Go (deepseek-v4-flash)
- **Platforms:** Discord (connected)
- **Terminal:** Local backend (Windows 10)
- **Voice:** Edge TTS (English), local Whisper STT
- **Personality:** kawaii (current default)
- **Memory:** Built-in (enabled)
