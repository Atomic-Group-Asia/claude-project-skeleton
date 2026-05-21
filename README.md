# Claude Project Skeleton

A standardized project template for teams using Claude Code. Copy the `skeleton/` folder into any new project to give Claude a consistent, well-structured starting point.

**Owner:** Jon Lai / Atomic Group
**Last updated:** 2026-05-21

---

## Why This Exists

When every team member sets up Claude Code differently, you get inconsistent AI behavior across projects. One person's Claude follows strict coding standards; another's hallucinates freely. One project has permissions locked down; another lets Claude run any shell command.

This skeleton solves that by defining a **minimum standard** every project must have. Claude Code reads specific files automatically at session start — this skeleton ensures those files exist, are well-structured, and enforce your team's standards from the first prompt.

---

## How Claude Code Loads Files

Understanding what Claude reads (and when) is critical to understanding why this skeleton is shaped the way it is:

| File | Loaded automatically? | When? |
|------|----------------------|-------|
| `CLAUDE.md` | Yes | Every session start. This is the #1 most important file. |
| `.claude/settings.json` | Yes | Every session start. Parsed for permissions and hooks. |
| `.claude/rules/*.md` | Yes, conditionally | Only when Claude touches files matching the rule's `paths:` frontmatter. |
| `.claude/skills/*/SKILL.md` | Indexed at start | Full content loads only when someone invokes `/skill-name`. |
| `.claude/agents/*.md` | Indexed at start | Full content loads only when Claude spawns that subagent. |
| `CLAUDE.local.md` | Yes | Every session start. Personal overrides, never committed to git. |
| `.claude/settings.local.json` | Yes | Every session start. Personal permission overrides, auto-gitignored. |
| `README.md` | No | Claude only reads this if asked, or if CLAUDE.md imports it with `@README.md`. |
| `MEMORY.md` | Yes, but system-managed | Lives at `~/.claude/projects/<path>/memory/MEMORY.md` — Claude creates and manages this automatically. Not part of the project skeleton. |

**Key insight:** If a file isn't in the table above, Claude doesn't know it exists unless you tell it. That's why CLAUDE.md uses `@imports` — to point Claude to reference docs it wouldn't otherwise find.

---

## The Three Tiers

### Tier 1 — Mandatory (every project, day 1)

These files are the baseline. Without them, Claude operates with zero project context.

```
project/
├── CLAUDE.md                    # Agent brain (Claude reads this every session)
├── README.md                    # Human brief
├── .env.example                 # Template for environment variables (copy to .env)
├── .gitignore                   # Keeps local/secret files out of git
├── outputs/                     # Where generated artifacts go (optional — delete if unused)
└── .claude/
    └── settings.json            # Permissions & hooks
```

**Stack-specific extras** the skeleton ships:

- `requirements.txt` — Python dependency manifest. **Delete it if this is not a Python project.**

**Why these and not fewer?**

- **Without CLAUDE.md:** Claude has no idea what the project is, what stack you use, or what rules to follow. Every team member gets different AI behavior. This is the #1 cause of "Claude did something stupid" — it wasn't stupid, it was uninformed.
- **Without settings.json:** Claude has default permissions, which are either too loose (security risk) or too tight (constant permission prompts that slow everyone down). Hooks don't run, so there's no quality gate on Claude's output.
- **Without README.md:** New team members (human ones) can't onboard. Claude can also reference it via `@README.md` for project context.
- **Without .env.example:** New developers don't know which env vars they need, and the README's `cp .env.example .env` step fails on first clone.

**Note on non-Claude agents:** Cursor / Codex / Windsurf / Aider can read `CLAUDE.md` directly — point them at it, or symlink `AGENTS.md → CLAUDE.md` per-project if your agent only reads `AGENTS.md`. The skeleton does not ship a separate `AGENTS.md` because keeping two copies in sync drifts within a week.

### Tier 2 — Progressive (add when complexity demands it)

