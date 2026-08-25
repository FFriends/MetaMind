**English** · [Русский](INSTALL.ru.md)

# Installation

MetaMind is three parts. Installing only the skill gives you the documentation procedure but leaves the rules silent until something triggers the skill — see [DESIGN.md](DESIGN.md) for why.

Everything below is manual. There is no installer: a script that quietly rewrites your `settings.json` is exactly the kind of thing these rules tell you not to run.

## Requirements

- Claude Code with skills support
- A `~/.claude` directory (on Windows: `%USERPROFILE%\.claude`)

## Before you start

Copy the two files you are about to edit:

```bash
cp ~/.claude/CLAUDE.md ~/.claude/CLAUDE.md.bak
cp ~/.claude/settings.json ~/.claude/settings.json.bak
```

If either file does not exist yet, you will create it in the steps below.

## Step 1 — the skill

Pick one language variant. Both install to the same path, so only one can be active.

```bash
cp -r skill/en/metamind ~/.claude/skills/metamind
```

For the Russian variant use `skill/ru/metamind` instead. The Russian variant matches Russian trigger phrases in its `description`; the English one matches English phrases. Pick the language you actually work in.

## Step 2 — the standing rules

Append the contents of [`install/claude-md-snippet.md`](../install/claude-md-snippet.md) to your `~/.claude/CLAUDE.md`. For the Russian variant use [`install/claude-md-snippet.ru.md`](../install/claude-md-snippet.ru.md).

This file is loaded into every session, which is what makes the rules always active.

## Step 3 — the session hook

Merge the block from [`install/settings-hook.json`](../install/settings-hook.json) into `~/.claude/settings.json`.

If your `settings.json` has no `hooks` key, paste the whole block. **If it already has one, merge into it** — do not replace the key, or you will drop the hooks you already had.

The hook prints one short line at session start: an activation banner and the pre-send checklist. It is a plain `echo`, ASCII only, with a 5-second timeout. It reads nothing, writes nothing and makes no network calls.

## Checking that it worked

1. The skill is in place: `head -3 ~/.claude/skills/metamind/SKILL.md` prints the YAML front matter with `name: metamind`.
2. `settings.json` is still valid JSON: `python -c "import json;json.load(open('$HOME/.claude/settings.json'))"` exits without error.
3. Start a new Claude Code session — the MetaMind line from the hook appears at startup.
4. Ask the agent to list its standing working rules. It should name them from `CLAUDE.md` without loading the skill.

## Removing it

| Part | How to remove |
|---|---|
| Skill | Delete `~/.claude/skills/metamind` |
| Rules | Delete the added section from `~/.claude/CLAUDE.md` |
| Hook | Delete the `hooks` key from `~/.claude/settings.json`, or just the `SessionStart` entry if you have others |

No part of MetaMind creates files anywhere else.
