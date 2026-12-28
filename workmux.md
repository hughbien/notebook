# Workmux

## Getting Started

[workmux](https://workmux.dev/guide/) pairs a Git worktree with a terminal window. A worktree is a
separate checkout of a branch in the same repository. You can leave a test running on one branch,
switch windows to fix a bug on another, then return to the first branch with your edits and shell
intact. The branches can still conflict when you merge them.

Run `workmux add` to start a task, commit in the new window, then run `workmux merge` to finish.
If a pull request already merged online, use `workmux remove` for cleanup. An AI agent is
optional.

### Quick start

You need Git 2.5 or newer and a running terminal multiplexer such as tmux. On macOS with Homebrew,
[install workmux](https://workmux.dev/guide/installation/) and start tmux from a repository on
`main`. Skip the last command if you're already in tmux.

```bash
brew install tmux raine/workmux/workmux
tmux
```

Try the [basic workflow](https://workmux.dev/guide/quick-start/) in a clean practice repository.
Preview the base branch, location and setup commands, then create the worktree.

```bash
workmux add release-notes --dry-run
workmux add release-notes
```

By default, a new branch starts at the current branch. Use `--base main` to start from `main` when
you're on another branch. In a project named `atlas`, the new window opens in
`../atlas__worktrees/release-notes`. In that window's shell, add a file and commit it.

```bash
printf '%s\n' 'Search now accepts quoted phrases.' > search-notes.txt
git add search-notes.txt
git diff --cached
git commit -m "Document phrase search"
workmux merge
```

[workmux merge](https://workmux.dev/reference/commands/merge/) merges into the project's main branch
by default, then closes the window and removes the worktree and local branch. If it stops on
uncommitted edits, check `git status` and commit the changes you intend to keep. Use `--into` for a
different target or `--keep` to inspect the result before cleanup.

### Commands

| Task | Command |
| --- | --- |
| List worktrees | `workmux list` |
| Close the window, keep the checkout | `workmux close release-notes` |
| Reopen the checkout | `workmux open release-notes` |
| Clean up after a merged pull request | `workmux remove release-notes` |

[workmux remove](https://workmux.dev/reference/commands/remove/) skips the merge. Add
`--keep-branch` to preserve the local branch. See the
[CLI reference](https://workmux.dev/reference/commands/) for the full command list.

### Configuration

`workmux init` creates an optional `.workmux.yaml`. The nearest project file takes precedence over
personal project settings and global defaults in `~/.config/workmux/config.yaml`. For a Node project
with a lockfile and test script, try this [configuration](https://workmux.dev/guide/configuration/).

```yaml
files:
  copy: [.env]
post_create:
  - npm ci
pre_merge:
  - npm test
```

A fresh checkout lacks ignored files. Copy `.env` for independent edits or use `files.symlink` for
files that should change everywhere. `post_create` finishes before the window opens, so use a pane
command instead for a long-running server. A failed `pre_merge` check stops the merge. Run
`workmux sync-files` to apply updated file rules to existing worktrees.

## AI Agents

An [agent](https://workmux.dev/guide/agents/) is a coding assistant running in a terminal pane. Give
each independent task its own worktree so the agents can edit and test files at the same time. Two
panes in one worktree share files and can overwrite each other's edits.

### Start two tasks

With Codex installed and signed in, put this layout in `.workmux.yaml`. The `<agent>` pane runs the
configured assistant and receives the prompt. The other pane gives you a shell.

```yaml
agent: codex
panes:
  - command: "<agent>"
    focus: true
  - split: horizontal
```

From the main checkout, run the setup wizard and accept the
[status hooks](https://workmux.dev/guide/status-tracking/) for your agent. Hooks report when the
agent is working, waiting for input or done. Start both jobs with `-b` to stay in the main checkout.

```bash
workmux setup
workmux add parser-tests -b -p "Add tests for quoted phrases in the search parser."
workmux add search-help -b -p "Document quoted search syntax in the CLI help."
workmux status
```

Both agents should appear once their first turns start. If one stays missing, check that Codex hooks
are enabled and the layout launches the agent. Run `workmux last-done` to cycle through waiting and
finished agents, newest first. Review the changes before merging.

### Prompts and delegation

- Use `-P task.md` for a written brief, `-e` to compose one in your editor, or `-A` to let a model
  name the branch. Repeat `-a` with different agent names to compare solutions in separate
  worktrees.
- [Fork a conversation](https://workmux.dev/guide/workflows/) with `--fork` to carry the current
  discussion into a new worktree with Claude Code, Codex or Pi. The original conversation stays
  available.
- For [Claude Code](https://workmux.dev/guide/claude-code/), a symlink to a Git-ignored
  `.claude/settings.local.json` shares granted permissions. Use separate global agent profiles with
  different `CLAUDE_CONFIG_DIR` values to keep work and personal accounts apart.
- Install [skills](https://workmux.dev/guide/skills/) with `workmux setup --skills` on supported
  agents. In Claude Code, `/worktree` delegates a task for you to review. `/coordinator` can also
  monitor, review and merge results in order. `/merge` handles a local commit, rebase and merge.
  `/open-pr` opens a draft description in the browser for you to review and submit.

## Dashboard

The [dashboard](https://workmux.dev/guide/dashboard/) brings agent output and Git changes into one
terminal view. With status hooks installed, open it while an agent has edits in progress.

```bash
workmux dashboard
```

1. In **Agents**, press `/` to filter by name. Select `parser-tests` to preview its output. Press
   `i` to reply directly to the agent and `Esc` to return to navigation.
2. Press `d` for the [diff](https://workmux.dev/guide/dashboard/diff-view/). **WIP** shows
   uncommitted changes to tracked files. If the agent already committed, press `Tab` for **review**,
   which compares the branch's commits with the point where it diverged from main.
3. In WIP, press `a` for [patch mode](https://workmux.dev/guide/dashboard/patch-mode/). A hunk is a
   block of changed lines. Stage the test with `y` and skip an unrelated edit with `n`. Use `s` to
   split a hunk when unchanged lines separate the edits, `u` to undo staging or `o` to send feedback
   with the diff.
4. Check `git diff --cached` in the worktree before committing. In the diff view, `c` sends a commit
   request and `m` sends a merge request. Both send
   [configurable text](https://workmux.dev/guide/dashboard/configuration/) to the selected agent.

Back at the top level, `Tab` switches to **Worktrees**. There `c` closes a window and `r` removes a
worktree. Review every selection, including filtered rows. The `R` cleanup list can include closed
pull requests that never merged.

## Sidebar

The [sidebar](https://workmux.dev/guide/sidebar/) keeps agent status visible while you edit. With
hooks installed, run `workmux sidebar` in tmux to toggle it across sessions. Use
`workmux sidebar --session` to change its visibility in the current session alone.

For a short list that puts agents waiting for input first within each project, add this
[template](https://workmux.dev/guide/sidebar/customization/) to `~/.config/workmux/config.yaml`.

```yaml
sidebar:
  group_by: project
  sort: priority
  layout: compact
  templates:
    compact: "{worktree} {fill} {status_label}"
```

`{fill}` aligns the status on the right. Focus the sidebar, move with `j` and `k`, and press `Enter`
to visit a pane. Use `f` to filter the list to this session. If a job seems to have vanished, expand
stale entries with `s`. **Quiet** means workmux has seen no recent output or status change. Check
the pane before assuming the job finished.

## Sandbox

A [sandbox](https://workmux.dev/guide/sandbox/) limits what the agent can access on your machine by
running it inside a container or virtual machine. **Supported agents run without interactive
approval prompts in the sandbox.** The agent can use its mounted credentials and edit code you later
run on the host. Review changes before running builds or tests locally.

### Try a container

With Docker running and the Codex pane layout above, add this to your global config. It masks the
project's `.env` inside the container. The file exclusion takes effect only in global config.

```yaml
sandbox:
  enabled: true
  container:
    runtime: docker
    excluded_files: [.env]
```

Start a new worktree.

```bash
workmux add search-audit -p "Check the search help for outdated examples."
```

The first launch pulls the agent image. In the new worktree's regular shell, run
`workmux sandbox shell --exec` to inspect the running container if a tool is missing.

- [Containers](https://workmux.dev/guide/sandbox/container/) start fresh each session. By default
  only agent panes run inside, and the network is open. To restrict outbound traffic, set
  `sandbox.network.policy` to `deny` and list the required HTTPS hosts under
  `sandbox.network.allowed_domains` globally. Docker and Podman support file exclusions. Apple
  Container rejects them.
- [Lima](https://workmux.dev/guide/sandbox/lima/) keeps a VM per project and can load tools from
  Devbox or Nix. It allows network access and exposes writable Git settings and hooks, which
  requires explicit acceptance.
- [Shared settings](https://workmux.dev/guide/sandbox/features/) control extra mounts and commands
  forwarded to the host. A forwarded build tool can execute edited project files on your machine.
  Merges requested from inside the sandbox skip host hooks, so run any required checks separately.

The guide's [comparison with Claude Code](https://workmux.dev/guide/sandbox/alternatives/) covers
version 2.1.39 on macOS. In that test, Claude's native sandbox restricted Bash commands while
workmux ran the entire agent in the guest.

## Remote servers

An experimental [remote workspace](https://workmux.dev/guide/remote/) runs the checkout and agent on
a Linux server. Your local tmux window connects over SSH, so work continues while your laptop
sleeps. The starting commit can be local and unpushed. You bring changes back to your computer to
push them.

### Start a remote job

Use tmux in window mode locally. The [server](https://workmux.dev/guide/remote/setup/) needs Linux
on x86-64 or ARM64, Git, tmux 3.3+, SSH access without prompts and systemd linger for the SSH user.
Linger keeps the user's services running after logout. For this example, use a trusted server with
Docker available without `sudo` and access to the image registry. Verify that `ssh buildbox` works,
then add this to `~/.config/workmux/config.yaml`.

```yaml
remotes:
  builder:
    host: buildbox
    isolation: container
```

Run these commands from the same local project. Check the prerequisites with `doctor`, then
[sign in](https://workmux.dev/guide/remote/logins/) to Codex on the server. Workspaces under that
SSH account share the login.

```bash
workmux remote setup builder
workmux remote doctor builder
workmux remote login builder codex
workmux add search-bench --remote builder -a codex -p "Benchmark the search parser."
```

Look for `search-bench@builder`. By default, only the Git checkout travels to the server. Use
`remote_files` to select extra files separately from local `files` rules.
[Close the local window](https://workmux.dev/guide/remote/usage/) with `workmux close search-bench`
and reconnect with `workmux open search-bench`. A server reboot stops the agent but preserves its
checkout.

### Bring the work home

Choose one of these [local commands](https://workmux.dev/guide/remote/git/) after review.

| Goal | Command | Effect |
| --- | --- | --- |
| Integrate finished commits | `workmux merge search-bench` | Merges locally and removes the remote workspace by default |
| Continue editing locally | `workmux remote pull search-bench` | Stops the agent and moves the checkout, including unfinished edits |

Commit outstanding changes before merging. Unstaged or untracked files normally block the merge.
Neither operation brings back ignored files, submodule contents or conversation history. Resolve
merge conflicts locally and rebase conflicts on the server. For
[cleanup](https://workmux.dev/guide/remote/troubleshooting/), preview leftovers with
`workmux remote gc builder --dry-run`. Give each client computer a separate server `path` so cleanup
can tell which workspaces belong to it.

## Alternative backends

A backend is the terminal program workmux controls to create and switch windows. workmux detects it
from environment variables. All four alternatives below are experimental.

| Backend | Setup and limits |
| --- | --- |
| [kitty](https://workmux.dev/guide/kitty/) | Enable remote control and a Unix socket. Use the `splits` layout for percentage sizing. Each OS window has its own tabs. |
| [WezTerm](https://workmux.dev/guide/wezterm/) | Connect to the Unix multiplexer at startup. Open tabs in `CurrentPaneDomain` so they share a socket. Check agent status in the dashboard. |
| [Zellij](https://workmux.dev/guide/zellij/) | Use version 0.44.1+ in window mode. Splits are equal or stacked. The sidebar works, but dashboard previews are unavailable. |
| [Rex](https://workmux.dev/guide/rex/) | Run inside Rex with `rex` on your path. Enable Remote Control for switching sessions. Otherwise workmux prints the session name. |

For example, from a repository inside Zellij on macOS or Linux, create a tab without changing the
Zellij configuration.

```bash
workmux add search-index --mode window
```

The new checkout opens in the current session. If workmux detects the wrong backend, set
`WORKMUX_BACKEND=zellij` in that shell.

## Guides

Parallel checkouts can still compete for ports, dependency directories and build locks. Decide which
resources each task needs to own and which ones it can share.

### Session mode

In tmux or Rex, run `workmux add indexer --session` to give one task its own group of windows.
workmux remembers [session mode](https://workmux.dev/guide/session-mode/) for that checkout. For a
repeatable layout with separate editor and test windows, set `mode: session` and define `windows`.
Each window can have its own `panes` list. Remove the top-level `panes` key to avoid a configuration
error.

### direnv and monorepos

If you use [direnv](https://workmux.dev/guide/direnv/), symlink the project's `.envrc` into new
checkouts. Review it before running `direnv allow`. Keep service ports in a separate `.env.local`
per worktree and load it after `.env` so two copies of a server can listen on different ports.

In a [monorepo](https://workmux.dev/guide/monorepos/), a nested config replaces the root config. For
a repository with `api/.workmux.yaml` and `api/.env`, put this in the nested config.

```yaml
files:
  copy: [.env]
post_create:
  - pwd
```

Run the following from the repository root.

```bash
cd api
workmux add query-limits
```

The hook prints the new checkout's `api` directory. The window opens there and the copy comes from
`api/.env`. If the root setup didn't run, move reusable settings to the global config and include
`"<global>"` in the relevant hook or file list.

### Jujutsu (jj)

To use [Jujutsu](https://workmux.dev/guide/jj/) with workmux, install jj 0.46 or newer. Git and
jj must share a checkout (a colocated repository). Start with an initial commit and a `main`
bookmark. Run `workmux add tokenizer --base main` to create a workspace with a bookmark for the
branch. jj snapshots new files automatically, so ignore private files before copying them. After
editing, run the following in the workspace.

```bash
jj status
jj describe -m "Keep quoted phrases together"
workmux merge
```

A changed working copy without a description blocks a normal merge. Resolve any conflicts in jj and
retry. The merge targets the saved local base bookmark when available.

### Git worktree caveats

- [Install dependencies per checkout](https://workmux.dev/guide/git-worktree-caveats/) if versions
  may differ. A shared `node_modules` symlink lets an install on one branch change another branch's
  dependencies.
- Give each Rust checkout its own `target/` so builds can run concurrently without waiting for the
  same Cargo lock. Use `sccache` to reuse compiled dependencies.
- If Git reports a symlink you meant to ignore, check the trailing slash. `tests/venv/` matches
  directories only. `tests/venv` also matches the link.

### Nix

With [Nix flakes](https://workmux.dev/guide/nix/) enabled, try
`nix run github:raine/workmux -- --help` before installing. The flake provides a package for Home
Manager or NixOS and includes Bash, Zsh and Fish completions. Skip manual completion setup when
using it.
