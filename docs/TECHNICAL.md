**English** · [Русский](TECHNICAL.ru.md)

# Technical reference

## Release 1.4.0 contents

Each of `skill/en/metamind` and `skill/ru/metamind` contains 12 files.

| Package path | Purpose |
|---|---|
| `SKILL.md` | Name and description in YAML, workflow selection |
| `agents/openai.yaml` | Implicit selection policy for Codex |
| `references/rules.md` | Improvement suggestions, standards checks, workflow stages and authority |
| `references/project-detection.md` | Boundaries, exclusions and profiles |
| `references/docs-procedure.md` | Documentation checks, project memory and consent for design preferences |
| `references/editing.md` | Editing guidance and examples |
| `references/templates/` | Three templates for AGENTS, ARCHITECTURE and TECHNICAL |
| `PROVENANCE.md`, `originalurl.txt`, `LICENSE` | Origin, version, design references and license |

There is no build or runtime of its own. The client needs skill support and access to the selected folder.
Files in `install/` are for setup only. Keep them outside the active skill.

## Contracts

- `name` matches the folder. `description` occupies one quoted YAML line.
  Put important terms first in case the client shortens the catalog.
- `allow_implicit_invocation: true` permits automatic selection. Verify explicit invocation separately.
- Files ending in `.md.template` contain Markdown. They are inactive examples. Fill the necessary
  sections with verified project facts before using them.
- Test ChatGPT, ChatGPT for Windows, Codex and Codex on Windows in the available modes. Check local and remote environments separately.
- Standards checks rely on primary sources available to the client. A status check alone cannot establish compliance.
- Interviews and planning use the current conversation and client mode. The skill cannot toggle the mode. Search and interview helpers are optional.

## Troubleshooting

| Observation | Check |
|---|---|
| Missing skill | Check name, directory depth, file access and YAML in a new session. Look for another copy with the same name. |
| Explicit invocation works but matching fails | Compare the task with the description. Check the selection policy and catalog available to that client. |
| Codex standing guidance is missing | Check the actual `CODEX_HOME`, higher priority files, working directory and project instruction size budget. |
| Cyrillic looks garbled | Read explicitly as UTF-8. Compare editor and terminal output before deciding whether to resave. |
| The installer can read a file but the client cannot | Repeat without elevated access and inspect inherited permissions. Avoid granting access to the entire profile. |

## Maintenance

Keep both languages, affected snippets and [verification scenarios](TESTING.md) in sync.
Check links in the full repository and in each isolated package. List the environments actually
tested in the release report. A successful test on one client or Windows release does not establish
compatibility with another.
