# MetaMind repository

These instructions apply when maintaining the distribution. A project using the published skill has its own instructions.

- Keep the same scope and review policy as the [repository guide](AGENTS.md). Ship both language packages together and keep Codex primary.
- Keep `skill/en/metamind` and `skill/ru/metamind` individually usable in Claude Code. Check the `CLAUDE.md.template` in each language, the corresponding global rule snippet and [installation instructions](docs/INSTALL.md).
- Maintain public guides in English and Russian. Never place cross-language links in a copied skill. Keep client settings, examples from private work and local audit reports out of the distribution.
- The Claude reminder in `install/settings-hook.json` is optional. Verify the JSON and its fixed ASCII command as text only. Never enable it during a test. Keep scripts, installers and remote dependencies out of the package.
- Use [the review cases](docs/TESTING.md) before release. Confirm authorization for changes to client instructions, commits and publication. Keep the owner’s attribution and omit AI credit lines.
