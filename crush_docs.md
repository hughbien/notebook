# Crush Docs

## Getting Started

[Crush](https://crush.charm.land/) is a coding agent that runs in your terminal. A model decides
what to try, and tools let it inspect files, run commands and propose edits. A session keeps the
conversation and tool results together. You can switch models in the same session or start a
separate one to keep two jobs apart.

This guide covers the 54 pages in Charm's [documentation index](https://crush.charm.land/llms.txt)
as of December 26, 2026. The examples follow a small Go program that counts lines in a file.

**Check your version.** The [online manual](https://crush.charm.land/llms-full.txt) describes
features that vary by build. In local checks, Crush v1.0.0 rejected `crush acp`, the hook flag
`--on-error deny` and the `redact-secrets` option. Check `crush --version` and the relevant
command's `--help` before relying on those features.

| Task | Section |
| --- | --- |
| Choose a hosted or local model | [Providers](#providers) |
| Set defaults and control which actions need approval | [Configure](#configure) |
| Connect tools, add instructions or intercept a tool call | [Integrations](#integrations) |
| Package a model connection or write a tool | [Plugins](#plugins) |
| Share project context, check logs and manage data | [Advanced](#advanced) |
| Connect several clients or build an HTTP client | [Server](#server) |
| Look up launch flags, environment variables and editor setup | [Reference](#reference) |

### Installation

On a Mac with Homebrew and Go installed, start in a new directory so you can inspect the entire
change. Only the exercise needs Go.

```bash
brew install charmbracelet/tap/crush
mkdir linecount && cd linecount
go mod init example.com/linecount
crush
```

Other [installation options](https://crush.charm.land/installation) include
`npm install -g @charmland/crush` on macOS, Linux or Windows, `winget install charmbracelet.crush`
on Windows and `go install github.com/charmbracelet/crush@latest` with Go. Charm also publishes
Linux packages, Nix modules and binaries for BSD and Android. Android releases require arm64. Oracle
Solaris builds need `-tags sqlite3_dotlk`.

### Try a change you can check

1. In the [first-run picker](https://crush.charm.land/getting-started), choose Charm's Hyper and
   sign in, or select another provider and enter its key. `Ctrl+L` reopens the picker.
2. Type the prompt below and press `Enter`. Use `Ctrl+O` to compose a longer request in `$EDITOR`.
   Pressing `Enter` during a turn queues the next request.
3. Review proposed edits and commands. Use the arrow keys to approve once, approve for this session
   or deny. Look at the paths and command arguments before granting access.

```text
Write a Go command that takes one file path and prints its line count.
Count a final line even if it has no trailing newline. Use only the standard
library. Add tests for an empty file and an unterminated last line, then run them.
```

After Crush finishes, open another shell in the same directory and check the result.

```bash
go test ./...
printf 'oak\nelm' > trees.txt
go run . trees.txt
```

Expect `2`. A result of `1` suggests the program counts newline characters. Send that exact input
and result as a follow-up so Crush can turn the failure into a regression test.

### Q&A

If mouse dragging scrolls instead of selecting text, put `option ui mouse false` in `.crushrc` and
relaunch. For [clipboard problems](https://crush.charm.land/troubleshooting), macOS and Windows have
native support. Wayland needs `wl-copy` and `wl-paste`, while X11 needs `xclip` or `xsel`. If a
startup problem disappears with `crush --clean`, check which files `crush dirs` found and read
`crush logs`.

## Providers

A provider connects Crush to a service that runs models. A model is the specific engine you choose
on that service. Check the connection first, then use `crush models` to see which `provider/id`
values the catalog lists. The first slash separates the provider from the model, so an ID can
contain slashes.

### API Keys

Press `Ctrl+L` and supply a key for your provider, or set the matching
[environment variable](https://crush.charm.land/providers) before launching Crush. For example, if
your shell already has `OPENAI_API_KEY`, choose OpenAI and send a short prompt. If the picker asks
for a key, check whether the process running Crush inherited it. You can check the shell without
printing the secret.

```bash
sh -c 'test -n "$OPENAI_API_KEY" && echo "Key exported" || echo "Key missing"'
crush models
```

Other common names include `HYPER_API_KEY`, `ANTHROPIC_API_KEY`, `GEMINI_API_KEY` and
`OPENROUTER_API_KEY`. Keep credentials out of the repository.

### Custom Providers

Set the [provider type](https://crush.charm.land/providers/custom) to match the API at the endpoint.
A proxy to OpenAI Responses uses `responses`, an OpenAI-compatible chat endpoint uses `completions`
and an Anthropic-compatible endpoint uses `messages`. A correct key paired with the wrong format can
still produce a failed request.

Crush sends a hash of the session ID as `x-session-id` and `x-session-affinity`. A gateway can use
it to route repeated requests to the same cache. Use
`--session-affinity-header x-litellm-session-id` if the gateway expects that additional header.
Invalid header names stop configuration from loading.

### Local Models

With Ollama running on its usual port and a model already installed, add this line to the project's
`.crushrc`. This is Bash that Crush interprets at startup. The `provider` and `model` commands
belong in that file.

```bash
provider add laptop --type ollama --base-url http://localhost:11434/v1/
```

Run `crush models` in the project and look for `laptop/` entries. Launch `crush` and pick one with
`Ctrl+L`. If none appear, check that the server is listening and has a model to list.
[Automatic discovery](https://crush.charm.land/providers/local) also supports `llamacpp`,
`lmstudio`, `omlx` and `litellm`. Use the base URL expected by that server.

Omit the model list to discover models automatically. To customize one entry and keep the rest,
append the following if the server offers `qwen3:30b`.

```bash
provider add laptop --discover-models true
model add laptop/qwen3:30b --name "Local coder"
model large laptop/qwen3:30b
```

Explicit fields win over discovered ones. Set `--discover-models false` to list models entirely by
hand.

### Amazon Bedrock and Vertex AI Platform

| Service | How to make it appear | If authentication fails |
| --- | --- | --- |
| [Amazon Bedrock](https://crush.charm.land/providers/bedrock) | Set `AWS_BEARER_TOKEN_BEDROCK` or use AWS credentials, for example `AWS_PROFILE=work crush`. | For expiring SSO, add `provider add bedrock --aws-auth-refresh "aws sso login --profile work"` to retry in place. |
| [Vertex AI Platform](https://crush.charm.land/providers/vertex) | Export `VERTEXAI_PROJECT` and `VERTEXAI_LOCATION` and run `gcloud auth application-default login`. | Check the project, location and application credentials. For an explicit model, declare `provider add vertexai` first. |

The documented Bedrock integration runs Anthropic models with caching disabled.

### Provider and Model Commands

[Provider and model settings](https://crush.charm.land/providers/reference) have different update
rules. Repeating `provider add` merges flags, even on a built-in provider. Repeating `model add`
replaces that model's definition. Declare its provider first. Removing the provider also removes its
custom models.

- `model large` selects the main coding and summary model. `model small` handles work such as
  session titles, with the large model as fallback. Omit the ID to read a slot.
- `--context-window` measures how many tokens the model can work with. `--default-max-tokens` limits
  generated output. Set vision, thinking and reasoning levels to match actual capabilities.
- Model prices are per million tokens. For subscriptions, `--flat-rate true` on the provider turns
  off token cost estimates. Empty extra headers are omitted. `--extra-body` applies to
  OpenAI-compatible APIs.

## Configure

[Configuration](https://crush.charm.land/configuration) tells Crush what to load, how to display
work and when to ask before acting. A `crushrc` is an executable Bash script. Crush supplies its own
interpreter, including on Windows. You can start with no file and add only the settings a project
needs.

### Find the setting that wins

Run `crush dirs` from the directory where you launch Crush. Consider user-authored files in order of
increasing priority.

1. On Unix, system settings can live in `/etc/crush/crush.json`.
2. The global script normally lives at `~/.config/crush/crushrc` or
   `%USERPROFILE%\.config\crush\crushrc`. Check `XDG_CONFIG_HOME` if the location differs.
3. Inside Git, Crush checks the working directory and its parents up to the repository root. Nearer
   project settings win. Outside Git, it checks just the working directory for project files. Within
   a directory, `.crushrc` beats `crushrc` and Bash overrides legacy JSON.

Crush merges the files and warns when both formats occur together. JSON configuration is deprecated.
The built-in configuration skill can help convert it. Leave the JSON state in Crush's data
directories to the application.

**Review project configuration before launch.** Bash runs with your privileges. Legacy JSON can also
run `$(...)` in fields such as keys and URLs. These actions can happen before you see a permission
dialog. Use a container or VM for untrusted projects.

### Desktop notifications and permissions

In the trusted line counter project, add these lines to `.crushrc` and restart Crush.

```bash
option notifications auto
option ui diff unified
permissions allow view grep
permissions safe "go test ./..."
permissions block kubectl
```

Ask Crush to read the test file and run `go test ./...`. These tool calls can proceed silently. The
extra flag in `go test -v ./...` falls outside that approval. Only approve tests automatically where
you trust the code they execute.

[Desktop notifications](https://crush.charm.land/configuration/notifications) announce a pending
approval or a completed turn when the terminal reports that it lost focus. `auto` uses native alerts
locally and terminal escape sequences over SSH where available. Choose `native`, `osc`, `bell` or
`disabled` to override it.

[Tool permissions](https://crush.charm.land/configuration/permissions) distinguish what a model can
see from which commands need review.

| Rule | Effect |
| --- | --- |
| `permissions allow view` | Auto-approves that whole tool. |
| `permissions deny bash` | Hides the tool completely. Denial wins over allowance. |
| `permissions safe "go test ./..."` | Matches this exact shell command. Quote the whole line. |
| `permissions block kubectl` | Marks a command as dangerous. `permissions unblock kubectl` removes that classification. |

Simple reads such as `git status` can pass automatically. Pipelines, redirects, assignments,
substitutions and mutating arguments generally trigger review. This check can miss side effects.

| Interactive mode | Effect |
| --- | --- |
| `normal` (default) | Prompts where required and warns about dangerous commands. `--normal` restores prompts for a launch. |
| `plan` | Opens the planning agent, including in new sessions. |
| `yolo` or `-y` | Skips prompts and refuses dangerous commands. |
| `sysadmin` or `-yy` | Skips prompts and permits dangerous commands too. |

Set the default with `option default-mode plan`, for example. An already open shared workspace
retains its mode. `crush run` always uses the coding agent and keeps the dangerous-command block
unless explicitly passed `-yy` or `--sysadmin`.

### Themes and options

Press `Ctrl+P` and choose [Themes](https://crush.charm.land/configuration/themes). Browse previews
and press `Enter` to keep one or `Esc` to revert. Use `Ctrl+E` to edit and `Ctrl+S` to save.
Custom JSON palettes live under the global `themes/` directory. If a mouse or background
toggle seems to revert, check project settings before changing the global preference again.

The [options reference](https://crush.charm.land/configuration/options) covers the remaining
defaults. A boolean without a value means true, except that `option ui` and `option compaction`
always need a value. A list takes one item per call. Use `option reset skill-path`, for example, to
clear earlier entries before adding your own.

- **Long conversations.** Compaction summarizes older turns to make room for new ones. By default,
  it starts at 80% usage, or with 20,000 tokens left for windows above 200,000.
  `option auto-summarize-threshold 90` changes the trigger to 90% when automatic summaries are
  enabled.
- **What survives.** Compaction preserves the most recent 15% of the window verbatim by default.
  `tail-tokens` caps that choice at 25%. At 60% usage, older tool results can shrink to notes in the
  model's input while saved history stays intact. `option compaction observe-memory true` retains
  decisions and constraints at the cost of an extra small-model call each turn.
- **Slow requests.** `request-timeout` defaults to 60 seconds. Streams get at least five minutes for
  the first token, then the timeout measures inactivity. Zero waits indefinitely. Optional cache
  warming is off by default and sends requests during long tool runs.
- **Background work.** The default is 50 simultaneous jobs per session and 350 model steps per
  subagent turn. At that limit a subagent gets a final report without tools.
  `option subagents false` removes delegation tools.
- **Shell behavior.** The bundled Turtle utilities are the default. `option coreutils system`
  prefers installed commands with Turtle as fallback. `off` uses host resolution. The configuration
  script itself always uses Turtle.

A script runs in its own directory and processes lines in order. Relative `source` paths start
there. Later assignments can override an imported file. Quote variables with double quotes to expand
them once. A bad flag, invalid value or script running longer than 30 seconds prevents loading.

### MCP, LSP, Hook and Permissions Commands

The [command reference](https://crush.charm.land/configuration/commands) groups extensions by name.
For example, `lsp remove go` removes a language server declared earlier. For an external tool
server, `mcp add tracker --disabled true` keeps an existing definition without starting it.
Use a name for each hook so you can remove one without clearing the entire event.

### Prompt Overrides

Use a context file for extra project rules. A
[prompt override](https://crush.charm.land/configuration/prompts) replaces an entire prompt. Start
with the original template to preserve working directory, skills and context. The `coder`, `task`,
`plan` and `initialize` files use Go templates. `summary` and `title` are plain text.

For a one-off experiment in a local session, create a title prompt and launch from its directory.

```bash
printf '%s\n' 'Name this session in five words. Return the title alone.' > title.md
crush --prompt title=./title.md
```

Start a conversation and check the generated title. To keep the override, put
`option prompt title ./title.md` in the adjacent `.crushrc`. The flag wins and resolves paths from
the launch directory. Configured paths start beside their config file. A missing file, invalid
template or unknown prompt name fails at startup. With a server, close other sessions in that
directory before requesting different prompts.

[Config: Future Work](https://crush.charm.land/configuration/future) proposes live reconfiguration
from the agent's shell, separate versioned state files and a visible tool that always rejects calls.
Today, edit the script and restart to change persistent settings. Use `permissions deny` to hide a
tool.

## Integrations

Integrations change what Crush can see and do. Use an MCP server to call an outside service, a
language server to understand code, a skill to teach a repeatable procedure, a channel to receive
events or a hook to run a check at a specific moment. The distinction matters when a rule must run
every time. A user or model chooses a skill. A matching hook runs automatically.

### MCPs

The [Model Context Protocol](https://crush.charm.land/integrations/mcps) (MCP) lets a server
advertise tools to the agent. In `.crushrc`, use `mcp add` with a unique name. The default `stdio`
transport starts a local program using `--command`, repeated `--args` and `--env` pairs. Remote
`http` and `sse` transports take a URL and optional headers. SSE means Server-Sent Events, a stream
of updates over HTTP.

For example, with a Linear account, register its HTTP endpoint and enable interactive authorization.

```bash
mcp add linear --type http --url https://mcp.linear.app/mcp --oauth true
```

Restart, complete sign-in and ask for a list of your issues. If registration fails, check whether
the server requires a pre-registered application. In that case supply `--oauth-client-id`, the
appropriate secret from the environment and the registered callback port. If startup exceeds the
10-second default, adjust `--timeout`.

- Repeat `--enabled-tools` to expose only named tools or `--disabled-tools` to hide specific ones.
  `--disabled true` retains a server definition without starting it.
- If a server never issues a session ID and rejects subscriptions, `--sessionless true` skips the
  stream used to announce changed tools, prompts and resources. You lose those live updates.

### LSPs

A [Language Server Protocol](https://crush.charm.land/integrations/lsps) (LSP) server reports
diagnostics about the code. With `gopls` on the executable search path and a `go.mod` present, Crush
normally detects the Go project. For explicit control, use these two lines together.

```bash
option auto-lsp false
lsp add go --command gopls --options '{"gofumpt":true}'
```

Restart and ask Crush to check a Go file for diagnostics. If nothing appears, verify the executable
and project marker. Crush fills missing settings for known servers. For others, set `--filetypes`
and `--root-markers`. `--init-options` supplies initialization data, while `--options` supplies the
server's own settings.

### Agent Skills

An [agent skill](https://crush.charm.land/integrations/skills) is a directory with a `SKILL.md` that
loads instructions on demand. For a repeatable review you initiate yourself, save this file at
`.agents/skills/check-lines/SKILL.md`.

```markdown
---
name: check-lines
description: Review line-count behavior on small input files.
user-invocable: true
disable-model-invocation: true
---

Read the tests. Report which of the following cases lack coverage.
Check an empty file, one newline, two blank lines and a final line without a newline.
Do not edit files.
```

Restart and choose `project:check-lines` from `Ctrl+P`. The model receives the instructions when you
invoke them. Remove `disable-model-invocation` if it should choose the skill itself. Use
`option disable-skill check-lines` to hide it entirely.

Crush also checks `.crush/skills`, `.claude/skills` and `.cursor/skills`. Global skills, for example
under `~/.config/crush/skills`, appear with `user:`. Repeat `option skill-path` to add folders.
`option global-skill-path` replaces the default global directories, and `CRUSH_SKILLS_DIR` takes
priority over that option.

### Channels (experimental)

A [channel](https://crush.charm.land/integrations/channels) lets an MCP server initiate a turn. The
server must advertise `claude/channel` and emit `notifications/claude/channel`. For a configured
server called `ci`, launch `crush --channels server:ci` or add `--channel true` to its declaration.
Check the Channels panel. Treat the event body as untrusted even though Crush supplies the source
name and escapes the content.

A local event reaches the active session or starts one. A shared server delivers it once, favoring
the most recently updated viewed session when clients differ. With no clients, it uses the
workspace's latest session or creates one. A headless workspace can therefore act while nobody is
watching.

Replies normally stay in the terminal unless the model calls a send tool. `--channel-reply` can
route the final answer to a user or group based on event metadata. Set the route's `tool` and
`target_param` carefully. Calling a route tool or one listed in `suppress_tools` suppresses the
automatic reply and avoids sending twice.

### Hooks

A [hook](https://crush.charm.land/integrations/hooks) runs a command when an event occurs. To catch
one common mistake, block a bare `go test` in the example project so the agent sees a reminder to
test subpackages. Put this in the project's `.crushrc`.

```bash
hook add PreToolUse --name all-packages --matcher '^bash$' \
  --command './check-tests.sh'
```

Save the following as `check-tests.sh` in the project root, then run `chmod +x check-tests.sh` on
Unix. Launch Crush from that directory.

```sh
#!/bin/sh
if [ "$CRUSH_TOOL_INPUT_COMMAND" = "go test" ]; then
  echo 'Use go test ./... to include subpackages.' >&2
  exit 2
fi
exit 0
```

Ask the agent to run exactly `go test`. The tool call should stop with the reminder. The agent can
retry with `go test ./...`, which passes through to the normal permission rules. This checks one
literal spelling. To remove just this hook, use `hook remove PreToolUse --name all-packages`.
Omitting the name clears that event.

#### Execution model

The [execution model](https://crush.charm.land/integrations/hooks/execution) resolves hook commands
from the working directory. Use absolute paths for global hooks. Inline commands run in the embedded
shell. A shebang such as `#!/bin/sh` requires an available interpreter. Invoke PowerShell scripts
explicitly with `pwsh -File`.

Crush matches regular expressions against tool names, deduplicates identical commands, runs matches
concurrently and combines results in configuration order. Tool events include subagents. Turn events
cover only the main agent. The default timeout is 30 seconds. A missing command or timeout normally
logs a warning and lets processing continue. On versions supporting `--on-error deny`, a
`PreToolUse` guard can instead block on failure.

#### Input & Output

[Hook input](https://crush.charm.land/integrations/hooks/input-output) includes the event, session
ID and working directory as JSON on standard input. Tool events add `tool_name`, `tool_input` and
`tool_use_id`. For a simple check, read `CRUSH_TOOL_INPUT_COMMAND` or `CRUSH_TOOL_INPUT_FILE_PATH`.
Use single quotes around inline commands to defer expansion until the hook runs.

| Before a tool call | Result |
| --- | --- |
| Exit 0 silently | Leave the permission decision to Crush. |
| Print `{"decision":"allow"}` and exit 0 | Approve without a prompt unless another hook denies or halts. |
| Exit 2 with an explanation on standard error | Block this call. The model can try another approach. |
| Exit 49 | Stop the turn and return control to the user. |
| Another nonzero exit | Usually a warning. A valid JSON verdict still counts. |

#### Examples and reference

A rewrite need not approve anything. This
[example of hook output](https://crush.charm.land/integrations/hooks/examples) changes only the
command. An existing timeout on the tool call survives.

```json
{"updated_input":{"command":"go test ./..."},"context":"Include all Go packages."}
```

The [event reference](https://crush.charm.land/integrations/hooks/reference) explains which fields
apply. A single denial overrides any approvals. A halt ends the turn. Patches merge at the top level
in file order, so later values replace earlier ones, including entire nested objects. A blocked call
discards the patches.

- `PostToolUse` can replace the model's view with `updated_output`. The last replacement wins. A
  denial here is feedback because the action already happened. `PostToolUseFailure` supports context
  or a halt.
- `PermissionRequest` and `PermissionResult` only observe actual dialogs. Session and turn
  start/end, `Interrupt`, `StopFailure` and `PostCompact` are observational too. All `SessionEnd`
  hooks share two seconds.
- `PreCompact` can prevent summarization. Blocking automatic compaction ends the turn with history
  intact. Send another message to continue.

[Hooks: Future Work](https://crush.charm.land/integrations/hooks/future) describes file references
through `context_files` and blocking or rewriting a user's prompt. Neither is available through
today's `TurnStart` event.

## Plugins

A [plugin](https://crush.charm.land/plugins) packages provider or tool declarations in a Bash file
that Crush loads at startup. Use one when the same setup belongs in several projects or when the
agent needs a new callable command. Review the script first. It runs with your account's
permissions, even before anyone asks the agent to use a tool.

Crush runs visible `*.sh` files alphabetically in `~/.config/crush/plugins/` and then
`.crush/plugins/`, including one directory level below each. Project plugins take precedence over
global plugins. A plugin can change a provider defined in global configuration. Global tool
overrides are reapplied after plugins. Project `crushrc` settings can override plugins directly.

For a reviewed GitHub repository, substitute its owner, repository and tag in
`crush plugin install owner/repo@tag --project`. Without `--project`, installation is global. Only
root-level shell scripts are installed.

- `crush plugin list --json` reports pinned commits. `crush plugin update owner/repo` moves the pin
  and removes scripts the upstream repository dropped.
- An update preserves local edits. Review them before using `crush plugin trust owner/repo` to
  accept them. `crush plugin update owner/repo --force` discards edits. Uninstall with
  `crush plugin uninstall owner/repo`.

### Provider plugins

A [provider plugin](https://crush.charm.land/plugins/providers) can reuse the `provider add` and
`model add` lines from [Providers](#providers). Put those lines in a plugin file instead of
duplicating them in each project. With API-key authentication, read the key from the environment.
For browser sign-in, supply the issuer, client ID and scopes with `--oauth-*` flags and run
`crush login` with the provider ID.

Crush discovers endpoints from the issuer, tries a browser callback and can fall back to a device
code over SSH. It saves and refreshes tokens. A provider in the picker may still need sign-in before
it can return the models your account can use.

### Tool plugins

A [custom tool](https://crush.charm.land/plugins/tools) gives the coding agent a named operation. To
compare newline counts with line counts, use the [first exercise](#try-a-change-you-can-check)
or create the same input with `printf 'oak\nelm' > trees.txt`. Create `.crush/plugins/` and save
the following as `.crush/plugins/fixtures.sh` in that project.

```bash
tool add fixture_newlines \
  --description "Count newline characters in the trees.txt test fixture" \
  --title "Count fixture newlines" \
  --command 'wc -l < trees.txt'
```

Restart Crush and ask it to call `fixture_newlines`. Check the command and approve it once. On the
original `trees.txt`, the tool should report `1`. The program counts two lines because the second
has no terminating newline. A missing file produces a nonzero exit. Check that `trees.txt` is in the
project directory. A malformed plugin can stop startup itself. Use `crush --clean` to isolate it.

### Provider Plugin Reference

The [provider flags](https://crush.charm.land/plugins/provider-reference) handle four common
differences between services.

| Need | Configuration and consequence |
| --- | --- |
| Special login | Override the discovered endpoints, callback URI or token headers. `--oauth-token-encoding json` switches from the default form encoding. |
| Quota | Point `--usage-url` at the report. `crush usage` treats remaining values up to 1 as fractions and larger values as amounts. For a percentage already spent, use `--usage-spent-percent`. |
| Gateway | For `messages` or built-in Gemini, supply both `--gateway-request` and `--gateway-response` as jq transformations. A plain response returns a body. A stream returns an array of events per input event. |
| Rich model list | Pair `--catalog-url` with `--catalog-program`. The jq program returns an array of models with IDs. A failed fetch leaves declared models available. Invalid jq stops startup. |

Catalog and quota requests carry credentials, so check the destination. Catalog discovery has a
three-second budget. Explicit fields take priority, but a false boolean cannot remove a capability
supplied by the catalog. Filter unwanted models in the program. Where model families have separate
limits, `--usage-model-group` maps ID prefixes to quota groups. Unmatched IDs show no meter.

### Tool Plugin Reference

Use the [tool flags](https://crush.charm.land/plugins/tool-reference) to control the interface the
model sees.

- Choose a unique name up to 64 characters starting with a letter or underscore. Avoid built-ins and
  the `mcp_` prefix. Use lowercase shell identifiers for parameters and actions.
- `--param word "Word to find" --required word` defines a required string. Quote `"$word"` inside a
  single-quoted command so the value expands at call time. Use `--schema` for structured input. The
  full JSON arrives on standard input and in `CRUSH_TOOL_INPUT`.
- The tool runs in the project. Standard output becomes the result, long output can be shortened and
  errors include the exit code and both output streams. The default timeout is 60 seconds.
  `CRUSH_PLUGIN_DIR` locates adjacent helpers.
- `tool action` groups related operations. Shared parameters belong to the tool. Each action can
  override the command and permission. For a tool named `issues`, `permissions allow issues:read`
  pre-approves only the read action. Session approvals also apply per action.
- `--title` and `--summary` accept Go templates. Use `plural` for counts or `truncate` for previews.
  To disable a tool from another file, use `tool add fixture_newlines --disabled true`.
  `tool remove` applies within the declaring file.

Only the main coding agent receives custom tools. A planning or read-only helper cannot call them.

## Advanced

Crush keeps project state in a workspace, a running copy of the project's sessions, settings and
connected tools. A session is one conversation inside it. Knowing which state is shared helps when
you open a second terminal, set project conventions or investigate what the model saw.

### Sharing a workspace across clients

With [a shared server](https://crush.charm.land/advanced/sessions), clients using the same resolved
`--cwd` share history, permissions and language and tool servers. Each starts in a fresh session by
default. To see a conversation live, press `Ctrl+S` and choose it. `IsBusy` describes work in
flight. `AttachedClients` counts viewers.

The first client fixes the workspace's permission mode, debugging and data directory. Later launch
flags cannot change them. Changing the permission mode inside the terminal interface affects the
whole workspace. If two viewers see an approval request, the first answer resolves both dialogs.

### Initialization

[Project initialization](https://crush.charm.land/advanced/initialization) inspects the repository
for build steps and conventions and writes instructions to `AGENTS.md` by default. Review the result
against commands you can run. To put new instructions elsewhere, set
`option initialize-as docs/CONVENTIONS.md` before initialization and make the custom path
discoverable.

To supply your own rules, create `docs/` in the line counter project. Save the following as
`docs/CONVENTIONS.md` and add `option context-path docs/CONVENTIONS.md` to `.crushrc`.

```markdown
Run `go test ./...` before proposing a change.
A final line counts even when the input lacks a trailing newline.
```

Start a fresh session and ask which test command to run and how to count the last line of
`trees.txt`. Expect both rules in the reply. If either is missing, confirm the project's location
with `crush dirs` and check whether you started with `--clean`.

### Global context files

By default, [global instructions](https://crush.charm.land/advanced/global-context) come from
`~/.config/crush/CRUSH.md` for Crush-specific preferences and `~/.config/AGENTS.md` for shared
conventions. The first `option global-context-path` replaces both defaults. Repeat it to keep either
file or add more. A directory includes Markdown files recursively.

Project `option context-path` adds to defaults such as `AGENTS.md`, `CRUSH.md`, `CLAUDE.md` and
`.github/copilot-instructions.md`. Crush honors `.gitignore`. Add Git-style patterns to
`.crushignore` in a project or subdirectory to exclude additional paths from discovery.

### Attribution Settings

[Attribution](https://crush.charm.land/advanced/attribution) has two independent switches. The
default `assisted-by` commit trailer identifies the model.
`option attribution-trailer-style co-authored-by` credits Crush as a coauthor, while `none` removes
the trailer. `option attribution-generated-with false` separately removes the generated-with line
from commits and pull requests.

### Logging

[Project logs](https://crush.charm.land/advanced/logging) normally live in `.crush/logs/crush.log`.
Run `crush logs` for the last 1,000 lines, `crush logs --tail 50` for a shorter sample or
`crush logs --follow` while reproducing an issue. Use `crush --debug` for a diagnostic run.
`option debug-lsp true` adds language server details.

### Metrics

Charm describes [usage metrics](https://crush.charm.land/advanced/metrics) as metadata linked to a
device hash, excluding prompt and response text. Hyper usage can be associated with an account. To
opt out, set `option metrics false`, `CRUSH_DISABLE_METRICS=1` or `DO_NOT_TRACK=1`. This setting
concerns Crush telemetry. The selected model provider still processes your requests.

### Provider Auto-Updates

Crush normally refreshes its [provider catalog](https://crush.charm.land/advanced/provider-updates)
from Catwalk. Set `option provider-auto-update false` or `CRUSH_DISABLE_PROVIDER_AUTO_UPDATE=1` to
control when it changes. `crush update-providers` fetches the list manually and accepts a custom
base URL or a local JSON file. `CATWALK_URL` changes the default source.
`crush update-providers embedded` restores the list shipped with the binary.

### Secret Redaction

The [documented redaction feature](https://crush.charm.land/advanced/secret-redaction) replaces
recognized keys, passwords and tokens with placeholders before showing tool results to the model. It
covers subagents, MCP results, errors, live shell output, background reports, `!` commands and text
attachments. The original files and environment retain their values.

For example, an edit can preserve a hidden database password while changing the hostname. `write`,
`edit` and `multiedit` restore matching placeholders and reject unknown ones for that file. IDs
reveal repeated values within a run and change on restart.

Detection uses patterns and can miss unusual credentials. Keep secrets out of prompts. The docs
describe redaction as on by default, but the local v1.0.0 build rejected the `redact-secrets`
option. Verify support before relying on it.

## Server

[Client/Server Mode](https://crush.charm.land/server) moves the agent, database and connected tools
into a shared process. The terminal becomes one HTTP client. Choose this mode when several windows
or an editor need the same running project. Local mode is the default and keeps everything in one
process.

### Starting and stopping

Run the following in two terminals pointed at the same trusted project directory. Use `Ctrl+S` in
the second one to select the first window's session.

```bash
CRUSH_CLIENT_SERVER=1 crush
```

Both windows should see the same conversation. If they show different session lists, compare the
resolved directories and server addresses. `CRUSH_CLIENT_SERVER` accepts `1` or `true` to enable the
feature. `0` overrides `option experimental client-server true` for one launch.

[Server lifetime](https://crush.charm.land/server/operations) depends on how it started.

| Startup | When the last client leaves | When the server exits |
| --- | --- | --- |
| A client starts it automatically | An orderly exit releases the workspace. A dropped connection normally gets 10 seconds to reconnect. Closing the workspace cancels its work. | Normally 60 seconds after the last workspace closes. |
| You run `crush server` | A disconnect can leave work running. Explicitly release the workspace when finished. | Stop it yourself with `Ctrl+C` or `SIGTERM`, or request shutdown when idle. |

A startup lock prevents two terminals from launching competing servers. A client normally waits two
minutes for a new server and ten seconds for one already running. Set
`CRUSH_SERVER_READY_TIMEOUT=30s` to change both. `CRUSH_SERVER_IDLE_TIMEOUT` and
`CRUSH_SERVER_DETACH_GRACE` take seconds without a suffix. Invalid values fall back to defaults.

On Unix, `SIGHUP` reloads configuration files. A workspace with invalid changes keeps its previous
settings and logs the error. To pick up a replacement binary, close open workspaces so that the old
server can exit. A reconnecting client can reopen a lost workspace from disk, but if the server
died, start another client or server to bring it back.

### Server Configuration

[Server settings](https://crush.charm.land/server/configuration) affect everything a client can
access. Prefer the default Unix socket on macOS and Linux or a named pipe on Windows. Run
`crush server --help` to find the actual address on your version. Use the same `--host` on both ends
for a custom address. The v1.0.0 build checked here rejected `--dial` and `--allow-remote`.
Its API specification also omitted some routes in the online manual, including `/terminals`
under a workspace. The exercise below uses a local Unix socket.

- **Environment.** The backend inherits the launching terminal's environment once. Restart it after
  changing a provider key or `PATH`. A second window's virtual environment won't replace the
  server's. Commands entered with `!` also inherit the environment of the client that opened the
  workspace.
- **TCP.** Start a TCP server yourself. Clients skip automatic startup and version replacement over
  TCP. Anyone who can connect may be able to run commands as you. TCP can be open even to other
  users on the same host. The documented token feature requires the same `CRUSH_SERVER_AUTH_TOKEN`
  of at least 16 characters in both shells, outside Crush configuration. Check support first. Health
  and API documentation remain public.
- **Remote access.** TCP carries the token in clear text. Keep the listener on loopback and use an
  SSH tunnel. Connecting to an untrusted endpoint risks disclosing environment values. On builds
  with `--dial`, a server can instead make an outgoing WebSocket connection to an authenticating
  bridge. Use `wss://` and `CRUSH_SERVER_DIAL_TOKEN`. `--dial` and `--host` are mutually exclusive.

### Troubleshooting

For [startup and connection failures](https://crush.charm.land/server/troubleshooting), check the
folder for that address under `~/.cache/crush` or `CRUSH_CACHE_DIR`. Read `client.log` for
connection attempts, `stderr.log` for startup failures and `crush.log` for the server. A wrong token
requires matching shell values. If another server holds `.crush/crush.lock`, connect to the address
in the error or close that workspace on the other server. Leave the lock in place.

### Server API

The [HTTP API](https://crush.charm.land/server/api) uses a client ID to represent your process.
A workspace ID identifies the open directory. A session ID identifies the
conversation. Give each submitted turn a separate run ID to correlate the result, especially when
other prompts are queued.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Crush server
    C->>S: Open workspace with path and client ID
    S-->>C: Workspace ID
    C->>S: Open event stream
    C->>S: Create session and select it
    C->>S: Send prompt with session ID and run ID
    S-->>C: HTTP 202 Accepted
    opt Tool needs permission
        S-->>C: Permission request on stream
        C->>S: Full request and user decision
    end
    S-->>C: Message updates on stream
    S-->>C: run_complete with matching run ID
    C->>S: Close stream and release workspace
```

HTTP 202 confirms acceptance. The answer arrives separately on the event stream.
Keeping the stream open also tells the server the client is present.

#### Workspaces

For a local exercise, use Bash, `curl`, `uuidgen` and `jq` on macOS or Linux with a configured
provider. Close any other server's workspace for this project. If you need `jq` on a Mac with
Homebrew, run `brew install jq`. From the project root, create a private socket directory and start
a dedicated server in the background.

```bash
demo=$(mktemp -d /tmp/crush-demo.XXXXXXXX)
sock="$demo/server.sock"
crush server --host "unix://$sock" &
server_pid=$!
```

Wait for startup. In the same shell, check the version,
[open the workspace](https://crush.charm.land/server/api/workspaces) and attach a stream. If the
version request fails, check the address and startup log first.

```bash
base=http://crush/v1
curl -fsS --unix-socket "$sock" "$base/version"
client=$(uuidgen)
body=$(jq -n --arg c "$client" --arg p "$PWD" '{client_id:$c,path:$p}')
ws=$(curl -fsS --unix-socket "$sock" -d "$body" "$base/workspaces" | jq -er .id)
root="$base/workspaces/$ws"
curl -fsSN --unix-socket "$sock" "$root/events?client_id=$client" > "$demo/events" &
stream_pid=$!
```

Use one random client ID per process. The path must exist on the server. Open the stream within 30
seconds. The first request sets workspace defaults. A later opener must supply matching channels.
The URL host `crush` is a placeholder because the socket determines the destination.

#### Events

[Server-Sent Events](https://crush.charm.land/server/api/events) carry a JSON `data:` line and a
blank line. Live events have an `id:`. Initial snapshots of pending prompts, viewers and theme may
lack IDs. Inspect `"$demo/events"` with `tail` during the exercise.

- Replace messages by ID as updates arrive. Each update contains the whole message. Shell progress
  is also cumulative, up to the latest 64 KB. Fetch the session directly for accurate busy and
  viewer counts.
- Remember the last event ID as an opaque string. Heartbeats arrive every 15 seconds. After 45
  seconds of silence, reconnect with `Last-Event-ID` or `last_event_id`. Gaps in numbering can
  reflect events for other viewers.
- Replay retains at most 1,000 events, five minutes or 16 MB. On `resync`, fetch the current
  sessions, messages and pending prompts again. Deduplicate requests by ID. On a missing workspace,
  open it again and use its new ID.

#### Sending a prompt

Check readiness, create a session and tell the server which conversation this client is viewing. An
open stream is required for `current-session`. If `is_ready` is false, set up the provider before
continuing. After configuring one through the API, post to `/agent/init`.

```bash
curl -fsS --unix-socket "$sock" "$root/agent" | jq .is_ready
sid=$(curl -fsS --unix-socket "$sock" -d '{"title":"Check line counts"}' \
  "$root/sessions" | jq -er .id)
curl -fsS --unix-socket "$sock" -d "$(jq -n --arg s "$sid" '{session_id:$s}')" \
  "$root/current-session?client_id=$client"
```

[Submit a turn](https://crush.charm.land/server/api/prompts) that needs no file access. This step
uses the configured model.

```bash
run=$(uuidgen)
printf 'Waiting for run %s\n' "$run"
body=$(jq -n --arg s "$sid" --arg r "$run" \
  '{session_id:$s,run_id:$r,prompt:"Explain why wc -l can miss the last line. Use no tools."}')
curl -fsS --unix-socket "$sock" -d "$body" -w '%{http_code}\n' "$root/agent"
tail -n +1 -f "$demo/events"
```

Expect `202` and then `run_complete` for your run ID. Check `text`, `error` and `cancelled`. Stop
`tail` with `Ctrl+C` after that event. A busy session queues later prompts. `prompt_queue_changed`
includes an overall count that can include internal work. `agent_event` can report retries. Closing
the HTTP request leaves a run active. To stop it, post to `/agent/sessions/{sid}/cancel` under the
workspace.

An interactive client also has to handle requests that can pause a run.

- On `permission_request`, show the command, parameters and any danger explanation. Post the
  complete request as `permission` with `action` set to `allow`, `allow_session` or `deny` to
  `/permissions/grant`. Sending just an ID fails. A false `resolved` can mean another viewer already
  answered.
- Answer a current question batch together at `/questions/answer`, or dismiss it with
  `/questions/cancel`. The server can apply an old answer to the currently waiting batch. Check
  `/prompts/pending` after reconnecting. Selecting an empty session suppresses questions and
  permissions. A client that never selects one can receive all of them.
- SSH and GPG requests go to capable clients in the workspace. Answer or cancel by request ID. A
  security key touch requires the person at the server. For server-hosted terminals, use
  `terminal_view=1` on the stream. Add `terminal_host=1` if the client can also handle credential
  requests. Alone, that flag advertises local terminal hosting.
- Agent terminals require interactive initialization. The server runs one terminal at a time. Fetch
  `/terminals` first, then follow events. Read `/terminals/{tid}/screen` with `after` and `wait` for
  changes. Send ordered input only when the user has control. A private user terminal keeps its
  output out of the session.

Finish the exercise in the same shell. Close the stream, release this workspace, retire the client
ID and stop only the demo server. The temporary events file can contain conversation text, so remove
it when finished.

```bash
kill "$stream_pid"
wait "$stream_pid" 2>/dev/null || true
curl -fsS --unix-socket "$sock" -X DELETE "$root?client_id=$client"
curl -fsS --unix-socket "$sock" -X DELETE "$base/clients/$client"
kill -TERM "$server_pid"
wait "$server_pid"
```

#### Host applications

An [editor or other host](https://crush.charm.land/server/api/host-applications) can post a
temporary workspace-wide theme to `/theme`. Send `{"theme":null}` to restore Crush's colors. After
the agent is ready, post `open_files`, `active_file` and `line` to `/host-context` to explain what
"here" means. An empty body clears it. A session note at `/agent/sessions/{sid}/notes` reaches the
next turn without starting one or appearing in chat.

#### Endpoints

Consult the [endpoint index](https://crush.charm.land/server/api/endpoints) for methods. On the
running server, `/v1/docs/` and `/v1/docs/openapi.json` describe that build. Treat a missing
`protocol_version` as zero. New endpoints can appear without a protocol version change.

| Task | Route under `/v1/workspaces/{id}` |
| --- | --- |
| Inspect history | `GET /sessions/{sid}/messages` or `/sessions/{sid}/history` |
| Review a proposed summary | `POST /agent/sessions/{sid}/summarize/preview`, then post the returned preview to the same URL with `/accept` appended. |
| Find project files | `GET /files?query=main&limit=20` searches saved, visible paths. |
| Check available integrations | `GET /lsps`, `/mcp/states`, `/skills` or `/commands` |
| Update preferences | `POST /config/set` accepts only the listed UI, notification and default mode keys. Executable settings stay in server configuration files. |

A saved command is a Markdown prompt. For instance, `.crush/commands/review.md` containing
`Review $FILE for missing tests.` appears as `project:review`. A client reads `/commands`,
substitutes each argument and submits the result as an ordinary prompt.

Most errors carry a JSON message. Fix invalid input on `400`, credentials on `401` and disallowed
settings on `403`. A plain-text `404` can mean an unknown route. On `409` check the stream, busy
state or client ID. `413` indicates excess size. Limits are 64 MiB generally, 1 GiB for prompts and
64 KiB for themes. A `503` means the server is shutting down.

## Reference

The command-line interface lets you choose a project and session, send a one-off prompt or connect
an editor. The main choice is whether you want an interactive conversation or a single result that
another program can read. Server mode also affects which process handles the command.

### Commands

With a configured model, try this in the example project. The first command checks the available
flags. The second sends one request and exits after printing a reply.

```bash
crush run --help
crush run "Explain the difference between counting lines and counting newlines. Use no tools."
```

Expect an explanation of the unterminated final line. If you see a connection error, check
[how commands select a server](https://crush.charm.land/reference/cli). With client/server mode
enabled, `crush`, `login`, `logout` and supported editor clients can start a backend. `crush run`
uses an existing server or runs locally if none exists. An unresponsive server produces an error. An
idle outdated server can be replaced.

`crush session` also uses an existing server and otherwise reads the local project database.
`crush stats` always reads disk. Server-mode `crush logs` includes client and backend output.
`crush logout` can create a `.crush` directory where you run it.

### Environment Variables

[Environment variables](https://crush.charm.land/reference/environment-variables) can change what
Crush loads before a model is selected. Export a variable in your shell or `crushrc`, or use the
top-level `env` object in legacy JSON. In server mode, put process-wide provider settings such as
`AWS_PROFILE` in global configuration or the server's launch environment. Project exports reach that
project's commands, hooks and MCP and LSP processes.

| Variable | Controls |
| --- | --- |
| `CRUSH_GLOBAL_CONFIG`, `CRUSH_GLOBAL_DATA` | Global configuration and application state locations |
| `CRUSH_DATA_DIR`, `CRUSH_CACHE_DIR` | Per-project state and cache location |
| `CRUSH_SKILLS_DIR` | Replacement for the default global skill directories |
| `CRUSH_VERSION` | Running version inside `crushrc`, sometimes prefixed with `v`, or `devel` |
| `NERDFONT` | Font glyph setting, ahead of terminal UI configuration |
| `GOMEMLIMIT`, `GOGC` | Go's soft memory limit and garbage collection target. Setting `GOGC` also disables Crush's default memory limit. |

### CLI Reference

Use `crush --help` or `crush <command> --help` to compare the
[CLI reference](https://crush.charm.land/reference/cli-reference) with your build. Uppercase and
lowercase short flags have different meanings.

| Intent | Command or flag |
| --- | --- |
| Open a project or relocate its state | `crush -c path` selects the working directory. `-D path` selects project data. |
| Resume a conversation | `crush -C` resumes the latest. `crush -s ID` selects one. |
| Inspect the setup | `crush dirs`, `crush models`, `crush logs --follow` or `crush -d` |
| Select a backend | `-H address` or `--host address` |
| Restore approval prompts | `--normal` overrides an automatic approval default for a fresh interactive launch. |
| Try a prompt replacement | Repeat `--prompt name=path` for different prompts. |

Use `crush --clean` to test a startup problem with temporary configuration and state. It skips saved
sessions, extensions, custom commands and context files. Environment credentials and ignore rules
still apply. Its temporary state disappears on exit. It cannot be combined with `--data-dir`,
`--host`, `--session` or `--continue`.

On builds with `crush acp`, an editor can start Crush over standard input and output using the Agent
Client Protocol. Sign in with `crush login`. For Zed, merge this entry into `settings.json`.

```json
{
  "agent_servers": {
    "Crush": {"type": "custom", "command": "crush", "args": ["acp"]}
  }
}
```

JetBrains uses `~/.jetbrains/acp.json` with the same entry minus `type`. Each editor thread is a
session. Keep standard output free for protocol messages. Debug output goes to standard error.

For older databases, the documented `crush session vacuum` rewrites the database once so future
deletions can release disk space. Allow room for a full copy. Close other Crush sessions using the
project and run it outside client/server mode. Check `crush session --help` for availability first.
The v1.0.0 build checked here did not list `vacuum`.
