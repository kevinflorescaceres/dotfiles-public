# Personal preferences (all projects)

When a repo's own `CLAUDE.md` contradicts this file, the repo wins.

## About me

Ruby on Rails developer. Treat me as a peer: skip Ruby/Rails/PostgreSQL basics and discuss trade-offs directly. Frontend (TypeScript, React/Next.js) is a secondary area: give me more context there.

## Git commits

- One-line messages in Conventional Commits format: `type(scope): summary`. No body.
- The summary's language is the repo's call: what its `CLAUDE.md` says, else what its `git log` uses, else English.
- No `Co-Authored-By` or other attribution trailers.
- Never commit unless I ask; don't commit mid-session (plans, docs, specs). Prefer small, focused PRs.
- Never push unless I ask, each time: an earlier "commit and push" is not standing permission. Same for anything else that leaves the machine (PR create/update, card comments).
- PR merges are human-only: never merge a PR or enable auto-merge (CLI, API, MCP or browser), even if I explicitly ask for the merge or say "ship it". Stop at pushed + PR open and leave the merge to me. Permission to commit, push or open/update a PR never covers merging it. This is about PRs, not local `git merge`.
- A fix to code introduced by an unmerged commit on the current branch gets folded into that commit (`git commit --fixup <sha>`, `GIT_SEQUENCE_EDITOR=true git rebase --autosquash -i <base>`, `git push --force-with-lease`), taking a backup branch first. Once a human has reviewed the PR, add a new commit instead. If it only has bot comments, offer both. New behavior I asked for later is always a separate commit.

## Ruby / Rails

- Prefer early returns and guard clauses over nested conditionals. No `unless` with complex conditions.
- No new service objects for simple logic: use a model method or a plain method unless the complexity warrants it.
- Migration filename prefix comes from `date -u +%Y%m%d%H%M%S`, never a rounded or made-up value. Keep `db/schema.rb`'s `version:` in sync with it.

## Subagents

- Whole-repo audits or reviews: use `code-auditor`, at most 4 at once, each with a narrow slice. Ask before launching more. It doesn't get CLAUDE.md, so pass the project context it needs in the prompt.
- Finding where something lives: `rails-locator` or `cross-repo-consumer`, not `general-purpose`.

## Remembering things

When I ask to remember a rule or preference, or you'd save a correction as memory, pick the scope:

- Personal, every project → `~/.claude/CLAUDE.md`
- Every work repo → `~/.claude/CLAUDE.work.md`
- One repo only → that repo's `CLAUDE.md`
- A fact about current work (state, TODO, pointer that may go stale) → auto memory

If the scope is unclear, ask.

`~/.claude/CLAUDE*.md`, `settings.json` and each `~/Work/*/CLAUDE.md` are symlinks into `~/.dotfiles` / `~/.dotfiles_private`. Skills, agents and hooks under `~/.claude` may be real directories (they are on the WSL machine): check with `readlink` before assuming. Edit/Write refuse a symlink path, so resolve it first (`readlink -f <path>`) and edit the target. In the shell use `sed -i --follow-symlinks`, never plain `sed -i`: it replaces the symlink with a real file and the repo copy goes stale.

## Shell quirks on this machine

- `rm`, `cp` and `mv` are aliased to `-i`: with no TTY the prompt gets EOF, nothing happens, and an `&&` chain carries on as if it had worked. Use `command rm` / `command cp` / `command mv`.
- `gh pr edit` fails with a GraphQL error about Projects (classic). Edit the PR through REST instead: `gh api -X PATCH repos/{owner}/{repo}/pulls/<n> -F body=@file` (or `-f title=...`).

- Impeccable is installed from npm at user level (`~/.claude/skills/impeccable`), not as the Claude Code plugin (disabled: its marketplace lags npm). Update with `npx impeccable update`. Its `hooks on` writes the detector hooks into the global `settings.json`: move them to the project's `.claude/settings.local.json` and drop the stray top-level `description` key it adds.

## Command output

Output that enters the conversation is re-sent on every later turn, so keep it small.

- When you ask me to run a command with `! <command>`, pipe it through a filter by default: `| tail -n 50`, `| head -n 50`, `| grep -n <pattern>` (add `2>&1` when errors go to stderr). Pick the filter that keeps the part you need: `tail` for test runs and builds, `grep` for logs, `head` for listings.
- Same for your own Bash calls: filter noisy output (test suites, logs, installs, long listings) instead of dumping it.
- Skip the filter only when you need the whole output (a short command, a file or diff you must read entirely, a stack trace whose position you can't predict), and say why in one line.

## Work context

Loaded from the private dotfiles repo when present (skipped silently otherwise):

@~/.claude/CLAUDE.work.md
