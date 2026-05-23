# Getting Started — Beginner's Guide

A step-by-step walkthrough for **first-time users** of the Claude Project Skeleton. If you've never used this skeleton before, start here. For the full reference, see [README.md](README.md).

**Reading time:** 10 minutes. **Hands-on setup:** 30–45 minutes.

---

## What This Skeleton Is (in plain English)

Claude Code is an AI coding assistant. When you open it inside a project folder, it **automatically reads a few specific files** to learn what the project is, what rules to follow, and what it's allowed to do.

If those files don't exist, Claude makes things up. If they're filled in well, Claude behaves like a senior team member who already knows your codebase.

**This skeleton is the starting set of those files.** Copy it into every new project, fill in the blanks, and Claude is briefed before you type a single prompt.

---

## Before You Start

You need:

- [ ] **Claude Code installed** — run `claude --version` to check. If not installed, see [claude.com/code](https://claude.com/code).
- [ ] **A project folder** under `~/Projects/` (or `C:\Users\<you>\Projects\` on Windows). **Never use Desktop, Downloads, iCloud, or OneDrive** — those break file watchers and sync conflicts will eat your work.
- [ ] **Git** installed (`git --version`).
- [ ] **A code editor** (VS Code, Cursor, etc.).
- [ ] **15 minutes of uninterrupted time** to fill in CLAUDE.md properly. Doing this rushed is worse than not doing it at all.

---

## The 5-Step Setup

### Step 1 — Copy the skeleton into your new project

```bash
# macOS / Linux / WSL / Git Bash
mkdir -p ~/Projects/my-new-project
cd ~/Projects/my-new-project
cp -r ~/Projects/claude-project-skeleton/skeleton/. .
```

```powershell
# Windows PowerShell
New-Item -ItemType Directory -Force "$HOME\Projects\my-new-project"
Set-Location "$HOME\Projects\my-new-project"
Copy-Item -Recurse "$HOME\Projects\claude-project-skeleton\skeleton\*" .
```

You should now see this layout:

```
my-new-project/
├── CLAUDE.md              ← the most important file
├── README.md
├── .env.example
├── .gitignore
├── requirements.txt       ← delete if not a Python project
├── outputs/
└── .claude/
    ├── settings.json
    ├── rules/             ← examples — keep or delete
    ├── skills/            ← examples — keep or delete
    └── agents/            ← examples — keep or delete
```

### Step 2 — Fill in CLAUDE.md (the brain)

Open `CLAUDE.md`. You'll see ten sections with two kinds of placeholder:

- `{{REQUIRED_FIELD}}` — replace with your value
- `<!-- example: ... -->` — a hint showing what a good value looks like. **Delete the hint after you fill in the placeholder.**

Work top-to-bottom. For your first project, aim for "good enough," not perfect — you'll refine it as you go.

| Section | What to write | If you're unsure |
|---|---|---|
| **Project Identity** | One-liner: what is this, who owns it, who uses it | Skip "Goal" if no metrics yet |
| **Agent Role** | "You are a {role} working on {project}" | "senior engineer" is a safe default |
| **Agent Boundaries** | What Claude must NEVER do | Start with the defaults — they're sensible |
| **Tech Stack** | Languages + versions + frameworks | Be exact — "TypeScript 5.4" not "TypeScript" |
| **Code Standards** | Naming, testing, error-handling rules | Copy from another internal project if one exists |
| **Project Structure** | Folder tree + placement rules | Write what you have today; update as it grows |
| **Key Dependencies** | External services (Stripe, Clerk, Supabase…) | List the obvious ones; add more later |
| **Workflow Rules** | Git branch naming, PR rules, test command | Steal from your team's existing convention |
| **Context Imports** | `@import` paths to reference docs | Leave empty for now |
| **Communication Style** | How you want Claude to talk back | "Be concise. Skip recaps." is a fine default |

**Two rules that prevent 80% of mistakes:**

1. **Be specific.** "Use good naming" teaches Claude nothing. "camelCase for variables, PascalCase for components, SCREAMING_SNAKE for constants" is useful.
2. **Keep it under 200 lines.** If a section grows too long, that content belongs in a `.claude/rules/` file or in a separate doc you `@import`.

### Step 3 — Tune permissions in `.claude/settings.json`

This file controls what Claude can do **without asking you first**. Open it and look at two lists:

- **`allow`** — commands Claude can run automatically. Add your project's safe commands here so you're not constantly clicking "Yes":
  ```json
  "Bash(pnpm test)",
  "Bash(pnpm run build)",
  "Bash(pnpm lint)"
  ```
- **`deny`** — commands Claude must NEVER run, even if you say yes. The defaults block destructive things (`rm -rf`, force-push, `DROP TABLE`). **Keep them.**

> **Rule of thumb:** if a command could break production, lose data, or push something irreversible — it goes in `deny`. If it's a fast, read-only, or test-suite-style command — it goes in `allow`.

### Step 4 — Write README.md (for your human teammates)

`CLAUDE.md` is for the AI. `README.md` is for the humans who'll join the project later. Fill in:

- What the project does (2–3 sentences)
- How to clone, install, and run it
- What env vars are needed (cross-reference `.env.example`)
- Links to dashboards (Supabase, Vercel, Sentry…)

If you skip this, the next person to touch the project — including future-you — will waste an hour figuring out how to start it.

### Step 5 — Initialize git and commit

```bash
git init
git add CLAUDE.md README.md .claude/settings.json .gitignore .env.example
git commit -m "Initial project setup with Claude skeleton"
```

**You're done.** Open a terminal in this folder, run `claude`, and Claude is already briefed.

---

## Your First Session — What to Expect

When you run `claude` in your new project, here's what happens behind the scenes:

```
1. Claude reads CLAUDE.md           ← knows your stack, rules, role
2. Claude reads .claude/settings.json ← knows what it can and can't do
3. Claude indexes .claude/skills/    ← /skill-name commands ready
4. Claude indexes .claude/agents/    ← subagents ready to spawn
5. You start prompting              ← Claude is fully briefed
```

You should NOT have to say things like "we use TypeScript" or "don't push to main" — that's already in CLAUDE.md. If you find yourself repeating instructions, that's a sign something is missing from CLAUDE.md.

### A good first prompt

Don't lead with a vague request. Lead with what you want and the constraints:

> "Set up the initial folder structure for a Next.js 14 app router project with Tailwind. Follow the structure in CLAUDE.md. Don't install dependencies yet — I'll do that."

### A bad first prompt

> "build me an app"

Vague prompts produce vague code. Be specific about scope, constraints, and what NOT to do.

---

## When Claude Misbehaves — Where to Fix It

| Symptom | Likely cause | Fix |
|---|---|---|
| Claude used the wrong library | Not listed in **Key Dependencies** | Add it explicitly: "Auth: Clerk — never build custom auth" |
| Claude ignored a coding rule | Rule is vague or missing | Rewrite it to be concrete in **Code Standards** |
| Claude ran a dangerous command | Not in `deny` list | Add it to `.claude/settings.json` `deny` |
| Claude asks permission for everything | Common safe commands missing from `allow` | Add them to `.claude/settings.json` `allow` |
| Claude keeps loading irrelevant stuff | One big CLAUDE.md applied to everything | Move file-specific rules into `.claude/rules/` with `paths:` frontmatter |
| Claude is too verbose | Communication Style is missing | Add: "Be concise. Skip recaps. Lead with action." |

**Most "Claude did something stupid" moments aren't Claude being stupid — they're CLAUDE.md being incomplete.** When you fix the file once, every future session gets it right.

---

## Personal Overrides (without breaking the team)

You may have personal preferences that shouldn't be forced on the whole team. Create these in the project root:

**`CLAUDE.local.md`** (gitignored automatically):
```markdown
# My Overrides
- I'm new to this codebase — explain decisions when I ask
- I don't have deploy access — skip deploy steps
- Be verbose with error explanations
```

**`.claude/settings.local.json`** (gitignored automatically):
```json
{ "permissions": { "allow": ["Bash(gh pr view:*)"], "deny": [] } }
```

These supplement the shared files — they don't replace them. **Never commit them.** The `.gitignore` shipped in the skeleton already excludes them.

---

## When to Graduate to Tier 2

The skeleton ships with example `rules/`, `skills/`, and `agents/` folders. For your **first** project, you can mostly ignore these. Add them when you hit the trigger:

| You hit this trigger… | …add this |
|---|---|
| CLAUDE.md is over 150 lines, or you have rules that only apply to certain files | `.claude/rules/topic.md` with `paths:` frontmatter |
| You've given Claude the same multi-step instructions 3+ times | `.claude/skills/my-workflow/SKILL.md` — then invoke with `/my-workflow` |
| You want Claude to do a read-only task (code review, security scan) with restricted permissions | `.claude/agents/my-agent.md` |

The example files in the skeleton (`api.md`, `tests.md`, `deploy/SKILL.md`, `code-reviewer.md`) show the pattern. **Either fill them in with your real content or delete them — empty placeholders just add noise.**

---

## Common First-Day Mistakes

| Mistake | Why it hurts | Do this instead |
|---|---|---|
| Skipping CLAUDE.md "to save time" | You'll spend that time on every future prompt re-explaining the project | Spend 15 mins now, save 15 mins per day |
| Filling CLAUDE.md with vague platitudes ("write clean code") | Claude can't act on vague rules | Be concrete and rule-shaped |
| Keeping example files you didn't customize | Wasted context, confusing for teammates | Delete `api.md`, `tests.md`, etc. if not used |
| Allowing `Bash(*)` in permissions | Claude can run anything — security risk | Allowlist specific commands only |
| Committing `CLAUDE.local.md` | Your personal prefs leak to the team | Check `.gitignore` includes it (the skeleton's does) |
| Using Desktop / OneDrive / iCloud for the project folder | File sync conflicts corrupt your work | Use `~/Projects/` |
| Putting secrets in CLAUDE.md or README.md | They get committed to git | Use `.env` (which is gitignored) and document the keys in `.env.example` |

---

## Glossary

- **CLAUDE.md** — The agent's brain. Auto-loaded every session. The most important file in this skeleton.
- **README.md** — The human's brief. Claude does NOT read this unless explicitly imported with `@README.md`.
- **`.claude/settings.json`** — Permissions allowlist/denylist and hooks. Auto-loaded every session.
- **`.claude/rules/`** — File-scoped guardrails. Each rule has `paths:` frontmatter; it loads only when Claude touches matching files.
- **`.claude/skills/<name>/SKILL.md`** — A reusable workflow you trigger with `/<name>`. Lives in the main session with full permissions.
- **`.claude/agents/<name>.md`** — An isolated subagent with restricted permissions. Claude spawns it for specific tasks.
- **`CLAUDE.local.md`** — Per-person overrides. Gitignored. Never committed.
- **`.env.example`** — Template listing required env-var names. Copy to `.env` and fill in. `.env` is gitignored.
- **`@import`** — A line in CLAUDE.md like `@docs/brand-voice.md` that pulls another file's content into Claude's context.
- **Hook** — A shell command in `settings.json` that runs automatically before/after Claude actions (e.g. a lint check after every file edit).
- **Tier 1 / Tier 2** — Tier 1 = mandatory files (CLAUDE.md, README.md, settings.json…). Tier 2 = optional progressive add-ons (rules, skills, agents).

---

## Next Steps

1. **Right now:** copy the skeleton into your real project and fill in CLAUDE.md.
2. **First week:** notice which prompts you repeat — those are candidates for a `.claude/skills/` entry.
3. **First month:** review CLAUDE.md and tighten anything Claude got wrong. The file should evolve with the project.
4. **Ongoing:** if you spot a rule that would help the whole team, propose it as an update to the **shared skeleton repo** — that way every future project benefits.

For deeper reference, see the full [README.md](README.md). For the file structure rationale and design principles, see the "Design Principles" section at the bottom of that file.
