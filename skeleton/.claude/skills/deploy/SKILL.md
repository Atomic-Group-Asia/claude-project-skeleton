---
name: deploy
description: Run the full deploy pipeline — tests, build, and deploy to staging or production
---

<!-- =============================================================
     TIER 2 — ADD WHEN NEEDED
     Trigger: When you catch yourself giving Claude the same
     multi-step instructions repeatedly. Write it once as a skill,
     invoke with /deploy forever after.

     WHY SKILLS EXIST:
     Skills are reusable workflows that any team member can invoke
     with a slash command (e.g., /deploy). Unlike CLAUDE.md rules
     which are passive context, skills are active — they define
     a sequence of steps Claude follows when triggered.

     Skills are INDEXED at session start (Claude knows they exist)
     but only LOADED when invoked (they don't waste context).

     HOW TO USE:
     1. Team member types: /deploy
     2. Claude loads this SKILL.md
     3. Claude follows the steps below
     4. Team member reviews and approves at each checkpoint

     HOW TO CREATE YOUR OWN:
     1. mkdir .claude/skills/my-workflow
     2. Create SKILL.md with name/description frontmatter + steps
     3. Claude auto-discovers it on next session start
     ============================================================= -->

# Deploy Pipeline

Run the full deployment pipeline with safety checks at each stage.

## Steps

### 1. Pre-flight Checks
- Confirm current branch: `git branch --show-current`
- Check for uncommitted changes: `git status --porcelain`
- If there are uncommitted changes, STOP and ask whether to commit or stash first

### 2. Run Tests
```bash
{{npm test}}
```
- If any tests fail, STOP and report which tests failed
- Do not proceed to build with failing tests

### 3. Build
```bash
{{npm run build}}
```
- If the build fails, STOP and report the error
- Do not proceed to deploy with a broken build

### 4. Confirm Target
- Ask the user: "Deploy to **staging** or **production**?"
- Default to staging if unclear
- For production: require explicit confirmation ("Yes, deploy to production")

### 5. Deploy
```bash
# Staging
{{npm run deploy:staging}}

# Production (only if explicitly confirmed)
{{npm run deploy:production}}
```

### 6. Verify
- Check the deployment URL is reachable
- Report the deployed URL and any relevant logs
- Ask: "Deployment complete. Anything else to verify?"
