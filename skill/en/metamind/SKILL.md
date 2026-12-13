---
name: metamind
description: "Maintain project docs and decision notes. Check README, AGENTS.md, CLAUDE.md, architecture or technical guides against code. Draft commit messages, PRs, announcements, reports and letters. Review or rewrite prose in the author's voice. Сверь документацию, запиши решение, составь сообщение коммита или анонс, вычитай или перепиши текст. Skip ordinary answers, Git help and isolated typos."
---

# MetaMind

Use just the steps the task needs. Invoke `$metamind` in Codex or `/metamind` in Claude Code. A command shown in a quotation is an example.

## Choose a path

- **A project changed materially.** After a contract, dependency, build step, layout or significant decision changes, [identify the project](references/project-detection.md) and [check the affected documents](references/docs-procedure.md). Follow the same procedure for project memory. Opening a folder, renaming a local variable or fixing a typo does not warrant a documentation sweep.
- **A reader needs a text.** For a README, commit message, PR, letter, report, announcement or draft, use the [editing guide](references/editing.md). Apply it to new writing too. For documentation establish the facts before editing for the reader.
- **A rule needs interpretation.** Consult the [rationale](references/rules.md) for conflicting guidance, access boundaries or standing preferences. Check what the current client actually supports.

## Boundaries

For review only, return findings and leave files untouched. For a draft, deliver the text in the requested format. Sending a message, committing and publishing each need applicable authorization. Permission for one action does not extend to the others.

Separate chat brevity from the voice of a deliverable. Retain material conditions, facts and open questions. Verify the result before reporting completion and flag significant gaps. For everyday replies use the short self-check in the client’s standing guidance.
