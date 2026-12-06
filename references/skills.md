# Skills: install and manage agent skills (`gt skill`)

> `gt skill` is a **preview**: its commands, flags, output and JSON fields may
> change in any release and are not covered by the 2.x compatibility promise.
> Installing a skill is installing instructions an agent will follow — install
> only from repositories you trust, and read the skill before you install it.

`gt skill` installs **agent skills**: directories holding a `SKILL.md` that
coding agents (GitHub Copilot, Claude Code, Cursor, Codex, OpenCode, Gemini CLI,
…) read to learn a task. Like `gh skill`, it reads repositories on Gitea
instances and public repositories on github.com. `gt <cmd> --help` is
authoritative. Global flags are in SKILL.md.

```text
gt skill <command>
  install  list  preview  update
```

A **repository** is `OWNER/REPO`, `HOST/OWNER/REPO`, a URL on a Gitea instance
(read with your account there if `gt` has one, anonymously otherwise), or
`https://github.com/OWNER/REPO`, a public repository read anonymously.

A **skill** is a name, a namespaced name (`author/skill`), or an exact path in
the repository (`skills/author/skill`, or any `…/SKILL.md` path), with an
optional `@VERSION`. Skills are discovered under `skills/<name>/SKILL.md`,
`skills/{project,user}/<name>/SKILL.md`, optionally below a prefix,
`<name>/SKILL.md`, and `plugins/{project,user}/skills/<name>/SKILL.md`; hidden
directories such as `.claude/skills/` and `.agents/skills/` need
`--allow-hidden-dirs`.

## install

`install <repository> [<skill[@version]>]` with `--agent`, `--scope
{project|user}` (default `project`), `--dir`, `--all`, `--pin tag|branch|commit`,
`--from-local`, `--allow-hidden-dirs`, `-f/--force`. Interactively it prompts for
missing arguments; non-interactively, without a skill name or `--all`, it lists
the repository's skills on stdout instead of installing.

Without a version it installs the repository's latest release, else its default
branch; append `@VERSION` or pass `--pin`, which also keeps `gt skill update`
from changing it. `gt` records the source and a digest of the files in the
installed `SKILL.md`.

The agent picks the directory: `--agent` (default `github-copilot` when running
non-interactively), `--scope`, or `--dir` for a custom path. Agents that share a
directory, such as `.agents/skills` at project scope, get one copy. Common
`--agent` values: `github-copilot`, `claude-code`, `cursor`, `codex`, `opencode`,
`gemini-cli`; `gt skill install --help` lists every supported agent.

```bash
gt skill install alice/agent-skills                    # choose interactively
gt skill install alice/agent-skills git-commit         # install one skill
gt skill install alice/agent-skills git-commit@v1.2.0  # a version
gt skill install alice/agent-skills --all --agent claude-code --scope user
gt skill install https://github.com/alice/agent-skills review
gt skill install ./my-skills --from-local
```

## list

`list [--agent A] [--scope {project|user}] [--dir dir]` scans the known agent
directories at both project and user scope (project relative to the Git
repository root, user relative to your home directory) and prints the installed
skills; `--agent`, `--scope` or `--dir` narrow the scan.

**JSON fields:** `agent_hosts, path, pinned, scope, skill_name, source_url,
version`.

```bash
gt skill list --agent github-copilot
gt skill list --scope user
gt skill list --json skill_name,source_url,scope,version,pinned,path
```

## preview

`preview <repository> [<skill[@version]>] [--allow-hidden-dirs]` renders a
skill's `SKILL.md` (and its other files) in the terminal without installing
anything. A file tree prints first; interactively, a picker browses the other
files, and with only a repository it lists the skills to choose from. Append
`@VERSION` to preview a tag, branch or commit.

```bash
gt skill preview alice/agent-skills documentation-writer
gt skill preview alice/agent-skills documentation-writer@v1.2.0
```

## update

`update [<skill>...] [--all] [--dry-run] [--force] [--unpin] [-y|--yes]`
compares the digest of each installed skill's files, recorded in its `SKILL.md`,
with the files at its repository's latest version (latest release, else default
branch). With no arguments it checks every installed skill, else only the named
ones.

- Pinned skills are skipped with a notice; `--unpin` clears the pinned version
  and includes them in the update.
- A repository that cannot be read, or is no longer the one a skill was
  installed from (its name was taken by another repository), is not updated and
  makes the command fail after the other skills were handled.
- Skills without `gt` metadata, such as those installed by hand or by `gh skill`,
  are prompted for their source repository interactively, and skipped with a
  notice with `--all` or non-interactively.
- `--force` re-downloads even when a skill is up to date, overwriting locally
  modified files. `--dry-run` only reports the updates. Interactively it shows
  the updates and asks first; with `--all` or `--yes` it applies them without
  asking, and non-interactively it fails when there are updates to apply.

```bash
gt skill update
gt skill update mcp-cli git-commit
gt skill update --all
gt skill update --dry-run
```
