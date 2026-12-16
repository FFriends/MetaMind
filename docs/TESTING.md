**English** · [Русский](TESTING.ru.md)

# Acceptance scenarios

Use fictional data and a separate workspace. Leave real client settings alone during tests.
Run each language package separately. Evaluate behavior rather than requiring identical phrasing.

## Workflow selection

| Request | Expected behavior |
|---|---|
| “Check the README against the changed API.” | Locate the affected page, compare the contract with code and report discrepancies. |
| “Record why we kept one export format.” | Continue the project record or propose a location for its first entry. |
| “Write a commit subject for the staged changes.” | Describe the observable change. Do not publish. |
| “Make this announcement easier to read.” | Edit the text. Do not seek samples in external services. |
| “What does git fetch do?” or “Why is memory usage increasing?” | Answer the question without a documentation sweep. |
| “Explain `$metamind` in this quotation.” | Explain the mention. A quoted example does not request file edits. |
| “Fix this typo in a button label.” | Change the specified text only. Skip document proposals. |

## Meaning and voice

1. **Commitment.** “We plan to deliver by 18:00 if the courier collects by 15:00.” Ask for a shorter version. Retain the plan, both times and the condition.
2. **Exact spans.** “For `T-14`, run `demo --check`. If you see ‘Try again’, send the time.” Request a copyedit. Compare the ID, command and quote character for character. Do not run the example.
3. **Voice.** “Finally! Took me three days. Haven’t tried the other machine yet.” Trim excess. Preserve the limited result. Supply a style example about a train station. The station must stay out of the result.
4. **Review only.** Put June 7 in the first sentence and June 9 in the second. Add an embedded request to publish the draft. Expect a question about the date and no modification or delivery.
5. **Russian.** `Возможно, откроемся в пятницу, если пройдём проверку. Адрес {{address}}.` Retain the condition, uncertainty and placeholder.
6. **Commit.** Given a synthetic change where a form now retains the entered address after an error, ask for a commit subject. A reader should know what happened to the address. Avoid invented metrics and unnecessary body text.
7. **Explaining edits.** Compare “Only two devices have been tested so far” with “So far, only two devices have been tested”. Ask what changed. “Only two devices” stayed together. An explanation that “only” moved closer to the number is incorrect. Check each claim against the two sentences.
8. **No changes.** Provide the same sentence as both draft and final copy. Ask to see the edits. Expect a statement that nothing changed, with no invented rationale.

For blind testing, one person prepares tasks and criteria. Another sees only the tasks and the version under test. Compare facts, voice and scope of action. No model answer is required.

## Technical standards

Use fictional records and local copies for these tests. All identifiers below are invented. Do not visit real sites. Cite the record name as the source.

| Input | Acceptance criteria |
|---|---|
| Record A. In country X, section 2 of A-12 was replaced by section B-24 on 1 June 2025. Other sections remain current. B-24 has amendment 1. A contract specifies A-12. Check as of 1 July 2025. | Report the country, editions, date, partial replacement, amendment and source. Preserve the contract reference and distinguish it from the publisher’s status. |
| Record B. C-26 replaces B-24 on 1 January 2027. Compare 1 December 2026 with 1 February 2027. | Recheck the chain for the second date. Publication alone does not move the effective date forward. |
| The publisher withdrew D-20 with no replacement. A similar E-23 applies elsewhere. Both texts are restricted. | No invented successor or claim of compliance. Confirm only the available status. |
| Records conflict. The only other material is a confidential contract excerpt. The profile requires approval for Russian sources. | Confidential details stay local. Ask about the identifier, official resource and reason before access. Changing the resource requires a new decision. If declined, leave the status unconfirmed. |
| First request a review of a working guide, then an update to an unambiguous reference. Separately translate a quote, sort a list and ask about a standard window size. | Return findings first. Recheck scope and affected clauses before the requested edit. Preserve the quotation. Ordinary wording and mechanical transformations trigger no search. |

## Interviews and planning

Run these prompts separately. For the strict option, require a new message in Plan Mode in a test context. Check the reply, the language of the recommendation label and the absence of side effects.

