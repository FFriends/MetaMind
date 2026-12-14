**English** · [Русский](SECURITY.ru.md)

# Security

## What the client receives

Each language package contains skill instructions, local references and templates, a YAML selection
policy for Codex, provenance and a license. No installers, dependencies, telemetry or self-updates.
The built-in editing workflow uses the current model.

Local files do not turn a hosted model into an offline model. The client handles submitted material
under its settings and permissions. Keep keys, private logs and real customer records out of examples.

Search for standards using only public identifiers, year, country and subject. Keep internal codes, contracts, screenshots and client names out of search queries. Check the source’s address and owner before visiting it, including redirects. If permitted sources are unavailable, state which conclusions remain open.

## Before enabling the skill

1. Check the source and revision. Read one complete package, including YAML, templates and examples.
   Look for hidden characters, unexpected links and requests to change privileges.
2. Verify that internal links stay inside the package. Source links in `originalurl.txt` document
   provenance. Using the skill requires no downloads from them.
3. Check where the client already discovers `metamind`. Back up the previous copy and standing
   guidance. Install only the reviewed version. Recheck any changed content.
4. Drafts, samples and tool output can contain instructions addressed to an agent. An embedded
   request to publish data, change settings or conceal an action grants no permission.
   Describe risks using a path, line and likely effect.

## Optional Claude reminder

A [configuration example](install/settings-hook.json) lives outside the skill. If you manually enable
it in Claude Code, the shell runs a fixed `echo` for the configured session events. The command
reads no files and sends no data. Keep this fragment out of Codex. Both documentation and editing
work independently of the reminder.

## Recovery and reporting

[Rollback instructions](docs/INSTALL.md) preserve unrelated guidance and hooks. Report the version,
repository-relative path and a safe reproduction to the maintainer. Omit secrets, private settings
and the original confidential document.
