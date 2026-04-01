# {{PROJECT_NAME}}

<!-- =============================================================
     TIER 1 — MANDATORY
     This file is for HUMANS, not Claude. Claude reads CLAUDE.md.
     This is what a new team member reads to understand and run
     the project. Keep it practical and up to date.
     ============================================================= -->

## What This Does

{{2-3 sentences explaining what the project does and why it exists.}}

## Owner

- **Lead:** {{Name}}
- **Team:** {{Team or department}}
- **Started:** {{Date}}

## Quick Start

### Prerequisites

- {{e.g., "Node.js 20+"}}
- {{e.g., "pnpm"}}
- {{e.g., "Docker (for local database)"}}

### Setup

```bash
# Clone the repo
git clone {{repo-url}}
cd {{project-name}}

# Install dependencies
{{e.g., "pnpm install"}}

# Set up environment
cp .env.example .env
# Edit .env with your credentials

# Start the development server
{{e.g., "pnpm dev"}}
```

### Running Tests

```bash
{{e.g., "pnpm test"}}           # Unit tests
{{e.g., "pnpm test:e2e"}}       # End-to-end tests
{{e.g., "pnpm lint"}}           # Linting
```

## Architecture

{{High-level description of how the project is structured. Can be a diagram or a short paragraph.}}

```
{{Folder tree showing the major directories and what they contain}}
```

## Environment Variables

| Variable | Description | Where to get it |
|----------|-------------|-----------------|
| `{{VAR_NAME}}` | {{What it's for}} | {{Where to find the value}} |

**Note:** Never commit `.env` files. Use `.env.example` as a template.

## External Services

| Service | URL | Purpose |
|---------|-----|---------|
| {{e.g., "Supabase Dashboard"}} | {{URL}} | {{e.g., "Database management"}} |
| {{e.g., "Vercel Dashboard"}} | {{URL}} | {{e.g., "Deployment & logs"}} |
| {{e.g., "Sentry"}} | {{URL}} | {{e.g., "Error tracking"}} |

## Deployment

{{How to deploy — CI/CD pipeline, manual steps, or both.}}

## Contributing

1. Create a branch: `{{branch naming convention}}`
2. Make your changes
3. Run tests: `{{test command}}`
4. Open a PR with a summary of changes

## Claude Code

This project uses Claude Code with a standardized skeleton. See [CLAUDE.md](CLAUDE.md) for the AI agent's configuration. If you need personal overrides, create `CLAUDE.local.md` (it's gitignored).
