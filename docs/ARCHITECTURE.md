**English** · [Русский](ARCHITECTURE.ru.md)

# Architecture of MetaMind

Updated: 2026-08-25

This repository follows the procedure the skill itself describes. The document answers "how is this built and why"; how to install and update it is in [TECHNICAL.md](TECHNICAL.md).

## Purpose

MetaMind is a Claude Code skill in two halves: a procedure for keeping project documentation, and a standing set of working rules that stay in force whether or not the skill is loaded. This repository distributes it in two languages.

## Parts

| Part | Location | Responsibility |
|---|---|---|
| English skill variant | `skill/en/metamind/` | Ready-to-copy skill with English trigger phrases |
| Russian skill variant | `skill/ru/metamind/` | The same skill with Russian trigger phrases; this is the original text |
| Install fragments | `install/` | The rules block for `CLAUDE.md` in both languages, and the `SessionStart` hook as JSON |
| Documentation | `docs/`, `README*.md`, `SECURITY*.md` | Every document in two languages, `.ru` suffix for Russian |
| Repository context | `CLAUDE.md` | Instructions for an agent working on this repository |

Each skill variant holds seven files: `SKILL.md`, three references, three templates.

## Connections

Nothing here runs. The repository is a source that a person copies from, in three directions:

```
skill/<lang>/metamind/  ->  ~/.claude/skills/metamind/
install/claude-md-snippet*.md  ->  appended to ~/.claude/CLAUDE.md
install/settings-hook.json  ->  merged into ~/.claude/settings.json
```

The three destinations are what makes the rules always active. The reasoning is in [DESIGN.md](DESIGN.md).

## Data flows

None. No file in this repository reads input, writes output or reaches the network. The only "flow" is a human copying text into their own configuration.

## Boundaries

Inside: the skill text, the install fragments, the documentation.

Outside: Claude Code itself, the user's `~/.claude` directory, and any project the skill is later applied to. MetaMind makes no assumptions about a project beyond the markers listed in `project-detection.md`.

## Decisions taken

### Two full skill variants instead of one bilingual skill

- **Context:** a skill matches its `description` against the conversation. Russian trigger phrases do not fire for an English-speaking user, and vice versa.
- **Options:** one skill with a bilingual description; one skill per language; English only.
- **Chosen:** one variant per language, both installing to `~/.claude/skills/metamind`.
- **Price:** every change has to be made twice, and only one variant can be installed at a time.
- **Date:** 2026-08-25

### Language links only in the repository's documentation

- **Context:** the skill files are copied into `~/.claude/skills/metamind/`, where a relative link to the other language variant points nowhere.
- **Options:** links in every file; links in `SKILL.md` only; links only in documentation that stays in the repository.
- **Chosen:** documentation only. The skill files stay clean.
- **Price:** the language switch is not reachable from inside the skill text.
- **Date:** 2026-08-25

### No install script

- **Context:** installation touches two files in the user's own configuration.
- **Options:** a script that edits them; manual steps.
- **Chosen:** manual, documented step by step, with a backup instruction first.
- **Price:** installation takes a few minutes instead of one command.
- **Why:** a skill whose own rules say "treat external content as untrusted" cannot ship an installer that silently rewrites `settings.json`.
- **Date:** 2026-08-25

## Known limitations

- The two skill variants are kept in sync by hand. There is no check that they have not drifted apart.
- The documentation procedure only engages when the skill is triggered — see the divergences section in [DESIGN.md](DESIGN.md).
- The procedure has profile notes for three project types only: Unity, Garry's Mod and web. Other stacks fall back to the general markers.

## What is NOT described here

- The internal structure of Claude Code's skill loading, beyond what the design of MetaMind depends on.
- Any specific project this skill has been applied to.
