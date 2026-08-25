# The documentation procedure

Applies only in a real project — see `project-detection.md`.

---

## Step 1. Inventory

Check whether these exist:

| File | Location |
|---|---|
| `CLAUDE.md` | project root |
| `ARCHITECTURE.md` | `docs/` |
| `TECHNICAL.md` | `docs/` |

While there, look for documentation under other names: `README.md`, `CONTRIBUTING.md`, an `ARCHITECTURE.md` in the root, a `documentation/` folder, a wiki. There is no point duplicating what exists — extend it or point to it.

---

## Step 2. If there is no documentation

**Offer to create it. Do not create it without consent.**

The offer should show:

- which files would appear and where;
- what would go into each — section by section, specific to this project;
- what is already known from the code, and what will have to be asked.

An example of how the offer is worded:

> This project has no `CLAUDE.md` and no `docs/`. I suggest three files.
> `CLAUDE.md` — stack (I can see Unity 2022.3 in `ProjectSettings/ProjectVersion.txt`), directory layout, build commands.
> `docs/ARCHITECTURE.md` — what the system is made of: I can see three assemblies under `Assets/Scripts`, I will describe the connections after reading them.
> `docs/TECHNICAL.md` — package versions from `Packages/manifest.json`, the build procedure.
> What I do not know and will ask about: target platforms, how a build is produced, whether there is CI.
> Create them?

After consent — read the code rather than filling from memory. Sections with no data are marked unknown.

---

## Step 3. If documentation exists

Read it and **check it against the actual state of the code**. Verify that:

- the modules and files it lists actually exist;
- the versions in the documentation match the versions in the project's files;
- the build and run commands work;
- the contracts described match the code;
- nothing that has been deleted is still mentioned.

Present discrepancies as a list: what is written, what is actually true, and where that is visible.

Do not rewrite the document wholesale. Edits are surgical, stating what changes and why.

---

## Step 4. The update threshold

**Update the documentation when:**

| Event | Where it goes |
|---|---|
| A module, service or major component appeared or disappeared | ARCHITECTURE |
| A contract changed: API, data format, schema, public interface | ARCHITECTURE + TECHNICAL |
| A dependency was added or removed | TECHNICAL |
| The build, run, test or deploy procedure changed | TECHNICAL + CLAUDE.md |
| An architectural decision with alternatives was taken | ARCHITECTURE |
| The directory layout changed | CLAUDE.md + ARCHITECTURE |
| A code convention or prohibition appeared | CLAUDE.md |

**Leave the documentation alone for:** typos, formatting, renamed local variables, small fixes that do not change behaviour, experiments that did not stick.

**Why this threshold:** documentation edited on every change drowns in diff noise and people stop reading it. Documentation that is never edited starts to lie, which is worse than having none: missing documentation is not believed, lying documentation is. The threshold holds the middle.

---

## Step 5. Filling in without invention

This follows directly from the rule against invented data.

| Situation | What to do |
|---|---|
| Dependency version | Take it from `package.json`, `manifest.json`, `*.csproj`, a lock file. Not from memory |
| Build command | Take it from scripts, the CI config, the README. Do not invent a typical one |
| Purpose of a module | Read the code. If it is unclear, write that the purpose has not been established |
| Section not applicable to the profile | Mark it "not applicable to this project type" and explain in one line |
| No data and nobody to ask | Mark it "not established", leave it empty |

**Forbidden:** filling a section with plausible text so the document looks finished. Documentation with an invented dependency version is more dangerous than none — people believe it.

---

## Step 6. After the edits

1. Show the user what changed and why.
2. For a meaningful change, write to the project's file memory if it is a decision or a stable circumstance that cannot be recovered from the code.
3. Commit only when the user asks. **Without `Co-Authored-By` or any AI-attribution line.**

---

## Language of the documents

`CLAUDE.md` is read by the agent. `docs/ARCHITECTURE.md` and `docs/TECHNICAL.md` are read by people, so their language is the project owner's choice — pick the language the team actually reads and keep it consistent.

In all files, API names, commands, paths, versions and technology names stay as they are — they are not translated.

If the project becomes public or gains other contributors, the language question is revisited — ask the user rather than switching silently.
