# What counts as a project

Documentation is only offered in real projects. The point of the rule is to stay out of temporary and service directories.

---

## Signs of a project

**One** of the blocks below is enough.

### A git repository

A `.git` directory in the current folder or above it in the tree. The most reliable sign.

Exception: a repository that is a workbench or a sandbox (see the exclusion list below).

### Codebase markers

| Profile | Markers |
|---|---|
| **Unity** | `Assets/`, `ProjectSettings/`, `Packages/manifest.json`, `*.csproj`, `*.sln` |
| **Garry's Mod** | `lua/`, `gamemodes/`, `addons/`, `garrysmod/`, an `addon.json` file |
| **Web** | `package.json`, `index.html`, `src/`, `vite.config.*`, `next.config.*`, `tsconfig.json` |
| **General** | `README.md` next to sources, `Makefile`, `docker-compose.yml`, `pyproject.toml`, `go.mod`, `Cargo.toml` |

A single `*.lua` or `*.cs` file with no structure around it is not a project.

---

## What is NOT a project

Here the skill stays silent and offers nothing:

- **Temporary directories** — anything under `%TEMP%`, `AppData\Local\Temp`, `/tmp`, scratchpad directories
- **Downloads** — `Downloads` and its localised equivalents
- **The agent's own service directories** — everything inside `~/.claude`, including `skills`, `plugins`, `projects`, `plans`
- **Workbenches and scratch areas** — directories created for review, audit or experiments, with no codebase of their own. The sign: the contents consist entirely of reports, clones of other people's repositories and one-off scripts
- **Directories inside `node_modules`, `vendor`, `.venv`, `dist`, `build`** — foreign or generated code
- **Drive roots and the user's home directory** — even when they formally match the markers

---

## Edge cases

**A workbench with a git repository inside it.** If the folder holds a clone of somebody else's project for study, it is not our project. The sign: `origin` points at a foreign repository and there are no commits of our own.

**A monorepo.** Documentation is kept at the repository root. For large subprojects inside it, a separate `CLAUDE.md` next to their root is acceptable if the user wants one — ask, do not decide alone.

**An empty folder with a single `package.json`.** The marker is formally there, the codebase is not. Offering documentation is premature — say that the project is still empty and return to the question when code appears.

**Cannot be determined.** Ask the user whether to treat this folder as a project. Do not decide silently in either direction.

---

## Order of checks

1. Determine the root: walk up to `.git` or to the folder holding the markers.
2. Check the root against the exclusion list. If it matches — stay silent.
3. Determine the profile from the markers: Unity, Garry's Mod, web, general. The profile selects the template.
4. Check whether `CLAUDE.md`, `docs/ARCHITECTURE.md` and `docs/TECHNICAL.md` exist.
5. Proceed according to `docs-procedure.md`.

The profile is determined by the actual files, not by the folder's name.
