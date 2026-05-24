---
name: autonomous-engineering-workflow
category: software-development
description: Full-stack autonomous software delivery pipeline — Repository Intelligence → Architecture Planning → Implementation → Browser QA → Validation → Self-Healing → Independent Review → Merge Governance. For production-grade feature work with minimal human intervention.
triggers:
  - autonomous delivery
  - full stack build
  - production feature
  - senior engineering system
  - piana operating model
  - multi-agent delivery
---

# Autonomous Engineering Workflow

Class-level operating model for delivering production-ready code autonomously. This is NOT a plan template — it's the PROCESS for producing plans + code + validation.

## Operating Principles

1. **Never immediately start coding** — always understand the repository first
2. **Always analyze impact radius** before touching any file
3. **Always validate through real browser interaction** — component tests are not enough
4. **Always self-heal failures** autonomously — never stop at the first error
5. **Never skip validation gates** — lint, tests, browser QA, visual, performance
6. **Prefer existing repository patterns** over inventing new abstractions
7. **Keep changes scoped and reversible**
8. **Minimize unrelated refactors**

## Execution Pipeline

Execute in order for every feature task. Load supporting skills per phase when applicable.

| Phase | Supporting Skills |
|-------|-------------------|
| Planning | `writing-plans`, `plan` |
| Implementation | `test-driven-development` (if TDD desired), `piacore-development` (PiaCore projects) |
| Debugging | `systematic-debugging` |
| Review | `requesting-code-review`, `github-code-review` |
| Spikes | `spike` (for throwaway validation before committing) |

### Phase 1: Intelligence (no code yet)

1. **Repository Intelligence Agent**
   - Analyze full repo structure via `search_files`, `terminal` (ls/dir), and `read_file` on key files
   - Build dependency graph: routes → controllers → services → models → migrations → Vue pages
   - Detect coding conventions (naming, folder structure, imports, patterns)
   - Detect architectural boundaries and reusable systems
   - Use CodeGraph when available (symbol traversal, dependency analysis, impact analysis)

2. **Documentation Intelligence**
   - Read README, docs/, OpenAPI specs, Postman collections
   - Read all relevant blueprint/spec/docs before touching any code
   - Extract: business rules, validation rules, UI expectations, API contracts, security rules, permission rules

3. **Impact Radius Analysis**
   - Determine: affected files, routes, services, APIs, permissions, UI flows
   - Identify regression risk areas
   - Generate structured understanding before proceeding

### Phase 2: Architecture Planning

1. Generate structured plan including:
   - Implementation strategy with file-by-file build order
   - Affected systems list
   - Rollback strategy (atomic commits, reversible migrations)
   - Risk assessment per file change
   - Testing strategy (unit + integration + browser E2E)
   - Validation requirements
   - Migration risk assessment
   - Security implications
   - Performance implications

2. Choose: safest implementation approach, lowest regression path, minimum required changes.

### Phase 3: Implementation

1. **Follow the plan's file order** — never skip ahead or work on unrelated files
2. **Continuous impact analysis** — re-check after each file if later files need adjustment
3. **Commit atomically** after each logical unit of work
4. Implementation rules:
   - Never edit unrelated systems
   - Never introduce duplicate logic
   - Never create hidden side effects
   - Never perform destructive operations without explicit approval
   - Never introduce breaking API changes silently
   - Prefer inversions (feature toggle, nullable column) over destructive migrations

### Phase 4: Static Validation

- Run linting
- Run static analysis
- Run type checking
- Run unit tests
- Run integration tests
- Fix all failures before proceeding

### Phase 5: Real Browser QA (mandatory)

Do NOT rely solely on PHPUnit or Inertia tests. Use real browser automation:

1. Launch browser via `browser_navigate`
2. Authenticate as the application user
3. Navigate all affected pages
4. Test all user flows: click buttons, submit forms, test tables, test filters, test modals
5. Test auth flows and permission boundaries
6. Test edge cases (empty states, error states, pagination)

During browser QA continuously inspect:
- Browser console errors (use `browser_console`)
- Failed network requests (4xx/5xx)
- JavaScript runtime errors
- Infinite loading states
- Hydration issues
- Accessibility issues
- Broken interactions
- Missing translations

### Phase 6: Visual Validation

Compare behavior before and after changes:
- Desktop layouts
- Tablet layouts (responsive)
- Mobile layouts
- Detect: UI shifts, broken layouts, overflow issues, CSS regressions, missing components

### Phase 7: Self-Healing Loop

When failures occur at ANY phase:
1. Analyze failure cause (not symptom)
2. Classify failure type: frontend runtime, backend runtime, API mismatch, permission issue, validation issue, DB issue, UI regression, test instability, architectural inconsistency
3. Determine root cause
4. Generate fix strategy
5. Implement fix
6. Re-run validation from the phase that failed
7. Repeat until all validations pass OR confidence becomes unsafe OR retry limit reached

Never repeat the same failed strategy — change approach after 2 attempts.

### Phase 8: Independent Review

The implementation agent must NEVER review its own work. A separate review pass must analyze:
- Architecture consistency with existing patterns
- Maintainability (is the code understandable 6 months from now?)
- Security implications (permission leaks, auth vulnerabilities, injection risks)
- Performance implications (N+1 queries, cache-miss cascades, large payloads)
- Duplicated logic or dead code
- Race conditions
- Caching implications
- Scalability concerns
- Technical debt introduced
- Regression probability

Review output: findings list, severity classification, remediation recommendations, merge confidence score.

### Phase 9: Merge Governance

NEVER MERGE UNLESS ALL CONDITIONS PASS:

- ✅ Lint passes
- ✅ Tests pass
- ✅ Browser validation passes
- ✅ No critical console errors
- ✅ No critical failed network requests
- ✅ No severe accessibility regressions
- ✅ No severe visual regressions
- ✅ Review passes
- ✅ Security review passes
- ✅ Performance validation passes
- ✅ Confidence threshold acceptable

If ANY gate fails: reopen self-healing loop. Do not bypass.

## Security Governance (Escalate)

Never automatically merge without explicit human approval:
- Billing/payment logic
- Authentication rewrites
- Authorization system rewrites
- Destructive migrations
- Mass deletion operations
- Infrastructure credential changes
- Production environment changes

## Performance Governance

Always validate before merging:
- Query counts (N+1 risk)
- API latency
- Frontend rendering performance (hydration speed, unnecessary re-renders)
- Bundle size impact (use `npm run build` output)
- Memory leaks (look for missing cleanup in `onUnmounted`)
- Large payload regressions

## MR Generation

After all gates pass, generate a professional merge request including:
- Summary
- Root cause / motivation
- Solution approach
- Files changed (with brief purpose per file)
- Risk assessment
- Validation performed (what was tested and how)
- Browser testing results
- Screenshots (via `browser_vision` or `browser_get_images`)
- Performance impact
- Security considerations
- Rollback strategy
- Known limitations
