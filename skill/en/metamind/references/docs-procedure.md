# Documentation and project memory

Identify the [project and profile](project-detection.md). Check the brief, relevant code and current documents. Templates are optional aids.

## Host context

- **Codex.** Check the applicable guidance from global scope down to the working directory. Each directory contributes at most one file, with `AGENTS.override.md` checked first, then `AGENTS.md`, then configured fallback names. Avoid assuming that nested guidance or a long file was loaded in full. Check which instructions apply to the target files. Use the [AGENTS template](templates/AGENTS.md.template) when requested.
- **Claude Code.** Follow applicable host and project guidance. Use the [CLAUDE template](templates/CLAUDE.md.template) for project instructions. Keep startup settings separate. For a project supporting both hosts, state shared facts once in normal documentation and link to it from approved client instructions.

## What to update

Map the change to the closest source for its intended reader. Check existing README, CONTRIBUTING, decision records, API references, CHANGELOG and the project’s own documentation directory first.

| Change | Where to look |
|---|---|
| Module, data flow, system boundary or decision with alternatives | Relevant decision record or [architecture](templates/ARCHITECTURE.md.template) |
| Interface, schema, format or compatibility | Contract and consumer examples. Update architecture when a boundary changes |
| Version, dependency, build, startup, tests or release | README and [technical guide](templates/TECHNICAL.md.template). Flag stale agent guidance separately |
| Layout or work conventions | Navigation and relevant client rules. Confirm edits to those rules |
| Formatting, typo, local name or discarded experiment only | Keep the task narrow |

1. For a discrepancy pair the old claim with the observed fact and its evidence, such as a file and section. Distinguish declared, locked and running versions. A documented command stays untested until a safe run confirms it.
2. Make focused changes to existing ordinary documents within the brief. For review only, return findings. Before a new file, substantial rewrite or change to agent instructions, propose the path, contents and reason. Obtain consent. A direct request for that specific change already sets the scope.
3. Retain the project’s language and terminology. For new documents follow the owner’s preference. Identify consequential unknowns and how to verify them. Skip irrelevant sections. Preserve identifiers, commands, paths and versions.
4. Reread the changes in context. Check links, examples and privacy. Identify actual tests and environments you could not verify. Confirm publishing separately.

## Memory

Check the [current stage](rules.md) first. During interviews and planning keep decisions in chat, except for a separately requested record that the client mode permits.

After a significant decision, locate the project’s established record. Continue the appropriate entry with the reason, current state and next unresolved question. Mark a previous decision as superseded when appropriate and retain the history. If there is no record, propose a local destination outside the published project and wait for a choice. Leave client state directories alone. Keep keys, private messages and confidential reports out of the repository.
