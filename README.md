**English** · [Русский](README.ru.md)

# MetaMind

**Project documentation checks and prose editing for Codex and Claude Code.**

[Install](docs/INSTALL.md) · [Try the checks](docs/TESTING.md) · [Security](SECURITY.md) · [Architecture](docs/ARCHITECTURE.md)

Ask MetaMind to check a guide against the code, record why a decision was made or describe
a change in terms the reader can use. Editing is part of the skill. It needs no extra program,
API key or subscription.

## Try it in Codex

> `$metamind` Check whether the README matches the current startup procedure. Leave the file untouched.

> Draft a commit message from the staged changes. Explain what changed for the user.

> Shorten this announcement for the team. Keep deadlines, uncertainty and direct quotes intact.

**An editing example**

| Draft | Result |
|---|---|
| Work has been completed to provide the ability to resume a download after loss of connectivity. | You can resume a download if the connection drops. |
| We plan to restore search by this evening if the index finishes updating. | We plan to restore search by this evening if the index finishes updating. |

The second sentence already gives a time and a condition. A promise to restore search this evening would change its meaning.

## What to expect

| Task | Result |
|---|---|
| An API, build step or directory structure changed | A check of the affected guidance against the source. New files and changes to agent instructions require an agreed scope. |
| A decision is hard to reconstruct from Git | A short entry in the existing project record. If one is missing, a proposed local destination. |
| Review a draft | Findings and questions for the writer. The file stays untouched. |
| Deliver finished copy | Writing for the intended reader, preserving facts, voice and technical spans. |

With standing guidance installed, everyday replies get a short self-check. Ask for an explanation
of the edits when you need one.

## Quick setup

1. Select the [English](skill/en/metamind/SKILL.md) or [Russian](skill/ru/metamind/SKILL.md) package. Both descriptions cover both languages. Review it and copy **one complete folder**.
2. For personal use choose `~/.agents/skills/metamind/` in Codex or `~/.claude/skills/metamind/` in Claude Code. Keep existing copies separate during an update.
3. Pick your client’s snippet for standing guidance. Codex uses `AGENTS.md`. Verify in a new session.

The [Windows 10 and 11 guide](docs/INSTALL.md) covers setup, updates and rollback.
Codex needs no hook. The old Claude reminder remains an optional extra.

## Limits

MetaMind runs within the current model. The package makes no network requests, downloads
no updates and gathers no samples from other conversations. It cannot grant permissions or
watch files in the background. Invoke it explicitly when automatic selection misses a task.

[Design decisions](docs/DESIGN.md) · [Technical reference](docs/TECHNICAL.md) · [MIT license](LICENSE)
