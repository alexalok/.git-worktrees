# Worktree Scripts

Small shell helpers for a Git worktree-based workflow:

- `create-worktree`: create a linked worktree for a feature branch, copy the current dirty state into it, optionally copy extra files, optionally run setup commands, then open it in Visual Studio Code
- `delete-worktree`: validate the current linked worktree before removing it
- `codex-workspace`: run `codex` and, when invoked from a linked worktree, also add the main worktree to the workspace

## Requirements

- Git
- Bash
- Python 3
- Visual Studio Code or the `code` CLI for `create-worktree`
- Optional: `rsync` for faster copying of untracked files

## Install

Make the scripts executable and place this directory on your `PATH`, or symlink the individual scripts somewhere already on your `PATH`.

Example:

```bash
chmod +x create-worktree delete-worktree codex-workspace
ln -s "$PWD/create-worktree" ~/bin/create-worktree
ln -s "$PWD/delete-worktree" ~/bin/delete-worktree
ln -s "$PWD/codex-workspace" ~/bin/codex-workspace
```

## Usage

### `create-worktree`

```bash
create-worktree <branch-name>
```

Behavior:

- creates a linked worktree under `~/.git-worktrees/worktrees/<repo_name>/<branch_name>/`
- creates a new local branch when the name is unused
- copies staged, unstaged, and untracked changes from the current worktree only when creating a new branch
- if the name matches an existing local branch or a unique remote-tracking branch, starts detached at the current `HEAD` and then switches to that branch without copying local changes
- optionally applies repo-local setup from `setup-worktree.toml`
- opens the new worktree in Visual Studio Code

Branch names matching `main`, `master`, `staging`, `experimental`, or `release` are rejected.

### `delete-worktree`

```bash
delete-worktree [-y]
```

Behavior:

- refuses to run from the main worktree
- checks that the current linked worktree is clean, including untracked files
- if `HEAD` is detached, checks that it is reachable from a pushed branch
- inspects submodules and tightens removal when they are involved
- prompts before force deletion unless `-y` is provided

### `codex-workspace`

```bash
codex-workspace [codex args...]
```

Behavior:

- when run inside a linked Git worktree, resolves the main worktree and launches:

```bash
codex --add-dir <main-worktree> ...
```

- when run outside a linked worktree, falls back to plain `codex`

## Optional setup-worktree config

If the repo root contains `setup-worktree.toml`, `create-worktree` validates and uses it.

Supported top-level properties:

- `commands`: array of shell commands to run inside the new worktree
- `files`: array of repo-root-relative paths, written with a leading `/`, to copy into the new worktree after the dirty state is copied

Example:

```toml
commands = [
    "npm install",
]

files = [
    "/package.json",
    "/nested/package-lock.json",
]
```

Notes:

- `files` entries must start with `/`
- `files` entries must not contain `.` or `..` path segments
- unsupported top-level keys are ignored with a warning
- `setup-worktree.toml` is repo-local configuration; the tracked example file is `setup-worktree.example.toml`

## Notes

- if a branch name matches multiple remotes, `create-worktree` uses `checkout.defaultRemote` when configured; otherwise you must specify the remote branch explicitly
- if setup commands fail, the created worktree is preserved so it can be inspected manually
- `delete-worktree` can use `git worktree remove -f -f` when validation requires a forced removal path
