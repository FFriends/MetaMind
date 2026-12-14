![MetaMind. An engineer in goggles between a turquoise neural network and a ringed planet](assets/readme/metamind.webp)

<h1 align="center">MetaMind for ChatGPT and Codex</h1>

<p align="center">
  A skill that checks docs against code, records decisions and edits drafts in your own voice.
</p>

<p align="center">
  <a href="README.md">Русский</a> · <strong>English</strong> &nbsp; / &nbsp;
  <a href="docs/INSTALL.md">Install</a> ·
  <a href="docs/TESTING.md">Examples</a> ·
  <a href="docs/ARCHITECTURE.md">How it works</a> ·
  <a href="SECURITY.en.md">Security</a>
</p>

## Check a guide against the code

<img align="right" width="36%" src="assets/readme/check.gif" alt="The engineer compares code with a guide, spots a mismatch and draws a check mark.">

> `$metamind` Check the export example in the README against the code. List any outdated instructions. Leave the files untouched.

Suppose the README uses `--output` but the program only accepts `--out`. MetaMind points out the mismatch and suggests a corrected command. The file stays as it was.

After a change to an API, build step or directory structure, ask MetaMind to update the affected sections. New documents, major revisions and edits to `AGENTS.md` need your agreement.<br clear="all">

## Edit a draft

<img align="right" width="36%" src="assets/readme/edit.gif" alt="The engineer crosses out a repeated phrase, checks the line and smiles.">

> Shorten this announcement for the team. Keep the condition and explain the edit.

**Before**<br>
You can resume a download if the connection drops. If you lose your connection, you won’t have to start the download over.

**After**<br>
You can resume a download if the connection drops.

Both sentences made the same point. Keeping the first removes the repetition and preserves the condition.<br clear="all">

Sometimes the best edit is to leave a sentence alone. Shortening “We plan to restore search by this evening if the index finishes updating” to “We’ll restore search this evening” would turn a plan into a promise.

| Request | What you get |
| --- | --- |
| Review the draft | Specific feedback and questions for the writer. Your draft stays intact. |
| Rewrite it for the reader | Finished copy in your voice, with dates, numbers, quotations and commands intact. |
| Show me what changed | The final text and reasons for material edits. If nothing changed, MetaMind says so. |

## Keep the context behind a change

**Record a decision.** “Write down why we kept CSV as the only export format.” MetaMind adds an entry to your decision log. If there isn’t one, it suggests a local place to keep the note. It uses the reasons you supplied or asks for the missing context.

**Draft a commit.** “Write a commit subject for the staged changes.” For a fix to empty table exports, a useful subject might be `Keep CSV headers when there are no data rows`. Committing and publishing require separate instructions.

## Check a standard for a specific date

> Review the standards cited in the contract appendix. Which editions applied when we signed, which are current today and what replaced them? Leave the contract untouched.

MetaMind checks the jurisdiction, scope, amendments, partial replacements and transition dates. For several documents it returns a table with sources. A reference to an older edition in the contract stays intact.

A publisher’s record may establish status. Confirming compliance with a clause requires the clause itself and evidence that its requirements are met.

## Discuss the work before it starts

> Interview me before planning the migration. Read the project first and find out what we can’t afford to lose.

During the interview, the agent reads the material, asks questions and summarizes decisions in chat. Code, documentation and decision records stay untouched. Implementation requires a separate instruction after the plan is agreed.

In Codex, you can [require a pause before Plan Mode](docs/INSTALL.md). An ordinary-mode interview then ends with a suggested next message. Requests for lesson plans and article outlines can still be answered directly.

## Quick start

1. Choose the [English](skill/en/metamind/SKILL.md) or [Russian](skill/ru/metamind/SKILL.md) package. Both understand requests in either language. [Review the contents](SECURITY.en.md) and back up any existing copy.
2. For **Codex on Windows 10 and 11**, copy one complete `metamind` folder to `~/.agents/skills/metamind/`. The folder should contain `SKILL.md` directly. For standing guidance, compare the [AGENTS.md snippet](install/agents-md-snippet.md) with your existing instructions. No hooks are required.
3. In **ChatGPT and ChatGPT for Windows**, check whether your workspace offers the skill. For an explicit invocation, type `@` and select MetaMind if listed. A local Codex installation does not guarantee availability in another chat.
4. Try the first prompt in a new session. In Codex, use `$metamind`. Without project access, the agent can review only the material you provide.

[Windows 10 and 11 setup, updates and rollback](docs/INSTALL.md) · [Verify the installation](docs/TESTING.md)

## Limits and privacy

Editing is built into MetaMind. It needs no separate program, API key or subscription. The skill uses your current model and client permissions. If you use a hosted model, it processes the text you send to it.

The skill has no networking code, automatic updater or background file monitor. To check standards, the agent uses the client’s available search tools and queries only public information about the standard. It does not search other conversations for writing samples.

The cover and GIFs live in `assets/readme/`. Review the selected skill folder separately before installing it. CriticalMind cannot fully inspect an archive containing images.

[Design decisions](docs/DESIGN.md) · [Technical reference](docs/TECHNICAL.md) · [MIT license](LICENSE) · [Russian translation](docs/LICENSE.ru.md)