These are not needed on day 1. Add each one when you hit its trigger.

```
└── .claude/
    ├── rules/                   # File-scoped guardrails
    ├── skills/                  # Reusable workflows
    └── agents/                  # Specialized subagents
```

| Item | Trigger to add it |
|------|-------------------|
| `rules/` | When CLAUDE.md exceeds ~150 lines, or when different parts of the codebase need different rules |
| `skills/` | When you catch yourself giving Claude the same multi-step instructions repeatedly |
| `agents/` | When you need Claude to do isolated tasks (code review, security scan) with restricted permissions |

**Why not include these on day 1?** Empty directories with placeholder files teach Claude nothing. They just add noise. Rules, skills, and agents are powerful — but only when they contain real content shaped by real project needs.

### Team Additions — Per-person overrides (gitignored)

```
├── CLAUDE.local.md              # Personal instruction overrides
└── .claude/
    └── settings.local.json      # Personal permission overrides
```

**Why these matter for teams:** Two developers on the same project might need different permissions (one has deploy access, another doesn't) or different preferences (one wants verbose output, another wants terse). These files let each person customize without affecting the shared config.

---

## File Reference

### Tier 1 Files

| File | Template | Purpose |
|------|----------|---------|
| `CLAUDE.md` | [skeleton/CLAUDE.md](skeleton/CLAUDE.md) | Agent role, boundaries, tech stack, code standards, workflow rules, context imports |
| `README.md` | [skeleton/README.md](skeleton/README.md) | Human-facing project brief |
| `.claude/settings.json` | [skeleton/.claude/settings.json](skeleton/.claude/settings.json) | Permissions allowlist, hooks, model config |
| `.env.example` | [skeleton/.env.example](skeleton/.env.example) | Env-var template; copy to `.env` and fill in |
| `.gitignore` | [skeleton/.gitignore](skeleton/.gitignore) | Keeps secrets and personal files out of git |
| `outputs/README.md` | [skeleton/outputs/README.md](skeleton/outputs/README.md) | Output-routing convention (delete the folder if unused) |
| `requirements.txt` | [skeleton/requirements.txt](skeleton/requirements.txt) | Python deps — **delete if not a Python project** |

### Tier 2 Files

| File | Template | Purpose |
|------|----------|---------|
| `.claude/rules/api.md` | [skeleton/.claude/rules/api.md](skeleton/.claude/rules/api.md) | Example: guardrails for API files only |
| `.claude/rules/tests.md` | [skeleton/.claude/rules/tests.md](skeleton/.claude/rules/tests.md) | Example: guardrails for test files only |
| `.claude/skills/deploy/SKILL.md` | [skeleton/.claude/skills/deploy/SKILL.md](skeleton/.claude/skills/deploy/SKILL.md) | Example: reusable deploy workflow |
| `.claude/agents/code-reviewer.md` | [skeleton/.claude/agents/code-reviewer.md](skeleton/.claude/agents/code-reviewer.md) | Example: isolated code review subagent |

### Team Files

These are **per-person** files. They are gitignored, so they don't ship with the skeleton — you create them yourself when you need them.

| File | Purpose |
|------|---------|
| `CLAUDE.local.md` | Personal CLAUDE overrides (gitignored) |
| `.claude/settings.local.json` | Personal permissions (auto-gitignored) |

**Minimal `CLAUDE.local.md`:**

```markdown
# My Overrides

- I'm new to this codebase — explain architectural decisions when I ask
- I don't have deploy access — skip deploy steps
```

**Minimal `.claude/settings.local.json`:**

```json
{ "permissions": { "allow": ["Bash(gh pr view:*)"], "deny": [] } }
```

---

## Team Playbook — How to Use This

### Step 1: Starting a New Project

Every new project at Atomic Group starts the same way. No exceptions.

```bash
# 1. Create your project in ~/Projects/ (NEVER Desktop, Downloads, or iCloud)
mkdir ~/Projects/my-new-project
cd ~/Projects/my-new-project

# 2. Copy the skeleton
cp -r ~/Projects/claude-project-skeleton/skeleton/. .

# 3. Open in your editor
code .    # or cursor, or whatever you use
```

### Step 2: Fill In CLAUDE.md (15-20 minutes)

Open `CLAUDE.md`. You'll see 10 sections with two kinds of placeholder to fill in:

- `{{REQUIRED_FIELD}}` — replace with your value
- `<!-- example: ... -->` — inline comment showing what a good value looks like; delete after replacing
- Bullets under `<!-- Examples — replace these -->` are sample rules — rewrite them as your project's actual rules

Work through them top to bottom:

| Section | What to fill in | Time |
|---------|----------------|------|
| **Project Identity** | Project name, owner, one-line goal | 1 min |
| **Agent Role** | What Claude's job is in THIS project | 2 min |
| **Agent Boundaries** | What Claude must never do, what it can do freely | 3 min |
| **Tech Stack** | Languages, frameworks, versions — be specific | 2 min |
| **Code Standards** | Naming conventions, testing requirements, formatting | 3 min |
| **Project Structure** | Folder layout — where things go | 2 min |
| **Key Dependencies** | External services (auth, payments, databases) | 2 min |
| **Workflow Rules** | Git conventions, PR process, deploy steps | 2 min |
| **Context Imports** | `@import` any reference docs (brand guides, SOPs) | 1 min |
| **Communication Style** | How Claude should talk to your team | 1 min |

**Rules of thumb:**
- Keep the whole file under 200 lines. If a section needs more than 20 lines, that content belongs in a separate file imported with `@`
- Every line should earn its place. Ask: "If I remove this line, will Claude make a mistake?" If no, delete it.
- Be specific. "Use TypeScript" is useless. "TypeScript 5.4, strict mode, no `any` types" is useful.
- Delete the `<!-- example: ... -->` comments after you've filled in the placeholder — they're scaffolding, not instructions to Claude.

### Step 3: Configure Permissions (5 minutes)

Open `.claude/settings.json`. Edit two things:

**1. The `allow` list — what Claude can do without asking:**
- Add your project's test, build, and lint commands
- Add read access to directories Claude needs
- Keep it minimal — only whitelist commands that are SAFE to auto-run
- Example: `"Bash(pnpm test)"`, `"Bash(pnpm run build)"`

**2. The `deny` list — what Claude must NEVER do:**
- Keep the defaults (no `rm -rf`, no `force-push`, no `npm publish`)
- Add project-specific dangers (e.g., `"Bash(prisma migrate deploy*)"` if you don't want auto-migrations)

**The hook** (PostToolUse syntax check) works out of the box for Python and JS/TS. If your project uses another language, edit the hook or remove it.

### Step 4: Write README.md (10 minutes)

Open `README.md`. This is for **humans**, not Claude. Fill in:
- What the project does (2-3 sentences)
- How to set up and run it
- What environment variables are needed
- Links to external dashboards and services

### Step 5: Initialize Git and Commit

```bash
git init
git add CLAUDE.md README.md .claude/settings.json .gitignore .env.example
git commit -m "Initial project setup with Claude skeleton"
```

**Cross-platform note:** the PostToolUse hook in `.claude/settings.json` uses POSIX shell syntax (case statement, `${VAR##*.}`). It works on macOS, Linux, WSL, and Git Bash on Windows. On native Windows PowerShell it will no-op silently — if your team uses Windows without WSL, rewrite the hook in PowerShell or swap in a Node/Python script.

**That's it. Your project is ready for Claude Code.** Open a terminal, run `claude`, and Claude already knows your project's role, stack, rules, and boundaries.

---

## Day-to-Day Usage

### What happens when you open Claude Code

```
You open Claude Code in your project directory
         ↓
Claude auto-reads CLAUDE.md
         ↓
Claude follows @imports → reads any referenced docs
         ↓
Claude loads .claude/settings.json (permissions, hooks)
         ↓
Claude loads any matching .claude/rules/ for files you're editing
         ↓
Claude is fully briefed — ready to work
```

You don't need to say "read the brand guide" or "check the coding standards." Claude already has them. Just start working.

### When Claude does something wrong

**It ignored a coding standard?** → The standard is probably missing from CLAUDE.md or too vague. Add it, be specific.

**It used the wrong library/approach?** → Add it to the "Key Dependencies" or "Agent Boundaries" section. "Never use X, always use Y" works.

**It ran a dangerous command?** → Add it to the `deny` list in settings.json. That's a hard block, not advisory.

**It keeps loading irrelevant context?** → Move that content from CLAUDE.md into a `.claude/rules/` file with `paths:` frontmatter so it only loads when relevant.

### When to personalize (CLAUDE.local.md)

Create `CLAUDE.local.md` in the project root (it's gitignored) when you need personal overrides:

```markdown
# My Overrides

- I'm new to this codebase — explain architectural decisions when I ask about them
- I don't have deploy access — skip deploy steps
- Be verbose with error explanations
```

This supplements the shared CLAUDE.md without changing it for everyone else. If your override conflicts with CLAUDE.md, your local file wins.

---

## Growing Beyond Tier 1

### When to add `.claude/rules/` (Tier 2)

**Trigger:** Your CLAUDE.md is over 150 lines, OR you notice Claude applying API rules when you're editing CSS.

**How:**
1. Identify which CLAUDE.md sections only apply to certain files
2. Move that content into `.claude/rules/topic.md`
3. Add `paths:` frontmatter to scope it

```markdown
---
name: Frontend Rules
description: Standards for React components
paths:
  - "src/components/**"
  - "src/pages/**"
---

- Use Tailwind classes only, no inline styles
- Every component must have a .test.tsx file
- Use named exports, not default exports
```

Now these rules only load when Claude touches frontend files. Your CLAUDE.md gets shorter, and Claude's context stays lean.

### When to add `.claude/skills/` (Tier 2)

**Trigger:** You've given Claude the same multi-step instructions 3+ times.

**How:**
1. Create a folder: `.claude/skills/my-workflow/`
2. Create `SKILL.md` inside it with `name:` and `description:` frontmatter
3. Write the steps Claude should follow
4. Now anyone on the team can type `/my-workflow` to run it

**Examples of good skills:**
- `/deploy` — run tests, build, deploy to staging
- `/scaffold` — create a new module with boilerplate, tests, and types
- `/release` — bump version, update changelog, tag, push
- `/review` — review PR against coding standards

**Bad candidates for skills (just put in CLAUDE.md instead):**
- One-off instructions
- Simple rules ("use camelCase")
- Anything that doesn't have multiple steps

### When to add `.claude/agents/` (Tier 2)

**Trigger:** You need Claude to do a task with **restricted permissions** — typically read-only analysis.

**How:**
1. Create `.claude/agents/my-agent.md`
2. Set `tools:` frontmatter to restrict what it can access
3. Set `model:` frontmatter if you want a cheaper model for simple tasks

**Examples of good agents:**
- `code-reviewer.md` — read-only, can't edit files, reviews against standards
- `security-scanner.md` — read-only, checks for common vulnerabilities
- `doc-writer.md` — can only write to `docs/` directory

**Key difference from skills:**
- **Skills** run in the main session with full permissions
- **Agents** run in isolated context with restricted permissions

Use skills for workflows you trust. Use agents for tasks where you want guardrails.

---

## Team Onboarding Checklist

When a new team member joins and starts using Claude Code:

- [ ] They clone this skeleton repo
- [ ] They understand the 3 tiers (mandatory, progressive, personal)
- [ ] For each project they work on:
  - [ ] Verify CLAUDE.md exists and is filled in
  - [ ] Verify .claude/settings.json has appropriate permissions
  - [ ] Create their own CLAUDE.local.md if they need personal overrides
  - [ ] Create their own .claude/settings.local.json if they need different permissions
- [ ] They know NOT to:
  - [ ] Edit the shared CLAUDE.md for personal preferences (use CLAUDE.local.md)
  - [ ] Commit CLAUDE.local.md or settings.local.json
  - [ ] Create projects outside ~/Projects/
  - [ ] Store secrets in any committed file

---

## Common Mistakes

| Mistake | Why it's bad | Fix |
|---------|-------------|-----|
| Putting everything in CLAUDE.md | Claude's context fills up, important rules get diluted | Keep under 200 lines, use @imports and rules/ |
| Empty placeholder files | Claude loads them but learns nothing — wasted context | Only create files when they have real content |
| Overly broad permissions | Claude runs dangerous commands without asking | Whitelist specific commands, not patterns |
| No permissions at all | Claude asks permission for EVERYTHING — slow | Add your safe commands to the allow list |
| Committing CLAUDE.local.md | Your personal preferences override everyone else's | Ensure .gitignore includes it |
| Duplicating content | Same rules in CLAUDE.md AND rules/ files | Single source of truth — pick one location |
| Vague instructions | "Write good code" teaches Claude nothing | "Use camelCase, no `any` types, 80% test coverage" |
| Mixing audiences | README.md written for Claude, or CLAUDE.md written for humans | CLAUDE.md = for Claude. README.md = for humans. |

---

## FAQ

**Q: Can I have multiple CLAUDE.md files in subdirectories?**
A: Yes. Claude loads CLAUDE.md from the project root, plus any CLAUDE.md files in parent directories. But keep it simple — one per project is usually enough.

**Q: What if I don't know my tech stack yet?**
A: Start with just the Project Identity and Agent Role sections. Add Tech Stack and Code Standards once you've made those decisions. A partial CLAUDE.md is better than none.

**Q: How do @imports work?**
A: Add a line like `@docs/brand-voice.md` in CLAUDE.md. Claude reads that file as if its content were inline at that point. The file can live anywhere in the project — just give the relative path.

**Q: Does Claude remember things between sessions?**
A: Yes — via MEMORY.md, which Claude manages automatically at `~/.claude/projects/<path>/memory/`. You don't create or edit this file. It's per-user, per-project, and never committed to git.

**Q: What if two team members disagree on a CLAUDE.md rule?**
A: The shared CLAUDE.md should reflect team consensus. Individual preferences go in CLAUDE.local.md. If it's a real disagreement about standards, resolve it as a team — then update CLAUDE.md.

**Q: Can I use this skeleton for non-code projects?**
A: Yes. Content projects, research projects, data analysis — the skeleton works for anything Claude Code touches. Just adapt the sections (e.g., replace "Code Standards" with "Content Standards").

---

## Design Principles

1. **Claude reads CLAUDE.md, humans read README.md.** Don't mix audiences. CLAUDE.md is written FOR Claude, README.md is written FOR people.

2. **CLAUDE.md is an index, not a container.** Keep it under 200 lines. Use `@imports` to pull in heavy reference docs from wherever they live. Don't duplicate content.

3. **Permissions are explicit, not implicit.** settings.json should whitelist exactly what Claude can do. Default-deny is safer than default-allow.

4. **Rules scope to files, not to sessions.** A rule about API design shouldn't load when Claude is editing CSS. Use `paths:` frontmatter to keep context lean.

5. **Skills replace repetition.** If you've given Claude the same 10-step instruction three times, it's a skill. Write it once, invoke with `/name`.

6. **Local files are for people, shared files are for teams.** Never commit CLAUDE.local.md or settings.local.json. They exist so individuals can customize without breaking team config.

7. **Start minimal, grow intentionally.** An empty rules/ folder helps nobody. Add Tier 2 components only when real project needs demand them.
