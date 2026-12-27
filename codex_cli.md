# Codex CLI

## How to read this reference

The [Codex CLI reference](https://learn.chatgpt.com/docs/developer-commands?surface=cli) covers
shell commands and shortcuts inside a chat. Run `codex` in your shell to start a conversation.
Type `/` inside Codex to see the available actions.

From a Git repository, check your sign-in and ask a question that needs no edits.

```bash
codex login status
codex -s read-only "How do I run one test here? Cite the file that defines the command."
```

If you're signed out, run `codex login` first. Once Codex answers, type `/status` to check the
model and permissions. If it described the wrong project, check `/pwd`.

## Global flags

Flags control where Codex works and how it runs. Most defaults come from `~/.codex/config.toml`.
Subcommands accept different flags. Check `codex exec --help` before reusing a flag in a script.

| To change | Use |
| --- | --- |
| Starting directory | `-C PATH` |
| Write access | `-s read-only` for inspection or `-s workspace-write` for edits |
| Approval requests | `-a on-request` lets Codex ask. With `-a never`, blocked commands fail. |
| Model | `-m MODEL` or `--oss --local-provider ollama` for a local model. LM Studio uses `lmstudio`. |
| Input | `-i screenshot.png` to attach an image. Repeat for more files. |
| Web search | `--search` for live results. The default uses cached results. |
| Configuration | `-p NAME` adds `$CODEX_HOME/NAME.config.toml`. `--strict-config` rejects unknown fields. |
| Terminal history | `--no-alt-screen` keeps output in your terminal's scrollback. |

For example, from the repository root, start an editing session and check `/status` for the
expected writable directory.

```bash
codex -C . -s workspace-write -a on-request
```

The reference also lists `-c key=value` for a one-time override. Codex CLI 0.180.0 marks `-c`
deprecated in `codex --help`. Prefer a dedicated flag when available.

## Command overview

Run `codex` for a conversation, `codex exec` for a script or `codex review` for a code review.
For instance, with local edits in a Git repository, `codex review --uncommitted` reports findings
and returns to the shell. If the edits are already committed, target the commit instead.

| Task | Shell command |
| --- | --- |
| Ask a question and follow up | `codex "Explain the build"` |
| Get one answer and exit | `codex exec "List the test suites"` (short form `codex e`) |
| Review changes since branching from `main` | `codex review --base main` |
| Review the latest commit | `codex review --commit "$(git rev-parse HEAD)"` |
| Continue or branch a conversation | `codex resume` or `codex fork` |
| Browse chats on a shared server | `codex agents` |
| Diagnose a broken installation | `codex doctor --summary` |

## Command details

A session holds the conversation. A Git worktree is a separate checkout of the files.
Fork a session to try a different approach. Add a worktree to keep the edits separate, too.

### Continue, fork or queue work

After leaving a chat with `/quit`, run one of these from the same directory.

| Command | Result |
| --- | --- |
| `codex resume --last` | Continue the latest chat here. Add `--all` to search across directories. |
| `codex fork --last` | Copy the history into a new chat in the same checkout. |
| `codex fork SESSION_ID --worktree` | Copy the chat into a new local checkout. Supply the actual ID. |

Omit `--last` to pick a chat. If a session seems missing, try `codex resume --all` or add
`--include-non-interactive` for scripted runs. Use `-C PATH` to override the saved directory.

For a chat named `test-docs`, send a follow-up from a second shell.

```bash
codex queue --thread test-docs --message "Check the example on a clean checkout."
```

Use the session ID if names collide. Adding `--resume` asks the server to reopen the chat.
Check for warnings because queuing can succeed even when resuming fails.

### Save a report from a script

In a Git repository with a README, use Bash to keep the report and event log outside the checkout.

```bash
out=$(mktemp -d)
codex exec -s read-only --json -o "$out/report.md" \
  "Compare the README test instructions with the build files. List discrepancies." \
  > "$out/events.jsonl"
cat "$out/report.md"
```

`--json` emits one event per line. `-o` saves the final answer. Use `--output-schema FILE`
to specify its JSON structure or pass `-` as the prompt to read from standard input. If the
repository check fails, verify your location. Use `--skip-git-repo-check` for a non-Git directory.

Follow up with `codex exec resume --last "Which discrepancy matters most?"`. To branch off,
use `codex exec fork SESSION_ID`. With no prompt it creates a session without starting a turn.

### Review changes

Choose one target. `--uncommitted` covers staged, unstaged and untracked files. `--base BRANCH`
compares branches. `--commit SHA` isolates one commit and accepts `--title`. A custom review
prompt is a fourth choice and conflicts with the three target flags.

### Maintain the CLI

| Task | Commands |
| --- | --- |
| Sign in | `codex login --device-auth` for a device code, or pipe a key into `codex login --with-api-key`. |
| Check connectivity | `codex doctor --network-only`. Use `codex doctor --json` for a redacted report. |
| Try a feature | `codex features list` shows availability. `--enable NAME` lasts one run. `codex features enable NAME` persists. |
| Connect a tool | `codex mcp list` shows Model Context Protocol servers. `codex mcp add NAME --url URL` registers an HTTP server. |
| Find plugins | `codex plugin marketplace list` shows sources. `codex plugin list --available --json` includes uninstalled plugins. |
| Maintain the installation | `codex completion bash` prints completions. `codex update` upgrades supported releases. |
| Diagnose missing context | `codex debug prompt-input` shows model input. `codex debug models --bundled` lists built-in models. |

`codex --remote URL` connects the terminal to a server. The experimental `codex app-server`
hosts clients and `codex remote-control` manages remote access. A standalone `codex --no-daemon`
session cannot use `--remote` or `codex agents`.

## Flag combinations and safety tips

The sandbox limits what a command can do. The approval policy controls when Codex can ask for
permission. If a build writes to a sibling directory named `reports`, grant just that extra path.

```bash
codex -s workspace-write -a on-request --add-dir ../reports
```

Check the writable paths with `/status`. If a write still fails, check `/debug-config` before
widening access. `codex sandbox -- COMMAND` runs a command under sandbox rules. The experimental
`codex execpolicy check --rules FILE -- COMMAND` reports the policy decision without running it.

- `--approve-for-me` combines workspace writes, on-request approvals and automatic review. Omit
  `-a` and `-s` in interactive mode. Avoid `--yolo` outside an independently isolated environment.
  It disables both sandboxing and approval checks.
- `--worktree` requires a new or forked local session. It conflicts with resume, review,
  `--ephemeral` and `--ignore-user-config`.
- `codex exec --ephemeral` skips session storage. Adding `--trust` still saves project trust for
  future runs, including configured external tools.

## Interactive shortcuts

A turn lasts from sending a prompt until Codex finishes answering. If you spot a mistake mid-turn,
type a correction like `Use the unit tests only` and press `Enter`. Press `Tab` if it can wait.
A queued instruction takes effect after the current turn.

| Shortcut | Action |
| --- | --- |
| `@` | Find a workspace path to include in a prompt. |
| `!git status --short` | Run Git under the session's permissions. |
| `Up` / `Down` or `Ctrl+R` | Recall drafts or search previous prompts. |
| `Esc` twice with empty input | Edit your last prompt and fork from there. |
| `Ctrl+O` | Copy the latest completed answer. |
| `Ctrl+C` or `/exit` | Leave the CLI. |

## Related resources

For setup, see the [CLI quickstart](https://learn.chatgpt.com/docs/codex/cli). For settings you
want to reuse, see [configuration basics](https://learn.chatgpt.com/docs/config-file/config-basic)
and [advanced configuration](https://learn.chatgpt.com/docs/config-file/config-advanced). Put
repository-specific guidance such as the test command in
[AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md).

## Built-in slash commands

Slash commands control the open chat. Type `/` and a few letters to filter the menu. For example,
type `/mcp lo` and press `Tab` to complete `/mcp login`. If you queue a command while Codex works,
its menu or error appears on the next turn.

| Task | Commands |
| --- | --- |
| Check the session | `/status` for model, permissions and context. `/usage weekly` for account activity. |
| Diagnose a setting | `/debug-config` shows precedence and policy. `/warnings` recalls diagnostics. |
| Adjust access | `/permissions` changes the policy. `/approve` confirms one retry after automatic denial. |
| Control future sessions | `/memories` changes memory use and creation. `/experimental` saves feature choices. |
| Choose a model | `/model` or `/model --reasoning=high`. `/fast` persists where supported. |
| Supply context | `/mention README.md`, `/skills` for reusable instructions, `/mcp verbose` for tool diagnostics. |
| Manage integrations | `/apps`, `/plugins` and `/hooks` for connectors, plugins and event handlers. |
| Monitor work | `/ps` shows background terminals. `/stop` stops all of them in this session. |
| Switch conversations | `/agents` for chats, `/subagents` for delegated work, `/side` for a separate question. |
| Change location | `/pwd` to check, `/cd PATH` to move, `/worktree` for a separate Git checkout. |
| Personalize the terminal | `/config`, `/keymap`, `/vim`, `/theme`, `/statusline`, `/title`. `/tui` takes effect on restart. |
| Reuse work | `/presets` saves prompts and commands. `/init` drafts `AGENTS.md` in the current directory. |
| Save output | `/copy` for an excerpt, `/export notes.md` for the whole chat once idle. |
| Troubleshoot | `/daemon` checks the server. In local `/feedback`, `Ctrl+S` saves a diagnostic ZIP. |

If `/cd` fails, return to the main chat, wait for queued work to finish and check `/ps`. A running
background terminal can prevent the switch.

## Control your session with slash commands

Use a plan to agree on the change, a goal to track the desired outcome and a review to catch
mistakes. In a repository with a README and tests, start `codex -s workspace-write`. Wait for
each step to finish before entering the next.

1. Enter `/plan Check the README test command against the build files. Propose a docs-only fix.`
2. If a fix is needed, review the plan and choose the option to implement it. This can start a
   fresh chat with the plan. Name the implementation chat with `/rename test-docs`.
3. Set `/goal Verify the documented command locally and report the test result.` Read the output.
   If the command failed, check whether it ran any tests at all.
4. Inspect `/diff` for unrelated edits. Use `/review` to look for problems in the changes.
5. Use `/goal clear` when done, or `/goal pause` and `/goal resume` to take a break.

### What should carry over?

| Intent | Action |
| --- | --- |
| Catch up | `/recap` summarizes for you. `/compact` replaces older context with a summary to free space. |
| Clear the screen | `Ctrl+L` keeps the chat. `/clear` also starts a fresh chat. |
| Start another chat | `/new` starts empty and keeps the screen. `/fork` copies the history. |
| Reopen a saved chat | `/resume` opens a picker. `Ctrl+T` previews the selection. |
| Hide a finished chat | `/archive` or `codex archive test-docs`. Restore it with `codex unarchive test-docs`. |
| Erase a chat | `/delete` permanently removes the chat, saved side chats and descendant sessions. |
| Leave | `/quit` exits. `/logout` clears saved credentials. |
