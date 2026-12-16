![MetaMind. Mira wears her goggles above her eyes, between a turquoise neural network and a ringed planet.](assets/readme/metamind.webp)

<p align="center">
  <strong>MetaMind for ChatGPT and Codex</strong><br>
  A skill that checks docs against code, records why you made a decision and edits drafts in your own voice.
</p>

<p align="center">
  <a href="#mm-story"><strong>Read</strong></a> &nbsp;·&nbsp;
  <a href="#mm-install"><strong>Install</strong></a> &nbsp;·&nbsp;
  <a href="README.md" lang="ru">Русский</a>
</p>

<a name="mm-story"></a>

<h1 align="center">One Minute to Handover</h1>

May 14. At 18:00 you take over from Mira, the engineer on an orbital station. That leaves you 25 minutes to get the latest observations of the planet’s rings back to Earth. The link is down.

## `17:35` · Taking over

![Mira turns from the console. The planet’s rings shine through the window. A faint white mask is reflected in the dark glass on the left.](assets/readme/01-handover.webp)

> **Mira** — Pull up a chair, partner. We’ve got one mug of coffee between us and something odd in the log.

There isn’t a single reading for 17:14.

**Prompt** · `$metamind` Read the log and the instructions. Interview me before planning the transfer. Leave the files untouched.

**Result** · “Do we have a backup for 17:14? If we don’t, how should we record the gap?” Mira checks the archive. No backup. You agree to leave the readings blank and flag the missing minute.

<details>
<summary>Where the interview ends</summary>

MetaMind summarizes the decisions in chat. Your code, documentation and decision log stay untouched. Ask for the plan separately. Once you agree on the plan, give a separate instruction to start work.

In Codex, you can [require a pause before Plan Mode](docs/INSTALL.md). An ordinary-mode interview then ends with a suggested next message. You can still ask for a lesson plan or article outline and get it right away.

</details>

## `17:42` · Checking code

![Mira’s eyes are reflected in the terminal. Two rows of light differ in length. A black-gloved hand rests on the right edge of the console.](assets/readme/02-outdated-command.webp)

> **Mira** — Found it. That command worked. Two versions ago.

**Prompt** · Check the export example in the README against the code. Show me what’s out of date. Don’t edit any files yet.

**Result** · The program accepts `--out`. The guide still uses the old flag.

```diff
- orbit --output rings.csv
+ orbit --out rings.csv
```

<p align="center">
  <img src="assets/readme/check.gif" width="352" alt="Mira compares the command with the guide, spots the mismatch and draws a check mark.">
</p>

Mira fixes the example and exports the log. All she needs now is a connection.

## `17:49` · Yesterday’s date

![Mira faces a man in a white mask across the console. There’s a break in the lower signal trace.](assets/readme/03-severin.webp)

> **Severin** — Earth already acknowledged receipt. Date first, Mira. Everything else second.
>
> **Mira** — I checked, Severin. Yesterday’s.

Her old partner used to say that every shift. They wrote the station’s first operating guide together. Now Severin wants her to sign off with an old receipt. If she does, nobody on Earth will see the gap at 17:14.

**Prompt** · Compare the date on the receipt with the log. Which edition of the station’s reporting standard applies today?

**Result** · The receipt is dated **May 13**. It belongs to the previous log. Today is **May 14**, so the first edition still applies. The second has been published but won’t take effect until **May 15**.

*The station’s standard and the dates in this example are fictional.*

<details>
<summary>How to check a real standard</summary>

Ask which editions applied when you signed a contract and which apply today. MetaMind checks the jurisdiction, scope, amendments, full or partial replacements and transition periods. For several documents, it returns a table with sources. The original contract citation stays intact.

A publisher’s record can establish a document’s status. To assess compliance with a clause, you need the requirement itself and evidence that it’s being met. MetaMind flags anything it couldn’t verify.

</details>

## `17:54` · Calling Earth

![Mira leans toward the microphone. A waveform appears on the console as the first rays of sunlight reach the orange mug.](assets/readme/04-transmission.webp)

> **Mira** — I can promise the coffee will go cold. Let’s be a little more careful about the link.

**Prompt** · Shorten the message for Earth. Keep the condition and explain the edit.

**Before**<br>
Earth, if the link comes back up, we plan to send the log by 18:00. The timing depends on the link coming back up.

**After**<br>
Earth, if the link comes back up, we plan to send the log by 18:00.

