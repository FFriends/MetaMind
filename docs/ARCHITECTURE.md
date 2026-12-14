**English** · [Русский](ARCHITECTURE.ru.md)

# How MetaMind works

MetaMind helps an agent maintain documentation and write for people. It uses instructions in
the current client. It has no process or database of its own.

## What the agent reads

| Layer | Content | When it matters |
|---|---|---|
| Standing guidance | A selected snippet from `install/` | A quick check before replying and a reminder to check documentation after a material change |
| Entry point | `SKILL.md` from one language package | Explicit invocation or a task matching the description |
| References | `references/` inside that package | Project boundaries, document changes, rule rationale or editing |
| Templates | `references/templates/` | Approved creation or review of a particular document |

Both variants contain the same set of files. A copied package has no dependency on the other
language or the repository’s `docs/` directory. Maintenance guidance for this repository stays at the root.

## Task flow

**Task stage.** Before editing, the agent distinguishes interviews, plan requests and implementation instructions using the client mode and decisions in chat. No separate state store is involved.

**Standard.** Before relying on a requirement, the agent identifies jurisdiction and date, checks publisher and regulator information with available client tools and reports the edition, transition dates and gaps in evidence.

**API change.** The agent identifies the working tree and the owner of the contract, then compares code
with the description and examples. It corrects the relevant portion of regular documentation.
For new files or client instructions it asks for a decision if one has not been made.
Project memory preserves reasons that the code cannot explain.

**Editing.** The agent reads the draft, identifies the reader, protects verbatim spans and checks
the result against its source. For review it returns findings. For final copy it follows the
requested format. It uses no external editor or mail search.

**Combined task.** When updating a README, check the technical facts first, edit the explanation
and then verify commands, links and conditions again.

## Boundaries

The client controls the model, context, file access and permissions. If a command cannot run,
identify where it is declared and mark the missing execution result. Repository changes and
sending materials require applicable authorization.

[Design decisions](DESIGN.md) · [Files and verification](TECHNICAL.md)
