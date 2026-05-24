---
name: codebase-inspection
description: "Inspect codebases: pygount LOC metrics + codegraph symbol indexing + systematic audit & improvement workflow."
version: 2.1.0
author: Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [LOC, Code Analysis, pygount, Codegraph, Codebase, Metrics, Repository, Audit]
    related_skills: [github-repo-management, systematic-debugging, writing-plans]
prerequisites:
  commands: [pygount, codegraph]
---

# Codebase Inspection & Audit

## IMPORTANT: Lead With Business Purpose, Not Tech Stack

When a user asks you to describe or analyze a project, **always open with what the project does from a business perspective**, not what tech stack it uses. This is the #1 user-facing mistake to avoid.

**Wrong opener:** "This is a Laravel 12 + Vue 3 + Inertia app with 27 Eloquent models..."

**Right opener:** "This HR system helps Philippine companies manage employee records, attendance, and payroll — replacing spreadsheets and manual calculations."

If a user has corrected you on this before (e.g., "PLEASE don't explain it in a codebase way"), that is a strong preference signal. Every project analysis from then on must lead with business purpose. Save the tech stack for a reference section after the business context is established.

---

Two complementary tools for understanding a codebase, plus a systematic audit workflow for identifying and prioritizing improvements.

---

## Part 1: pygount — Lines of Code Metrics

Analyze repositories for lines of code, language breakdown, file counts, and code-vs-comment ratios.

### When to Use
- User asks for LOC (lines of code) count
- User wants a language breakdown of a repo
- User asks about codebase size or composition
- User wants code-vs-comment ratios

### Prerequisites
```bash
pip install --break-system-packages pygount 2>/dev/null || pip install pygount
```

### Basic Summary
```bash
cd /path/to/repo
pygount --format=summary \
  --folders-to-skip=".git,node_modules,venv,.venv,__pycache__,.cache,dist,build,.next,.tox,.eggs,*.egg-info" \
  .
```

**Always use `--folders-to-skip`** otherwise pygount will crawl dependency trees and hang.

### Common Folder Exclusions
```bash
# Python
--folders-to-skip=".git,venv,.venv,__pycache__,.cache,dist,build,.tox,.eggs,.mypy_cache"

# JS/TS
--folders-to-skip=".git,node_modules,dist,build,.next,.cache,.turbo,coverage"

# PHP
--folders-to-skip=".git,node_modules,vendor,storage,bootstrap/cache"

# Catch-all
--folders-to-skip=".git,node_modules,venv,.venv,__pycache__,.cache,dist,build,.next,.tox,vendor,third_party"
```

### Filter by Language
```bash
pygount --suffix=py --format=summary .
pygount --suffix=py,yaml,yml --format=summary .
```

### Output Formats
- `--format=summary` — summary table (recommended)
- `--format=json` — JSON for programmatic use
- Default — per-file breakdown

Columns: **Language**, **Files**, **Code**, **Comment**, **%**

---

## Part 2: codegraph — Symbol-Level Code Intelligence

codegraph builds a searchable graph of every symbol, file, import, route, and component in the project, then lets you query it.

### When to Use
- User wants to understand project structure and patterns
- You need a bird's-eye view before diving into specific files
- User asks "what does this project contain?"
- User asks about symbol definitions (classes, methods, routes, components)
- User wants to find affected tests by changed files
- User needs context assembled for a coding task

### Prerequisites
```bash
npm install -g codegraph
```

### Workflow

#### 1. Initialize (one-time)
```bash
codegraph init /path/to/project
```

#### 2. Index the project
```bash
codegraph index /path/to/project
```
Indexes all files, parses code, resolves references. Output shows file count, node count, edge count.

#### 3. Check status
```bash
codegraph status /path/to/project
```
Shows index statistics: total files/nodes/edges, breakdown by kind (import, class, method, route, component, etc.), breakdown by language.

