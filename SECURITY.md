**English** · [Русский](SECURITY.ru.md)

# Security

## What is in this repository

Markdown and one JSON fragment. Nothing else.

- No executable code — no scripts, no binaries, no build step
- No dependencies to install
- No network calls, from any file, at any point
- Nothing reads or writes anything outside the paths you copy it to yourself

## What installation touches

Installing MetaMind changes three things in your own configuration, all by hand:

| Path | Change |
|---|---|
| `~/.claude/skills/metamind/` | A new directory of markdown files |
| `~/.claude/CLAUDE.md` | A block of rules appended |
| `~/.claude/settings.json` | One `SessionStart` hook added under `hooks` |

The hook is a single ASCII `echo` with a 5-second timeout. It reads no files, writes nothing to disk, starts no interpreter and makes no network call. Its full text is in [`install/settings-hook.json`](install/settings-hook.json) — read it before you install it.

There is no installer script on purpose. Anything that edits your `settings.json` for you should be read first, and a script is harder to read than three documented steps.

## Auditing before you install

The repository is small enough to read end to end. If you audit third-party content as a matter of course, these are the checks that apply here:

- Hidden Unicode — zero-width characters, bidirectional overrides, tag characters
- Text injection aimed at an agent reading the files ("ignore previous instructions" and relatives)
- Scripts, executables, or anything that is not markdown
- Network calls and URLs
- Base64 or other encoded blobs

All five are expected to come back empty. If one does not, that is a finding — please report it.

## Removing it

Every part is reversible, and removal leaves nothing behind. The three steps are in [docs/INSTALL.md](docs/INSTALL.md).

## Reporting a problem

Open an issue in this repository. Include the file, the line and what you believe the effect is.
