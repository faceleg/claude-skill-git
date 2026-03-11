# claude-skill-git

A [Claude Code](https://claude.ai/claude-code) skill for git workflow — atomic commits, staging strategy, and commit message conventions, distilled from real-world practice.

## What it does

When invoked, this skill guides Claude through a disciplined git workflow: grouping changes into atomic commits, staging files safely by explicit path, writing conventional commit messages, and always showing staged files and the proposed message for user approval before committing.

## Installation

Copy `SKILL.md` into your Claude Code skills directory:

```bash
mkdir -p ~/.claude/skills/git
cp SKILL.md ~/.claude/skills/git/SKILL.md
```

## When Claude invokes it

Claude loads this skill when you ask it to commit changes, review staged files, split work into commits, or discuss git history strategy. Trigger phrases include:

- "commit these changes"
- "stage and commit"
- "how should I split this into commits"
- "review what's staged"

## Conventions covered

- **Atomic commits** — one complete thing per commit, describable in a single sentence
- **Staging strategy** — explicit paths only; `git add -p` for mixed files; never `git add -A` with asset catalogs
- **Commit messages** — conventional commits format (`type: description`), lowercase imperative, no trailing period
- **Approval rule** — staged files and proposed message are always shown before `git commit` runs
- **Safety rules** — no force-push to main, no `--no-verify`, no amending published commits without explicit instruction
- **Pre-flight check** — five-point verification before every commit workflow

## License

[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)

**Created by faceleg / [pagesofinterest.net](https://pagesofinterest.net)**