#### 4. Browse project structure
```bash
codegraph files
```
Shows the full directory tree with file counts and symbol counts per file. Run from inside the project directory (no path arg).

#### 5. Search symbols
```bash
codegraph query "Employee"
```
Fuzzy-searches indexed symbols. Results show symbol kind (class, method, enum, etc.), file, and line number.

#### 6. Build task context
```bash
codegraph context "Add a new attendance report endpoint"
```
Generates a markdown document with the most relevant files, symbols, and relationships for the given task description. Useful as input to the plan skill or delegate_task.

#### 7. Find affected tests
```bash
codegraph affected app/Models/Employee.php app/Http/Controllers/EmployeeController.php
```
Shows which test files are affected by changes to the given source files.

### Key codegraph Commands Reference

| Command | Description |
|---------|-------------|
| `init` | Set up .codegraph/ directory |
| `index` | Full index of all files |
| `sync` | Incremental re-index (faster for small changes) |
| `status` | Index statistics (nodes, edges, languages) |
| `files` | Project file tree with symbol counts |
| `query <search>` | Fuzzy symbol search |
| `context <task>` | Build markdown context for AI assistants |
| `affected <files...>` | Find affected test files |

### Interpreting Status Output

Nodes by kind gives you the project's architectural fingerprint:

- **Many `import`** nodes — heavy dependency graph
- **Many `route`** nodes — large API surface area
- **Many `component`** nodes — significant frontend/Vue/React surface
- **`file`** nodes = total files indexed
- **`class`** / `method` / `function` — backend domain model size

Files by language reveals the tech stack composition.

---

## Part 3: Systematic Codebase Audit & Improvement

After gaining initial awareness via pygount/codegraph, run a structured audit across all layers of the application.

### Order of Operations

1. **Initial reconnaissance** — codegraph status + codegraph files + pygount summary
2. **Core model audit** — Check each major model for:
   - Missing `$fillable` vs columns that are written but not guarded
   - Missing `$casts` (enums, dates, decimal, hashed)
   - `password` in `$fillable` (security risk — remove, set via dedicated methods only)
   - N+1 risks in relationship methods
   - Missing `$hidden` for sensitive fields
3. **Migration audit** — Verify every migration actually creates all columns the code references:
   - Cross-reference model $fillable/$casts against migration Schema::create()
   - Look for `$table->integer('status')->nullable()` that was never added
   - Check pivot table columns match belongsToMany definitions
4. **Service layer audit** — Identify SRP violations:
   - Files over 300 lines likely violate Single Responsibility Principle
   - Extract dedicated services for distinct responsibilities (e.g., contribution calculations out of payroll)
   - Look for duplicated code blocks between methods
   - Verify services don't return HTTP-specific responses (coupling to transport layer)
5. **Controller audit** — Check for:
   - Missing return type hints
   - Controllers that are too thick (should delegate to services)
   - Mixed return types that cause 500 errors
6. **Test audit** — Count and evaluate:
   - Number of test files vs production files (aim for 1:3 minimum)
   - Do tests cover critical business logic (payroll, permissions, state machines)?
   - Do test assertions match actual response format?
   - Are factories complete (all required fields covered)?
7. **CI/CD audit** — Check if CI runs the full quality gate:
   - Lint check → Static analysis → Tests (in that order)
   - Are caches configured for speed?
   - Does CI use `composer test` or a subset?
8. **Config & env audit** — Check:
   - `.env.example` documents all env vars
   - Config files have sensible defaults
   - Missing env vars have fallback handling

### Post-Fix Documentation

After completing an audit cycle:
- Create/update `README.md` — lead with business purpose (problem, users, outcomes), then cover stack
- Generate comprehensive docs covering: architecture, setup, domain model, API, admin panel, critical business logic
- Update `.gitignore` if generated docs should not be committed
- Save session-specific findings as a skill reference file

### Issue Prioritization Framework

