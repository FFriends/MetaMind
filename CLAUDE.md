# MetaMind

A Claude Code skill distributed in two language variants, plus the install fragments and documentation that go with it. This file is context for an agent working on **this repository**, not for a project that has MetaMind installed.

## Stack

- Content: Markdown with YAML front matter in `SKILL.md`
- Configuration fragment: JSON (`install/settings-hook.json`)
- Language / runtime: N/A for this project type — there is no executable code
- Build tool: N/A for this project type
- Package manager: N/A for this project type

## Layout

```
skill/en/metamind/    skill variant with English trigger phrases
skill/ru/metamind/    skill variant with Russian trigger phrases (original text)
install/              rules block for the global CLAUDE.md (both languages), SessionStart hook
docs/                 INSTALL, DESIGN, ARCHITECTURE, TECHNICAL — each as NAME.md + NAME.ru.md
README.md             English; README.ru.md is its Russian twin
SECURITY.md           English; SECURITY.ru.md is its Russian twin
```

## Commands

- Build: N/A — nothing is built
- Run locally: N/A — nothing runs
- Test: N/A — no test suite exists
- Lint / format: N/A

## Conventions

- Every document exists as a pair: `NAME.md` in English, `NAME.ru.md` in Russian. The first line of each is the language switch, `**English** · [Русский](NAME.ru.md)` or its mirror.
- A change to one skill variant must be applied to the other in the same commit. The two are synced by hand.
- A change to the rules must also be applied to `install/claude-md-snippet.md` and `install/claude-md-snippet.ru.md`.
- Every rule carries a `**Why:**` block. A rule without its reasoning is obeyed formally and breaks on the first non-standard case.
- Dates are written `YYYY-MM-DD`.

## Constraints

- **Never** add `Co-Authored-By` or any AI-attribution line to a commit, a PR body or a change note. The repository owner is the sole author.
- Do not add executable code, scripts or a build step. The security claim of this repository is that it contains none.
- Do not add an install script that edits the user's `CLAUDE.md` or `settings.json`.
- Do not add external URLs beyond the ones already in the documentation, and no remote assets.
- The hook command in `install/settings-hook.json` stays ASCII: its text passes through a shell, and non-ASCII output from a Windows console arrives mangled.
- Do not put language-switch links inside `skill/**` — those files get copied to `~/.claude/skills/metamind/`, where relative links point nowhere.

## Notes for the agent

- `skill/ru/metamind/` is the original text the English variant was translated from. When the two disagree, the Russian one is the source unless the change originated in English.
- `references/templates/CLAUDE.md.template` contains a fenced block nested inside a fenced block. It renders imperfectly on GitHub and is kept that way deliberately, identically in both variants.
- The three known divergences between this skill and the request it was built from are documented in `docs/DESIGN.md`. They are deliberate. Do not "fix" them without being asked.
