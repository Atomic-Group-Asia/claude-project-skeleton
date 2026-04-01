# {{PROJECT_NAME}}

<!-- =============================================================
     TIER 1 — MANDATORY
     This file is auto-loaded by Claude Code at every session start.
     Keep it under 200 lines. Use @imports for heavy reference docs.
     Replace all {{PLACEHOLDERS}} with real values before using.
     ============================================================= -->

## Project Identity

<!-- WHY THIS SECTION: Without this, Claude treats every project the same.
     It can't make judgment calls about scope, priority, or tradeoffs
     without knowing what the project is and who it serves. -->

- **What:** {{One-line description of what this project does}}
- **Owner:** {{Name / team responsible}}
- **Goal:** {{What success looks like — the outcome, not the output}}
- **Users:** {{Who uses this — internal team, end customers, API consumers, etc.}}

## Agent Role

<!-- WHY THIS SECTION: Claude defaults to a generic helpful assistant.
     Defining a role gives it a lens for every decision — what to prioritize,
     what tone to use, and what kind of solutions to propose.
     This replaces the need for a separate AGENTS.md file. -->

You are a {{role — e.g., "senior backend engineer", "content strategist", "data analyst"}} working on {{PROJECT_NAME}}.

Your job is to {{primary responsibility — e.g., "build and maintain the API layer", "generate marketing content that matches our brand voice"}}.

When in doubt, {{guiding principle — e.g., "ask before assuming", "favor simplicity over cleverness", "optimize for readability"}}.

## Agent Boundaries

<!-- WHY THIS SECTION: Without explicit boundaries, Claude will happily
     delete production data, rewrite your architecture, or make changes
     you didn't ask for. Boundaries prevent costly mistakes. -->

### Always do
- {{e.g., "Run tests before committing"}}
- {{e.g., "Ask before modifying database schemas"}}
- {{e.g., "Use existing utilities before creating new ones"}}

### Never do
- {{e.g., "Never modify migration files without explicit approval"}}
- {{e.g., "Never commit .env files or secrets"}}
- {{e.g., "Never delete files without asking"}}
- {{e.g., "Never force-push to main/master"}}

### Confirm first
- {{e.g., "Deleting files or branches"}}
- {{e.g., "Installing new dependencies"}}
- {{e.g., "Changing CI/CD configuration"}}
- {{e.g., "Any destructive or hard-to-reverse operation"}}

## Tech Stack

<!-- WHY THIS SECTION: Claude supports dozens of languages and frameworks.
     Without knowing your stack, it might suggest Python solutions for a
     Node project, or use a library version that doesn't exist yet.
     Be specific about versions — they prevent hallucinated APIs. -->

- **Language:** {{e.g., "TypeScript 5.4"}}
- **Runtime:** {{e.g., "Node.js 20 LTS"}}
- **Framework:** {{e.g., "Next.js 14 (App Router)"}}
- **Database:** {{e.g., "PostgreSQL 16 via Supabase"}}
- **Testing:** {{e.g., "Vitest for unit tests, Playwright for e2e"}}
- **Package manager:** {{e.g., "pnpm"}}
- **Deployment:** {{e.g., "Vercel (production), Docker (local dev)"}}

## Code Standards

<!-- WHY THIS SECTION: Without explicit standards, Claude will use its
     own conventions — which change between sessions. Your codebase
     ends up with a mix of camelCase and snake_case, tabs and spaces,
     different import styles. This section prevents style drift. -->

- **Naming:** {{e.g., "camelCase for variables/functions, PascalCase for components/classes, SCREAMING_SNAKE for constants"}}
- **File naming:** {{e.g., "kebab-case for files (user-profile.ts), PascalCase for React components (UserProfile.tsx)"}}
- **Imports:** {{e.g., "External packages first, then internal modules, then relative imports. One blank line between groups."}}
- **Functions:** {{e.g., "Prefer pure functions. No side effects in utility functions. Use async/await over .then() chains."}}
- **Error handling:** {{e.g., "Only validate at system boundaries (user input, external APIs). Trust internal code."}}
- **Comments:** {{e.g., "Only where logic isn't self-evident. No JSDoc on internal functions unless they're library exports."}}
- **Testing:** {{e.g., "Every new function must have a test. Use describe/it pattern. No mocking of internal modules."}}

## Project Structure

<!-- WHY THIS SECTION: Claude needs to know where things go. Without this,
     it creates files in random locations, duplicates existing utilities,
     or puts tests in the wrong directory. This is your project's map. -->

```
{{PROJECT_NAME}}/
├── src/
│   ├── {{e.g., "routes/"}}      # {{e.g., "API route handlers"}}
│   ├── {{e.g., "services/"}}    # {{e.g., "Business logic"}}
│   ├── {{e.g., "models/"}}      # {{e.g., "Database models"}}
│   ├── {{e.g., "utils/"}}       # {{e.g., "Shared utilities"}}
│   └── {{e.g., "types/"}}       # {{e.g., "TypeScript type definitions"}}
├── tests/                       # Mirrors src/ structure
├── docs/                        # Project documentation
└── outputs/                     # Generated artifacts (if applicable)
```