| Priority | Criteria | Action |
|----------|----------|--------|
| **Critical** | Security vulnerability, data loss risk, non-functional feature | Fix immediately, add test |
| **High** | Architectural violation, untested core logic, pre-existing bugs (tests fail) | Fix this session |
| **Medium** | Missing test coverage, CI gaps, code organization, missing env docs | Fix this session if time |
| **Low** | Style, comments, minor deduplication | Defer or skip |

### Fix Implementation Pattern

1. Fix the source code first
2. Update tests to match (or add new tests)
3. Update CI/config/static analysis as needed
4. Document the change in the relevant skill reference
5. Run the full test suite to verify

## Part 4: Business Context Analysis — What the Project *Is*

**Run this BEFORE Parts 1–3 when the user asks you to "describe" or "analyze" a project.** This is especially important if you don't yet know what the project does. It sets the frame for everything that follows.

### Why This Matters More Than Technical Metrics

- Users will correct you if you lead with tech details instead of purpose — this is a strong preference signal
- Business context shapes every audit decision (payroll bugs matter more than CMS styling)
- Documentation built from business context serves stakeholders, not just developers

### Workflow

#### 1. Establish the Problem Space

Read the project's README, AGENTS.md, composer.json description, and domain language. Answer:

- **What industry/domain is this for?** (HR, e-commerce, healthcare, internal tool?)
- **What manual process does it replace?** (spreadsheets, paper files, email chains, disconnected tools?)
- **Who was feeling the pain?** (HR admins, finance teams, employees, customers?)
- **What happens when it breaks?** (employees get wrong pay, data gets lost, audits fail?)

*Probe the README and the model/domain names for clues. "Employee," "Payroll," "Attendance," "Request" → HR system. "Order," "Product," "Cart" → e-commerce.*

#### 2. Identify the Users

Every system has distinct user types who interact with it differently. List them and what each can do.

#### 3. Map Features to Problems

For each major module, state the problem it solves in one sentence — the human outcome, not the route pattern.

#### 4. Frame the Output

When presenting findings or writing documentation:

- **Wrong opener:** "This is a Laravel 12 + Vue 3 + Inertia app with 27 Eloquent models..."
- **Right opener:** "This HR system helps Philippine companies manage employee records, attendance, and payroll — replacing spreadsheets and manual calculations."

When building docs, structure them as:
1. What problem does this solve?
2. Who is it for?
3. What can each user do?
4. What are the key features? (each explained by outcome, not by route or file path)
5. Then list the technical details as a reference section

### Pitfall: Don't skip this for familiar stacks

Even if you've seen a hundred Laravel apps, the business context is unique. A Laravel + Vue 3 app could be a hospital scheduling system, an e-commerce backend, or a payroll engine. Leading with "Laravel 12 + Vue 3" when the user asked "what is this project?" tells them you scanned the file tree, not the domain.

If a user has ever corrected you with "PLEASE dont explain it in a codebase way, explain its purpose as a project what problem it solve etc", that signal overrides all other analytical approaches for that user. Default to business-purpose-first in every subsequent interaction.

---

## Reference Files

`references/laravel-codebase-audit-patterns.md` — Concrete anti-patterns and bugs discovered during real audits: mass-assignment risks, missing migration columns, return-type mismatches, SRP violations, CI gate-skipping, and test assertion drift. Load this file alongside the skill when auditing a similar tech stack (Laravel/Vue/Inertia) to catch patterns the general workflow might miss.

`references/business-purpose-documentation.md` — How to write project documentation that leads with business purpose and problems solved, not tech stack. Every document's framing by type (README, admin panel, API, payroll, CMS, testing). Common anti-patterns.

`references/config-driven-cms-blocks.md` — Architecture pattern for config-driven CMS block editors. Block config structure, supported field types (text, textarea, select, file, repeater), conditional field visibility, upload-only file handling, repeater sub-field defaults, and template-level fields pattern (use_block_editor flag + DynamicForm component).
