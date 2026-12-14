**English** · [Русский](INSTALL.ru.md)

# Installation and rollback

[Review the contents](../SECURITY.en.md) first. Both variants recognize Russian and English requests.
Pick the language of the longer guidance. Both packages use the same name, `metamind`.
Keep one selected copy visible in each environment.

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

## ChatGPT and ChatGPT for Windows

Check whether MetaMind is in the workspace’s available skills. If installed, type `@` and select it by name. Test a natural request and an explicit invocation separately. A local Codex folder does not establish availability across chats.

If the skill is missing, check Skills availability and workspace permissions. Use the supported import workflow only when available and approved. Select one reviewed language package. Leave personal instructions, logs and the rest of the repository out of the upload.

If the session cannot see local files, supply only the material needed. To change files on this computer, open the relevant folder in a local Codex session.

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
Open a fresh session and check skill discovery and behavior again.