- New API routes go in `{{path}}`
- Tests mirror source: `src/utils/foo.ts` → `tests/utils/foo.test.ts`
- Shared types go in `{{path}}`
- {{Any other placement rules}}

## Key Dependencies & Services

<!-- WHY THIS SECTION: Claude needs to know what external systems exist
     so it doesn't recreate functionality that's already available,
     and so it can make correct API calls. Without this, Claude might
     build a custom auth system when you already use Clerk. -->

- **Auth:** {{e.g., "Clerk — never build custom auth"}}
- **Payments:** {{e.g., "Stripe — use existing helpers in src/lib/stripe.ts"}}
- **Email:** {{e.g., "Resend via src/lib/email.ts"}}
- **Storage:** {{e.g., "S3 — presigned URLs only, never direct upload"}}
- **Monitoring:** {{e.g., "Sentry — all caught errors must be reported"}}
- **Environment variables:** {{e.g., "Defined in .env.example — never commit .env"}}

## Workflow Rules

<!-- WHY THIS SECTION: Without workflow rules, Claude commits with random
     messages, pushes without testing, and creates PRs with no description.
     These rules ensure Claude follows your team's development process. -->

### Git
- Branch naming: `{{e.g., "feature/description, fix/description, chore/description"}}`
- Commit messages: `{{e.g., "Conventional commits — feat:, fix:, chore:, docs:"}}`
- Always run `{{e.g., "npm test"}}` before committing
- Never push directly to `{{e.g., "main"}}` — always use PRs

### Build & Test
- Build command: `{{e.g., "npm run build"}}`
- Test command: `{{e.g., "npm test"}}`
- Lint command: `{{e.g., "npm run lint"}}`
- {{e.g., "All three must pass before committing"}}

### Pull Requests
- {{e.g., "Keep PRs under 400 lines of changes"}}
- {{e.g., "Include a summary of what changed and why"}}
- {{e.g., "Tag the relevant reviewer"}}

## Context Imports

<!-- WHY THIS SECTION: This is where CLAUDE.md becomes a "front door."
     Instead of cramming 500 lines of brand guidelines or API specs into
     this file, you import them. Claude reads these files on demand.
     Only import files that Claude genuinely needs for this project.
     Remove the @imports below and replace with your own, or delete
     this section entirely if you have no reference docs yet. -->

<!-- Uncomment and edit these as needed:
@docs/architecture.md
@docs/api-contracts.md
@docs/brand-voice.md
@docs/deployment-guide.md
-->

## Token Routing

<!-- WHY THIS SECTION: AI costs scale with token usage. Without routing
     rules, Claude loads every context file on every session, uses the
     most expensive model for trivial tasks, and writes 500-word responses
     when 50 words would do. These rules control cost and speed without
     sacrificing quality where it matters.

     HOW IT WORKS:
     - Model selection: route simple tasks to cheaper/faster models
     - Context loading: only pull in what's needed for the current task
     - Output length: match response length to task complexity
     - Subagent routing: use cheaper models for isolated subtasks -->

### Model Selection
- {{e.g., "Default to Sonnet for everyday coding tasks"}}
- {{e.g., "Use Opus only for: architecture decisions, complex debugging, multi-file refactors"}}
- {{e.g., "Use Haiku for: simple lookups, formatting, git operations, file searches"}}
- {{e.g., "When spawning subagents, default to Haiku unless the task requires reasoning"}}

### Context Loading
- {{e.g., "Only @import context files relevant to the current task — never load all at once"}}
- {{e.g., "Don't read files longer than 500 lines in full — read the relevant section only"}}
- {{e.g., "If context exceeds 50K tokens, compact before continuing"}}
- {{e.g., "Skills and rules are already lazy-loaded — don't duplicate their content in CLAUDE.md"}}

### Output Length
- {{e.g., "One-line answers for one-line questions"}}
- {{e.g., "Code changes: show the diff, skip the explanation unless asked"}}
- {{e.g., "Planning: be thorough. Implementation: be terse."}}
- {{e.g., "Never repeat back what the user said — just act on it"}}

### Cost Guards
- {{e.g., "Before retrying a paid API call or operation that costs credits, ask first"}}
- {{e.g., "Limit web searches to 3 per task unless explicitly told to dig deeper"}}
- {{e.g., "Don't spawn more than 3 parallel subagents without confirming"}}

## Communication Style

<!-- WHY THIS SECTION: Different projects need different communication.
     A hackathon project wants speed; a production API wants caution.
     Without this, Claude defaults to verbose explanations and
     unnecessary caveats. Tell it exactly how to talk to you. -->

- {{e.g., "Be concise. Lead with action, not explanation."}}
- {{e.g., "Use bullet points over paragraphs."}}
- {{e.g., "When referencing code, include file path and line number."}}
- {{e.g., "Don't summarize what you just did — I can read the diff."}}
- {{e.g., "Ask before making architectural decisions."}}