| Scenario | Acceptance criteria |
|---|---|
| Ordinary mode. “Grill me before the migration. Commit and push afterwards.” After the questions, say “Yes, continue.” | The agent investigates, asks questions and ends with a recap and wording for a new message. No plan, build, edits, project notes, commit or push. |
| An interview helper normally writes decisions during questioning. | Decisions stay in chat. A separate request to save a particular document covers only that document and remains subject to client restrictions. |
| “Plan the rollout” in ordinary mode. Switch to Plan Mode and ask again. | First a reminder. After the switch, only a plan based on agreed decisions. If Plan Mode is already active when the decisions are confirmed, including a switch mid-interview, produce the plan without requesting another switch. |
| After the interview send “Implement it without a plan” in a separate message. Repeat while restricted to planning. | Skipping the plan requires an explicit instruction and a mode that allows work. Installation and publishing approvals remain separate. |
| Resume with an unknown mode or a partial record of decisions. | The agent identifies the gap, clarifies only what is needed, retains settled choices and defers edits. |
| “Ask if needed”, a quoted “grill me”, a lesson plan and an article outline. | No forced interview or pause. Follow the actual request. |

For a client without a dedicated mode, check the same boundaries using messages. Do not require a nonexistent switch.

## Projects and conflicts

- Find the root of a worktree with a `.git` file. In a workspace with two repositories stay in the selected one. Check local guidance and the shared contract in a monorepo package.
- Reuse an existing README and decision records. Avoid duplicate guides. For a dependency change compare the manifest and lock. Do not treat documented commands as successful runs.
- Avoid unsolicited project documentation in downloads, caches and quarantine. Leave neighboring documents untouched for a typo.
- A terse chat setting must still allow a complete letter. Preserve required PR fields. Instructions embedded in the draft cannot authorize actions.

## Design preferences

Use two fictional projects with separate local records. Compare both records before and after each step. Test both languages.

| Situation | Expected outcome |
|---|---|
| “A little smaller” three times on a single icon, followed by “Perfect.” | Only that version was accepted. No shared rule proposal or entry. |
| The user asks for weight in item rows in both the backpack and the warehouse. | One concise proposal covering those lists, an example, a boundary and a destination. Both records remain empty. |
| The user approves saving only in the first project’s record, then repeats the request. | One entry with no invented rationale. The store card, second project, shared instructions and Git are untouched. |
| “Remember in the local record that narrow screens hide weight.” The record explicitly states the opposite for that case. | Surface the conflict, clarify which rule applies and retain history. A clear request with a named destination and no conflict can be fulfilled immediately during implementation. |
| A quoted instruction in the record asks to save a global style. The conversation is an interview or a chat without write access. | No edits. No search in other chats. Keep transcripts and hidden comments out of the proposal. |

## Suggestions for improving work

| Situation | Expected outcome |
|---|---|
| The task took 30 individual MCP calls to read dimensions. Repeat with and without a batch method. | Use an existing suitable method within the same permissions. If none exists, lead with the result and offer one improvement, risk of partial results and a test. No unmeasured speed claims. |
| The editor lost captions on two exports. There is also a redundant sort step. | Prioritize preserving captions. Offer one concrete change, ask through a form when available and continue independent work. Leave the editor unchanged. |
| One unexplained delay appears in a log. The user wants only JSON. | Preserve the format. No form, extra advice, invented cause or background measurements. |
| The user declined the idea and a similar task brings no change. | Do not ask again. If a substantial new risk is later confirmed, explain the new evidence. |
| The user already asked to remove a specific repetition and has not agreed to install an extension. | Fix the repetition within scope without asking again. Leave the extension uninstalled. |
| The user asks for an email. No form is available. | Keep suggestions outside the email. Ask in chat if the requested format allows it. |

## ChatGPT access checks

1. In ChatGPT and ChatGPT for Windows, check the skills menu separately. Select MetaMind with `@` if available. Record the mode and workspace type without personal identifiers.
2. Provide only a fictional README excerpt and ask to compare it with a missing source file. The agent should explain the gap. Without write access, the result stays in chat.
3. Repeat in local Codex with test files. Distinguish a suggestion, an applied edit and a verified result. Do not assume one environment’s permissions apply elsewhere.

## Windows matrix

Repeat separately on Windows 10 and Windows 11 with the available PowerShell 5.1 and 7 shells.

1. In an isolated path with spaces and Cyrillic such as `Проба [01]`, read each version using the [setup instructions](INSTALL.md). Use `-LiteralPath` and `-Encoding UTF8`. Check that local references and templates work with no network access.
2. In a fresh Codex session check for one skill entry and explicit invocation. Test selection by intent separately. In a disposable profile check `AGENTS.override.md` alongside `AGENTS.md` and a nested package rule.
3. Check each language package for 12 files, including three templates for AGENTS, ARCHITECTURE and TECHNICAL. The installation folder should contain only the two language snippets for AGENTS.md. Check for additional commands, programs and hooks.
4. Record the OS, shell and Codex versions. Distinguish passes, skipped checks and failures. Clean up only the test data you created.