**Result** · The second sentence repeated the condition. “We plan to” stays. Without it, Earth might mistake an estimate for a promise.

<p align="center">
  <img src="assets/readme/edit.gif" width="352" alt="Mira crosses out the repetition, checks the line and smiles.">
</p>

<details>
<summary>Three ways to ask for an edit</summary>

- **Review my draft.** Get specific feedback and questions for the writer. Your draft stays intact.
- **Rewrite it for the reader.** Get finished copy in your voice, preserving dates, numbers, commands, quotations and your degree of certainty.
- **Show me what changed.** Get the final text and the reasons for material edits. If the draft already works, MetaMind can leave it alone.

</details>

## `17:59` · Handover

![Mira looks out at the sunlit rings. A turquoise check mark glows on the terminal. A closed logbook sits beside her mug.](assets/readme/05-one-minute.webp)

> **Mira** — That one’s ours. The station’s yours.

The link is back. One minute before handover, Earth confirms receipt of today’s log.

**Prompt** · Leave a note for the next shift explaining why we changed the instructions and what we still need to find out.

**Result** · “Export is working again. We replaced `--output` with `--out` in the example to match the current version. Earth received the log. We flagged the missing readings at 17:14. We still don’t know what caused it.”

<details>
<summary>Decision logs and commits</summary>

MetaMind continues your existing decision log. If there isn’t one, it suggests a local place to keep the note. If the reason is unclear, it asks.

Suppose you keep asking for units beside readings on different station panels. MetaMind can propose a rule for those panels, show an example and tell you where it would go. It saves the rule only when you ask or approve the proposal.

Ask for a commit subject based on the staged changes. For this change, try `Use --out in the export example`. Committing and publishing each require explicit instructions.

</details>

On her way out, Mira takes one last look at their first operating guide. Severin signed it years ago, at the exact minute missing from today’s log.

<p align="center"><strong><code>17:14</code></strong></p>

---

<a name="mm-install"></a>

## Quick start

Choose the [English](skill/en/metamind/SKILL.md) or [Russian](skill/ru/metamind/SKILL.md) package. Both understand requests in either language. [Review the contents](SECURITY.en.md) and back up your existing copy before an update.

### Codex on Windows 10 and 11

1. Copy one complete `metamind` folder to `~/.agents/skills/metamind/`. The folder should contain `SKILL.md` directly.
2. For standing guidance, compare the [AGENTS.md snippet](install/agents-md-snippet.md) with your existing instructions. No hooks are required.
3. Start a new session and try `$metamind Check the README against the code. Report discrepancies without editing files.`

### ChatGPT and ChatGPT for Windows

Type `@` and choose MetaMind if it’s available in your workspace. A local Codex installation doesn’t guarantee access in another chat. If the chat can’t see the project, share only material you’re allowed to provide.

### Updates and rollback

When updating in Codex, check the package and standing instructions separately. To roll back, restore the previous folder and the original guidance block. Keep any later edits. Start a fresh session and check that the skill is available.

[Windows setup](docs/INSTALL.md) · [Verify the installation](docs/TESTING.md)

## Limits and privacy

- **Suggestions.** If an editor loses captions or a task requires repeated manual steps, MetaMind can [suggest an improvement](docs/DESIGN.md#when-to-suggest-an-improvement). The agent explains the benefit and risk, asks for your decision and continues the main task.

- **Changes.** After a change to an API, build process or project structure, ask MetaMind to update the affected sections. New documents, major revisions and changes to `AGENTS.md` need your agreement.
- **Writing.** The built-in editor needs no separate program, API key or subscription. It uses your current model and client permissions. A hosted model processes the text you send to it in the cloud. MetaMind doesn’t collect writing samples from other chats.
- **Access.** The skill has no networking code, automatic updater or background file monitor. To check a standard, the agent uses the client’s available search tools and queries only public information about the standard.
- **Review.** All illustrations and GIFs live in `assets/readme/`. CriticalMind cannot fully inspect an archive containing images. Review the selected skill folder separately before installing it.

[Architecture](docs/ARCHITECTURE.md) · [Decisions](docs/DESIGN.md) · [Reference](docs/TECHNICAL.md)

[Security](SECURITY.en.md) · [MIT license](LICENSE) · [Russian translation](docs/LICENSE.ru.md)

[↑ Back to the story](#mm-story)
