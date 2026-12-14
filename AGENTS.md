# MetaMind repository

This guidance covers maintenance of this distribution. It does not configure downstream projects.

- Keep Codex the primary client and Claude Code compatible. Read [the design notes](docs/DESIGN.md) and [the verification cases](docs/TESTING.md) for affected behavior.
- Ship one self-contained directory per language under `skill/{ru,en}/metamind`. Update both together. Keep the name `metamind` and a short quoted description in each. Test selection in both languages.
- Keep the skill text-only and self-contained. No installers, package dependencies, remote assets, runtime API calls or background tasks. Keep the optional ASCII Claude reminder outside both packages and out of Codex.
- Keep the Russian README in `README.md`, English in `README.en.md` and the old `README.ru.md` as a short link page. Pair other public guides as `NAME.md` and `NAME.ru.md` with local language links. Keep templates and links usable after a single package is copied out. Root client guides, configuration fragments and license notices serve their specific formats.
- Verify both skill headers, relative links, template fences, the optional hook as data and two-way language parity. Check for private paths, credentials, personal instructions, logs and chat excerpts before staging. Keep audit reports outside Git.
- Confirm authority to change client guidance, commit or publish. Keep attribution to the repository owner. Do not add AI credit lines. Never modify real user profiles as part of a test.
