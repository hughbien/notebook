# Claude Code Docs

By Anthropic

## Getting started

[Claude Code](https://code.claude.com/docs/en/overview) is a coding assistant that can inspect a
project, change files and run programs. Start with one change you can check. Give Claude a symptom,
a way to reproduce it and a boundary on what it may change. Then inspect the result in the same
environment where the problem occurred.

This guide groups the 238 pages in the
[English documentation](https://code.claude.com/docs/llms.txt) into the eight main sections listed
on December 26, 2026. The links lead to the full option tables, release history and troubleshooting
steps. The examples use a small Python program that loses the leading zeros in customer IDs. Start
here for the exercise, or jump to the decision you need.

| If you want to... | Read |
| --- | --- |
| Delegate work or connect a tool | [Build with Claude Code](#build-with-claude-code) |
| Reuse a workflow across repositories | [Plugins](#plugins) |
| Roll out Claude Code to a team | [Administration](#administration) |
| Control access, execution and model choice | [Configuration](#configuration) |
| Look up a command or automate a check | [Reference](#reference) |
| Embed an agent in an application | [Agent SDK](#agent-sdk) |
| Identify the terms that apply to your account | [Resources](#resources) |

### Install and verify the CLI

The command-line interface (CLI) works with a paid Claude plan, a funded Console account or a
supported provider. For the [terminal quickstart](https://code.claude.com/docs/en/quickstart),
choose one installation method. The native installer runs a downloaded script and updates
automatically. On macOS, Linux or Windows Subsystem for Linux (WSL), run the following in a shell.

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

For native Windows, use PowerShell.

```powershell
irm https://claude.ai/install.ps1 | iex
```

If you prefer a package manager, update through that same manager.

| Environment | Install | Update |
| --- | --- | --- |
| Homebrew | `brew install --cask claude-code` | `brew upgrade claude-code` |
| WinGet | `winget install Anthropic.ClaudeCode` | `winget upgrade Anthropic.ClaudeCode` |

Open a fresh terminal and run `claude --version`. If the shell cannot find it, check the install
directory on `PATH` before reinstalling. Compare the number with the
[changelog](https://code.claude.com/docs/en/changelog) when a command is missing. Homebrew's
standard cask follows the stable channel, so a recently announced feature may arrive later.

### Core concepts

A model decides what information it needs. A **tool** performs an operation such as reading a file
or running a test. Claude Code feeds the result back to the model. This
[loop](https://code.claude.com/docs/en/how-claude-code-works) explains why a failing test is useful.
It gives the next decision a concrete input.

```mermaid
flowchart LR
    A[Goal and context] --> B{Enough evidence?}
    B -->|No| C[Request a tool]
    C --> D{Permitted?}
    D -->|Yes| E[Run it and read the result]
    D -->|No| F[Revise the approach or ask]
    E --> B
    F --> B
    B -->|Yes| G[Report result and checks]
```

A denied test leaves the result unverified. Check which commands actually ran before accepting a
claim that a fix works.

Choose an [extension](https://code.claude.com/docs/en/features-overview) by what needs to happen.
Put a lasting convention in `CLAUDE.md`, a reusable procedure in a skill and an automatic check in a
hook. A subagent can investigate a separate question. A Model Context Protocol (MCP) server connects
an external system. A plugin can distribute several of these together. The
[directory guide](https://code.claude.com/docs/en/claude-directory) distinguishes shared `.claude/`
files in a checkout from your personal `~/.claude/` files.

The [context window](https://code.claude.com/docs/en/context-window) is the finite amount of
material the model can consider at once. Instructions and tool descriptions take space before your
first question. File reads, output and replies add more. Use `/context` to see what fills it. Ask
for a small excerpt of a large log or send a subagent to return a diagnosis.

[Prompt caching](https://code.claude.com/docs/en/prompt-caching) reuses the identical beginning of a
previous request. Appending a new question usually preserves that work. Switching models can force a
fresh read. A cache hit saves processing but still consumes context space. Use `/usage` to check the
main conversation's cache performance. Use `/compact` at a task boundary to summarize earlier turns,
preserving the test command and unresolved questions in your request.

### Use Claude Code

#### Reproduce a bug and check the fix

With Git and Python 3 installed, run the following in a POSIX shell. Start in a folder where
`id-demo` does not already exist. Stop if directory creation fails. The first test
**intentionally fails**.

```bash
mkdir id-demo && cd id-demo
git init -q
cat > rows.py <<'PY'
import csv

def customer_ids(lines):
    return [str(int(row["id"])) for row in csv.DictReader(lines)]
PY
cat > test_rows.py <<'PY'
import unittest
from rows import customer_ids

class CustomerTest(unittest.TestCase):
    def test_leading_zeros(self):
        self.assertEqual(customer_ids(["id", "007"]), ["007"])
PY
python3 -m unittest -v
```

The failure shows `['7']` instead of `['007']`. Stage the starting files so you can see the
subsequent changes with `git diff`. Start in plan mode to inspect the problem before allowing edits.

```bash
git add rows.py test_rows.py
claude --permission-mode plan
```

Sign in if prompted and review the directory trust prompt. An approved `ANTHROPIC_API_KEY` can route
usage to API billing. Check `/status` if the account is unexpected. Give the session this task.

```text
Read rows.py and test_rows.py. Customer IDs are opaque text, including leading zeros.
Explain where "007" becomes "7" and propose the smallest fix. Wait for review.
```

Look for the conversion to `int`. After reviewing the plan, choose an editing mode and send the
follow-up.

```text
Change only rows.py. Keep the original ID field. Run python3 -m unittest -v
and show the diff. Leave the test, staging area and Git history alone.
```

Run `python3 -m unittest -v` and `git diff` yourself. Expect one passing test and a return
expression equivalent to `[row["id"] for row in csv.DictReader(lines)]`. Padding every ID to three
digits would also pass. Check the distinction with the following command.

```bash
python3 -c 'from rows import customer_ids; print(customer_ids(["id", "7", "A2"]))'
```

Expect `['7', 'A2']`. A conversion error or `'007'` here reveals a fix tailored to the first test.
Add this case to the suite before asking for a commit. This is the point of the
[workflow recipes](https://code.claude.com/docs/en/common-workflows) and
[prompt examples](https://code.claude.com/docs/en/prompt-library). Supply the business rule the
repository cannot reveal, then [give Claude a check](https://code.claude.com/docs/en/best-practices)
that distinguishes plausible implementations.

For a larger change, attach the failing log, point to a similar implementation with `@` and spell
out the measure of success. "Cut the import time for the 10,000-row fixture in half on this machine
and show both timings" gives Claude a stopping point. Ask for a plan first when several designs
would meet the target. For a one-line fix, a failing test and the intended behavior often suffice.

#### Decide what should survive the session

- **Team instructions.** Put the rule "Keep imported IDs as text. Run `python3 -m unittest -v` after
  importer changes." in `CLAUDE.md`. Keep path-specific instructions in `.claude/rules/`. With only
  `AGENTS.md`, supported sessions on 2.1.277 or later can load it directly. A `CLAUDE.md` or
  `CLAUDE.local.md` in the working directory or above changes that default. Import `@AGENTS.md`
  explicitly when both sets should apply.
- **Learned notes.** Claude can record discoveries in auto memory. The startup portion of
  `MEMORY.md` is limited to the first 200 lines or 25 KB, whichever comes first. Use
  [`/memory`](https://code.claude.com/docs/en/memory) to inspect the files Claude reads. A note can
  guide judgment. Enforce a requirement that must always hold with a test or permission rule.
- **Conversation history.** Name the [session](https://code.claude.com/docs/en/sessions) with
  `/rename id-import`. From the same directory, `claude --continue` reopens the latest eligible
  conversation and `claude --resume id-import` selects this one. `/branch try-padding` copies the
  conversation while sharing the working files. Use a Git worktree for an independent checkout. Use
  `/clear` for unrelated work. To preserve a readable record, use `/export` and check the transcript
  for private content.

### Platforms and integrations

When [choosing a platform](https://code.claude.com/docs/en/platforms), first decide where tools
should run. That determines which uncommitted files, credentials, network routes and dependencies
Claude can reach.

| Use case | Start here | What to check |
| --- | --- | --- |
| Keep using your own checkout from a phone | Run [`/rc`](https://code.claude.com/docs/en/remote-control) in a local session and open its link | Keep the machine awake and session running. Use an eligible Claude login. Team and Enterprise owners must enable it. API keys alone cannot connect. |
| Let a task continue with your laptop shut | Connect a GitHub repository at `claude.ai/code` and start a [cloud task](https://code.claude.com/docs/en/web-quickstart) | Check the branch, setup script and test output before opening a pull request. |
| Coordinate several changes | Create a [Project](https://code.claude.com/docs/en/claude-projects) with repositories and standing instructions | The coordinator can delegate work to parallel cloud sessions. Keep overlapping edits separate. |
| Review interactively | Open a folder in the [Desktop Code tab](https://code.claude.com/docs/en/desktop-quickstart) | Inspect the [visual diff](https://code.claude.com/docs/en/desktop), preview the app and select where each session runs. |

#### Claude Code in the cloud

With cloud access and a connected repository, `claude --cloud "Find missing importer tests"` starts
a new session. [`claude --teleport`](https://code.claude.com/docs/en/claude-code-on-the-web) brings
a cloud session into the terminal. Check the local Git state before handoff. An existing terminal
conversation stays local when you use `/rc`.

Before [sharing a session](https://code.claude.com/docs/en/share-sessions), read the tool results. A
transcript can include tokens, private code and connector data that the recipient could never
retrieve directly. For recurring checks, define a
[cloud scheduled task](https://code.claude.com/docs/en/routines) with the repository, environment,
prompt and a schedule, API trigger or GitHub event. Test it once with a reporting-only prompt before
granting write access.

#### Claude Code on desktop

In a [Desktop SSH session](https://code.claude.com/docs/en/desktop-ssh), commands run on the remote
host. Verify the remote working directory, runtime and credentials there. If a terminal login works
but Desktop fails, compare the
[SSH error](https://code.claude.com/docs/en/desktop-ssh-troubleshooting) and noninteractive shell
environment. Administrators can [restrict hosts](https://code.claude.com/docs/en/desktop-ssh-admin)
on client devices and enforce hooks on the machine running the work.

The [Linux beta](https://code.claude.com/docs/en/desktop-linux) uses apt on supported Ubuntu or
Debian systems. On Windows, select a
[WSL 2 distribution](https://code.claude.com/docs/en/desktop-wsl) to use its Linux Git and tools.
[Desktop schedules](https://code.claude.com/docs/en/desktop-scheduled-tasks) require an awake
computer with the app running. Check run history after sleep. On macOS, install Xcode and a
simulator runtime to [test an iOS build](https://code.claude.com/docs/en/desktop-ios-simulator) in
the simulator pane.

The [mobile app](https://code.claude.com/docs/en/mobile) controls cloud or Remote Control sessions.
For web testing, connect Claude in Chrome and launch
[`claude --chrome`](https://code.claude.com/docs/en/chrome). Ask it to import a sample CSV in a test
account and confirm the rendered ID. Chrome shares your signed-in state. Broader
[computer use](https://code.claude.com/docs/en/computer-use) in the interactive CLI requires macOS
14 or later, system permissions and approval for the apps involved.

#### Visual Studio Code

Install the [Claude Code extension](https://code.claude.com/docs/en/vs-code), open the project,
select the relevant lines and
[attach a file with `@`](https://code.claude.com/docs/en/vs-code-guide) to focus the question.
Review edits in the diff. Check
[extension settings and shortcuts](https://code.claude.com/docs/en/vs-code-settings) when the editor
behaves differently from the CLI. Update the extension and run `Developer: Reload Window` to
[diagnose a missing panel](https://code.claude.com/docs/en/vs-code-troubleshooting).

The [JetBrains plugin](https://code.claude.com/docs/en/jetbrains) uses a separately installed CLI.
Restart the IDE and use `/ide` to connect if necessary. In Slack,
[Claude Tag](https://code.claude.com/docs/en/claude-tag) uses the team's configured identity. Check
what that identity can access before assigning a channel task.

### Code review and pull requests

A pull request (PR) proposes a branch for review and merging. Separate three decisions when setting
up [Claude Ship](https://code.claude.com/docs/en/claude-ship) for GitHub. Who finds problems, who
can push fixes and who can authorize the merge?

#### Code Review

An organization owner or Claude Ship administrator
[enables repositories](https://code.claude.com/docs/en/code-review-setup) and chooses when
[managed reviews](https://code.claude.com/docs/en/code-review) run. Commit project-wide conventions
in `CLAUDE.md` and [review-specific checks](https://code.claude.com/docs/en/code-review-customize)
in `REVIEW.md`. A useful rule for the exercise is "For every importer change, check that both 7 and
007 round-trip unchanged."

On an enabled PR, post [`@claude review`](https://code.claude.com/docs/en/code-review-pull-requests)
as a top-level comment. Read the check summary and inspect each finding against the diff. A skipped
check can reuse earlier counts. Check the
[run title](https://code.claude.com/docs/en/code-review-troubleshooting) before treating silence as
success. Start with on-demand reviews to measure
[spend](https://code.claude.com/docs/en/code-review-costs) before reviewing every push.

#### PR Steward

[PR Steward](https://code.claude.com/docs/en/pr-steward) can change the branch to address feedback,
failures and conflicts. [Enable it](https://code.claude.com/docs/en/pr-steward-setup) on a pilot
repository with required human reviews. Inspect the app's commits. To stop it on one PR, post
[`@claude stop`](https://code.claude.com/docs/en/pr-steward-pull-requests) as the entire comment.
Keep merge requirements in [branch protection](https://code.claude.com/docs/en/pr-steward-security).
When no fix arrives, look for
[Steward's explanation](https://code.claude.com/docs/en/pr-steward-troubleshooting) and check
whether the PR qualified.

#### Claude Approvals

[Approvals](https://code.claude.com/docs/en/approvals) evaluates who must review the change. Commit
[`.claude/approvals.yml`](https://code.claude.com/docs/en/approvals-policy) on the default branch,
start in [observe mode](https://code.claude.com/docs/en/approvals-setup) and compare the decisions
with your team's expectations. A [classifier](https://code.claude.com/docs/en/approvals-classifiers)
answers a question about the change for a policy rule. Test uncertain results before relying on it.
To block merges, enforce the policy and require its check in
[GitHub rules](https://code.claude.com/docs/en/approvals-github-rules). If the
[check passes](https://code.claude.com/docs/en/approvals-pull-requests) and GitHub still blocks
merging,
[inspect the remaining requirements](https://code.claude.com/docs/en/approvals-troubleshooting),
including code owners.

For example, this policy previews a requirement for a reviewer other than the author. Using a simple
numeric count can let an eligible author fill a seat.

```yaml
version: 1
mode: observe
rules:
  - purpose: "Have another developer review each change"
    paths: ["**"]
    verdict:
      claude: comments
      seats:
        - count: 1
          from: ["humans", "!pr/authors"]
```

Try it on a test PR before and after another eligible developer approves. Compare the reported need
for a reviewer. Observe mode previews the result while you check for misclassified changes.

#### /ship and /steward

Run `git status --short` first. [`/ship`](https://code.claude.com/docs/en/ship-command) can commit
new files, push work, open a PR, review it and watch for changes. Use `/steward` to watch an
existing PR without the initial review. Only watch branches whose contributors you trust, since
their changes may run locally. If the
[watch never starts](https://code.claude.com/docs/en/ship-command-troubleshooting), check the mode,
host authentication and versions. For GitHub, use Claude Code 2.1.333+, Git 2.38+ and GitHub CLI
2.63+ with `gh auth login`. In public repositories, commit the intended changes yourself on a
feature branch first. Leave the final merge to the designated reviewer.

#### On-demand reviews

For a local check, run [`/code-review`](https://code.claude.com/docs/en/code-review-local) on a
feature branch. By default it considers branch changes and uncommitted changes to tracked files.
Adding `--fix` requests local edits. Adding `--comment` publishes feedback on a supported host. Use
[`/eval-builder`](https://code.claude.com/docs/en/eval-builder) to replay known past defects and
improve review rules. [`/code-review ultra`](https://code.claude.com/docs/en/ultrareview) can send a
deeper review to the cloud, with separate access and cost considerations.

#### Security scans

The [security guidance plugin](https://code.claude.com/docs/en/security-guidance) checks edits
during development. [Claude Security](https://code.claude.com/docs/en/claude-security) supports
broader defensive reviews and triage.

#### Run Claude in your own CI

In continuous integration (CI), the runner supplies the checkout, credentials and tools. For
[GitHub Actions](https://code.claude.com/docs/en/github-actions), install the GitHub App, configure
a workflow and authorize only the events and repository permissions it needs. Use a test PR to
verify a mention starts the job. For
[cloud provider authentication](https://code.claude.com/docs/en/github-actions-cloud-providers),
configure the provider to trust that workflow's OpenID Connect identity. Check the job log for
authentication errors before changing the prompt.
[GitLab CI/CD](https://code.claude.com/docs/en/gitlab-ci-cd) uses its own runner and variables.
[GitHub Enterprise Server](https://code.claude.com/docs/en/github-enterprise-server) needs an
administrator to connect the self-hosted instance.

## Build with Claude Code

A session combines a conversation with tools and a working directory. You can extend it in several
ways. Delegate a question that would fill the conversation with details, teach a procedure you
expect to repeat, or arrange for an action to run when a specific event occurs. The choice
determines who starts the work and what information comes back.

### Agents and parallel work

Start by deciding [who coordinates the work](https://code.claude.com/docs/en/agents). Each
additional agent makes model calls, and concurrent writers can undo each other's edits.

| Situation | Mechanism | How to use it |
| --- | --- | --- |
| One focused investigation | [Subagent](https://code.claude.com/docs/en/sub-agents) | Ask Explore to trace callers and return file names and evidence. It has its own context. Pass along any essential convention. |
| Independent jobs you will supervise | [Agent view](https://code.claude.com/docs/en/agent-view) | Start `claude --bg "List missing CSV edge cases"`, open `claude agents` and attach to a blocked job with `claude attach <id>`. |
| Workers need to debate findings | [Agent teams](https://code.claude.com/docs/en/agent-teams) | Set `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` before starting, request a team and give each worker a distinct responsibility. Check for unfinished tasks before shutdown. |
| Two existing sessions need one fact | [Cross-session messaging](https://code.claude.com/docs/en/cross-session-messaging) | Check `/list-agents` and ask the sender to relay the contract to the named session. Confirm receipt before editing. |
| Many similar checks must be combined | [Dynamic workflow](https://code.claude.com/docs/en/workflows) | Ask for a workflow that audits each package and deduplicates findings. Inspect the proposed JavaScript orchestration and follow it with `/workflows`. |

To give a reviewer a fixed job, create `.claude/agents/id-reviewer.md` in a trusted project. The
header describes when to delegate and limits the tools available to the reviewer.

```markdown
---
name: id-reviewer
description: Review a named Python importer for changes to identifier text.
tools: Read
---

Read the file named in the task. Trace one identifier from input to output.
Report any conversion that changes its spelling, the line and a counterexample.
```

Start a fresh session in the directory with `rows.py`. Ask "Use id-reviewer on rows.py. IDs are
text. Compare 007 with 7." The original implementation collapses the two IDs. The corrected version
preserves both. If the reviewer guesses, verify the file path and check `/agents`. With only `Read`,
it needs the filename.

For simultaneous edits, use a [Git worktree](https://code.claude.com/docs/en/worktrees), a separate
checkout with a branch and shared repository history. In a repository with a committed base, run
`claude --worktree id-tests`. New worktrees normally start from the remote default branch. Set
`worktree.baseRef` to `"head"` to use your current commit. Neither choice carries over ordinary
uncommitted edits. Verify the base, install dependencies, test and keep any needed commits before
removing the worktree.

### MCP

The Model Context Protocol lets a server advertise tools and data to Claude. A remote HTTP server
runs elsewhere. A standard input/output (stdio) server is a program Claude Code starts locally.
Verify its source before running it with your account's privileges.

Try the public [documentation server](https://code.claude.com/docs/en/mcp-quickstart) from a shell
in your project.

```bash
claude mcp add --transport http cc-manual https://code.claude.com/docs/mcp
claude mcp list
claude
```

Look for a connected server in `/mcp`. Ask "Use cc-manual to look up how I choose the base commit
for a worktree. Link the answer." Check that a server call appears and the answer mentions
`worktree.baseRef`. If the server is absent, check the project and scope. A different service may
require authorization through `/mcp`. Exit the session and run `claude mcp remove cc-manual` to undo
this registration.

| [Scope](https://code.claude.com/docs/en/mcp) | Who uses it | Where the entry lives |
| --- | --- | --- |
| `local`, the default | You in this project | Project entry in `~/.claude.json` |
| `project` | Collaborators who approve it | Repository `.mcp.json` |
| `user` | You across projects | Top-level `mcpServers` in `~/.claude.json` |

For duplicate names, local takes precedence over project, then user. A higher-priority definition
replaces the entire entry. Organization controls can restrict all three. Keep credentials outside
committed files and inspect the account behind any tool that can write.

### Skills

A [skill](https://code.claude.com/docs/en/skills) is a procedure stored in a directory with a
`SKILL.md` file. Project skills live under `.claude/skills/`. Personal ones go under
`~/.claude/skills/`. Put this file in `.claude/skills/check-ids/SKILL.md`.

```markdown
---
description: Check whether a Python CSV importer preserves customer IDs.
disable-model-invocation: true
---

Read $ARGUMENTS. Compare the results for 007, 7 and A2.
Run python3 -m unittest -v and report any uncovered behavior. Leave files unchanged.
```

Invoke `/check-ids rows.py`. The argument replaces `$ARGUMENTS`. Expect a distinction between what
the code appears to do and what the suite actually checks. If the procedure never starts on its own,
the header explains why. Remove `disable-model-invocation` to let Claude pick the skill by its
description. A request to leave files unchanged is guidance. Restrict tools separately when that
boundary matters.

### Artifacts

An [artifact](https://code.claude.com/docs/en/artifacts) is an interactive page published from an
eligible signed-in session to a private Claude URL. Ask for a table comparing the sample IDs before
and after conversion. Check the displayed values, then use `/artifacts` to reopen it or request an
update. Review the data and sharing audience before distributing a link. Keep the executable test in
the repository so a future change can be checked automatically.

### Automation

Choose the trigger that matches the problem.

- **An operation occurs.** A [hook](https://code.claude.com/docs/en/hooks-guide) runs a configured
  handler at a lifecycle event. Use `PreToolUse` to reject a proposed operation or `PostToolUse` to
  inspect the result. The [hook example](#hooks) shows how a denial reaches Claude.
- **An outside message arrives.** A [channel](https://code.claude.com/docs/en/channels) is an MCP
  server that delivers events to a running session. Install the approved integration, pair a sender,
  limit the allowed identities and launch with `--channels`. Treat messages as external input. This
  preview depends on provider and organizational access.
- **Time passes.** In an open session,
  [`/loop 5m check the CI result for this branch`](https://code.claude.com/docs/en/scheduled-tasks)
  schedules checks. Ask Claude to cancel the loop when done. Interrupting one turn leaves the
  schedule intact. Checks run while the session is running and idle. Recurring loops created on
  2.1.330 or later expire after 30 days. Use cloud scheduling for independent runs.
- **A result remains unfinished.** The [`/goal` command](https://code.claude.com/docs/en/goal) takes
  a condition. For example, `/goal All importer tests pass without changing expected IDs` asks a
  model to evaluate progress after each turn. Inspect the evidence because that judgment can be
  wrong. Use `/goal clear` to stop.
- **A script requests one answer.** [`claude -p`](https://code.claude.com/docs/en/headless) runs
  noninteractively. It can load project hooks without a trust prompt. See the
  [script example](#return-a-result-a-script-can-check) for `--bare`, exit status and result
  validation. A [`claude-cli://` link](https://code.claude.com/docs/en/deep-links) opens a prefilled
  interactive prompt that waits for a person to submit it.

### Guides

In a [large repository](https://code.claude.com/docs/en/large-codebases), start in the package that
owns the failure. Put shared conventions near the root and package test commands in a nested
`CLAUDE.md`. Claude loads instructions along the starting path, then discovers deeper instructions
as it works. If a shared schema lives outside the starting directory, add the specific directory
with `--add-dir ../shared`. Verify the actual test target before requesting changes across packages.

### Troubleshooting

1. If the shell cannot start Claude, check `claude --version`, `PATH` and the
   [installation and login diagnostics](https://code.claude.com/docs/en/troubleshoot-install).
   Multiple installations can leave an older executable first.
2. For [runtime problems](https://code.claude.com/docs/en/troubleshooting), reproduce once in a
   fresh conversation and note the version, directory and smallest failing prompt. Large search
   trees and long tool output can make a session appear stalled.
3. For [missing configuration](https://code.claude.com/docs/en/debug-your-config), inspect
   `/status`, `/context`, `/skills`, `/hooks`, `/mcp` and `/permissions`. Run `/doctor` to find
   invalid files. Check what loaded before rewriting a rule.
4. Match the exact message in the [error reference](https://code.claude.com/docs/en/errors). A usage
   limit, expired login and unavailable service call for different fixes. Check what already
   succeeded before retrying an operation with side effects.

## Plugins

A [plugin](https://code.claude.com/docs/en/plugins/overview) bundles extensions so people can
install, update and disable them together. A marketplace is a catalog that says where to fetch those
bundles. Start with a project skill while a procedure is changing. Package it once another
repository needs the same behavior.

### Use plugins

Open `/plugin` to inspect the source, included components and
[installation scope](https://code.claude.com/docs/en/plugins/install). User scope applies across
projects, project scope shares the choice with collaborators and local scope keeps it personal to
one project. Check
[the catalog's identity](https://code.claude.com/docs/en/plugins/anthropic-marketplaces) and
[review executable code](https://code.claude.com/docs/en/plugins/security), including hooks,
scripts, servers and dependencies. These can run with your privileges.

For example, install the Pyright language server and make sure `pyright-langserver` is on your path.
In Claude Code, run `/plugin install pyright-lsp@claude-plugins-official` and reload with
`/reload-plugins`. Open a Python file and ask Claude to find a definition. If
[code intelligence](https://code.claude.com/docs/en/plugins/code-intelligence) is unavailable, check
the server executable from the same environment that starts Claude.

### Create plugins

From a trusted repository containing `rows.py`, make a standalone plugin with one manual review
command. The [manifest](https://code.claude.com/docs/en/plugins/create) identifies the bundle. Keep
[component directories](https://code.claude.com/docs/en/plugins/components) beside `.claude-plugin/`
so discovery finds them.

```bash
mkdir -p csv-kit/.claude-plugin csv-kit/skills/roundtrip
cat > csv-kit/.claude-plugin/plugin.json <<'JSON'
{
  "name": "csv-kit",
  "description": "Review importers for ID conversion errors",
  "author": {"name": "Data team"},
  "version": "0.1.0"
}
JSON
cat > csv-kit/skills/roundtrip/SKILL.md <<'MD'
---
description: Check whether a CSV parser preserves the exact input ID.
disable-model-invocation: true
---

Read $ARGUMENTS. Trace 007, 7 and A2. Give the expected and actual ID
for each, citing the expression that determines the result. Make no edits.
MD
claude plugin validate ./csv-kit
claude --plugin-dir ./csv-kit
```

Run `/csv-kit:roundtrip rows.py`. The plugin name prefixes the skill so different plugins can supply
the same command. Expect three comparisons, including the conversion error on `A2` in the original
program. If the command is missing, inspect the directory layout and `/plugin`. The flag loads a
development copy for this session. Validation also reports public directory requirements. This local
example omits a README, license and icon. Before submitting a plugin, add the publishing metadata
and use `claude plugin validate --profile directory ./csv-kit`.

Declare other required plugins and compatible versions as
[dependencies](https://code.claude.com/docs/en/plugins/dependencies). For a repeatable test, use
Claude Code 2.1.269 or later and Git 2.31 or later if installed. Inside `csv-kit`, run
`claude plugin eval init`. Give the generated suite a broken fixture and a correct one, then run
`claude plugin eval .`. Grade both detection and false alarms.
[Evaluations](https://code.claude.com/docs/en/plugin-evals) use real model calls and normally repeat
cases with and without the plugin. A high score in both runs suggests the plugin adds little.

Before [publishing](https://code.claude.com/docs/en/plugins/publish), update the version and test a
clean install. Use `claude plugin details csv-kit` on an installed copy to
[inspect the context cost](https://code.claude.com/docs/en/plugins/measure). Descriptions occupy
space even when a skill stays idle. A related CLI can emit a
[plugin hint](https://code.claude.com/docs/en/plugins/cli-hints) so users can choose to install the
integration when they first need it.

### Mods

A [mod](https://code.claude.com/docs/en/plugins/mods/overview) runs JavaScript or TypeScript inside
Claude Code. Use one for an interactive pane or a local command that should respond immediately. A
shell hook is simpler for an external formatter. Mods run with user privileges, so review them as
local software.

To [add a command](https://code.claude.com/docs/en/plugins/mods/create) to the development copy,
create `csv-kit/hooks/hooks.json` with the following contents.

```json
{"modules": ["./register.js"]}
```

Create `csv-kit/hooks/register.js` next to it.

```javascript
export function register(on) {
  on('session.start', async (api, event, next) => {
    await api.command.register({ name: 'idrule', description: 'Show the ID contract' })
    return next(event)
  })
  on('command.run', { command: 'idrule' }, async () => {
    return { text: 'Customer IDs keep every character, including initial zeros.' }
  })
}
```

Relaunch `claude --plugin-dir ./csv-kit` with mods enabled. Type `/idrule` and expect the rule
immediately. The startup handler calls `next` to let startup proceed. The matched command supplies
its own answer. Check the [event contract](https://code.claude.com/docs/en/plugins/mods/events) and
[API](https://code.claude.com/docs/en/plugins/mods/api) before intercepting other operations.

For a visible counter, keep state in the module, update it on a tool call and invalidate the
relevant [render site](https://code.claude.com/docs/en/plugins/mods/interface) to redraw. Pick
controls from the [element gallery](https://code.claude.com/docs/en/plugins/mods/gallery). Write
[tests](https://code.claude.com/docs/en/plugins/mods/test) that simulate the event and assert the
resulting text, then run `claude plugin test` in the plugin. When a mod appears inert, inspect the
[debug log](https://code.claude.com/docs/en/plugins/mods/troubleshoot) for a skipped handler or
policy denial. Check client support and limits in the
[mod reference](https://code.claude.com/docs/en/plugins/mods/reference).

### Run a marketplace

For a local trial, put `csv-kit` under `catalog/plugins/`. Create
`catalog/.claude-plugin/marketplace.json` with this
[catalog entry](https://code.claude.com/docs/en/plugins/create-marketplace).

```json
{
  "name": "data-tools",
  "owner": {"name": "Data team"},
  "metadata": {"description": "Import and export tools"},
  "plugins": [{"name": "csv-kit", "source": "./plugins/csv-kit"}]
}
```

From the directory containing `catalog`, validate with `claude plugin validate ./catalog`. Register
it with `claude plugin marketplace add ./catalog` and install with
`claude plugin install csv-kit@data-tools --scope local`. Try the command in a fresh session without
`--plugin-dir`. A valid catalog can still point at an inaccessible repository. Test the
[hosted version](https://code.claude.com/docs/en/plugins/host-marketplace) with a collaborator's
level of access. Configure [relevance signals](https://code.claude.com/docs/en/plugins/relevance) to
suggest it only in projects that handle imports.

### Manage plugins for your organization

Use [managed settings](https://code.claude.com/docs/en/plugins/org) to register trusted catalogs,
restrict allowed sources and control `enabledPlugins`. For a private catalog, register it through
`extraKnownMarketplaces` before enabling individual plugins. For
[mod controls](https://code.claude.com/docs/en/plugins/mods/admin), `allowManagedModsOnly` limits
whose handlers can run. Verify the actual handlers on a pilot machine before expanding access.

### Troubleshooting and reference

For a [failed installation](https://code.claude.com/docs/en/plugins/troubleshooting), follow the
[loading sequence](https://code.claude.com/docs/en/plugins/loading). Can Claude read the
marketplace, resolve the requested version, fetch the files, enable the plugin in this scope and
load its components? Check `claude plugin list` and `claude plugin details csv-kit`. Reload after
changes. Use the [manifest fields](https://code.claude.com/docs/en/plugins/manifest-reference) for
bundle contents, [marketplace fields](https://code.claude.com/docs/en/plugins/marketplace-reference)
for sources and versions, and [CLI reference](https://code.claude.com/docs/en/plugins/cli-reference)
for installing, disabling or removing the right copy.

## Administration

Administration determines which identity pays for a request, where code runs and which rules apply
across machines. These choices are independent. A team can run a CLI locally, authenticate through a
cloud account and still need device policy to control tools. Pilot one complete path from sign-in to
a verified test result before rolling it out.

### Setup and access

1. Choose an [account and provider](https://code.claude.com/docs/en/admin-setup) for the pilot.
   Check the [installation requirements](https://code.claude.com/docs/en/setup), including a
   supported operating system, x64 or ARM64, at least 4 GB of RAM and access to the required hosts.
2. Verify [authentication](https://code.claude.com/docs/en/authentication) with `/status`. An active
   Claude apps gateway, provider selection, bearer token, API key or credential helper can change
   which account handles requests. Check the source of credentials without printing their values.
3. Choose a policy channel.
   [Endpoint-managed settings](https://code.claude.com/docs/en/managed-settings) apply on the
   device. Eligible Team and Enterprise owners can use
   [server-managed settings](https://code.claude.com/docs/en/server-managed-settings) for supported
   sessions. A provider override or custom API base URL can cause Claude Code to skip the remote
   fetch. Check `claude doctor` for the reported reason.
4. Test policy on every execution host. A policy protecting a developer's laptop does not
   automatically cover a container, SSH host or CI runner.

#### Pilot a managed policy

On an isolated test machine, have an administrator merge these keys into the active managed policy.
The example disables the bypass mode and denies direct reads of a synthetic test file.

```json
{
  "permissions": {
    "disableBypassPermissionsMode": "disable",
    "deny": ["Read(./pilot-private.txt)"]
  }
}
```

For file deployment, use `managed-settings.json` under the system directory for the platform.

| Platform | Directory |
| --- | --- |
| macOS | `/Library/Application Support/ClaudeCode/` |
| Linux or WSL | `/etc/claude-code/` |
| Windows | `C:\Program Files\ClaudeCode\` |

Create a harmless `pilot-private.txt` in the working directory. Start a new session, check `/status`
and `/permissions` and request "Use only Read to open pilot-private.txt. Stop if denied." Expect a
denial. A successful direct read means the policy or path needs investigation. This test checks a
single tool path. Other programs running as the user can still have file access.

By default, the first managed source with policy keys generally wins. Check remote policy, device
management and system files in that order. Some restrictions combine across sources. Administrators
can explicitly select `managedSourcesBehavior` of `"merge"`. Verify the resolved settings on the
device.

- For [MCP policy](https://code.claude.com/docs/en/managed-mcp), use `managed-mcp.json` for
  exclusive configuration. For an approved catalog, pair `allowedMcpServers` with
  `allowManagedMcpServersOnly: true` in managed settings. A deny match still blocks access.
- For [auto mode](https://code.claude.com/docs/en/auto-mode-config), describe trusted infrastructure
  narrowly and inspect `claude auto-mode config`. A model judges proposed actions. Enforce mandatory
  limits separately.
- For [mandatory Bash sandboxing](https://code.claude.com/docs/en/sandbox-admin-config), check
  support before setting `sandbox.enabled` and `sandbox.failIfUnavailable` to `true`. Missing Linux
  dependencies or a native Windows session can prevent startup.

### Deployment

Choose the [provider](https://code.claude.com/docs/en/third-party-integrations) your organization
can provision and audit. Check
[feature availability](https://code.claude.com/docs/en/feature-availability) before promising that
cloud sessions, specific models or account integrations will work. For manual CLI setup, set the
relevant selector to `1` and configure its identity and routing. Use one path at a time.

| Service | Selector | Also check |
| --- | --- | --- |
| [Amazon Bedrock](https://code.claude.com/docs/en/amazon-bedrock) | `CLAUDE_CODE_USE_BEDROCK` | AWS profile, region, inference profiles and model access |
| [Claude Platform on AWS](https://code.claude.com/docs/en/claude-platform-on-aws) | `CLAUDE_CODE_USE_ANTHROPIC_AWS` | AWS identity, `ANTHROPIC_AWS_WORKSPACE_ID` and region |
| [Anthropic-managed Google Cloud](https://code.claude.com/docs/en/claude-models-on-google-cloud-anthropic-managed) | `CLAUDE_CODE_USE_ANTHROPIC_GOOGLE_CLOUD` | Google credentials, project and `ANTHROPIC_GOOGLE_CLOUD_WORKSPACE_ID` |
| [Google Cloud Agent Platform](https://code.claude.com/docs/en/google-vertex-ai) | `CLAUDE_CODE_USE_VERTEX` | Application Default Credentials, `ANTHROPIC_VERTEX_PROJECT_ID` and `CLOUD_ML_REGION` |
| [Microsoft Foundry](https://code.claude.com/docs/en/microsoft-foundry) | `CLAUDE_CODE_USE_FOUNDRY` | Entra identity or key, `ANTHROPIC_FOUNDRY_RESOURCE` and deployment names |

Configure [network settings](https://code.claude.com/docs/en/network-config) before launch. Set
`HTTPS_PROXY` for the proxy, `NO_PROXY` for direct destinations and `NODE_EXTRA_CA_CERTS` for an
approved private certificate authority. If shell access works but the IDE fails, compare their
launch environments. A [corporate launcher](https://code.claude.com/docs/en/corporate-launcher) can
apply required controls when starting processes. A
[development container](https://code.claude.com/docs/en/devcontainer) makes dependencies
reproducible. Check mounted credentials and network access as carefully as the image.

### Gateways

A [model gateway](https://code.claude.com/docs/en/gateways) routes requests through an
organization-operated service. It can authenticate callers, select a provider and account for spend.
Local shell commands still run on the execution host.

- **Claude apps gateway.** Plan
  [private network access](https://code.claude.com/docs/en/claude-apps-gateway-deploy) first.
  Sign-in rejects a public IP address. Configure the listener, identity provider, upstream provider
  and policy in [`gateway.yaml`](https://code.claude.com/docs/en/claude-apps-gateway-config).
  Connect a pilot user to the [gateway](https://code.claude.com/docs/en/claude-apps-gateway) and
  verify the model and user in its logs. A
  [spend cap](https://code.claude.com/docs/en/claude-apps-gateway-spend-limits) can produce HTTP 429
  on subsequent requests. Check the user's budget period before retrying. The
  [AWS](https://code.claude.com/docs/en/claude-apps-gateway-on-aws) and
  [Google Cloud](https://code.claude.com/docs/en/claude-apps-gateway-on-gcp) deployments illustrate
  the infrastructure involved.
- **Existing gateway.** Confirm the [gateway product](https://code.claude.com/docs/en/llm-gateway)
  supports the chosen API format. For Anthropic Messages, set
  [`ANTHROPIC_BASE_URL`](https://code.claude.com/docs/en/llm-gateway-connect) to the gateway base
  and provide its approved credential. During
  [rollout](https://code.claude.com/docs/en/llm-gateway-rollout), test a short response, a streamed
  response and a tool call. If ordinary text succeeds but tools fail, check whether the gateway
  preserves
  [`/v1/messages`, version and beta headers](https://code.claude.com/docs/en/llm-gateway-protocol)
  and streams the response intact.

### Usage and costs

For a pilot with a local OpenTelemetry collector accepting gRPC on port 4317, start a session with
metrics enabled in a subshell. The environment changes end when the subshell exits.

```bash
(
  export CLAUDE_CODE_ENABLE_TELEMETRY=1
  export OTEL_METRICS_EXPORTER=otlp
  export OTEL_EXPORTER_OTLP_PROTOCOL=grpc
  export OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317
  export OTEL_METRIC_EXPORT_INTERVAL=10000
  claude
)
```

Look for [`claude_code.session.count`](https://code.claude.com/docs/en/monitoring-usage) after an
export interval. If absent, compare the collector's port and protocol and inspect exporter errors.
Leave prompt and raw request logging off unless explicitly needed and authorized.

Use [`/usage`](https://code.claude.com/docs/en/costs) for session activity. An API cost estimate can
differ from subscription charges. Compare runs on similar tasks, including subagents, retries and
cache misses. Limit oversized tool results first. Use
[organization analytics](https://code.claude.com/docs/en/analytics) to check trends alongside review
effort and successful outcomes.

### Security and data

A repository, issue or web page can contain instructions crafted to influence the model. Treat
imported text as data. Review [project trust](https://code.claude.com/docs/en/security), executable
hooks and MCP permissions before exposing credentials. A local checkout still sends relevant
material to the model provider.

- [Training and retention](https://code.claude.com/docs/en/data-usage) are distinct. Consumer
  settings control model improvement. Commercial inputs are excluded from training by default unless
  the customer opts in. Sharing a transcript for feedback can upload code and logs under separate
  retention terms.
- [Zero Data Retention](https://code.claude.com/docs/en/zero-data-retention) requires separate
  enablement for eligible accounts. Confirm the covered inference path, exceptions and disabled
  features. Local history, third-party tools and your own logs have separate controls.
- For protected health information, verify the organization's agreement and
  [HIPAA configuration](https://code.claude.com/docs/en/hipaa-setup). Check the organization
  configuration in `/status` and confirm the specific client and connection are covered before using
  real data.

### Adoption

Use the [Champion kit](https://code.claude.com/docs/en/champion-kit) to structure a demonstration
around a real team task. Have a second developer repeat the importer exercise on a clean machine.
Compare the active policy, test results, review time and cost. A setup that works only with the
first developer's credentials needs another pilot.

## Configuration

Configuration controls what a session can do and how it behaves. Start with the narrowest scope that
fits the change. When behavior surprises you, identify the effective setting, the permission
decision and the operating system limits separately. A command can receive approval and still fail
because the environment has no access to its destination.

### Settings

For most [settings](https://code.claude.com/docs/en/settings), the highest source defining a key
wins. From highest to lowest, the order is managed policy, the command-line `--settings` value,
personal project settings in `.claude/settings.local.json`, shared project settings in
`.claude/settings.json` and personal defaults in `~/.claude/settings.json`. Start at the project
root to load its shared settings.

List settings such as permission rules generally combine. An empty list in a higher file may leave a
lower rule active. Ordered model fallbacks and managed restrictions have
[key-specific behavior](https://code.claude.com/docs/en/settings-reference). Compare the
[sample settings](https://code.claude.com/docs/en/settings-example) for each scope. Use `/status`
for active sources, `/permissions` for resolved rules and `/doctor` for invalid settings.

### Permissions and sandboxing

A **permission rule** matches a proposed tool call. A **mode** supplies a policy for decisions such
as whether to ask first. For a trial, in a trusted Python project, merge the following object into
`.claude/settings.local.json`. Create the directory if needed. Keep existing settings.

```json
{
  "permissions": {
    "defaultMode": "default",
    "allow": ["Bash(python3 -m unittest -v)"],
    "ask": ["Bash(git push *)"],
    "deny": ["Edit(/fixtures/**)"]
  }
}
```

Restart `claude`, inspect `/permissions` and request the exact test command. It should run without a
prompt unless a stronger rule blocks it. A different command such as
`python3 -m unittest -v test_rows` falls outside that exact allow rule. Only preapprove tests you
trust, since a test suite runs repository code.

[Rules](https://code.claude.com/docs/en/permissions) are evaluated in the order
**deny, ask, allow**. A narrow allow cannot reopen a broad denial. In a project setting,
`/fixtures/**` starts at the project root, `./fixtures/**` follows the current directory and
`**/fixtures/**` matches at any depth. A shell pattern checks the proposed command text. For
protection across programs, restrict the underlying access too.

| [Mode](https://code.claude.com/docs/en/permission-modes) | What changes |
| --- | --- |
| `default`, labeled Manual | Most edits, commands and external actions need approval. |
| `plan` | Claude explores and proposes changes. Permitted shell commands may still run. |
| `acceptEdits` | Approves edits and common file operations in authorized working directories. |
| `auto` | A classifier assesses risky actions. It can make mistakes and can allow pushes. |
| `dontAsk` | Actions that would normally wait for approval are generally denied. Useful for unattended scripts. |
| `bypassPermissions` | Skips most checks. Reserve it for an independently isolated, disposable environment. |

The mode named `default` can be misleading. On eligible clients from 2.1.283, new interactive
terminal and VS Code sessions normally start in `auto`. Print mode and the SDK start in Manual
absent overrides. Switch with Shift+Tab where supported. A
[classifier billing notice](https://code.claude.com/docs/en/auto-mode-classifier-billing) can mean a
gateway prevented server-side checks and separate model requests will count toward usage.

#### Bash sandboxing

[Bash sandboxing](https://code.claude.com/docs/en/sandboxing) asks the OS to limit shell writes and
network connections. It starts off. On Linux or WSL 2, install `bubblewrap` and `socat`. On macOS
the OS supplies the support. Run [`/sandbox`](https://code.claude.com/docs/en/sandbox-setup), select
regular permissions and restart if using auto mode. Auto-allow reduces approval prompts for
sandboxed commands.

Test an expected project write and a connection to an approved host. For a failure, compare the
[effective paths and domains](https://code.claude.com/docs/en/sandbox-reference) with the command's
actual cache directory, registry and redirects.
[Diagnose the specific denial](https://code.claude.com/docs/en/sandbox-troubleshooting) before
expanding access. Most readable files and exported secrets can still be visible. Other tools,
excluded commands and unsandboxed retries can act outside those limits. Use a
[container or virtual machine](https://code.claude.com/docs/en/sandbox-environments) to isolate the
entire process when running unfamiliar code.

### Environments

A [cloud environment](https://code.claude.com/docs/en/cloud-environments) supplies preinstalled
software, network policy, variables and setup steps for new cloud sessions. Select it before
launching the task. For the importer, use `python3 --version` as a setup check and run the tests in
the session. Put dependencies in a repeatable setup script, allow their registries and return zero
on success. A long setup can miss caching. If tests never start, inspect setup logs before changing
the application.

#### Self-hosted environments

A [self-hosted environment](https://code.claude.com/docs/en/self-hosted-environments) runs cloud
tasks on your own infrastructure. An environment identifies the pool, a runner polls for work and a
session executes a task. This Team and Enterprise beta requires an owner to enable it.

1. On a dedicated Linux or macOS test host, check Git 2.24 or later and Claude Code 2.1.224 or
   later. Verify `claude self-hosted-runner --help` shows runner flags. With an owner login and Git
   access, run `claude self-hosted-runner setup` and follow the
   [setup prompts](https://code.claude.com/docs/en/self-hosted-environments-quickstart).
2. Check the runner appears online, choose its environment for a test repository and ask for the
   Python version and branch. Confirm the result against the intended host. A queued session
   suggests a registration, capacity or connectivity problem.
3. For [production](https://code.claude.com/docs/en/self-hosted-environments-deploy), prefer a fresh
   container or VM per session, one slot per runner, short-lived credentials and restricted outbound
   traffic. Use wrapper scripts and
   [lifecycle hooks](https://code.claude.com/docs/en/self-hosted-environments-configuration) to
   prepare and clean up the checkout. Keep these scripts outside the session's write access.
4. Exercise [a test session](https://code.claude.com/docs/en/self-hosted-environments-testing) in CI
   with a known prompt and captured result. Inspect
   [health and metrics](https://code.claude.com/docs/en/self-hosted-environments-reference). Verify
   the [session identity](https://code.claude.com/docs/en/self-hosted-environments-identity) before
   issuing a credential limited to the intended task and repository.

#### Self-hosted Agent Proxy

The [Agent Proxy](https://code.claude.com/docs/en/self-hosted-agent-proxy) handles outbound requests
from self-hosted sessions. It checks requests with Anthropic and can attach service credentials
outside the session. This beta requires Claude Tag. The
[setup guide](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup) calls for a Linux proxy
host, non-root runners, Claude Code 2.1.352 or later and Git 2.31 or later. Older clients may ignore
proxy settings.

Review runner [registration](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy) and
check which requests can travel directly. Keep
[secret references](https://code.claude.com/docs/en/self-hosted-agent-proxy-credentials) on the
proxy. Restrict hosts, methods and paths. A
[request hook](https://code.claude.com/docs/en/self-hosted-agent-proxy-hooks) can block a request or
redact selected values, so test both an allowed request and a refusal. Examine
[which data leaves the network](https://code.claude.com/docs/en/self-hosted-agent-proxy-data) before
routing sensitive traffic. For failures, use
[health checks and port settings](https://code.claude.com/docs/en/self-hosted-agent-proxy-reference)
to distinguish an unreachable service from a credential problem. Follow the
[rotation procedure](https://code.claude.com/docs/en/self-hosted-agent-proxy-troubleshooting) when
changing keys or certificates.

### Model and responses

Use [`/model`](https://code.claude.com/docs/en/model-config) to select an available model and
`/status` to verify it. Aliases follow releases. Pin an exact supported ID for a reproducible
evaluation. The `opusplan` alias uses Opus to plan and Sonnet to implement. Use `/effort` to adjust
reasoning effort on supported models.

- [`/fast`](https://code.claude.com/docs/en/fast-mode) can reduce latency at a different price and
  may switch models. Check the selection before a long job.
- The [advisor](https://code.claude.com/docs/en/advisor) sends the conversation to a second model
  for guidance. Anthropic deprecated it and scheduled shutdowns beginning in January 2027. Avoid
  depending on it for new workflows.
- Experimental [Code Mode](https://code.claude.com/docs/en/code-mode) lets Claude write JavaScript
  to coordinate calls and filter results. Eligible native interactive terminals on 2.1.323 or later
  can try `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1 claude` with a supported model. Resume with the
  feature enabled. Review each tool's access as usual.
- An [output style](https://code.claude.com/docs/en/output-styles) changes how Claude responds. Try
  `/output-style explanatory` to learn from edits or `/output-style concise` for brief answers. Use
  a schema for machine-readable guarantees.

### Interface

| Need | Control |
| --- | --- |
| Insert a newline | Use Ctrl+J in the [terminal](https://code.claude.com/docs/en/terminal-config) when Shift+Enter submits. |
| Inspect a long session | Try [`/tui fullscreen`](https://code.claude.com/docs/en/fullscreen) and return with `/tui default`. |
| Use a screen reader | Start [`claude --ax-screen-reader`](https://code.claude.com/docs/en/accessibility) for linear output. |
| Dictate a prompt | With a local microphone and eligible login, enable [`/voice`](https://code.claude.com/docs/en/voice-dictation). Hold Space to dictate and check the text. Tap mode can submit automatically. |
| Monitor context | Ask [`/statusline`](https://code.claude.com/docs/en/statusline) to show the model and context use. The configured script reads JSON on standard input and prints the line. |
| Remap a key | Open [`/keybindings`](https://code.claude.com/docs/en/keybindings), edit `~/.claude/keybindings.json` and check whether the terminal intercepts the shortcut. |

## Reference

Claude Code has separate controls for starting a process, steering a conversation and deciding which
operations can run. Shell flags configure the invocation. Slash commands act inside a session. Tools
perform the work, and hooks let you inspect or interrupt particular steps. In a script, check both
the process outcome and the data you received.

### CLI reference

| Goal | [Invocation](https://code.claude.com/docs/en/cli-reference) | Effect |
| --- | --- | --- |
| Work interactively | `claude "Trace the CSV loader"` | Starts with a prompt and keeps the session open. |
| Answer once | `claude -p "Describe rows.py"` | Prints a result and exits. Can also read standard input. |
| Pick up prior work | `claude --resume id-import` | Loads the matching saved conversation. Use a session ID for automation. |
| Restrict built-ins | `--tools "Read"` | Limits which built-in tools the model can request. `--allowedTools` instead preapproves matching calls. |
| Limit a print run | `--max-turns 5 --max-budget-usd 1` | Caps turns and checks estimated API spend. An in-flight call can overshoot the budget. |
| Consume events | `-p --output-format stream-json --verbose` | Emits a sequence of JSON records. Add `--include-partial-messages` for incremental text. |

#### Return a result a script can check

In a trusted directory containing `rows.py`, use a funded API key supplied through
`ANTHROPIC_API_KEY`, Python 3 and a POSIX shell. This call uses API credit. `--bare` skips discovery
of personal and project extensions and instructions, while settings and permission rules can still
apply. It also skips subscription login. Ordinary `-p` can load project hooks and servers without an
interactive trust prompt.

```bash
schema='{"type":"object","properties":{"preserves":{"type":"boolean"}},"required":["preserves"]}'
claude --bare -p "Read rows.py. Does customer_ids keep 007 exactly as written?" \
  --tools "Read" --max-turns 5 --output-format json --json-schema "$schema" > report.json &&
python3 - <<'PY'
import json
from pathlib import Path

report = json.loads(Path("report.json").read_text())
answer = report.get("structured_output") or {}
if report.get("is_error") or not isinstance(answer.get("preserves"), bool):
    raise SystemExit("No usable verdict")
print(answer["preserves"])
PY
```

Expect `False` for the original importer and `True` after the fix. The shell's `&&` prevents parsing
after a failed call. The redirection creates or replaces `report.json`, so use a fresh output path
if you need to keep an earlier report. A successful process can still return no structured answer.
Keep the independent Python test as the acceptance check. A schema verifies the shape of an answer
and cannot verify the reasoning behind it.

### Commands, environment and tools

Type `/` for [commands](https://code.claude.com/docs/en/commands) available in this session. Use
`/help` for help, `/status` for the active account and model, `/diff` for changes, `/tasks` to
inspect ongoing work and `/usage` for consumption. Commands can depend on the version, account and
interface.

Check [environment variables](https://code.claude.com/docs/en/env-vars) in the process that launches
Claude. Restart after changing shell exports. A settings file's `env` block can replace inherited
values. Precedence varies by feature. For example, `/model` overrides `ANTHROPIC_MODEL`, while
`CLAUDE_CODE_EFFORT_LEVEL` can override `/effort`.

Use exact [tool names](https://code.claude.com/docs/en/tools-reference) in permission rules and hook
matchers. `Read` inspects content, `Edit` replaces matching text and `Write` can replace an entire
file. Before retrying a failed replacement, reread the file and select a unique fragment. `Bash`
invokes the shell. A path-based `Edit` rule also covers `Write` and `NotebookEdit`. A hook matcher
names the individual tools, so list each one you intend to intercept.

### Interactive mode and checkpointing

In the [terminal](https://code.claude.com/docs/en/interactive-mode), Esc interrupts work while
preserving completed changes. Ctrl+O shows the transcript, Ctrl+R searches input history and Ctrl+B
can move running work into the background. Use `/btw` for a side question and `/tasks` to check
background work before closing.

A [checkpoint](https://code.claude.com/docs/en/checkpointing) records file state around a prompt.
Open `/rewind` or double-tap Esc with an empty prompt. Choose code, conversation, both or a summary
of part of the conversation. Restoring just the code is useful when the diagnosis was right and the
implementation was wrong.

Snapshots cover the most recent 100 checkpoints and have a retention period. A file changed only by
shell commands or a separate subagent can escape tracking. Later changes to an already tracked file
can be rolled back too. Inspect `git diff` before and after. A rewind cannot retract a pushed
commit, database change or sent message.

### Hooks

A [hook](https://code.claude.com/docs/en/hooks) associates an event, an optional matcher and one or
more handlers. The matcher selects which occurrences trigger the handler. A command handler receives
a JSON object on standard input. What the exit status means depends on the event.

| Event | A useful action |
| --- | --- |
| `SessionStart` | Supply a short environment check. |
| `UserPromptSubmit` | Validate the request before the model processes it. |
| `PreToolUse` | Inspect arguments and deny a call before it runs. |
| `PostToolUse` | Check a successful change. The operation has already happened. |
| `Stop` | Check whether work is complete. Use `stop_hook_active` to avoid making the same check loop forever. |

For example, protect a reference CSV from accidental direct edits. In a trusted project on macOS or
Linux, create `.claude/guard.py`.

```python
import json
import sys
from pathlib import Path

event = json.load(sys.stdin)
path = Path(event["tool_input"]["file_path"])
if path.name == "expected.csv":
    print("Keep expected.csv unchanged. Correct the importer.", file=sys.stderr)
    sys.exit(2)
```

Merge the following into `.claude/settings.json`. The command quotes the project directory so paths
containing spaces work.

```json
{
  "hooks": {
    "PreToolUse": [{
      "matcher": "Edit|Write",
      "hooks": [{
        "type": "command",
        "command": "python3 \"${CLAUDE_PROJECT_DIR}/.claude/guard.py\""
      }]
    }]
  }
}
```

Run these commands in an interactive shell to check both branches before enabling the hook in a
session. The first command intentionally returns a nonzero status.

```bash
echo '{"tool_input":{"file_path":"expected.csv"}}' | python3 .claude/guard.py
echo "$?"
echo '{"tool_input":{"file_path":"rows.py"}}' | python3 .claude/guard.py
echo "$?"
```

Expect the warning and exit status `2`, then status `0`. Restart and inspect `/hooks`. For
`PreToolUse`, status `2` blocks the call and the standard error text tells Claude why. Status `0`
here lets normal checks continue. An ordinary script crash can have different behavior from an
intentional block. This handler covers every matching basename for Edit and Write. Shell commands
and other clients remain outside it.

### Channels reference

A [channel server](https://code.claude.com/docs/en/channels-reference) announces the experimental
`claude/channel` capability, verifies the sender and emits `notifications/claude/channel` with the
message content. Start with one-way alerts and test both an accepted and a rejected sender. A
two-way integration also exposes a reply tool. Authenticate the sender before forwarding any text,
especially if the channel can relay permission decisions. If delivery fails, check the launch flags,
organizational policy and `/mcp` connection.

### Glossary

The [glossary](https://code.claude.com/docs/en/glossary) separates three kinds of state that often
explain surprising results. The **session** is the saved conversation. The **context window** is the
portion available to the model now. The **working tree** is the actual set of project files.
Resuming recovers conversation history, compaction changes what the model sees, and checking out a
different branch changes the files.

## Agent SDK

The [Claude Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview) embeds Claude Code in a
Python or TypeScript program. Your application supplies a task and limits. A Claude Code subprocess
handles the model and tool calls, then sends back a stream of messages. Use it when your program
needs to make approval decisions, display progress, keep conversations or validate results.

### Build agents

For a first [Python agent](https://code.claude.com/docs/en/agent-sdk/quickstart), use Python 3.10 or
later, a POSIX shell, a trusted directory and a funded `ANTHROPIC_API_KEY` supplied by your
environment. Model requests incur charges. The example creates a small input file in a new
directory.

```bash
mkdir id-audit && cd id-audit
python3 -m venv .venv
. .venv/bin/activate
python -m pip install claude-agent-sdk
printf 'def normalize(value):\n    return str(int(value))\n' > importer.py
```

Save this as `audit.py` alongside `importer.py`. The agent can inspect the source without executing
the importer. The host checks the final message before using its contents. Use this example with a
trusted local file because the request can send its contents to the provider.

```python
import asyncio
from claude_agent_sdk import ClaudeAgentOptions, ResultMessage, query

schema = {
    "type": "object",
    "properties": {
        "output": {"type": "string"},
        "explanation": {"type": "string"}
    },
    "required": ["output", "explanation"],
    "additionalProperties": False
}

async def audit():
    options = ClaudeAgentOptions(
        tools=["Read"],
        setting_sources=[],
        strict_mcp_config=True,
        max_turns=5,
        output_format={"type": "json_schema", "schema": schema},
    )
    prompt = 'Read importer.py. Predict normalize("007") and explain the result.'
    result = None
    async for message in query(prompt=prompt, options=options):
        if isinstance(message, ResultMessage):
            result = message
    if result is None or result.subtype != "success" or result.is_error:
        raise RuntimeError(f"Audit failed: {getattr(result, 'subtype', 'no result')}")
    data = result.structured_output
    if not isinstance(data, dict) or not isinstance(data.get("output"), str):
        raise RuntimeError("No validated prediction")
    print(repr(data["output"]), data["explanation"])

asyncio.run(audit())
```

Run `python audit.py`. Expect `'7'` and an explanation that converting through an integer loses the
zeros. Change the return expression to `return value` and repeat. Expect `'007'`. For this known
fixture, check both predictions independently before and after the edit.

```bash
python -c 'from importer import normalize; print(repr(normalize("007")))'
```

If the executable is missing, check the installation first. The SDK normally bundles a CLI, but a
Python source distribution or a TypeScript installation that skipped optional dependencies can omit
it. For older projects, [migrate](https://code.claude.com/docs/en/agent-sdk/migration-guide)
`claude_code_sdk` to `claude_agent_sdk` and `ClaudeCodeOptions` to `ClaudeAgentOptions`. For
[runtime failures](https://code.claude.com/docs/en/agent-sdk/troubleshooting), distinguish launch
errors, provider errors, a turn limit and a missing validated result.

The [options object](https://code.claude.com/docs/en/agent-sdk/configuration) also accepts `cwd`,
`model`, `env` and `max_budget_usd`. Set a definite working directory in a service. The default turn
and budget limits are uncapped. Increase a limit only after inspecting the run. Once the small
example works, use the [sample applications](https://code.claude.com/docs/en/agent-sdk/examples) to
see how a host manages longer tasks.

### Core concepts

In the [agent loop](https://code.claude.com/docs/en/agent-sdk/agent-loop), a model response can
include several tool requests. The runtime checks each one, executes permitted calls and returns
their results to the model. A stream can therefore contain many content blocks for a single model
response. Use the result and usage fields to measure work. Counting display updates would overstate
the number of model calls.

- **Configuration.** Current
  [filesystem defaults](https://code.claude.com/docs/en/agent-sdk/claude-code-features) can discover
  user, project and local instructions and extensions. Passing `setting_sources=[]` disables those
  ordinary sources. Managed controls and some host state can still apply. `strict_mcp_config=True`
  restricts configured MCP servers separately.
- **Continuity.** Save `result.session_id`. To
  [resume](https://code.claude.com/docs/en/agent-sdk/sessions), supply `resume=session_id` in a
  later call with the same workspace and relevant options. Add `fork_session=True` to explore an
  alternative while keeping the original transcript. Both can still change the same files.
- **Storage.** By default, transcripts live under `~/.claude/projects/` in newline-delimited JSON. A
  [SessionStore](https://code.claude.com/docs/en/agent-sdk/session-storage) implements `append` and
  `load` for a shared backend. Preserve the project key and isolate tenants. Restoring the
  conversation on another host still requires the right checkout and any local checkpoint backups.

### Input and output

Use a string for one request. For
[streaming input](https://code.claude.com/docs/en/agent-sdk/streaming-vs-single-mode), use a Python
`ClaudeSDKClient`, call `client.query()` and drain `client.receive_response()` through its result
before sending the next turn. In TypeScript, supply an async iterable of user messages. Keep it open
for follow-ups and close it when finished.

An application should distinguish
[a question for the user](https://code.claude.com/docs/en/agent-sdk/user-input) from a request to
run a tool. Show the proposed action and its arguments, then return a decision through the
permission callback. For `AskUserQuestion`, return the answers in the requested structure. Handle
cancellation explicitly.

For [streaming output](https://code.claude.com/docs/en/agent-sdk/streaming-output), set
`include_partial_messages=True` in Python. Render text deltas as they arrive. Reconcile them with
the completed block so users see the text once. Buffer partial tool arguments until the complete
block arrives.

For [structured output](https://code.claude.com/docs/en/agent-sdk/structured-outputs), validate the
final `structured_output`. Intermediate `StructuredOutput` calls can fail and retry. If the result
says `error_max_structured_output_retries`, simplify the schema and check for contradictory
requirements. A successful result can also lack the field.

### Extend with tools

1. Define a [custom tool](https://code.claude.com/docs/en/agent-sdk/custom-tools) with a name,
   description, input schema and handler. For example, a `lookup_id` handler can take a string and
   return only whether the customer exists. Validate the caller's access in the handler.
2. Register it with `create_sdk_mcp_server` and pass the server through
   [`mcp_servers`](https://code.claude.com/docs/en/agent-sdk/mcp). A tool named `lookup_id` on
   server `customers` is called `mcp__customers__lookup_id`. Grant only the intended operations.
   Setting `tools` alone limits built-ins.
3. For a large catalog, [tool search](https://code.claude.com/docs/en/agent-sdk/tool-search) loads
   relevant definitions on demand on supported models. Give similarly named operations distinct
   descriptions and check the server connection if a tool never appears.
4. To delegate, expose `Agent` and define
   [subagents](https://code.claude.com/docs/en/agent-sdk/subagents) under `agents`. Specify the
   role, prompt and tools. Send the path and acceptance criteria to a reviewer. An asynchronous
   launch status means the result is still pending.

### Customize behavior

The SDK's [system prompt](https://code.claude.com/docs/en/agent-sdk/modifying-system-prompts) is
minimal by default. Choose the `claude_code` preset for familiar coding behavior, optionally
appending team guidance. Filesystem configuration is a separate choice. To load trusted project
[skills](https://code.claude.com/docs/en/agent-sdk/skills), include `"project"` in `setting_sources`
and make the `Skill` tool available. To load a
[plugin](https://code.claude.com/docs/en/agent-sdk/plugins) explicitly in Python, pass
`plugins=[{"type": "local", "path": "./csv-kit"}]`. Verify the loaded components in the
initialization message.

### Control and observability

- **Approvals.** An SDK [permission callback](https://code.claude.com/docs/en/agent-sdk/permissions)
  receives unresolved requests. Explicit denials and already approved operations can skip it. Use a
  [`PreToolUse` hook](https://code.claude.com/docs/en/agent-sdk/hooks) when a check must see even a
  preapproved call. Distinguish `tools`, which chooses built-ins, from `allowed_tools`, which
  preapproves matching actions.
- **Recovery.** Enable
  [file checkpointing](https://code.claude.com/docs/en/agent-sdk/file-checkpointing) with
  `enable_file_checkpointing=True` and request `extra_args={"replay-user-messages": None}`. Save the
  UUID of the replayed user prompt and the session ID. Call `rewind_files(prompt_uuid)` on the
  connected Python client to restore tracked edits. Use version control for shell-only and
  independent subagent changes.
- **Accounting.** For one streaming call, read the latest
  [cumulative cost](https://code.claude.com/docs/en/agent-sdk/cost-tracking) instead of adding every
  result. If totals reset with `/clear`, save the preceding total. Deduplicate per-step input usage
  by model message ID. Use the result for output totals.
- **Monitoring.** Correlate
  [OpenTelemetry events](https://code.claude.com/docs/en/agent-sdk/observability) with the session
  ID and application request. Keep raw code out of routine telemetry.
  [Task updates](https://code.claude.com/docs/en/agent-sdk/todo-tracking) can drive a progress view
  on models that expose task tools. Completion still requires checking the result.

### Deployment

A [hosted agent](https://code.claude.com/docs/en/agent-sdk/hosting) needs a process, working files,
memory and time to finish. Decide whether to keep a process alive for a conversation or start one
per turn and resume from storage. Handle timeouts, terminate abandoned children and avoid two
writers resuming one conversation at once.

For [untrusted work](https://code.claude.com/docs/en/agent-sdk/secure-deployment), isolate each
tenant in a separate restricted environment. Mount only needed files, limit outbound connections and
broker credentials outside the working directory. A tool allowlist cannot isolate a shared host.
Test cancellation, lost credentials and a failed tool before accepting real jobs.

### SDK references

| Purpose | [TypeScript](https://code.claude.com/docs/en/agent-sdk/typescript) | [Python](https://code.claude.com/docs/en/agent-sdk/python) |
| --- | --- | --- |
| Package | `@anthropic-ai/claude-agent-sdk`, Node.js 18.14+ | `claude-agent-sdk`, Python 3.10+ |
| Single run | `query({prompt, options})` | `query(prompt=prompt, options=options)` |
| Sources and limits | `settingSources`, `maxTurns`, `maxBudgetUsd` | `setting_sources`, `max_turns`, `max_budget_usd` |
| Approval callback | `canUseTool` | `can_use_tool` |
| Final record | `message.type === "result"` | `isinstance(message, ResultMessage)` |

The [TypeScript V2 preview](https://code.claude.com/docs/en/agent-sdk/typescript-v2-preview) was
removed in version 0.3.142. Migrate older `unstable_v2_*` code to `query()` with streaming input or
session resumption.

## Resources

The [legal and compliance guide](https://code.claude.com/docs/en/legal-and-compliance) identifies
the agreements, identity and data controls that apply to a particular use of Claude Code. Start with
who operates the software, who signs in and who receives the bill. A developer using a subscription,
a hosted terminal and an application built with the SDK involve different obligations.

### Check the intended use

| Situation | What to verify |
| --- | --- |
| Personal use | Review the [consumer terms](https://www.anthropic.com/legal/consumer-terms) and applicable plan limits. |
| Team, Enterprise or API use | Check the [commercial terms](https://www.anthropic.com/legal/commercial-terms) and any negotiated agreement, including your provider's terms. |
| Hosting the CLI for others | Check the conditions for distributing an unmodified binary, preserving sign-in options, direct user authentication and billing, and naming the product. |
| Building an application | Use authorized API or provider credentials. Keep consumer sign-in tokens out of application storage. |

For example, suppose a hosted training lab lets learners run Claude Code. Verify that the lab uses
the published binary, learners can sign in directly and usage is billed to their own accounts under
the applicable agreement. A shared subscription token in the lab image fails that check. Review any
negotiated exceptions before launch.

For regulated data, verify the signed agreement, eligible services and enabled configuration against
the [Trust Center](https://trust.anthropic.com). Check the
[Usage Policy](https://www.anthropic.com/legal/aup) separately. Send security reports through the
HackerOne form linked in the compliance guide and keep sensitive details out of public issues.
