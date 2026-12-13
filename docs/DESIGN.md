**English** · [Русский](DESIGN.ru.md)

# Design decisions

## Standing guidance and the skill

A documentation keyword in a description cannot guarantee that an agent checks a guide after an API
change. A short standing reminder covers that case. The client loads the longer procedure and examples
on demand. This keeps recurring context small, but selection still depends on the model.
Use `$metamind` in Codex for an explicit choice.

Codex uses `AGENTS.md` for standing guidance. The legacy Claude Code reminder remains optional.
It prints one line. Its presence does not establish that the agent ran any checks.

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

## Owner preferences

- Language for new documents. For example, English agent instructions and Russian team guides.
- How to ask questions. For example, one decision per question with the preferred option first and a reason.
- Authorship and separate publication decisions within repository policy.
- Where to keep project decisions and which material belongs in private or shared notes.

Keep personal choices in your own settings. Share only agreed team rules. Installing the package does not
rewrite client settings. [Applying changes](INSTALL.md).
