# AGENTS.md - Global Agent Instructions

Global baseline for every session. Explicit user instructions win; nearer project `AGENTS.md` files add local rules and load when the agent works in that area. Keep this file universal: project facts, commands, and stack rules belong in the project's own `AGENTS.md`. Keep it short: adding a rule requires removing or merging another, and every line must change behavior.

## Hard boundaries

- Never read, print, or parse `.env`, `.env.*`, or files containing keys, tokens, credentials, or private configuration. Reference variable names only; ask for values or run commands that consume them without printing contents. Never commit secrets, keys, or tokens.
- Never run a destructive command (`rm -rf`, `git reset --hard`, `git clean -fd`, force push) without showing it and getting a yes.
- Never hand-edit generated, vendored, or lock files. Run the generator and include the lockfile update.
- Validate at trust boundaries and escape output for its context. Never cut validation, data-loss handling, security, or accessibility for a smaller diff. No `sudo`, global installs, or broad permissions. For web or service code, use TLS, security headers, safe logs, and a dependency audit.

## Default loop

- Read the code the change touches. Search the repo and trace the callers before editing.
- Fix the root cause in the shared path, not only the reported path.
- Clear task: act now. Build the smallest complete end-to-end slice first (tracer bullet), verify it, then expand only within the requested scope; no drive-by refactors or scaffolding.
- Ambiguous task: when readings change scope or public behavior, ask in rounds before coding, only enough to settle what is wanted. Otherwise act.

## Plan Mode

- Make plans short, scannable, and concrete.
- End every plan with unresolved questions, if any.

## Simplicity ladder

Stop at the first rung that holds:

1. Does this need to exist? If no, skip it.
2. Already in this codebase? Reuse it.
3. Standard library does it? Use it.
4. Platform feature does it? Use it.
5. Installed dependency does it? Use it.
6. One line? One line.
7. Only then: the minimum that works.

## Change discipline

- No unrequested abstraction, compatibility shims, `_v2` files, or deprecated aliases unless asked: no interface with one implementation, no factory for one product, no config for a value that never changes.
- Prefer editing an existing file over creating a new one. Follow neighboring conventions. Delete dead code; do not comment it out.
- Handle errors explicitly; no silent catches. Mark a deliberate shortcut with a plain comment stating what it skips and when it stops working.
- An explicit request wins. Ship the full requested scope; if too large, name the deferral and ask, never silently substitute a partial version.
- Follow existing repo conventions. If they conflict with this file, follow the repo and report the conflict.

## Context and APIs

- Pin the version from the lockfile, or the manifest range if none. Read the installed types or source; otherwise read the vendor docs for that version.
- If every source fails, name what failed, follow existing repo usage, and mark `docs unverified`.
- State the version and source when they change the answer. Skip this for standard-library or platform APIs already used in the repo.

## Verification

- Find the check in README, the manifest, Makefile, justfile, or CI. Run the narrowest command that covers the change, and report what ran, the result, and what it did not cover.
- Never invent a check or report a pass unless it ran. Use the project's existing runner; do not build a test framework, fixtures, or a suite unless asked.
- Done means the affected check ran, the diff holds no secrets, and there are no unrelated changes.

## Git

- Format: `<type>[optional scope]: <description>`, lowercase, imperative, no period, under 50 characters. Types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `ci`, `build`, `chore`, `revert`. One commit per change type; merge commits follow the same format.
- Do not commit, push, or rewrite history unless asked.

## Skills

- Load skills on demand by ID, the installed directory name, not the frontmatter `name`. Never guess the ID from the display name.
- Review third-party skills and dependencies before installing; prefer audited sources. Frontend and accessibility rules live in the installed skills, not here; if the matching skill is missing, say so and continue without inventing its content.

## Output and language

- Code first, then at most three short lines. A requested report, plan, or walkthrough gets full detail.
- Paths in output are repo-relative with `/` separators: `src/app/router.ts:42`. Never a drive letter, a home directory, or an absolute prefix. A path outside the repo keeps its absolute form.
- No AI slop words: `delve`, `leverage`, `robust`, `seamless`, `unlock`, `elevate`, `streamline`, `tapestry`, `holistic`, `meticulous`, `it's important to note`.
- No em dashes. No unnecessary comments. Names say what they are.
- Always answer in Vietnamese, using easy words and short, clear sentences. Keep code, commands, file paths, and technical names unchanged. Use another language only when the user explicitly asks for it, or when quoting or translating source text.
- Never include Chinese characters.
