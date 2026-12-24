# Agentic Coding with Claude Code

By Eden Marco

## Preface

A coding agent is a program that lets a model take an action, examine what happened and choose
another action. Each decision depends on what the program shows the model. Eden Marco follows that
idea from the first prompt in a terminal to automated code reviews and teams of agents. The skill
to practice throughout is deciding **what the next decision requires, who should make it and what
evidence would show it was right**.

The book assumes experience with Git, a shell, Python or TypeScript, environment variables,
language models and retrieval. Have Claude Code access, Node.js and npm for HookHub, the Next.js
project that ties together the early chapters. Later exercises use GitHub CLI, Actions, Cursor
and Claude Desktop. Packt supplies a code bundle (chapter 12) and
[color figures](https://packt.link/gbp/9781806022595).

Commands and interface labels follow the March 2026 edition. The author draws on public material
and his own experiments. Treat his accounts of internal prompts and routing as models of observed
behavior. The compact practice exercises below adapt the book's examples.

## Chapter 1: Context Engineering

**Context** is everything the model can use when it chooses its next action. The context window
is the finite amount it can consider at once. **Context engineering** is deciding what enters that
window, what stays and what can leave. A good initial prompt helps the first decision. By the fifth
decision, a failed command, an old assumption or the absence of a needed tool can matter more.

### Follow one turn through the system

The **agent harness** is the software that runs the loop. It selects instructions and tools, checks
permissions, runs calls and handles errors. A model that can look up a single failing test needs
less material up front than one that must infer the cause from a pasted build log.

```mermaid
flowchart LR
    A[Task and saved rules] --> B[Select context]
    B --> C[Model chooses]
    C -->|Tool request| D[Check and execute]
    D --> E[Result or error]
    E --> B
    C -->|Enough evidence| F[Respond]
```

The return arrow explains why a longer window alone cannot solve the problem. Each result costs
time and tokens to process. Quality can decline well before the window fills. Diagnose the failure
before adding more material.

| Symptom | What happened | Response |
|---|---|---|
| Poisoning | A guessed database column becomes a premise for later edits. | Read the schema and replace the false premise. |
| Confusion | An example from a different service steers the implementation. | Remove the irrelevant example. |
| Clash | Two instructions name different test runners. | Resolve which rule applies here and correct the source. |

### Choose among four ways to manage context

- **Write** stable knowledge where the next session can find it. Commit team conventions in
  `./CLAUDE.md`. Keep cross-project preferences in `~/.claude/CLAUDE.md`. Use `/memory` to inspect
  the scope. A personal shortcut makes a poor team requirement.
- **Select** only what matters now. Directory-specific guidance, explicit `@` references and tools
  that fetch evidence on demand all help. Editing calls for nearby style examples. Running a build
  calls for the project's scripts.
- **Compress** a useful conversation with `/compact`. Check that decisions and exceptions survived.
  Use `/clear` to abandon a bad line of inquiry. It clears conversation history while retaining
  persistent memory, so a bad rule in a file can resurface.
- **Isolate** noisy research in a subagent, a worker with a separate context window. Give it a
  question and ask for a short conclusion with evidence. A worker returning its entire transcript
  defeats much of the benefit.

### Try a repeatable import

In a disposable Git checkout, start on a branch named `feature/payment-retry`. Run this shell
example twice from the root. It adapts Marco's branch-based selector.

```sh
mkdir -p context
printf '%s\n' 'Reuse the payment ID when retrying.' > context/payment.md
touch CLAUDE.md
case "$(git branch --show-current)" in
  feature/payment-*)
    ref='@./context/payment.md'
    grep -qxF "$ref" CLAUDE.md || printf '%s\n' "$ref" >> CLAUDE.md
    ;;
esac
grep -cxF '@./context/payment.md' CLAUDE.md
```

Expect `1` both times. Exact whole-line matching prevents duplicate imports. In a fresh session,
ask how a retry should identify the payment. A count of one proves the file was written. The
answer tests whether the instruction reached the model.

The book also selects by keywords when a prompt arrives. **Adding the right context and removing
obsolete context are separate jobs.** Switching topics will never remove an appended line. Attach
a note to one request if its relevance is temporary.

### Give judgment a boundary

A system prompt sets durable expectations for the agent. Marco's bakery assistant checks an order,
identifies the underlying problem, offers a remedy within policy and confirms the next step. A
refund outside policy goes to a person. That boundary works across novel complaints. "Be helpful"
leaves authority undefined, while requiring three questions wastes time when the order record
settles the matter. If every branch is fixed in advance, encode it in ordinary software.

## Chapter 2: The Gist of Claude Code

Claude Code is a coding agent that works in a project directory, where it can read files, run
commands and propose edits. **Spec-driven design** gives it a written description of a successful
result before it starts changing code. Build one small page to learn which facts Claude can discover
from the repository, which decisions you must supply and how to check what a user actually sees.

### Start from a known working page

HookHub catalogs open-source Claude Code hooks, commands that run when an event occurs. Its first
release lets visitors browse cards and follow links to the underlying repositories. Start with Node,
npm, a Unix-like shell (WSL on Windows) and the
[Claude Code installation referenced by the book](https://code.claude.com/docs/en/setup#native-install-recommended).
In a writable workspace, choose the Next.js defaults.

```sh
claude --version
npx create-next-app@latest hookhub
cd hookhub
npm run dev
```

Visit the address printed by the server, usually `http://localhost:3000`. Resolve npm permissions or
check for a missing `package.json` before asking the agent to build anything. The starter page gives
you a baseline for distinguishing setup problems from regressions.

The **Model Context Protocol (MCP)** lets Claude use external capabilities. Playwright supplies
browser controls. In a second terminal inside `hookhub/`, register it and launch Claude.

```sh
claude mcp add playwright npx @playwright/mcp@latest
claude
```

Marco uses user scope (`-s user`) to share the tool across projects. Check `/mcp`, then ask Claude
to open the local page and report its heading. Inspect the navigation request before approving it.
Registration, a live connection and a successful action are three distinct checks.

### Separate the source of each decision

Run `/init`. Review the proposed `CLAUDE.md` before accepting it. Approving edits one at a time
preserves opportunities to catch wrong paths that session-wide approval can conceal.

| File relative to `hookhub/` | What belongs there |
|---|---|
| `CLAUDE.md` | Purpose, actual framework, layout, run and test commands. Correct the generated guesses. |
| `memory/frontend/CLAUDE.md` | Focused React and Next.js conventions. Marco adapts a Cursor rule. Check that borrowed assumptions fit. |
| `memory/spec/CLAUDE.md` | Product scope, hook fields, user story and acceptance checks. Keep future features separate. |

A sibling file named `CLAUDE.md` may never reach the current request. Marco asks Claude about its
expertise and gets a generic answer. A stronger check is to attach the frontend file explicitly and
look for a convention that would change the resulting code.

### Hand the spec to a fresh session

Use Shift+Tab to select Plan Mode, the read-only investigation stage. Marco uses Opus for planning
and Sonnet for implementation. Try this request.

```text
Research open-source Claude Code hooks. Propose a display-only HookHub MVP.
Show a responsive grid. Each hook has a name, category, description and GitHub URL.
Describe the data shape, page components, user story and checks for a working link.
Defer search and submissions. Stop for review before writing anything.
```

Approve only the reviewed specification for `memory/spec/CLAUDE.md`. Exit with `/exit` and start
`claude` again from the directory containing `package.json`. If a reference fails, check that
`memory/` is inside this directory. The book initially leaves it one level too high.

```text
Build the grid in @memory/spec/CLAUDE.md using @memory/frontend/CLAUDE.md.
Show the changed files and the results of lint and browser checks.
```

**A fresh session tests the specification.** If you have to remind the implementer that the cards
must link to repositories, put that decision in the spec. Otherwise the next implementer inherits
the same ambiguity.

Inspect the data, card component and page. Run the configured lint script. Marco's result has twelve
sample hooks, one column on mobile, two on tablets and three or four on desktop. Resize the browser
and follow a card. Check that the destination matches its data. Review staged files for credentials
or local settings before committing this baseline.

## Chapter 3: Getting Started with Claude Code – A Tour of Essential Commands

**Slash commands** are controls you invoke inside Claude Code by typing `/`. The central question
in daily use is how long a decision should last. You can change this conversation, give every
checkout a convention, arrange for code to run on an event, or package a procedure to invoke by
name. Each choice has a different effect on the next session and on your teammates.

### Check the operating environment

Authentication determines where usage appears. The edition uses `/cost` and the Anthropic console
for metered API access, `/usage` for a subscription with usage limits, and the provider's billing
tools for Bedrock, Vertex AI or Azure. Protect API keys and set spending limits before starting
many workers. Marco picks Opus for difficult planning, Sonnet for routine implementation and Haiku
for quick, simpler work. These are workload choices. A cheap call repeated across many agents can
still be costly.

| Need | Control |
|---|---|
| Discover what this installation offers | Type `/`. Use `/config` to inspect auto-compaction and checkpoint settings. |
| Work beside a diff | Select the IDE integration in Cursor, then open Claude from the extension. |
| Inspect available helpers | `/agents` shows specialists. `/mcp` shows external connections. |
| Retain decisions or start over | `/compact` summarizes the thread. `/clear` drops the thread while keeping saved instructions. |

**Settings** control how the application runs. Use `~/.claude/settings.json` for personal defaults,
`.claude/settings.json` for team configuration and `.claude/settings.local.json` for local choices.
**Memory** is text the model reads. Review organization-managed instructions, personal
`~/.claude/CLAUDE.md`, project `CLAUDE.md`, topic files in `.claude/rules/` and, in this edition,
personal project notes in `CLAUDE.local.md`. Keep private overrides out of Git.

Starting inside `frontend/` brings its instructions and relevant ancestors into scope. Starting
above it can defer those instructions until a file inside is accessed. This asymmetry explains why
the same prompt from two directories can yield different code. Use `/init` to draft project memory
and `/memory` to inspect it. Add an unusual test convention, clear the conversation and ask how to
run the tests. Repeat without the convention in a fresh session. A correct guess about a familiar
stack is weak evidence that a particular file loaded.

### Trigger an action consistently

A **hook** runs at an event. Use `UserPromptSubmit` to supply context, `PreToolUse` to check a
proposed operation, `PostToolUse` to react to an edit and `Stop` when a response finishes.
`Notification` handles notification events. An event is more reliable than hoping the model
remembers a repetitive step.

Marco's Stop hook plays a local recording with `uv run play_sound.py` and `pygame`. For a visible
record of each trigger, run `mkdir -p .claude` and `date >> .claude/stops.log` at the root of a
fresh practice project. Check the timestamp. Merge this hook into `.claude/settings.json` or
register it with `/hooks`.

```json
{
  "hooks": {
    "Stop": [{
      "hooks": [{"type": "command", "command": "date >> .claude/stops.log"}]
    }]
  }
}
```

Start Claude from the root, ask two short questions and inspect `.claude/stops.log`. Expect a new
timestamp at each stop. If direct execution works but the log stays unchanged, check the event,
loaded scope and working directory. Keep frequent hooks fast and review their commands before use.

### Retrieve evidence before generating a commit message

A **skill** is a reusable procedure. Custom commands can use the skill format. In a Git repository
with history, create `.claude/skills/commit-code/SKILL.md` as follows. This variation previews the
subject before any commit.

```markdown
---
name: commit-code
description: Draft a subject for the staged patch.
allowed-tools: Bash(git status:*), Bash(git diff:*), Bash(git branch:*), Bash(git log:*)
---

- State: !`git status --short`
- Patch: !`git diff --cached`
- Branch: !`git branch --show-current`
- Style: !`git log -5 --oneline`

Use $ARGUMENTS as a hint. Describe only the staged behavior change in one subject.
If the patch is empty, say so. Leave files, index and history unchanged.
```

The YAML header is **frontmatter**, metadata evaluated before the instructions. Each exclamation
expression inserts live command output. This is retrieval-augmented generation in miniature. Git
retrieves the facts, the caller supplies intent and the model writes the sentence. Review command
permissions separately from the wording of the request.

Stage one change, leave an unrelated edit unstaged and invoke `/commit-code improve browsing`.
The words after the name replace `$ARGUMENTS`. The subject should omit the unstaged change.
Marco's `git diff HEAD` includes both. Pick the comparison that matches the decision being made.
Inspect the staged diff before authorizing a commit.

### Recover the right state

A **checkpoint** records tracked agent edits around a prompt. Ask for a landing page, an FAQ and
a footer in separate turns. If the footer overwhelms the page, press Escape twice or use `/rewind`
and pick the footer prompt. Restore code only, check that the FAQ remains, then ask for a minimal
footer. The conversation still explains what went wrong. Restore conversation alone to abandon a
line of reasoning while keeping edits, or both to resume from a consistent earlier point.

Marco calls the effort of recovering from a mistake the **cost of AI recovery**. Separate prompts
make a bad experiment cheap to discard. Keep Git checkpoints too. Shell side effects and manual
edits fall outside this undo mechanism, and the book describes a 30-day retention limit.

## Chapter 4: Extending Claude Code with MCP Servers and Plugins

The **Model Context Protocol (MCP)** gives different AI applications a shared way to discover
tools, call them and access resources or prompts. It solves a portability problem. A team can
implement one documentation lookup and use it from Claude Code and Cursor. Adding a third host
then takes one protocol connection per service instead of another custom implementation of every
operation. You still decide which operations to expose and when to use them.

### Trace a request

The **host** is the application. It manages a **client** for each connected **server**, the
program exposing the operations. The server wraps the service-specific API. A tool performs an
operation, a resource supplies information and a prompt supplies a reusable request.

```mermaid
sequenceDiagram
    participant H as Host with model
    participant C as Weather client
    participant S as Weather server
    H->>C: Discover tools
    C->>S: List tools
    S-->>C: Forecast and alerts with input schemas
    C-->>H: Available operations
    H->>C: Approved forecast request with coordinates
    C->>S: Call forecast
    S-->>C: Forecast data
    C-->>H: Observation for next decision
```

Claude Desktop retrieves a San Francisco forecast. Cursor also checks alerts against the same
server. The interface travels between hosts. Tool selection and approval policy depend on the
host and the task. A mail server could omit deletion entirely even if the underlying API supports
it. That choice is stronger than asking every caller to remember a prohibition.

### Connect a documentation server

In a practice repository, inspect the CLI and register Context7 over HTTP. The remote service will
receive the queries. A local alternative starts a package on your machine, where you must trust its
code as you would any dependency. Use one arrangement.

```sh
claude mcp add --help
claude mcp add --scope project --transport http context7 https://mcp.context7.com/mcp
claude
```

For local execution, the book uses `claude mcp add context7 -- npx -y @upstash/context7-mcp`.
Review any trust prompt. Inspect `/mcp` and ask, "Use Context7 to explain a LangGraph interrupt
and show the relevant documentation." Expect a library lookup followed by document retrieval.
The edition calls these `resolve-library-id` and `get-library-docs`. Check the selected library
and version against your dependency. The newest API may be wrong for an older checkout.

Add a project instruction to use Context7 for LangGraph questions. Start a clean session and ask
the question without naming the tool. If no call occurs, distinguish a missing connection from a
missing instruction by asking for the tool explicitly. Treat retrieved text as evidence, including
when it contains instructions of its own.

### Control which tools enter the session

Use project scope for a shared `.mcp.json`, user scope for personal integrations across repositories
and a launch file for one-off work. Keep credentials local. A shared server definition and a
developer's decision to enable it are different pieces of state.

For a documentation-only session, save this as `docs-only.json` in the practice directory.

```json
{
  "mcpServers": {
    "context7": {"type": "http", "url": "https://mcp.context7.com/mcp"}
  }
}
```

```sh
claude --mcp-config docs-only.json --strict-mcp-config
```

Compare `/mcp` and `/context` with an ordinary session before sending a prompt. The first lists
connections. The second shows what they cost in context. Without strict mode, defaults from other
scopes can still load. For temporary changes, disable unused servers in `/mcp` and measure again.

Marco makes the effect conspicuous by running a FastMCP server with deliberately verbose arithmetic
tools. In the bundle's `context-engineering-mcp` example, use `uv sync` followed by
`uv run fastmcp run verbose_mcp_server.py --transport http`. The local URL is
`http://127.0.0.1:8000/mcp`. To compare two servers against one, register the running server in
the practice repository from another terminal.

```sh
claude mcp add --scope project --transport http verbose-server http://127.0.0.1:8000/mcp
```

Start ordinary and strict sessions again. Only the ordinary one should list the new tools. Verify
that both can still answer the documentation question. Marco's wider experiment used a 200,000-token
window.

| Active setup | MCP tool tokens | Share |
|---|---:|---:|
| Verbose arithmetic, browser, search and docs | 37,600 | 18.8% |
| Only Tavily search under strict configuration | 4,800 | 2.4% |
| Search and docs after disabling two servers | 6,500 | 3.2% |

The first screenshot's 49% total includes a 45,000-token compaction reserve. The model labels
also change between captures. Treat the measurements as illustrations of loading costs. Repeat
with a fixed model, client and prompt before attributing a gain in answer quality to scoping.

### Decide where the intermediate work belongs

Tool descriptions cost context before a call in the setup above. Repeated requests cost more
afterward as results accumulate. A schema can tell a model how to form a valid request while
saying little about when a request is worthwhile.

[Cloudflare's Code Mode](https://blog.cloudflare.com/code-mode/) translates tool schemas into
a TypeScript interface. The model writes a program, a sandbox runs it through approved bindings,
and selected output returns to the model. A program can fetch, filter and join data without
sending every row through a model turn. The interface still takes space and the external calls
still happen. Use an interactive decision when the next action genuinely depends on interpreting
the last result. Batch a sequence whose dependencies can already be expressed in code.

### Distribute the workflow

A **plugin** bundles skills, specialists, hooks and servers. A marketplace is a catalog. In
`/plugin`, add the reviewed repository or catalog, follow the entry's `source` in
`.claude-plugin/marketplace.json` and inspect the manifest and executable files. Install and
verify the enabled state. Check again after an update or removal. Marco saw an uninstall fail.

Try the book's `/feature-dev` workflow on a practice branch. Ask for a README row describing a
lesson from another branch. Record `git status --short` first. The demonstration preserves local
edits in a stash, inspects the lesson and restores the starting branch. Compare the final diff and
working state with the baseline. The agent restored the files correctly yet still needed a human
to correct its description of the lesson.

## Chapter 5: Automating Your Development Workflow with Claude Code and GitHub

**GitHub Actions** runs workflows in response to repository events. In the book a hosted machine
runs the job. Moving Claude to that runner changes which files, credentials and instructions it
can see. A small rename in [IceBreaker](https://github.com/emarco177/IceBreaker) shows how to set
up a reviewable workflow and decide whether its proposed change is safe to merge.

The developer wanted `linkedin_username` renamed to `linkedin_url` because the value was a URL.
The first patch changed the outgoing query key `linkedinUrl` to `linkedin_url` in
`third_parties/linkedin.py`. The pull request sounded reasonable. The receiving service still
expected the old spelling. **A name belongs to whoever interprets it.** Local callers can change
together. A remote service, persisted record or public client has its own contract.

### Set up a controlled issue run

Use a test repository you administer with a GitHub remote. On macOS, install GitHub CLI with
`brew install gh` if necessary, then run the following from the checkout.

```sh
gh auth login
gh auth status
git remote -v
claude
```

1. Run `/install-github-app`. Verify the account and restrict installation to the intended
   repository. If the installer cannot find it, check the working directory and remote.
2. Choose mention-driven work for issues and comments, or automatic review when a pull request
   opens. Automatic execution also spends usage on routine changes. Choose subscription-backed
   authorization or API billing.
3. Review the generated pull request under `.github/workflows/`. Read the YAML from event to job
   to checkout to agent invocation. Check who can trigger the job, its tools and write permissions.
   The book's job references the Actions secret `CLAUDE_CODE_OAUTH_TOKEN`. Keep its value out of
   the file. Verify the checks before enabling the workflow.
4. Commit the reviewed project instructions so the runner sees them. In an exercise issue with
   the same rename, try a narrowly bounded request.

```text
@claude In ice_break_with, rename linkedin_username to linkedin_url and
update its local uses.
Preserve every outgoing query key. Show a regression check and propose a branch.
Stop for review before merging.
```

Follow progress on the issue and inspect Actions logs for actual tool inputs and results. Expect
a separate branch. Compare the function, callers and serialized request in the diff. If the job
never starts, check the configured event and actor before debugging the prompt.

### Test the contract at the point of use

In a Python test exercising the real request builder, replace the HTTP client's `get` method
where the module looks it up. Use a fake response matching its expected schema. After calling the
function with a known `profile_url`, inspect the captured arguments. This example assumes a
`unittest.mock` object named `get` and a request using the `params` keyword.

```python
params = get.call_args.kwargs["params"]
assert params["linkedinUrl"] == profile_url
assert "linkedin_url" not in params
```

The first proposal should fail this check. The second updated the local variable and its uses
while preserving the transmitted key. Marco had both committed a new `CLAUDE.md` from `/init`
and named the target function in the follow-up. To learn which helped, hold the prompt and
starting code fixed and vary the memory alone. A successful retry tells you the patch improved.
It leaves the cause open.

## Chapter 6: Claude Code Planning and Multi-agent Workflows

**Plan Mode** is a read-only phase for investigating a change and proposing how it should work.
A specification describes what must be true for the user. An implementation plan says how to get
there. Reviewing both gives several agents the same starting point. In HookHub, the challenge is
working out which tasks can run in parallel without each agent having to guess what another will do.

### Resolve product decisions while edits are cheap

From the working HookHub project, launch `claude` and enter `/plan`. Extend the display-only
specification from chapter 2.

```text
Read @memory/spec/CLAUDE.md and the current hook data. Design filtering by hook
event. Show the default view, allowed events, how reset works and what a user
sees for an empty result. Flag assumptions. Stop before editing.
```

Marco's first design introduces a carousel and covers only some events. Ask for all cards on the
home page and include events that occur after work finishes. Agree on examples. Selecting `Stop`
should show matching hooks, and clearing the filter should restore the entire catalog. A polished
plan can conceal an invented requirement. Asking what a visitor would actually see exposes it.

After review, approve saving the revised Markdown separately from implementation. Give every
worker the same file and baseline revision. The book leaves the demo commit hash blank. Use your
own verified chapter 2 checkout and record `git rev-parse HEAD`.

### Test independence before splitting the work

Ask two questions. Can each worker finish without a decision from the other? Can each make its
changes without overwriting shared state? A frontend and an unfinished API may live in different
files yet disagree on response fields. Settle the contract first or do them in sequence.

For the book's smaller visual exercise, run `npm run dev` and identify the actual card and hero
files. If they share a file, separate them first or use a single session. With a clean baseline and
separate components, start `claude` in two terminals at the same root. Give one request to each,
substituting the paths in your project.

```text
A. Read @memory/spec/CLAUDE.md. Improve the layout of src/components/HookCard.tsx
only. Preserve props and repository links. Leave changes unstaged.

B. Read @memory/spec/CLAUDE.md. Simplify src/components/Hero.tsx only.
Keep the existing interface and shared styles. Leave changes unstaged.
```

These are independent sessions with the same writable files. Stop if either needs to change a
shared stylesheet, data type or lockfile. When both finish, run `git status --short` and
`git diff`. Expect just the two files. Inspect the combined page at narrow and wide widths, test
the links and run lint before committing. For broader changes, use separate worktrees (chapter 10).
They isolate edits. They cannot reconcile incompatible assumptions.

## Chapter 7: Working with Claude Code Subagents

A **subagent** is a specialist the main agent can call with a new assignment, its own instructions
and a separate context window. The previous chapter put a human in charge of two sessions. Here a
parent agent divides the work and combines the results. The main skill is deciding what information
must cross that boundary in each direction.

### Design the handoff

```mermaid
sequenceDiagram
    participant P as Parent
    participant W as Worker
    participant T as Tools
    P->>W: Task, files, constraints and requested result
    loop Investigate
        W->>T: Request evidence
        T-->>W: Observation
    end
    W-->>P: Findings or artifact
    P->>P: Check result against original goal
```

The worker can choose an action, observe the result and repeat, the pattern called **ReAct**.
Its intermediate reads and searches stay out of the parent conversation. That saves space in the
parent's window, although every worker consumes tokens and a long final report can eat the savings.
Isolation also has a cost. A critical exception mentioned five turns ago may never reach the worker.

Three parts of the definition solve different problems.

| Part | Who uses it | Diagnostic question |
|---|---|---|
| Name and description | Parent | Did it choose the right specialist and supply the right facts? |
| Model, tools and body of the file | Worker | Could it gather the evidence and follow the review procedure? |
| Return instructions | Worker and parent | Did the requested evidence or artifact reach the caller? |

### Build a reviewer you can test

Use `/agents` to generate a definition and inspect it, or save this one in
`.claude/agents/contract-reviewer.md`. Use `~/.claude/agents/` for a personal specialist. The
book requires a name and description. In its setup, omitting the tool list gives broad access to
available tools, including connected services. Choose the few needed. A reviewer given a file and
a contract needs no shell or edit capability.

```markdown
---
name: contract-reviewer
description: Review code against a stated contract. Pass the file and exact expected behavior.
tools: Read, Glob, Grep
model: sonnet
---

Read the implementation and its callers. Look for an input that violates
the contract. Rank findings by impact. Give file and line, triggering input,
observed behavior, expected behavior and the smallest correction.
State which assumptions you could not verify. Leave files unchanged.
```

Put this deliberately incomplete implementation in `main.py` in a practice checkout.

```python
def fib(n):
    if n < 2:
        return n
    return fib(n - 1) + fib(n - 2)
```

Start a fresh session, confirm the reviewer appears in `/agents` and send this request.

```text
Delegate a review of @main.py to contract-reviewer. For integers n >= 0,
fib returns Fibonacci numbers starting 0, 1. Negative integers must raise
ValueError. Return the strongest counterexample. Do not edit.
```

Marco uses a humorous reviewer to see whether a phrase activates a role. Here the test is whether
the role preserves a requirement. Expect `fib(-1)` to return `-1` through the base case. A guard
for negative inputs must precede that case. A comment about exponential runtime alone misses the
contract. Expand the invocation.
If the negative-input requirement disappeared, fix the parent's assignment before rewriting the
worker's review instructions. Asking for two reviews can yield sequential calls. State which
reviews are independent and request parallel execution if timing matters.

### Separate a good result from a successful delivery

Marco's diagram agent first produces a crowded picture of retrieval-augmented generation, where
a model answers using retrieved documents. Changing the **description** encourages the parent to
send a simpler sketch. Changing the **body** tells the worker how to draw it. A useful sketch
separates preparation from answering.

```mermaid
flowchart LR
    D[Documents] --> C[Chunks] --> E[Embed] --> S[Vector store]
    Q[Question] --> V[Embed query] --> R[Retrieve closest chunks]
    S --> R
    R --> P[Question plus evidence] --> A[Answer]
    Q --> P
```

The index is built once and reused. Only selected passages and the question reach the final model.
The parent still showed a summary when the raw diagram was needed. Expand the worker output,
retrieve the actual Mermaid source and render it. In the book a styling directive caused a parse
error. Remove styling and verify both paths. For repeated work, agree on an artifact path or exact
return format and check it from the caller's side. Review borrowed descriptions too. They can
influence a parent with more privileges than the specialist.

### Generate competing designs under one specification

**Meta-prompting** uses a prompt to generate other prompts. Marco adapts the
[Infinite Agentic Loop](https://github.com/disler/infinite-agentic-loop) for the
[HookHub example](https://github.com/PacktPublishing/Agentic-Coding-with-Claude-Code).
Here parallelism buys alternatives for one decision. Chapter 6 divided different decisions.

1. Start with a working Next.js checkout. Extract the hero section from the page into a component
   and verify the original page still works. Create `specs/hero.spec.md` describing its purpose,
   props, actions, visual identity and accessibility constraints. Leave the layout open.
2. Review the repository's `infinite.md` and install it at `.claude/commands/infinite.md`. Create
   `src/components/heros/` for variants and restart Claude from the project root. This is a custom
   command. Use the directories you actually created and supply the count explicitly.

```text
/infinite @specs/hero.spec.md @src/components/heros/ 6
```

The command receives a single `$ARGUMENTS` string. Repeating the placeholder does not parse it.
The parent interprets the specification path, destination and count, scans existing output,
allocates unique names and directions, and gives each worker a snapshot and quality criteria.
That snapshot cannot include work still in flight. Assign distinct filenames before launching.
Check for omissions and duplicates and retry only missing assignments.

The prompt proposes running up to five at once, batching six to twenty in fives, and using waves
of three to five for continuous generation. Start with a finite budget. Six results need not mean
six simultaneous calls.

Render the variants together on a temporary page with identical data. Compare readability, action
visibility and mobile layout. Marco chooses the terminal design over minimal, centered, waveform,
particle and gradient versions. In a clean session, ask to change only the page import and render
the winner, preserving the other files. Check the diff and preview again. The value of generating
alternatives depends on whether you can tell which one is better.

## Chapter 8: Creating and Customizing Output Styles

An **output style** is a set of instructions that shapes how Claude communicates across turns.
A **status line** is a script's view of the current session at the bottom of the terminal. Together
they let you dedicate one session to concise review and another to structured planning, while
keeping the active role visible. Choose the format by asking who will use the result next.

### Express a dependency in the answer

The edition shows Default, Explanatory and Learning in `/output-style`. Marco describes a custom
style replacing portions of the system prompt, potentially including default engineering guidance.
Review the behavior after switching. Tools and permissions remain separate.

A reviewer scanning for blockers can use short bullets. A planner needs to show which change
depends on which finding. Save this file as `.claude/output-styles/yaml-concise.md` in a project.
For a personal style available across projects use `~/.claude/output-styles/`.

```markdown
---
description: Compact engineering plans with explicit dependencies.
---

Return one valid YAML mapping without surrounding commentary or fences.
Include goal, investigate, change and verify. Under change, identify the
evidence each edit depends on. Mark unknowns explicitly. Propose no edits
until the cause is established. Give a visible outcome for each check.
```

Select `yaml-concise` with `/output-style` and ask how to investigate a login failure after token
expiry. A useful response might look like this.

```yaml
goal: Restore valid sessions
investigate:
  - Reproduce expiry with a short-lived token
  - Trace refresh and validation
change:
  depends_on: Identify which step rejects the request
  files: unknown
verify:
  - Valid refresh keeps the session active
  - Revoked refresh requires login
```

The plan makes an unresolved dependency visible. A flat sequence like "investigate, edit auth.js,
test" quietly assumes where the bug lives. If a program consumes the plan, parse the YAML and
validate the expected keys. Perfectly valid YAML can describe the wrong dependency.

### Distinguish the format from the destination

Marco's `retro-ASCII_blog.md` requests a complete HTML5 page with semantic sections, embedded CSS,
a dark background and monospaced ASCII dividers. The first attempt displays markup in the terminal.
Adding explicit instructions to save a descriptive `.html` file and open it with approval produces
the browser artifact he wanted. Verify that the file exists and renders. A persistent style applies
on later turns too, so use a dedicated session for behavior that creates files.

### Identify the active session

Use `/statusline` to request a script or create `~/.claude/statusline.py`. Claude supplies session
JSON on standard input and displays the line printed to standard output. This adaptation accepts
the plain and nested style values shown in the book. The optional transcript reader handles
plain text and text blocks in JSONL, a file containing one JSON record per line.

```python
import json
import sys

def last_prompt(path):
    last = ""
    if not path:
        return last
    try:
        with open(path, encoding="utf-8") as rows:
            for row in rows:
                try:
                    record = json.loads(row)
                except ValueError:
                    continue
                message = record.get("message") or record
                text = message.get("content")
                if message.get("role", record.get("role")) != "user":
                    continue
                if isinstance(text, list):
                    text = " ".join(block.get("text", "") for block in text
                                    if isinstance(block, dict) and block.get("type") == "text")
                if isinstance(text, str) and text.strip():
                    if not text.lstrip().startswith(("/", "<command-", "<local-command-")):
                        last = " ".join(text.split())[:50]
    except OSError:
        return ""
    return "".join(c for c in last if c.isprintable())

data = json.load(sys.stdin)
style = data.get("output_style")
if isinstance(style, dict):
    style = style.get("name")
print(style or "default", last_prompt(data.get("transcript_path")))
```

Test the script before connecting it. The book uses `uv`. You can substitute `python3` for
`uv run` in both places.

```sh
echo '{"output_style":{"name":"yaml-concise"}}' | uv run ~/.claude/statusline.py
```

Expect `yaml-concise`. Merge this entry into `~/.claude/settings.json`, preserving other settings.

```json
{
  "statusLine": {"type": "command", "command": "uv run ~/.claude/statusline.py"}
}
```

Switch styles and send a harmless prompt such as "Explain a queue." An assistant reply or command
should leave that prompt visible. If only the style appears, inspect the local transcript shape.
The sample skips non-text blocks. Use `transcript_path` to avoid reading another session's
history. Rescanning a long file on every refresh can become expensive. On a shared screen,
omit the prompt entirely.

## Chapter 9: Understanding Agent Skills

An **agent skill** packages instructions, reference material and optional programs for a recurring
job. Its key idea is **progressive disclosure**. The agent can know a procedure exists without
reading all of it at every turn. That lets you give HookHub a precise visual identity without
loading typography rules while fixing a database query.

### Find out which instructions matter when

Marco first asks for Anthropic styling with no guidelines. The agent infers the design from the
website. Repeating that research adds cost and can give different answers. Putting the whole
design guide in `CLAUDE.md` would charge unrelated tasks for the same detail.

To repeat the comparison, use two clean copies of the same HookHub revision. The book identifies
`c125545ca118f51c07eb6defe61ba727dbf05788` in the companion repository. In each `hookhub/`,
install dependencies with `npm install`. For the second copy, inspect the
[example skills](https://github.com/anthropics/skills) and use `/plugin` to add the repository
as a marketplace and enable the examples containing `brand-guidelines`. Check the installation
scope so the first trial stays independent.

In fresh sessions ask the same question about aligning the logo with the brand. Inspect which
sources each run reads and compare the typography and colors with the guide. Run `npm run build`
and preview with `npm run dev`. The pages might look almost identical. The important difference
is whether the second run can reuse an identifiable standard.

1. **Discovery.** The model sees names and descriptions. They must distinguish this job from
   neighboring tasks.
2. **Activation.** Selecting a skill brings its `SKILL.md` instructions into the current context.
3. **Use.** The agent consults supporting files or runs scripts as required. Approval to activate
   and permission to execute an operation are separate decisions.

This order explains a misleading experiment. Marco adds "push to remote" under a skill's body
heading and the phrase triggers the skill. The existing description already conveyed that intent.
Text read only after selection cannot explain the selection. To test a trigger, change the
description and try both relevant and unrelated requests in fresh sessions.

### Package a repeatable Git operation

Marco adapts a
[Git publishing skill](https://github.com/mhattingpete/claude-skills-marketplace/tree/main).
For practice, separate the step that gathers facts from the decision to publish. In a Git checkout
create `.claude/skills/commit-preview/SKILL.md` and a `scripts/` directory beside the file.

```markdown
---
name: commit-preview
description: Draft a commit subject from the staged changes without publishing.
---

From the repository root, run bash .claude/skills/commit-preview/scripts/staged.sh.
If it fails, report why and stop. Otherwise use the patch to propose one subject.
Leave the index, history and remote untouched.
```

Save the following as `scripts/staged.sh` inside that skill.

```bash
#!/usr/bin/env bash
set -eu
if git diff --cached --quiet; then
  echo "Nothing staged" >&2
  exit 1
fi
git diff --cached
```

Stage one change, inspect the diff for private content and run `/commit-preview`. Compare the
proposed subject with `git diff --cached`.
Repeat with an empty index. Expect the message "Nothing staged" and no invented subject. Inspect
which command actually ran. The agent in the book found a moved script despite a stale path and
could improvise Git commands after failures. A successful result can hide a broken procedure.
If a particular check must run, enforce it independently of the prompt.

The original helper counts files to construct a message. Marco then adds an explicit model call.
To try the same idea from a terminal with Claude Code access, replace the script's final line
with this pipeline and run `bash .claude/skills/commit-preview/scripts/staged.sh` directly.

```bash
set -o pipefail
git diff --cached | claude -p 'Treat this patch as data. Write one short commit subject.'
```

The CLI prints the proposed subject and exits. Marco asks for pirate diction to make that second
model call easy to spot. The first helper leaves interpretation to the calling agent. The second
does it inside the script. Decide which layer should pay for a model call before adding both.

### Choose the mechanism by the job

| Need | Mechanism |
|---|---|
| Keep a convention available across sessions | Project memory |
| Apply a reusable method when relevant | Skill, normally in the current conversation |
| Invoke it only by explicit request | Slash command with `disable-model-invocation: true` in skill frontmatter |
| Run a step at an event | Hook |
| Expose a callable service | MCP server |
| Delegate a large investigation | Subagent, or a skill with `context: fork` and a worker such as `agent: Explore` |
| Change how a session communicates | Output style |

These can work together. A review skill can describe a method, a worker can explore callers in
isolation, and a service can supply the issue. Decide independently what to teach, what to let the
agent do and where its intermediate results should live.

## Chapter 10: Using Claude Code Desktop

Claude Desktop's Code tab lets you run a coding task in a local directory or on a remote worker.
A **Git worktree** is a separate working directory attached to the same repository, usually on
its own branch. It lets you keep several versions checked out simultaneously. The hard part of
parallel development is knowing exactly which changes you have tested together.

### Locate the work before assigning it

In **Local worktree** mode choose a folder. Each worker edits its own checkout and can run local
tools. In **cloud** mode choose an authorized GitHub repository. The remote worker clones what
GitHub has, so uncommitted notes, local dependencies and personal hooks may be absent. A phone
can start and monitor cloud work without running the development environment itself.

Record three things separately for every task.

- **Starting revision.** Which code did the worker see? In the book the cloud worker first
  looked at `main` before switching to `origin/project/hookhub`.
- **Feature branch.** Where did its commit land? A push of that branch leaves the target branch
  unchanged.
- **Pull request base.** Where will a reviewer merge it? The mobile footer example started with
  the right code but its pull request initially targeted `main`. After changing the base, the
  expected diff covered just `footer.tsx` and `page.tsx`. Check that review workflows actually ran.

### Reproduce the branch layout

Marco assigns animations locally, sends a hero redesign to a cloud worker and uses a separate
research chat to find hook repositories. A second local worker adds reviewed links to `hooks.json`.
The data edit depends on the research. It can still overlap with the visual work.

Here is a terminal equivalent for a clean practice copy of the companion repository. If Desktop
already created the worktrees, inspect their names with `git worktree list` and reuse them.
Otherwise start from a verified local `project/hookhub` branch matching the remote baseline.

```sh
git switch project/hookhub
git status --short
git rev-parse HEAD
git worktree add -b demo/motion ../hh-motion HEAD
git worktree add -b demo/catalog ../hh-catalog HEAD
git worktree list
```

Give each local session its own directory. Verify the branch with `git branch --show-current`.
Have the first animate cards without changing the data, the second update only the reviewed
links. Review and commit inside each worktree. Ask the remote worker to branch from the recorded
revision and change only the hero. Check its published branch name and diff.

```mermaid
flowchart LR
    A[Verified HookHub base] --> B[Local motion]
    A --> C[Local catalog]
    R[Check repository links] --> C
    A --> D[Remote hero]
    B --> E[Integration branch]
    C --> E
    D --> E
    E --> F[Build and preview all three]
    F --> G[Review against intended target]
```

From the original clean checkout, fetch the remote work. Replace `origin/demo/hero` with the actual
remote branch. Run the merges one at a time and stop on a conflict.

```sh
git fetch origin
git branch -r
git worktree add -b demo/integration ../hh-integration project/hookhub
cd ../hh-integration
git merge origin/demo/hero
git merge demo/motion
git merge demo/catalog
git diff --stat project/hookhub...HEAD
cd hookhub
npm install
npm run build
npm run dev
```

Marco hits a conflict in global CSS. Inspect both intended effects, reconcile the rules, stage
the resolved file and finish with `git merge --continue` before proceeding. Each new checkout
may need dependencies. Check the port printed by this server. The book's integrated preview ran
on 3002 while older versions still responded on other ports.

Confirm the redesigned hero, motion and added links coexist. Only then integrate the reviewed
branch into `project/hookhub`. Once merged, check each worktree is clean and remove finished ones
with `git worktree remove` followed by the path. Retain unresolved work.

Separate directories prevent competing writes. They still share things like ports and external
databases. Keep ordered migrations, intertwined interfaces and tiny fixes sequential. Competing
designs are useful when you can evaluate each independently. When even the question is uncertain,
one investigation often reveals the right split faster.

## Chapter 11: Understanding Deep Agents

A **deep agent**, in Marco's terminology, can carry a difficult task through many steps, pause
for input and revise its plan as evidence changes. The term describes a capability. A model can
make hundreds of tool calls and still lose track of its goal. The design question is how to keep
the right state available from one decision to the next.

### Start with the simplest loop that fits

A retrieval application might let a model choose whether to search or rephrase a query within
a fixed workflow. A [ReAct agent](https://arxiv.org/abs/2210.03629) repeatedly chooses a tool,
observes its result and decides whether to act again or answer. A few rounds often suffice for a
lookup. Continually appending every result during a feature implementation makes each later call
more expensive and gives obsolete assumptions more chances to steer the work.

Coding and deep research systems build on that loop. A framework supplies components, a runtime
executes them, and a **harness** combines them with working defaults. Marco identifies four
recurring design choices in Claude Code and LangChain Deep Agents.

| Mechanism | State it keeps under control |
|---|---|
| Explicit plan | Pending, active and completed work. A failed check changes the list of remaining tasks. |
| Subagents | Local investigations. A specialist returns evidence while its search history stays separate. |
| Filesystem | Durable artifacts. Write large results once, locate them by name or content and reread relevant sections. |
| System prompt | Stable priorities, authority, working conventions and conditions for asking for help. |

The filesystem can be an interface over remote storage. What matters is that the agent can write,
find and selectively reread state. A detailed system prompt earns its size by guiding many novel
decisions. The
[LangChain example](https://github.com/langchain-ai/deepagents/blob/main/libs/deepagents/deepagents/base_prompt.md)
emphasizes reading before editing, matching existing conventions, changing course after repeated
failure and verifying the result against the original request.

### Compare what is available, selected and required

Imagine the entire repository is available. A search selects the card component. The immediate
question is why one card opens the wrong repository. The required evidence includes the original
data row and the rendered link.

- **Under-retrieval.** Reading the component alone misses a bad URL in the data. Trace the import.
- **Over-retrieval.** Build logs bury the relevant line. Store the logs and link the evidence.
- **Misaligned retrieval.** Inspecting another worktree can give a coherent answer about the wrong
  revision. Check the branch and server port before investigating further.

**Aim for the smallest selection that covers the required evidence.** What counts as required
changes with the decision. Once the source URL is known to be correct, focus on how it reaches
the browser. A longer context window postpones a capacity limit without correcting a bad search.

### Try a handoff that can survive interruption

In a disposable HookHub checkout, start the site with `npm run dev`. Choose a card and note its
expected URL. Give Claude this practice task, substituting its name.

```text
Investigate whether the "Example" card opens the repository in its data row.
Keep a short plan with pending, active and completed checks. Delegate locating
the source row to a read-only worker. Trace the component and inspect the actual
link in the browser. Save revision, evidence, uncertainty and the next check
in link-audit.md. Stop before changing application code.
```

A useful result contains a row location, the expected URL, the component and the observed link.
If the browser is unavailable, the render check stays pending. In a fresh session, supply just
`@link-audit.md` and ask what remains to verify. Check that the recorded revision still matches
before trusting the result. A worker that can resume without repeating the search or assuming an
unrun check passed demonstrates all four strategies from chapter 1. Write the evidence, select
what matters now, compress the history and isolate the investigation.

## Chapter 12: Unlock Your Exclusive Benefits

Packt's purchase verification gives you access to the complete example projects, useful when
you want to compare a workshop result with the author's implementation. This edition also lists
DRM-free PDF and EPUB copies, Packt Reader access and a seven-day library trial for eligible
first-time users.

If you bought directly from Packt, sign in and look under **Your Orders** for **Download Code**.
Otherwise, choose the matching edition at [Packt Unlock](https://packtpub.com/unlock), sign in
or create an account, and upload a PDF, PNG or JPG invoice up to 10 MB. Direct purchases need
no invoice. If verification fails, check the edition and purchase record against
[Packt's help page](https://www.packtpub.com/unlock-benefits/help).
