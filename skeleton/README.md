# {{PROJECT_NAME}}

<!-- =============================================================
     TIER 1 — MANDATORY
     This file is for HUMANS, not Claude. Claude reads CLAUDE.md.
     This is what a new team member reads to understand and run
     the project. Keep it practical and up to date.

     Placeholder convention:
       {{REQUIRED_FIELD}}   — must be replaced
       <!-\- example: ... -\->  — shows what to put in the placeholder
     ============================================================= -->

## What This Does

{{TWO_OR_THREE_SENTENCES}}
<!-- example: An internal billing dashboard for the finance team. Pulls invoice data from Stripe, reconciles it against our ledger, and surfaces discrepancies for review. Replaces the spreadsheet-based reconciliation that took 2 days per month. -->

## Owner

- **Lead:** {{LEAD_NAME}}
- **Team:** {{TEAM}}
- **Started:** {{START_DATE}}   <!-- example: 2026-03-15 -->

## Quick Start

### Prerequisites

<!-- Replace with your project's actual prerequisites -->
- Node.js 20+
- pnpm
- Docker (for local database)

### Setup

```bash
# Clone the repo
git clone {{REPO_URL}}
cd {{PROJECT_NAME}}

# Install dependencies
{{INSTALL_COMMAND}}        # example: pnpm install

# Set up environment
cp .env.example .env
# Edit .env with your credentials

# Start the development server
{{DEV_COMMAND}}            # example: pnpm dev
```

### Running Tests

```bash
{{TEST_COMMAND}}           # example: pnpm test      — unit tests
{{E2E_COMMAND}}            # example: pnpm test:e2e  — end-to-end
{{LINT_COMMAND}}           # example: pnpm lint      — linting
```

## Architecture

{{HIGH_LEVEL_DESCRIPTION}}
<!-- A diagram or short paragraph explaining how the project is structured. -->

```
{{FOLDER_TREE}}
```

## Environment Variables

| Variable | Description | Where to get it |
|----------|-------------|-----------------|
| `{{VAR_NAME}}` | {{WHAT_IT_IS_FOR}} | {{WHERE_TO_FIND_VALUE}} |

**Note:** Never commit `.env` files. Use `.env.example` as a template.

## External Services

| Service | URL | Purpose |
|---------|-----|---------|
| {{SERVICE_NAME}} | {{URL}} | {{PURPOSE}} |
<!-- example row: Supabase Dashboard | https://app.supabase.com/project/xxx | Database management -->

## Deployment

{{DEPLOY_INSTRUCTIONS}}
<!-- example: CI auto-deploys main to staging on merge. Production deploys are manual via `pnpm deploy:prod` after staging QA. -->

## Contributing

1. Create a branch: {{BRANCH_NAMING}}   <!-- example: `feature/short-description` -->
2. Make your changes
3. Run tests: {{TEST_COMMAND}}
4. Open a PR with a summary of changes

## Claude Code

This project uses Claude Code with a standardized skeleton. See [CLAUDE.md](CLAUDE.md) for the AI agent's configuration. If you need personal overrides, create `CLAUDE.local.md` in this folder (it's gitignored — see the outer skeleton README for a minimal template).
