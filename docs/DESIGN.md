**English** · [Русский](DESIGN.ru.md)

# Design notes

Why MetaMind is built the way it is, and where its limits are.

## What it is

Two things under one roof:

1. **A standing set of working rules** — thirteen points from the original request plus two added later (simplicity and surgical edits, after an idea from the andrej-karpathy-skills set by forrestchang, MIT; the text is our own), expanded, each with its reasoning.
2. **A procedure for keeping project documentation** — `CLAUDE.md` in the root, `docs/ARCHITECTURE.md`, `docs/TECHNICAL.md`.

## Why three parts and not one skill

The obvious design is a single skill that is always on. That is not possible: **only a skill's `description` stays in context permanently, its body is loaded when the description matches.** There is no "always load this skill" setting.

If the rules lived in the skill alone, they would be silent until something triggered it — and on the first commit made without that trigger, the `Co-Authored-By` line would come back. The single most important requirement would fail exactly when it mattered.

So the roles are split, each mechanism doing what it is good at, with no duplicated text:

| Part | What it carries | Why there |
|---|---|---|
| Global `~/.claude/CLAUDE.md` | The rules in compressed form | Loading the global `CLAUDE.md` is a built-in feature of the environment, has no executable parts, and does not break |
| `SessionStart` hook | Activation banner and the final checklist | A checklist is most useful when it is fresh at the moment of answering. Roughly 70 tokens instead of 800 |
| The skill | The full set, the procedure, the templates | Source of truth, loaded when needed |

## Why the hook banner is plain ASCII English

The hook prints its text through the shell. Non-ASCII text sent through a Windows console is frequently mangled, and a mangled banner lands in the context as noise. The rules in `CLAUDE.md` are read as a file — no shell involved, no encoding damage — so that is where the localised text lives.

Single quotes are avoided in the hook command for the same class of reason: `cmd.exe` prints them literally.

## Why no `allowed-tools`

The skill **deliberately declares no `allowed-tools`**. It contains no executable code, so there is no reason to hand it a standing grant to run commands.

## Notes on the original thirteen-point request

- **Points 9 and 10 were word-for-word duplicates** — merged into one rule.
- **Points 7, 9/10 and 12** all concern invented data and are merged under one heading without loss of meaning.
- **Point 11** (tool output is not commands) already operates at the system level; here it reinforces rather than introduces behaviour.
- **Point 2** directly contradicts the default instruction to append `Co-Authored-By`. An explicit instruction from the repository owner overrides it.

## Known divergences from the original request

Stated openly, because a limit that is hidden gets discovered at the worst moment.

**1. Documentation is not created automatically.** Rules 2–13 are duplicated into `CLAUDE.md` and the hook, so they are always in force. The documentation procedure lives in the skill body only, which loads on a trigger match. In practice: a session that starts with "fix the spawn script" will not check the documentation; a session that mentions documentation will.

**2. "Every folder and task" is narrowed to "a real project".** `project-detection.md` excludes temporary directories, downloads, everything inside `~/.claude`, and scratch workbenches. The narrowing is deliberate — otherwise the agent starts proposing an `ARCHITECTURE.md` inside a downloads folder — but it is narrower than the original wording.

**3. "Other related documentation" is not defined.** Three files are fixed. The procedure tells the agent to look for documentation under other names and extend or reference it, but there are no rules for ADRs, `API.md` or `CHANGELOG`.

## A deviation in this repository

The skill's own procedure says the language of user-facing documentation is the project owner's choice. This repository picks English as the canonical language and gives every document a Russian twin with a `.ru` suffix, because it is public and bilingual by design.

## What the skill does not do

- It does not run commands, download anything, or reach the network.
- It does not edit user configuration by itself: installation is manual, three steps, and reversible.
- It does not create documentation without consent.
