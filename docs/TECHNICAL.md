**English** · [Русский](TECHNICAL.ru.md)

# Technical documentation for MetaMind

Updated: 2026-08-25

Answers "how do I install this, change it and not break it". Why it is built this way is in [ARCHITECTURE.md](ARCHITECTURE.md).

## Stack and versions

| Component | Version | Read from |
|---|---|---|
| Content format | Markdown + YAML front matter | the files themselves |
| Runtime | none | there is no executable code in this repository |
| Dependencies | none | nothing to install, nothing to build |

The only requirement on the consuming side is a Claude Code installation that loads skills from `~/.claude/skills/`.

## Install paths

| Source | Destination |
|---|---|
| `skill/en/metamind/` or `skill/ru/metamind/` | `~/.claude/skills/metamind/` |
| `install/claude-md-snippet.md` or `.ru.md` | appended to `~/.claude/CLAUDE.md` |
| `install/settings-hook.json` | merged into `~/.claude/settings.json` under `hooks` |

Step-by-step instructions: [INSTALL.md](INSTALL.md).

## File inventory

Each skill variant contains the same seven files:

```
metamind/
├── SKILL.md
└── references/
    ├── rules.md
    ├── docs-procedure.md
    ├── project-detection.md
    └── templates/
        ├── CLAUDE.md.template
        ├── ARCHITECTURE.md.template
        └── TECHNICAL.md.template
```

Repository documentation exists as pairs: `NAME.md` in English and `NAME.ru.md` in Russian, each linking to the other in its first line.

## Contracts

**Skill front matter.** `SKILL.md` starts with YAML holding two fields: `name` (must equal the directory name, `metamind`) and `description` (what the model matches the conversation against). Changing `description` changes when the skill fires; changing `name` breaks the skill unless the directory is renamed with it.

**Hook block.** `install/settings-hook.json` holds a `hooks.SessionStart` array entry with `matcher`, `type: command`, `command`, `timeout` and `statusMessage`. The `command` is a single ASCII `echo`. Keep it ASCII: the text goes through the shell, and non-ASCII output from a Windows console arrives mangled.

## Updating the skill

1. Make the change in one language variant.
2. Apply the same change to the other variant in the same commit. The two are kept in sync by hand — there is no automated check.
3. If the change affects the rules, update `install/claude-md-snippet.md` and `install/claude-md-snippet.ru.md` too: the short version of the rules lives there, not in the skill.
4. If the change affects how the parts fit together, update `ARCHITECTURE*.md` and, when a decision with alternatives was made, add it to the decisions section.

## Common problems

| Symptom | Cause | What to do |
|---|---|---|
| The skill never fires | The installed variant's `description` is in the other language | Install the variant matching the language you work in |
| Both variants seem installed | They share one destination path | Only one can exist at `~/.claude/skills/metamind`; reinstall the one you want |
| The rules are ignored until documentation is mentioned | Only the skill was installed, steps 2 and 3 were skipped | Add the `CLAUDE.md` snippet and the hook |
| The startup banner is garbled | Non-ASCII text in the hook command | Keep the hook command ASCII; localised text belongs in `CLAUDE.md` |
| Claude Code fails to start after step 3 | `settings.json` is no longer valid JSON | Restore the backup and merge the block again, minding the commas |
| `CLAUDE.md.template` renders oddly on GitHub | It contains a fenced block nested inside a fenced block, so the outer fence closes early | Known and deliberate: the file reads correctly as text for an agent, and both variants stay identical |

## What is NOT described here

- The internals of Claude Code's skill loading.
- Any project that this skill has been applied to.
