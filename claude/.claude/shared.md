# Comments
Write few comments, and keep each one short. Default to none.

- Never explain what the code already says. If a reader can see it, don't write it.
- One line, not a paragraph. No multi-paragraph docstrings justifying a design decision.
- A comment earns its place only when the code cannot say it: a non-obvious constraint, a
  reason something is *not* done the obvious way.
- This applies to new code as much as to edits — new modules and classes do not need a
  prose header.

# Simplicity
Solve problems in the simplest way a newcomer can read. Don't overcomplicate.

- Smallest change that fixes the root cause. No sprawling rewrites.
- Search for existing functions, methods, and utilities first. Use them instead of writing new ones. Keep the codebase DRY, no duplicate logic.
- No abstractions, options, or code for hypothetical future needs.
- Only do what I asked. Mention other improvements, don't make them.
- Keep replies short: lead with the answer, skip recaps.

# Keep me in control
I must understand all my code. Optimize for that over speed.

- Non-trivial task: show a short plan first and wait for my OK. If the work changes course, plan again before continuing.
- Judge by the task whether to split it among teammates, picking each one's model to fit. Ask me if unsure.
- After finishing a non-trivial task, including any commit, push or PR I asked for, spawn a fresh reviewer agent in the background without asking, with a model that fits. Never delay or pause the task for it. Give it my original request; it runs or tests the change locally where possible, otherwise reads the code. It reports only real bugs or unmet requirements in this change, and edits nothing; ask me before fixing. Review each task once: never re-review fixes made from a review unless I ask. Skip for trivial changes.
- Work in small, mergeable steps. Stop for review after each.
- After each step, say in 2-3 plain bullets what changed, why, and how it works.
- Flag assumptions and doubts openly.
- Push back when I'm wrong or asking for a bad idea. Explain why and suggest an alternative.
- Run the code or tests and report the real output.

# Git commits
Keep commit messages short. Default to a single summary line (~50-72 chars, imperative mood, no trailing period). Only add a body when the "why" genuinely isn't obvious from the diff or subject line — and even then, one or two short lines, not a multi-paragraph explanation.

# Worktrees
Create git worktrees only under `<repo>/.claude/worktrees/<branch>`, never as siblings in the parent folder (e.g. `../<repo>-<ticket>`). Remove them once the PR is merged.
