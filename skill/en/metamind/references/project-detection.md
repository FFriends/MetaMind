# Find the project

Start with the subject of the request. Editing a letter or a specific paragraph does not call for a repository survey.

## Set boundaries

1. Identify the directory of the affected source. In Git use a permitted read operation such as `git -C "<folder>" rev-parse --show-toplevel`. A worktree or submodule can have a `.git` file. Use the working tree and stay out of internal Git storage.
2. If Git is unavailable, look upward within authorized boundaries for a coherent group of sources and manifests. One empty manifest, standalone script or README is insufficient. In a workspace containing separate repositories, check each affected one. The common parent does not become a project.
3. In a monorepo consider root and nearest package guidance. Document shared decisions where the contract lives and local details in the package. Check the scope of nested instructions. Clarify the target when more than one project is plausible.
4. Avoid unsolicited documentation in downloads, temporary folders, home and drive roots, quarantine, client state and installed skills. Skip generated directories, caches, vendored code and audit workbenches. Distinguish a skill’s source repository from its installed copy. A direct request to inspect a particular file remains in scope.

## Profiles

Choose from observed code and purpose. Combine profiles when relevant, for example a Python MCP server.

| Project | Evidence | What to check |
|---|---|---|
| Unity | `Assets`, `ProjectSettings/ProjectVersion.txt`, `Packages/manifest.json` and lock file | Startup scene, assemblies, targets, generated `Library` and `Temp` |
| Garry’s Mod | `lua`, `gamemodes`, `addons`, `addon.json` | Client, server and shared code, handler order, Workshop dependencies |
| Web | Page sources, routes, build configuration, manifest and lock file | Execution location, external data, CSP, supported browsers |
| Codex skill | `SKILL.md`, local links, invocation examples and optional `agents/openai.yaml` | Explicit and automatic selection, adjacent skills and install scope |
| MCP | Tool declarations, schemas, transport and client setup | Read and write permissions, side effects, server startup, variable names with values omitted |
| Plugin | Manifest, registration, entry points and supported hosts | Permissions, activation, lifecycle and deactivation |
| Python or Node.js utility | `pyproject.toml`, `package.json`, locks, CLI source and tests | Runtime and declared range, arguments, exit codes, files and working directory |

For other stacks use verified entry points and contracts. Never launch unknown tools to classify a project.
