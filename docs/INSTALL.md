**English** · [Русский](INSTALL.ru.md)

# Installation and rollback

[Review the contents](../SECURITY.md) first. Both variants recognize Russian and English requests.
Pick the language of the longer guidance. Both packages use the same name, `metamind`.
Keep only one selected copy visible to each client.

## Codex on Windows 10 and 11

1. Open a reviewed checkout. Choose `skill/en/metamind` or `skill/ru/metamind`.
   Confirm that the folder contains `SKILL.md`, `references` and the supporting files.
2. Check `~/.agents/skills`, `~/.codex/skills` and project skills for an existing copy.
   If a name matches, stop and compare versions. Back up the entire old folder outside
   discovery paths. If you use CriticalMind, follow its review and update approval procedure.
3. For a fresh personal install, copy the chosen folder to `~/.agents/skills/metamind`.
   For an agreed team installation use `.agents/skills/metamind` in the project.
   Place `SKILL.md` directly under `metamind`. Avoid an extra nested folder.
4. For light checks of everyday replies and the documentation reminder, read the
   [English snippet](../install/agents-md-snippet.md) or [Russian snippet](../install/agents-md-snippet.ru.md).
   Compare it with the global `AGENTS.md` under `CODEX_HOME`, usually `~/.codex`.
   Check for a higher priority `AGENTS.override.md`. Back up the current file.
   Merge your choices into one effective location without duplicating sections.
5. Start a fresh session. Test `$metamind`, then try a documentation request without the explicit
   mention. See [verification cases](TESTING.md).

Read the default personal installation in PowerShell 5.1 and 7.

```powershell
$skill = Join-Path $HOME '.agents\skills\metamind'
Get-Content -LiteralPath (Join-Path $skill 'SKILL.md') -Encoding UTF8 -TotalCount 4
Get-Content -LiteralPath (Join-Path $skill 'references\editing.md') -Encoding UTF8 -TotalCount 1
```

Expect the name `metamind` and a readable editing guide heading. Check access from a normal
Codex session too. On access errors, inspect the scope and inherited permissions on the new
directory. Keep system policy, global encoding and quarantine permissions unchanged.

## Claude Code

1. Copy one personal package to `~/.claude/skills/metamind`.
2. For standing guidance, compare the [English](../install/claude-md-snippet.md)
   or [Russian snippet](../install/claude-md-snippet.ru.md) with `~/.claude/CLAUDE.md`.
   Make a backup before editing.
3. Only if you want a startup reminder, review the [example](../install/settings-hook.json).
   Back up `~/.claude/settings.json`. Manually add the single MetaMind entry to the
   `hooks.SessionStart` array, preserving other entries. Validate the JSON. This setting is optional.
4. Start a new Claude Code session and try `/metamind`. Use the same synthetic editing
   example as in Codex.

## Personal preferences

Interviews, planning and execution are separate by default. For stricter boundaries, add only the selected instructions to your client’s standing guidance. These examples do not enable anything by themselves.

**Separate entry into Plan Mode in Codex**

> In ordinary mode, finish an interview with a recap and wording for a new message with Plan Mode enabled. Wait for that message. For a direct work-plan request in ordinary mode, also remind me to enable Plan Mode. If already in Plan Mode, produce only the plan after I confirm the decisions. Implementation requires a separate instruction in a suitable mode.

**Approval before consulting Russian sources**

> First check permitted sources outside Russia. If insufficient, name the standard, official Russian resource and reason before each check. Wait for my approval. A different resource, standard or task requires a new decision.

If the client does not expose its mode, clarify it in chat. If there is no dedicated planning mode, use separate messages to switch stages.

## Updating and reverting

Review changes to the package and standing guidance separately. Keep versions distinct.
First save the old directory and an exact copy of the settings you plan to edit.
Stop to reconcile unexpected changes.

To roll back, restore the verified skill and its previous rules section, preserving subsequent
edits by others. For a first installation, take only the added files out of discovery.
If you enabled the Claude reminder, remove just its entry with `statusMessage` equal to `MetaMind`
after matching the command against your copy. Recheck JSON, discovery and behavior in a fresh session.
