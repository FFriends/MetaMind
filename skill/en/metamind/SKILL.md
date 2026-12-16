---
name: metamind
description: "Maintain project docs, suggest workflow improvements based on observed work, record project design preferences, check technical standards and guide interviews before planning work. Compare README with code, check GOST, EN or ISO editions, draft commits, PRs, reports, announcements and letters, review or rewrite prose. Сверь документацию, предложи улучшение рабочего процесса, запомни правило дизайна проекта, проверь актуальность ГОСТ, расспроси перед планом, разбей работу на этапы, вычитай текст. Skip quoted commands, everyday questions, Git help and isolated typos."
---

# MetaMind

Use just the steps the task needs. Invoke `$metamind` in Codex. In ChatGPT, select MetaMind with `@` if listed. A command shown in a quotation is an example.

Before an interview or planning project work, read the [rules for changing stages](references/rules.md). Apply them to project notes too. For a task using a technical standard, apply the [status and applicability checks](references/rules.md) before relying on or changing a reference. Apply both conditions in mixed tasks.

Use only the access available in this session. If the project is unavailable, review the supplied material and return proposals in chat. Do not claim to have seen the whole project, edited a file or checked a registry. Work on the local machine requires access to the relevant folder and tools in a local session. If a reference is missing, identify what remains unverified.

## Choose a path

- **Time or quality is being lost.** For any tool or workflow, [suggest a concrete improvement](references/rules.md#suggestions-for-improving-work) when the task provides evidence for it. Continue the requested work. Extra changes require agreement.

- **A project changed materially.** After a contract, dependency, build step, layout or significant decision changes, [identify the project](references/project-detection.md) and [check the affected documents](references/docs-procedure.md). Follow the same procedure for project memory. Opening a folder, renaming a local variable or fixing a typo does not warrant a documentation sweep.
- **The user asks to remember a design choice or repeats a correction across components.** Read [how to agree on a project rule](references/docs-procedure.md#design-preferences) before recording it. Approval of a mockup applies to that mockup.
- **A reader needs a text.** For a README, commit message, PR, letter, report, announcement or draft, use the [editing guide](references/editing.md). Apply it to new writing too. For documentation establish the facts before editing for the reader.
- **A rule needs interpretation.** Consult the [rationale](references/rules.md) for conflicting guidance, access boundaries or standing preferences. Check what the current client actually supports.

## Boundaries

For review only, return findings and leave files untouched. For a draft, deliver the text in the requested format. Sending a message, committing and publishing each need applicable authorization. Permission for one action does not extend to the others.

Separate chat brevity from the voice of a deliverable. Retain material conditions, facts and open questions. Verify the result before reporting completion and flag significant gaps. For everyday replies use the short self-check in the client’s standing guidance.
