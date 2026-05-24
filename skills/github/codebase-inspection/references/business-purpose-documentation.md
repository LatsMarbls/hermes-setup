# Writing Documentation from Business Purpose

## Golden Rule

Every document must answer **"What problem does this solve?"** before it answers **"How is it built?"**

Lead with the human outcome, not the framework. A reader should know what the system *is* and *why it exists* within the first paragraph — without needing to understand the tech stack.

## Document-by-Document Framing

| Document | Opener Framing | Avoid |
|----------|---------------|-------|
| **README** | "What problem does this solve? Who is it for?" | "Laravel 12 + Vue 3 + shadcn-vue" |
| **Admin Panel** | "What can admins achieve?" Each module = business outcome | Route patterns, controller names |
| **API Docs** | "What can employees do from their phone?" Each endpoint = a task | HTTP methods, response schemas (put those after) |
| **Payroll Docs** | "Instead of manual table lookups... you get this." | Class names, method signatures |
| **CMS Docs** | "What content managers can do." Start with the use case. | Vue component paths, block config structure |
| **Testing Docs** | "Why testing matters for this system." Real stakes: wrong pay, wrong attendance. | PHPUnit config, mock patterns |

## Common Anti-Patterns

- **"This is a Laravel app..."** as the first sentence → User will tell you they don't care about the tech stack first
- **Listing routes before describing features** → User needs to know what the system does, not how to call endpoints
- **Starting with file structure** → That's discovery notes, not documentation
- **Writing for developers when the audience is stakeholders** → Write for the person who'd read the README to decide if the system fits their needs

## When to Break Down Technical Details

After establishing purpose, organize reference docs by:

1. What problem → 2. Who it's for → 3. What can each user do → 4. Features (outcome first) → 5. Technical reference (last, in appendices if needed)

## User-Specific Preference Signal

This user corrected the assistant mid-session from codebase-focused to business-purpose-focused documentation. The lesson: when in doubt, open with "This system helps [person] do [outcome] by [solving problem]." Lead with the *before* (pain) and *after* (outcome), not the *middle* (implementation).
