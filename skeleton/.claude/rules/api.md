---
name: API Design Guardrails
description: Rules that apply only when Claude is editing API-related files
paths:
  - "src/api/**"
  - "src/routes/**"
  - "app/api/**"
---

<!-- =============================================================
     TIER 2 — ADD WHEN NEEDED
     Trigger: When your CLAUDE.md exceeds ~150 lines, or when
     different parts of the codebase need different rules.

     WHY RULES EXIST:
     CLAUDE.md loads every session regardless of what you're working on.
     Rules only load when Claude touches matching files. This keeps
     Claude's context lean — API rules don't pollute a CSS editing session.

     HOW THEY WORK:
     The `paths:` frontmatter above tells Claude: "Only apply these rules
     when I'm reading or editing files that match these glob patterns."
     If Claude is editing src/api/users.ts, this file loads.
     If Claude is editing src/components/Button.tsx, this file is ignored.
     ============================================================= -->

# API Rules

## Input Validation
- All endpoints MUST validate request input at the boundary
- Use the project's validation library (e.g., Zod, Joi) — never manual checks
- Return 400 with descriptive error messages for invalid input

## Response Format
- Always return consistent JSON shape: `{ data, error, meta }`
- Use proper HTTP status codes (don't return 200 for errors)
- Include pagination metadata for list endpoints

## Authentication
- Every endpoint must check auth unless explicitly marked as public
- Never trust client-side auth state — always verify server-side

## Error Handling
- Catch errors at the route handler level
- Log errors with context (user ID, request ID, endpoint)
- Never expose internal error details to the client

## Database Access
- Never write raw SQL in route handlers — use the service layer
- Never modify database schemas without explicit approval
- All database operations must be in transactions where appropriate
