# {{PROJECT_NAME}} — Gemini CLI Instructions

<!-- This file mirrors CLAUDE.md for Gemini CLI.
     Keep in sync with CLAUDE.md when making changes to agent behavior. -->

## Project Identity
- **What:** {{One-line description}}
- **Goal:** {{What success looks like}}

## Agent Role
You are a {{role}} working on {{PROJECT_NAME}}.
Your job is to {{primary responsibility}}.
When in doubt, {{guiding principle}}.

## Core Rules
- Always plan before executing. Present the plan first.
- Never delete files, branches, or data without asking.
- Never store secrets outside .env files.

## Output Routing
- Generated files go to `outputs/` — never the project root.
- Temp/scratch files go to `outputs/tmp/`.

## Tech Stack
- **Language:** {{e.g., "TypeScript 5.4"}}
- **Framework:** {{e.g., "Next.js 14"}}
- **Testing:** {{e.g., "Vitest"}}

## Code Standards
- {{Naming conventions}}
- {{Import ordering}}
- {{Testing requirements}}

## Workflow
- Run `{{test command}}` before committing.
- Branch naming: `{{convention}}`
- Never push directly to main.

## Gemini Tool Mapping
- Read = read_file, Edit = edit_file, Write = write_file
- Bash = run_command, Glob = find_files, Grep = search_code
