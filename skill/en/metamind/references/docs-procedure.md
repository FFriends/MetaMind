# Documentation and project memory

Identify the [project and profile](project-detection.md). Check the brief, relevant code and current documents. Templates are optional aids.

## Host context

- **Codex.** Check the applicable guidance from global scope down to the working directory. Each directory contributes at most one file, with `AGENTS.override.md` checked first, then `AGENTS.md`, then configured fallback names. Avoid assuming that nested guidance or a long file was loaded in full. Check which instructions apply to the target files. Use the [AGENTS template](templates/AGENTS.md.template) when requested.
- **ChatGPT.** In chat and the desktop app, check whether the skill and relevant materials are available. Do not assume access to Windows files or Codex standing guidance. Without project write access, provide text to paste and make it clear that nothing was saved.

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

For visual preferences, apply the conditions below first. Routine progress notes do not grant permission to retain a preference.

After a significant decision, locate the project’s established record. Continue the appropriate entry with the reason, current state and next unresolved question. Mark a previous decision as superseded when appropriate and retain the history. If there is no record, propose a local destination outside the published project and wait for a choice. Leave client state directories alone. Keep keys, private messages and confidential reports out of the repository.

## Design preferences

1. Use the user's directions in this conversation and agreed rules in the selected project. A repeated correction across distinct screens or components can justify a proposal. Iterations on one mockup, a bug fix, someone else's file edit and silence do not qualify. Leave other chats and services alone.
2. Find the narrowest shared rule. Show a short proposal with an example, a boundary and the intended location. Preserve how strongly the user expressed it. Give a reason only if the user supplied one. Test the proposal against a nearby case where it would get in the way. For example, “Show quantities at a glance in compact inventory lists, as in the backpack. This choice does not cover store cards.”
3. Keep the proposal in chat until approved. A direct request to remember a specific choice already covers that scope, even for one instance. Respect the current stage and file rules above. If scope is unclear, an older decision conflicts or private details might be published, clarify just that difference. Skip duplicate entries.
4. Use the agreed local project record. Team guides, global settings and agent instructions each require a specific request. Omit chat quotes, hidden comments, raw edits and personal data. Read the entry back and report its scope. Reuse it only in the same project under matching conditions. An exception for one screen leaves the broader rule intact.
