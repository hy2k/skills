# Skills layout

Where the agent skills in this repo come from, and which copy is authoritative when you want to change one.

## Which posture is this repo

Two postures: the tree is generated from a manifest, or it is the source itself. A generated tree is owned by `agentpm` (`agentpm.toml` + `agentpm.lock`) or by APM (`apm.yml` + `apm.lock.yaml`). Fill in the row that matches, and delete the other section.

| | Generated | Hand-authored |
| --- | --- | --- |
| Source of truth | dependency skills: the pinned package; repo-owned skills: the manifest's `local` dirs under the target (agentpm) or `.apm/skills/<name>/` (APM) | `.agents/skills/<name>/` |
| `.agents/skills/` | deployed output; a dependency skill is never edited here | the source |
| After editing a repo-owned skill | agentpm: edit its `local` dir in place; APM: edit `.apm/skills/<name>/`, then `apm install` | nothing to run |
| Versions | `agentpm.toml` + `agentpm.lock`, or `apm.yml` + `apm.lock.yaml` | git |
| Adding a skill | agentpm: create the dir under the target and list it in `local`; APM: create it under `.apm/skills/`, then install | create the dir under `.agents/skills/` |
| Drift | `agentpm check` or `apm audit`; `git diff --exit-code .agents` after install | none — git is the record |

This repo is: `<generated with agentpm | generated with APM | hand-authored>`.

## If generated

- **Never hand-edit a dependency skill in `.agents/skills/`.** The next install overwrites the edit, and a committed edit reads as drift.
- **Edit repo-owned skills where the manifest says they live.** agentpm `local` dirs are checked-in source inside the generated tree: edit them in place, and the tool never rewrites or prunes them. Under APM, edit `.apm/skills/<name>/` and run `apm install`.
- **A skill from another package has no local home.** Change the pin, or fork the package; do not patch the deployed copy.
- **Commit the manifest and its lockfile always** (`agentpm.toml` + `agentpm.lock`, or `apm.yml` + `apm.lock.yaml`), plus `.agents/skills/` when the repo wants a clone to need no install. `apm_modules/` is gitignored and rebuilt.
- **Verify with the owning tool.** `agentpm check` reports drift, orphans, dangling `skill://` references, frontmatter, and MCP approval; `apm audit` reports content drift and hidden characters. After an install, `git diff --exit-code .agents` must be clean.
- **Pin a tag.** Use a commit when the upstream has none, and a `path` for a skill inside a monorepo. Never pin a branch: the lockfile records a commit, and a branch silently changes what that commit was supposed to be.

## If hand-authored

- **`.agents/skills/` is the source.** Edit it directly; that directory is what the harness loads, so there is no second copy to keep in step.
- **There is no install step and no lockfile.** What is committed is what runs.
- **A skill taken from elsewhere is a fork.** Record where it came from and keep its licence, in the skill or in the repo's third-party notices. An unattributed copy is the failure mode this line exists to prevent.
- **One directory per skill, and the directory name is the identity** — it must match `name:` in the frontmatter.
- **Do not introduce a manifest later without migrating.** Two copies of one skill is worse than either posture alone: edits land in the copy nothing reads.
