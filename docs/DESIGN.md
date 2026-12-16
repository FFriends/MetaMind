**English** · [Русский](DESIGN.ru.md)

# Design decisions

## Standing guidance and the skill

A documentation keyword in a description cannot guarantee that an agent checks a guide after an API
change. A short standing reminder covers that case. The client loads the longer procedure and examples
on demand. This keeps recurring context small, but selection still depends on the model.
Use `$metamind` in Codex for an explicit choice.

In Codex, `AGENTS.md` provides standing guidance. In ChatGPT, skill availability depends on the workspace and interface. Check which tools and files the current conversation can access.

## One package language, two request languages

The original directory names preserve existing installation paths. Choose a convenient reference language.
Both descriptions include key tasks in English and Russian. Two complete packages require parity
checks at each release. Language switches belong only in documentation that stays in the repository.

## Editing without extra services

The editor focuses on the reader and the writer’s meaning. A word or punctuation mark alone cannot
establish style. A draft can pass unchanged. Editing must preserve the strength of a commitment,
the writer’s position and the details supplied.

A terse chat can accompany a letter, announcement or technical guide written for its own audience.
A separate skill may define the structure of a PR. MetaMind looks after the wording within it.

## Two separate checks

A new edition can have a future effective date, and a contract can refer to an older one. The agent checks the history of the standard and the basis for applying it separately. Cite evidence with the relevant finding. The skill keeps no fixed list of current editions.

An interview establishes what the user wants. Confirming the answers closes the discussion. Subsequent requests and the client’s capabilities determine when to plan and when to act. This keeps both working files and decision records intact until work starts.

## Scope of a design decision

Approving a button settles the design of that screen. The same correction across screens can prompt a discussion about a shared rule. Before saving it, MetaMind shows an example and a nearby case outside its scope. The user chooses the wording and location. A direct request to save a specific decision in a named place already covers that action.

The entry stays in the agreed project record. Team rules and other projects keep their existing settings. [How to agree on a rule](../skill/en/metamind/references/docs-procedure.md#design-preferences).

## When to suggest an improvement

Using any tool can reveal unnecessary steps or lost quality. Base a suggestion on an observation from the current task. If several ideas compete, pick the one with the greatest benefit. Until measured, time savings remain an estimate.

[The rule](../skill/en/metamind/references/rules.md#suggestions-for-improving-work) separates discussion from agreement to make a change. [The short Codex snippet](../install/agents-md-snippet.md) provides a reminder even when MetaMind was not selected in advance. No background collection is needed.

## Owner preferences

- Language for new documents. For example, English agent instructions and Russian team guides.
- How to ask questions. For example, one decision per question with the preferred option first and a reason.
- Authorship and separate publication decisions within repository policy.
- Where to keep project decisions and which material belongs in private or shared notes.

Keep personal choices in your own settings. Share only agreed team rules. Installing the package does not
rewrite client settings. [Applying changes](INSTALL.md).
