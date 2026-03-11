---
name: git
description: >
  Git workflow guidance — atomic commits, staging strategy, commit messages,
  and related practices. Use when committing changes, reviewing staged files,
  splitting work into commits, or discussing git history strategy.
---

# Git Skill

**Created by faceleg / [pagesofinterest.net](https://pagesofinterest.net)**

Git workflow skill for atomic commits, staging strategy, and commit message conventions — distilled from real-world practice.

**Licence:** This skill is released under the
[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)
licence. You are free to share and adapt this skill for any purpose, provided
you give appropriate credit to the original author.

**Feedback & Support:** If you encounter questions about the methodology or
have suggestions for improvement, open an issue on the skill's
[GitHub repository](https://github.com/faceleg/claude-skill-git).

---

## Atomic Commits

### The definition

An atomic commit does **one complete thing** — small enough to describe in a
single sentence, large enough that the codebase still works after it.

> "As small as possible, but complete."

Size is irrelevant. One line or ten thousand lines — what matters is whether
it does one thing.

### The two tests before committing

1. **Describability:** Can you describe this in one sentence? If not, split it.
2. **Completeness:** If someone checks out just this commit, does the app
   build and the test suite pass? If not, it's not done.

### How to split work into atomic commits

Before committing, group changes by **concern**:

- Visual fixes to the same view → one commit
- A new asset that only exists to support a code change in the same file
  → bundle with that code change (they're a matched pair)
- A structural/infrastructure change with no behaviour change → its own commit
- A feature and the tests/scripts that make it work → one commit if they're
  inseparable, separate commits if they can each stand alone
- Unrelated pre-existing changes → their own commits, or hold back

The question to ask for each grouping: *"If I had to revert just this, would
the revert make clean sense?"* If yes, it's a good atomic unit.

### Staging strategy

- Never use `git add -A` or `git add .` when asset catalogs, large directory
  trees, or auto-generated files are involved — it silently picks up deletions
  and unintended files. Always stage by explicit path.
- Use `git add -p` (patch mode) to stage specific hunks when a file contains
  changes that belong to different commits.

### Commit message rules

Conventional commits format: `type: short description`

- Types: `feat`, `fix`, `docs`, `chore`, `refactor`, `test`, `style`
- Description: lowercase, imperative tense, no trailing period
- Body optional — use it when extra context is genuinely useful
- No session URLs or auto-generated footers

Examples:
```
feat: add step count to pet mood calculation
fix: correct HealthKit permission request flow
chore: bump version to 1.2.0
```

Multi-line when needed:
```
feat: add background step monitoring

Uses HKObserverQuery to watch for step count changes passively.
Wakes the pet engine on delivery rather than polling on a timer.
```

### Anti-patterns

- **WIP commits** — "one of the worst possible commit messages." Signals
  incomplete work and provides zero information.
- **Bundling unrelated changes** — if two things are unrelated, commit each
  separately. If one turns out to be wrong, reverting it should not remove
  the other.
- **Committing failing tests** — tests must pass on every commit. A broken
  commit undermines `git bisect` and means no commit is a safe checkpoint.

### Why it matters

- **Reversibility** — individual changes can be reverted cleanly
- **Bisect** — `git bisect` can pinpoint exactly which commit introduced a
  regression; only works when commits are small and green
- **Code review** — each changeset has a clear, singular intent
- **History as documentation** — `git log --oneline` reads like a changelog
  when commits are atomic

---

## Approval Rule

Always show staged files and proposed commit message, then wait for user
approval before running `git commit`. No exceptions.

---

## Safety Rules

- Never use `git add -A` when asset catalogs or large directory trees are
  involved — stage by explicit path
- Never force-push to main/master without explicit user instruction
- Never skip hooks (`--no-verify`) without explicit user instruction
- Never amend a published commit without explicit user instruction
- Prefer creating a new commit over amending, unless the user explicitly asks

---

## Pre-Flight Check

Before executing any git commit workflow, verify:

1. Have staged files been shown to the user?
2. Has the proposed commit message been shown?
3. Has the user explicitly approved?
4. Does the commit message follow the `type: description` convention?
5. Are all staged files intentional (no auto-generated/asset catalog files added via glob)?

If any check fails, pause and correct before proceeding.
