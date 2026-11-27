# Start here (teammates)

We're building one project tonight for Codex Community Night (Black Friday edition, theme "Build Beyond the Sale").
Tracks: **01 The Better Buy** (shoppers: make one buying decision easier) or **02 The Smarter Shop** (sellers: solve one everyday problem for a shop).
Judged on one working flow: **who it helps, the problem, what changed.**

This repo is built from [agentic-hack-kit](https://github.com/akpmohan07/agentic-hack-kit): agents grill, plan, build, deploy and test; humans decide the problem and judge the result.

## Right now: add your idea (5 min)

1. Accept the GitHub invite (email, or github.com/notifications).
2. Clone and add your idea:
   ```bash
   gh repo clone akpmohan07/bf-build-night
   cd bf-build-night
   cp ideas/TEMPLATE.md ideas/idea-<your-name>.md
   ```
3. Fill in `ideas/idea-<your-name>.md` (or ask your agent to write it from what you tell it).
4. **Push it straight away** — only your own file, straight to `main`:
   ```bash
   git add ideas/idea-<your-name>.md
   git commit -m "idea: <short name>"
   git pull --rebase && git push
   ```
5. We compare the ideas in the shared doc and pick one.

Ideas so far: see `ideas/`. Mohan's is `ideas/idea-a-chair-buying-assistant.md`.

## After we pick: build your part

1. Mohan (the driver) runs `$hack` in team mode. Be there for the grill and Meeting 1 (about 20 min).
2. When `TEAM.md` appears and your issue says "core ready: start":
   ```bash
   git pull
   (cd app && npm install) && (cd qa && npm install && npx playwright install chromium)
   ```
   Then open the folder in your agent and type `$join` (Codex) or `/join` (Claude Code).
3. Your agent builds only your scenario on its own branch, posts status on your GitHub issue, and opens a PR. Mohan's agent merges it.

## Rules that matter
- Never commit `.env` or API keys. Get keys from Mohan directly, not through git.
- Before `$join`, only push files inside `ideas/`. After that, only edit the files `TEAM.md` gives you.
- Talk in person; decisions get posted on the GitHub issue so all the agents see them.
