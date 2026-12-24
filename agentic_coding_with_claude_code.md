# Agentic Coding with Claude Code

By Eden Marco

## Preface

Eden Marco's central question is **what should the model see at its next decision?** A coding agent
repeatedly reads, decides and acts. The software around it determines which instructions survive,
what actions are available and how much evidence comes back. A developer can change all three.

The examples assume comfort with Git, a Unix-like shell, Python or TypeScript, environment
variables, and the basics of language models, retrieval and tool use. The early chapters build
HookHub, a Next.js catalog of Claude Code hooks. Later examples draw on IceBreaker, a Python
project, and on agents built outside Claude Code.

The [companion repository](https://github.com/PacktPublishing/Agentic-Coding-with-Claude-Code) and
Packt bundle contain the larger projects. Commands and UI labels reflect the March 2026 book. Its
author draws on experiments and public material. Treat descriptions of internal prompts and routing
as explanatory models. The smaller examples below adapt the workflows for practice.

## Chapter 1: Context Engineering

An **agent harness** runs the model's loop. It gathers instructions and evidence, exposes tools,
handles failures and permissions, and decides what to send back after each action. The initial user
prompt is just one input. By the fifth step, the model may also see persistent rules, search
results, failed commands and a proposed solution that turned out to be wrong.

```mermaid
flowchart LR
    A[Task and persistent rules] --> B[Select context and tools]
    B --> C[Model decides next step]
    C -->|Tool request| D[Check permission and execute]
    D --> E[Observe result or error]
    E --> B
    C -->|Enough evidence| F[Answer or hand off]
```

This history costs tokens and time. Quality can decline before the window fills. **Poisoning** means
a false result becomes a premise for later work. **Confusion** means irrelevant information steers a
decision. **Clash** means two inputs disagree. If a failed migration is treated as successful, check
the live schema. If unrelated UI conventions are affecting a database edit, narrow the input. If two
specs name different fields, decide which one is authoritative.

### Choose among four interventions

| Strategy | When to use it | How to apply it |
|---|---|---|
| Write | A fact must outlive the chat. | Put team rules in `./CLAUDE.md`, personal preferences in `~/.claude/CLAUDE.md` and specialized knowledge in files you can import. |
| Select | Only part of the repository matters. | Attach a file with `@`, use directory-specific instructions or retrieve the relevant definition when needed. |
| Compress | Earlier decisions matter but a long investigation is over. | Use `/compact` and verify the retained decisions. Use `/clear` to abandon a misleading thread while retaining persistent memory. |
| Isolate | Research produces far more detail than the caller needs. | Give a subagent one question and ask it to return findings and evidence. Keep its search transcript separate. |

### Make memory updates repeatable

Suppose a payment branch needs a note on rounding. In a practice Git checkout with
`context/payment-flow.md` already written, run this shell fragment twice on a branch named
`feature/payment-rounding`.

```sh
case "$(git branch --show-current)" in
  feature/payment-*)
    ref='@./context/payment-flow.md'
    touch CLAUDE.md
    grep -qxF "$ref" CLAUDE.md || printf '%s\n' "$ref" >> CLAUDE.md
    ;;
esac
grep -cxF '@./context/payment-flow.md' CLAUDE.md
```

Expect one matching line. The fixed-string, whole-line comparison prevents duplicate imports. The
book also selects context by words in a submitted prompt, such as "migration." A limitation of
appending to persistent memory is that switching branches or topics does not undo an earlier import.
Review the file before committing it. For a one-off question, attach the note directly.

### Write a system prompt with room for judgment

Define the role, available evidence, decision criteria and escalation boundary. The bakery example
gives a support agent authority to inspect orders, propose an ordinary remedy and confirm the
outcome. An exception outside policy goes to a human. "Use good judgment" leaves the threshold
undefined. A fixed count of follow-up questions wastes turns when the order record already settles
the issue. Encode truly fixed decisions in code and reserve judgment for ambiguous cases.

## Chapter 2: The Gist of Claude Code

HookHub is a directory of open-source hooks. Its first release has one job. A visitor can browse a
grid and follow a card to the right repository. This is small enough to check in a browser and rich
enough to show how project memory, tool permissions and specifications interact.

### Establish the baseline

Install Claude Code using the
[setup instructions referenced by the book](https://code.claude.com/docs/en/setup#native-install-recommended).
With Node and npm available, run these commands in a writable workspace. The book uses macOS or a
Unix-like shell such as WSL.

```sh
claude --version
npx create-next-app@latest hookhub
cd hookhub
npm run dev
```

Choose the Next.js defaults and open the address the server prints, normally
`http://localhost:3000`. Confirm the starter page appears. A missing package script often means you
started in the parent folder. Resolve package permissions before continuing.

In a second terminal at the project root, register the Playwright browser server with Claude Code
and start the client.

```sh
claude mcp add playwright npx @playwright/mcp@latest
claude
```

The book uses `-s user` when it wants the tool available across projects. Run `/mcp` to check the
connection. Ask Playwright to open your local page and report its heading. Inspect the requested URL
and tool permission. A connected server and a successful browser action establish different facts.

### Separate durable knowledge from optional context

Run `/init`. Review the proposed root `CLAUDE.md` for the actual framework, purpose, directory
structure and commands. Approve changes individually while learning the project. Session-wide
approval means you will have fewer chances to catch an unexpected edit.

Create two more files **under the directory containing `package.json`**.

- `memory/frontend/CLAUDE.md` contains focused React and Next.js conventions. Marco adapts a Cursor
  rule. Review borrowed guidance for assumptions that conflict with the project.
- `memory/spec/CLAUDE.md` holds the product decision. Keep it compact enough to inspect before
  coding.

An arbitrary file named `CLAUDE.md` in a sibling directory may never enter the current context. In
the book, Claude gave a generic description of its expertise until the relevant material was
supplied. A better test is whether a requested implementation follows one specific convention.

### Plan, save and implement

Use Shift+Tab to enter Plan Mode. Marco uses a stronger reasoning model for planning and Sonnet for
implementation. Try this planning request.

```text
Research Claude Code hooks and propose a display-only HookHub MVP.
Each card needs a name, category, description and GitHub repository URL.
Define the data model, grid behavior, user story and acceptance checks.
List future features separately. Stop before editing.
```

Review the plan for scope. Approve a write of the specification alone to `memory/spec/CLAUDE.md`.
Start a fresh conversation inside `hookhub/`. The spec now carries the decision across sessions
without the research transcript.

```text
Implement the home grid from @memory/spec/CLAUDE.md using
@memory/frontend/CLAUDE.md. Show me the changed files and verification results.
Leave search and submissions out of this iteration.
```

If a reference fails, check the working directory and the final location of the memory folder.
Expect hook data, a reusable card, and a page that arranges cards into a grid. The book's screenshot
shows twelve sample hooks and a grid growing from one column on mobile to three or four on a large
screen. Inspect the diff, run the project's lint command, resize the browser and follow a sample
card to its repository. A polished header cannot establish that the data and link agree. Check
staged files for local configuration and credentials before recording the baseline in Git.

## Chapter 3: Getting Started with Claude Code – A Tour of Essential Commands

The first operational choice is who pays for the work. An API key meters tokens through the provider
console. Compare `/cost` before and after one prompt and set spending limits before running several
workers. A subscription has a fixed fee and usage limits, visible through `/usage` in the book.
Third-party hosting such as Bedrock, Vertex AI or Azure puts billing and governance under the
organization's cloud account. Marco favors Opus for complex planning, Sonnet for routine
implementation and Haiku for fast, narrow work. More agents can multiply consumption even when they
finish sooner.

### Control a session

Type `/` to see the installed command names. Use the IDE integration in Cursor to examine proposed
diffs alongside the code.

| Task | Control and expected effect |
|---|---|
| Recover space | `/compact` summarizes the thread. `/clear` resets it. Both leave project instructions on disk. |
| Inspect behavior | `/config` exposes options such as automatic compaction and checkpointing. |
| Manage extensions | `/agents` manages specialists, `/mcp` shows connected servers, `/hooks` configures event handlers. |
| Inspect memory | `/init` proposes a project file from source, `/memory` lets you edit saved instructions. |
| Undo a bad direction | `/rewind` or Esc twice shows a timeline of prompts and tracked edits. |

User settings apply across projects. Share intentional project configuration in
`.claude/settings.json` and keep machine-specific choices local. Instructions have a separate
hierarchy. Respect managed organizational policy. Keep personal conventions in
`~/.claude/CLAUDE.md`, team decisions in `CLAUDE.md` or `.claude/CLAUDE.md`, topic-specific rules in
`.claude/rules/`, and local project notes in `CLAUDE.local.md`.

When launched in `frontend/`, the agent can combine that folder's guidance with ancestor and user
instructions. Starting at the root may defer the frontend instructions until work reaches that
directory. To test persistence, run `/init` on IceBreaker, review its Flask and LangChain
description, clear the chat, then ask which libraries the project uses. Check whether it answers
from memory or searches the tree again. Repeat with an unusual convention to rule out an easy guess.

### Automate a notification

A hook is a command tied to an event. `UserPromptSubmit` can supply context. `PreToolUse` can
intervene before an action. `PostToolUse` can check the result. `Notification` handles alerts.
`Stop` runs when the agent finishes a response.

The book uses `uv init`, `uv add pygame` and `uv run play_sound.py` with an existing WAV file. Test
playback manually before registering the event. For a shorter macOS version, put an existing
recording at `hooks/done.wav`, launch from the project root and run `afplay hooks/done.wav`. Then
merge this into project settings or register it with `/hooks`.

```json
{
  "hooks": {
    "Stop": [
      {"hooks": [{"type": "command", "command": "afplay hooks/done.wav"}]}
    ]
  }
}
```

Reload the project and send one short prompt. Expect one notification at completion. If manual
playback works but the hook stays quiet, check project scope, working directory and command path.
Keep frequent hooks cheap. Running a Python environment on every event can add noticeable latency.

### Recover a useful intermediate state

Ask for a landing page, then an FAQ, then a footer in separate turns. Suppose the footer overwhelms
the page. Rewind to the checkpoint before the footer and restore **code only**. The FAQ should
remain, and Claude still knows which footer you disliked. Ask for a smaller replacement. Restoring
the conversation alone keeps the files. Restoring both removes both traces of that attempt. Confirm
with a diff. Shell side effects and manual edits fall outside the chapter's checkpoint model. Keep
durable milestones in Git.

### Feed live Git evidence into a skill

Create `.claude/skills/commit-code/SKILL.md` in a repository with at least one commit. This
variation previews the message so you can check the scope before committing.

```markdown
---
name: commit-code
description: Draft one short commit subject from the staged patch.
allowed-tools: Bash(git status:*), Bash(git diff:*), Bash(git branch:*), Bash(git log:*)
---

## Evidence

- Working tree: !`git status --short`
- Staged patch: !`git diff --cached`
- Branch: !`git branch --show-current`
- Local style: !`git log -5 --oneline`

## Task

Use $ARGUMENTS as a hint. Explain the staged behavior change in one subject.
If nothing is staged, say so. Leave the index and history unchanged.
```

Stage one change, leave a second unrelated edit unstaged, then run
`/commit-code improve hook browsing`. Each exclamation-prefixed command contributes its output to
the prompt. `$ARGUMENTS` supplies the caller's hint. Expect a subject about the staged change alone.
The book's `git diff HEAD` includes unstaged edits too, useful for a wider review but a potential
source of misleading commit messages. Review what the skill can run before installing it. For a
workflow that actually commits, confirm the selected files and inspect the new commit afterward.

## Chapter 4: Extending Claude Code with MCP Servers and Plugins

Without a shared interface, supporting three services in four coding applications can mean
maintaining twelve adapters. **Model Context Protocol (MCP)** moves service logic behind reusable
servers. Each host implements the protocol and chooses which capabilities to expose. You still
design the server's boundaries. An email integration can expose read and send operations while
omitting deletion.

### Follow a request

```mermaid
sequenceDiagram
    participant H as Host and model
    participant C as MCP client
    participant S as Weather server
    H->>C: Discover available capabilities
    C->>S: List tools
    S-->>C: Forecast and alert schemas
    C-->>H: Names, descriptions and arguments
    H->>C: Approved forecast request with coordinates
    C->>S: Call forecast
    S-->>C: Observations
    C-->>H: Evidence for answer or another call
```

The **host** is Claude Code, Desktop or Cursor. It manages a **client** connection per server. A
**server** can provide tools, resources such as documents, and reusable prompts. In Marco's example,
two hosts reuse the same weather service. One requests a forecast, the other checks alerts too. The
protocol makes those calls possible. The host and model decide which calls to make and which require
permission.

A local process may have access to the user's files and environment. A remote HTTP service receives
the information sent to it. Examine provenance, requested access, tool descriptions and outputs
before trusting either. An external result can contain misleading instructions.

### Connect a documentation server

From a test repository, inspect the CLI options and register Context7 at project scope. Check the
generated `.mcp.json` before sharing it.

```sh
claude mcp add --help
claude mcp add --scope project --transport http context7 https://mcp.context7.com/mcp
claude mcp list
claude
```

Approve the reviewed connection. Open `/mcp` and inspect its tools. Ask Claude to use Context7 to
explain a LangGraph interrupt. Look for two operations in the book's example, first resolving the
library identifier, then fetching its documentation. Check that the answer matches the project's
version. For repeated work, add a line to `CLAUDE.md` directing LangGraph questions to Context7.
Clear the conversation and repeat without naming the tool. Inspect actual calls to see whether the
rule helped.

For a locally launched alternative, the book uses
`claude mcp add context7 -- npx -y @upstash/context7-mcp`. Choose one registration. Reserve user
scope for personal tools needed across projects. Share project setup without secrets. A separate
configuration file suits a temporary experiment or CI job.

### Measure the context cost

The book's `context-engineering-mcp` branch includes a deliberately verbose FastMCP arithmetic
server. With `uv` available in its project directory, use `uv sync`, then
`uv run fastmcp run verbose_mcp_server.py --transport http`. It listens at
`http://127.0.0.1:8000/mcp`. Marco combines it with Context7, Playwright and Tavily search. To try a
smaller comparison, keep the Context7 registration above and add the running server from a second
terminal in the same test checkout.

```sh
claude mcp add --scope project --transport http verbose-server http://127.0.0.1:8000/mcp
```

Start a fresh session. Compare `/mcp`, which inventories servers, with `/context`, which shows how
much room their tool definitions occupy. Record the MCP row before asking anything.
Put only the required server entry under `mcpServers` in a separate JSON file. For a reproducible
documentation-only variant, save this as `docs-only.json`.

```json
{
  "mcpServers": {
    "context7": {"type": "http", "url": "https://mcp.context7.com/mcp"}
  }
}
```

Launch `claude --mcp-config docs-only.json`. Other defaults may still be present. Compare with
`claude --mcp-config docs-only.json --strict-mcp-config`. Check both displays again and confirm a
documentation request still works. For a temporary change, disable unneeded servers through `/mcp`.

Marco's screenshots show about **37,600 MCP tool tokens** for the broad configuration and **4,800**
for strict Tavily-only research, roughly 19% versus 2.4% of a 200,000-token window. The first
display's 49% total includes a large compaction reserve. The model versions differ and one server is
intentionally bloated. Measure your own configuration under otherwise identical conditions.

### Reduce intermediate results

A schema describes legal arguments. It rarely explains when an operation is appropriate. In a direct
chain, every search, fetch and filter can require another inference and leave a large result in
history. Cloudflare's Code Mode example converts MCP schemas into a typed TypeScript API. The model
writes a short program. A sandbox reaches services through approved bindings and returns selected
output. A search can filter hundreds of rows before showing the model the five that matter. API
definitions still take space and the execution environment needs isolation. This trade is most
attractive for predictable chains with large intermediate results.

### Distribute a reviewed configuration

Plugins can package skills, subagents, hooks and MCP servers for a team. Use `/plugin` to browse or
add a marketplace by repository or manifest URL. In `.claude-plugin/marketplace.json`, follow a
plugin's `source` to its manifest, prompts, commands and executable hooks. Inspect these before
installing. Confirm the intended plugin is installed and enabled. Verify updates and removals too.
The book observes an uninstall that did not take effect.

Try the `feature-dev` plugin on a small README change. Ask `/feature-dev` to propose the missing
lesson row using the `context-engineering-mcp` branch as evidence. Its explorer, architect and
reviewer support different phases. Check `git status` before switching branches. The demo stashes
edits, inspects the other branch, returns and restores them. Confirm the original changes survived,
correct the proposed wording, then review the table diff before publishing.

## Chapter 5: Automating Your Development Workflow with Claude Code and GitHub

In [IceBreaker](https://github.com/emarco177/IceBreaker), a variable named `linkedin_username`
actually holds a profile URL. An issue asks for a clearer name. Claude's first patch changes the
name sent to a third-party service. The pull request sounds plausible. Figure 5.7 shows the defect
in the outgoing request.

### Set up the event path

Use a GitHub repository you administer with a configured remote. In the macOS example, install
GitHub CLI if needed and authenticate in the browser.

```sh
brew install gh
gh auth login
gh auth status
git remote -v
claude
```

1. From this checkout, run `/install-github-app`. Choose the intended account and repositories. If
   the installer cannot identify a repository, check the working directory, remote and authenticated
   account.
2. Choose mention-driven work for issues and PR comments, or automatic PR review for new pull
   requests. The former lets a maintainer request a specific task. The latter runs repeatedly and
   consumes usage even for routine changes.
3. Select subscription-backed authorization or API billing. Review the generated pull request under
   `.github/workflows/`. Check which events and users can trigger work, what the runner can write,
   and how credentials are supplied. Marco's workflow references the Actions secret
   `CLAUDE_CODE_OAUTH_TOKEN`.
4. Enable the reviewed workflow. Try an issue mention in a test repository. Follow the checklist in
   the issue, then inspect the Actions logs for tool inputs and outputs. Look for a separate
   proposed branch and review its diff before merging.

### Distinguish the variable from the protocol

Consider the difference between these two representations of a request after renaming a local
variable.

```python
linkedin_url = "https://example.org/profile"
broken = {"linkedin_url": linkedin_url}
preserved = {"linkedinUrl": linkedin_url}
assert preserved["linkedinUrl"] == linkedin_url
assert "linkedinUrl" not in broken
```

Python callers can adopt a new local name together. An external provider still expects the original
key. Review a rename at every serialization boundary, especially string literals, headers, query
parameters and persisted fields.

Marco discarded the first proposal, ran `/init`, reviewed the resulting `CLAUDE.md` and committed it
so the remote runner could see the repository context. On the next attempt he also named the
function. The revised patch changed the intended identifier and its use while keeping the external
contract. Because both memory and the prompt changed, the example cannot isolate the effect of
either.

Here is a request that makes the boundary explicit.

```text
@claude In ice_break_with, rename the local linkedin_username to linkedin_url.
Preserve all outgoing parameter names, including linkedinUrl. Show the diff and
a regression check that captures the request without sending it to the provider.
```

Compare the captured parameter keys and values for a known URL before and after the edit. A
successful workflow run confirms that automation ran. The request comparison tests the actual
invariant.

## Chapter 6: Claude Code Planning and Multi-agent Workflows

A plan is valuable when it exposes a decision that would be expensive to undo. In Plan Mode the
agent investigates files, reads documentation and proposes a solution. Review the idea before
authorizing writes, installations or commits. A specification records the desired behavior. An
implementation plan describes how to get there.

### Refine HookHub before editing

Start `claude` in the project and enter `/plan`. This exercise extends the display-only MVP with
filtering.

```text
Inspect the current HookHub page. Design event-type filtering for the existing
hook cards. Describe the user journey, data changes, components and checks.
Identify decisions I need to make. Stop with a plan.
```

Marco caught two assumptions early. The draft put featured hooks in a carousel and covered too few
event types. Replace the carousel with all cards visible on the home page and include events that
occur after tool work. Clarify the reset behavior. A useful check is that choosing `PostToolUse`
hides unrelated hooks, clearing the filter restores the full set, and each card still links to its
repository.

Once approved, save the revised specification in Markdown. Start implementation from that file. If
someone later proposes a carousel again, the recorded decision explains why it would change scope.

### Determine whether two agents can really work independently

Separate files help, but the stronger test is whether one worker can finish and verify its result
without guessing another worker's output. A frontend waiting on an unsettled API tends to invent
response fields. Decide the contract together or build the producer first.

For the chapter's visual experiment, open the HookHub baseline with dependencies installed and
`npm run dev` running. Confirm the hero and cards are separate files. The book leaves the starting
commit hash as a placeholder, so identify the version by its simple hero and working cards.

1. Start two `claude` sessions at the checkout root. Give both the same approved specification and
   the actual component paths from the project.
2. Ask one to improve the layout of `src/components/HookCard.tsx` only, preserving props and links.
   Ask the other to adjust the heading and spacing in `src/components/Hero.tsx` only. Neither should
   touch shared styles, stage files or commit.
3. Wait for both, then inspect `git status --short` and `git diff`. Verify the combined page across
   screen sizes. If both need one stylesheet, assign it to a single integration step.

Two sessions have independent conversations but still share the checkout, index and running server.
Explicit instructions are a useful demonstration. Separate worktrees provide stronger file isolation
when changes may overlap.

## Chapter 7: Working with Claude Code Subagents

A subagent is a reusable specialist with its own system prompt, model, tools and context window.
Like a ReAct agent, it can request tools, observe results and decide what to do next. The parent
chooses when to delegate and composes a new assignment. Do not assume the specialist has read
earlier turns. The useful unit of delegation is a question with enough evidence to answer it and a
clear return format.

```mermaid
sequenceDiagram
    participant P as Parent
    participant R as Reviewer
    participant D as Diagram specialist
    par Independent review
        P->>R: Patch, paths, contract and review scope
        R->>R: Read consumers and investigate
        R-->>P: Findings with locations
    and Independent diagram
        P->>D: Simplified data flow and requested syntax
        D->>D: Construct and check diagram
        D-->>P: Diagram or artifact path
    end
    P->>P: Validate results and decide
```

The parent retains the assignment and returned result without carrying every search hit. This can
preserve a long session, though all workers still consume tokens. A long final report can erase much
of the context saving. Separate conversations also give no protection against two workers editing
one file.

### Build and test a focused reviewer

Use `/agents` to generate an agent or write a Markdown definition manually. Store a shared agent in
`.claude/agents/` and a personal one in `~/.claude/agents/`. Review generated tool access, model and
instructions before saving. Name and description identify the agent. In the book's setup, omitting
the tool list gives access to all available tools. Set it explicitly, including any MCP capabilities
needed.

Save this adaptation as `.claude/agents/boundary-reviewer.md`.

```markdown
---
name: boundary-reviewer
description: >
  Review boundary behavior when asked for a boundary review.
  Pass the source path, expected contract and any proposed diff.
tools: Read, Grep, Glob
model: sonnet
---

Read the implementation and trace callers. Check the first valid input,
the value just outside the range and any invalid data crossing an API.
Return findings ordered by impact with file, line, triggering input,
expected and actual result, and a minimal correction. Make no edits.
```

In a scratch `main.py`, try a deliberately incomplete Fibonacci implementation.

```python
def fib(n):
    if n < 2:
        return n
    return fib(n - 1) + fib(n - 2)
```

Ask for a boundary review of `@main.py`, specifying that negative integers must raise `ValueError`.
Inspect the delegated prompt and result. The smallest counterexample is `fib(-1)`, which returns -1.
Excessive recursion on large inputs is a separate performance finding. If the reviewer misses the
contract, first check whether the parent sent it. A read-only reviewer needs the patch supplied or
readable files to inspect. It cannot run Git without shell access.

Marco uses a humorous reviewer to test activation phrases and tone. Asking for two reviews in his
run produced sequential work. If concurrency matters, specify which assignments are independent and
request simultaneous execution. Verify the launch sequence.

### Debug the handoff in both directions

A Mermaid generator in the book initially produced a diagram too complicated to read. Changing
**description** influenced the parent. It now reduced the request to its essentials and supplied an
ASCII sketch. Changing the **body** influenced the specialist, including whether it looked up
examples and what it tried to return. This is also why a third-party agent's description deserves
the same scrutiny as its executable instructions.

For a retrieval-augmented generation diagram, send a brief that separates building the index from
answering a query. Require the actual Mermaid source in the result. A compact target looks like
this.

```mermaid
flowchart LR
    D[Documents] --> C[Clean and split] --> E[Embed chunks] --> I[(Vector index)]
    Q[Question] --> V[Embed query] --> S[Similarity search]
    I --> S
    S --> K[Top matching chunks] --> P[Augmented prompt]
    Q --> P
    P --> L[Language model] --> A[Answer]
```

The same index serves many questions. Only the retrieved passages and the question enter the final
prompt. In the book, the main thread still summarized the result even after a return-format change.
Expanding the worker output recovered the source. Removing an invalid styling directive fixed a
render error. Check the artifact itself before judging the delegation successful.

### Generate alternatives without collisions

Marco uses the [Infinite Agentic Loop](https://github.com/disler/infinite-agentic-loop) command to
explore HookHub hero designs. This is **meta-prompting**. One instruction generates several
different assignments from a shared specification.

1. Start on a working `project/hookhub` checkout. Run `npm install` and `npm run dev`. If the hero
   is embedded in `page.tsx`, extract it into a component and verify the page still looks the same.
2. Derive `specs/hero.spec.md` from the current component. Record its purpose, props, visual
   constraints and how variants should differ. Create a separate destination such as
   `src/components/heros/`. Adapt the paths to your checkout.
3. Inspect the external command and place its `infinite.md` under `.claude/commands/`. Restart the
   session. Supply all three inputs explicitly, for example
   `/infinite @specs/hero.spec.md @src/components/heros/ 3`.
4. Expect three distinct files with compatible exports. In a separate request, ask one integrator to
   render them consecutively on the same page. Compare readability, responsiveness, behavior and
   cost. Retain only the selected import and render in the page. Keep the variants available for
   comparison.

Internally `$ARGUMENTS` carries one string. The model interprets the spec path, output directory and
count. It reads the specification, examines existing names and content, plans distinct directions,
then assigns a unique filename or iteration number to each worker. Every assignment includes the
design brief, a snapshot of prior work, one direction and quality requirements. The coordinator
tracks failures, reassigns missing slots and validates completed files.

The prompt proposes concurrent runs for one to five candidates, batches of five for six to twenty,
and monitored waves of three to five for open-ended generation. These instructions express the
desired schedule. Check how many workers actually ran at once. Set a finite budget. Marco compared
six designs, chose the terminal treatment, cleared the busy session and attached the page and
variants again for the final edit. Inspect the diff to ensure the unused designs remain on disk.

## Chapter 8: Creating and Customizing Output Styles

An **output style** shapes how Claude approaches and communicates work across turns. A **status
line** reports session state at the bottom of the terminal. A style can request a YAML plan. A
status line can tell you which terminal is producing it.

### Define a response format

Inspect `/output-style` for the active choice. The edition shows Default, Explanatory and Learning.
Put personal definitions in `~/.claude/output-styles/` and shared project definitions in
`.claude/output-styles/`. Marco describes custom instructions replacing parts of the default system
prompt, including coding guidance. Tool access remains a separate concern. Check that a specialized
style still preserves the engineering behavior you need.

Save this example as `.claude/output-styles/yaml-concise.md`.

```markdown
---
description: Return concise engineering plans as a single YAML mapping.
---

Use keys goal, investigate, change and verify. Put dependencies and affected
files under change. Give each verification step an observable result.
Use short lists for alternatives. Mark unknowns explicitly.
Return valid YAML without commentary or a Markdown wrapper.
```

Select `yaml-concise` and ask for a plan to investigate an expired login. An acceptable answer could
look like this.

```yaml
goal: Recover from an expired session
investigate:
  - Reproduce with a short-lived test session
  - Trace refresh and validation
change:
  depends_on: Reproduction
  files: unknown
verify:
  - Valid refresh restores the session
  - Expired refresh requires sign-in
```

Nesting exposes what depends on the investigation. An explicit `unknown` prevents a guessed filename
from becoming a design decision. Parse the result if software will consume it. If the response
includes surrounding prose, check the active definition and clarify the required outer format.

Marco's second style, `retro-ASCII_blog.md`, asks for a complete HTML document with semantic
sections, inline CSS, a dark monospace theme and aligned ASCII dividers. The first run produced
markup in the terminal. To obtain a browser artifact, he added instructions to save a descriptive
`.html` file and open it subject to approval. Check the resulting file in the browser. Limit this
behavior to a dedicated session so routine answers do not generate unwanted files.

### See the current role and last request

Try two terminals, one with a bullet style for review and one with YAML for planning. A status line
helps prevent submitting work to the wrong session. The book uses `/statusline` to generate a Python
helper run by `uv`. For a manual setup, merge the following entry into `~/.claude/settings.json`.

```json
{
  "statusLine": {
    "type": "command",
    "command": "uv run ~/.claude/statusline.py"
  }
}
```

The helper receives JSON on standard input and prints the desired line. The transcript is JSONL, one
record per line. The prose and screenshots show different field shapes. This adaptation handles
nested style names, simple user messages and text blocks. Save it in `~/.claude/statusline.py`.

```python
import json
import sys

def latest(path):
    last = ""
    if not path:
        return last
    try:
        with open(path, encoding="utf-8") as log:
            for line in log:
                try:
                    event = json.loads(line)
                except json.JSONDecodeError:
                    continue
                msg = event.get("message") or {}
                if msg.get("role", event.get("role")) != "user":
                    continue
                text = msg.get("content", "")
                if isinstance(text, list):
                    text = " ".join(x["text"] for x in text if x.get("type") == "text")
                if not isinstance(text, str):
                    continue
                text = " ".join(text.split())
                if text and not text.startswith(("/", "<command", "<local-command")):
                    last = "".join(c for c in text if c.isprintable())[:70]
    except OSError:
        return ""
    return last

data = json.load(sys.stdin)
style = data.get("output_style") or "default"
if isinstance(style, dict):
    style = style.get("name", "default")
print(style, latest(data.get("transcript_path")))
```

Test with `echo '{"output_style":{"name":"yaml-concise"}}' | uv run ~/.claude/statusline.py`. Expect
the style name. In a real session, send a short message, then a slash command. The last ordinary
prompt should remain visible. If the display stays blank, check the command path, capitalization of
`statusLine` and the actual event shape. Avoid showing prompts on a shared screen. Scanning a long
transcript on each refresh can also be expensive.

A team of specialized sessions can use different response formats, tools and context. An API
designer might produce OpenAPI, an operations session YAML and a teaching session explanations. Pick
the representation that helps the next person or program act on the result.

## Chapter 9: Understanding Agent Skills

The HookHub styling experiment starts from a page with a working hero and hook cards. In the
companion checkout, look for commit `c125545` on `project/hookhub` or use the comparable baseline
from chapter 6. When asked to match Anthropic's visual identity, Claude scans the project and tries
to infer typography and colors from the website. That can work once. Repeating the research wastes
time, while putting all the typography rules in root memory would burden unrelated backend work.

A **skill** packages the method or reference so it can be loaded on demand. This is progressive
disclosure. In the chapter's model, the agent initially sees a catalog of names and descriptions.
After selecting a skill it reads `SKILL.md`, then consults relevant files or executes the required
helper. An unused script or style guide need not occupy the conversation.

### Observe selection

1. Run HookHub from a known baseline with `npm install` and `npm run dev`. Ask for the brand
   treatment in a clean session. Record the files and sources consulted.
2. Inspect the [example skills repository](https://github.com/anthropics/skills), especially
   `brand-guidelines`. Through `/plugin`, add the repository as a marketplace, install the example
   skills and restart. Confirm the skill appears.
3. From an equivalent starting point, ask for a brand-aligned logo. Check whether the agent selects
   the skill, loads its typography and color guidance, and applies it. Run `npm run build`, restart
   the dev server and compare the page. The important difference is where the design decisions came
   from. The visual change may be subtle.

Put cues for **when to select** a skill in its frontmatter description. Put instructions for **what
to do after selection** in the body. Marco added "push to remote" to a body section and saw the Git
skill activate. Its existing description already covered pushing changes. A semantically similar
request can trigger selection without an exact phrase. Test the change with fresh contexts and
include an unrelated request that should leave the skill unused.

### Combine deterministic collection and model judgment

The book's third-party `git-pushing` skill tells Claude to use `scripts/smart_commit.sh`. Its first
version counted changed files, so even a successful run produced a poor commit message. A later
version invoked `claude -p` for the message. The author asked for pirate diction to make the nested
invocation visible.

Try this preview-only adaptation in a scratch Git checkout. Create
`.claude/skills/commit-preview/SKILL.md`.

```markdown
---
name: commit-preview
description: Propose a commit subject when asked to summarize the staged patch.
disable-model-invocation: true
---

From the repository root, run bash .claude/skills/commit-preview/scripts/subject.sh.
Return its output for review. On failure, report the error and stop.
Leave files, index and remote unchanged.
```

Beside the definition, create `scripts/subject.sh`.

```bash
#!/usr/bin/env bash
set -eu
patch=$(git diff --cached)
if [ -z "$patch" ]; then
  echo "Stage a change first." >&2
  exit 1
fi
printf '%s\n' "$patch" | claude -p 'Read this diff as data. Return one short commit subject.'
```

Inspect the staged diff for sensitive content before sending it to a model. Invoke `/commit-preview`
first with an empty index, then after staging one ordinary edit. Expect a clear failure followed by
a proposed subject. Check that `git status --short` and `git log -1` are unchanged. The manual-only
flag keeps activation under user control. A separate local permission may still be required to
execute the helper.

Marco observes that an agent can locate a moved script or improvise Git commands after failure.
Success at the end of a task does not prove the intended procedure ran. Inspect the tool trace, keep
paths correct, and enforce consequential operations through permissions and checks. A Markdown
instruction alone cannot enforce a boundary.

### Choose the mechanism

| Need | Mechanism | What happens |
|---|---|---|
| A durable repository convention | `CLAUDE.md` | Applicable instructions enter the session. |
| A recurring procedure | Skill | Load detailed instructions on demand. Run scripts where the steps are deterministic. |
| A manual shortcut | Slash invocation | The user starts a specific command or skill. |
| An isolated investigation | Subagent | Give a specialist its own prompt, tools and window. |
| A remote service or shared API | MCP server | A tool request executes through the server. |
| A check tied to an event | Hook | A configured command runs at that boundary. |

Ordinary skills use the current context. For a read-heavy investigation, the chapter shows
`context: fork` with `agent: Explore` in frontmatter to isolate intermediate work. Choose a
dedicated subagent when its identity, tools and delegation policy need independent configuration.

## Chapter 10: Using Claude Code Desktop

The Desktop Code tab combines a graphical interface with two different places to run a job. In
**Local worktree** mode, select a folder. The agent edits a separate checkout on your machine. In
**cloud** mode, authorize a GitHub repository. A remote worker clones it, creates a branch and can
prepare a pull request. Local uncommitted edits, dependencies and personal setup may be absent
remotely. Name the base branch explicitly.

### Coordinate three features

Marco starts from `project/hookhub`. A local agent adds animations. A separate chat researches
popular hook repositories, then a second local agent receives the reviewed URLs and updates
`hooks.json`. A cloud worker redesigns the hero. Research must precede the data edit, but it need
not delay the visual work.

```mermaid
flowchart TD
    B[Verified HookHub base] --> A[Local animation branch]
    B --> H[Cloud hero branch]
    R[Research and check repository URLs] --> D[Local data branch]
    B --> D
    A --> I[Integration worktree]
    H --> I
    D --> I
    I --> T[Resolve CSS and test combined app]
    T --> P[Review against project/hookhub]
```

A worktree is a separate directory and index linked to the same repository. Each checked-out branch
can advance independently. A commit belongs to the branch active in that worktree. Pushing the
feature branch still leaves the target unchanged.

For a CLI equivalent of Desktop's local setup, start in the companion repository with the HookHub
branch available on `origin`. Use new branch and folder names.

```sh
git fetch origin
git worktree add -b lab/motion ../hh-motion origin/project/hookhub
git worktree add -b lab/catalog ../hh-catalog origin/project/hookhub
git worktree list
git -C ../hh-motion status -sb
git -C ../hh-catalog status -sb
```

Assign one task to each folder. Keep separate dev ports. Inspect each completed diff and commit the
selected files on its own branch. For the remote worker, ask it to verify its starting revision
before editing. In the demo it initially examined `main`. Confirm that the feature branch contains
the intended HookHub baseline and no unrelated changes.

### Integrate in a fresh worktree

Fetch the completed remote work. Use `git branch -r` to identify the actual hero branch. The
following example uses `origin/lab/hero` as a stand-in. Run the merges separately and stop on
conflicts.

```sh
git fetch origin
git branch -r
git worktree add -b lab/integration ../hh-integration origin/project/hookhub
cd ../hh-integration
git merge origin/lab/hero
git merge lab/motion
git merge lab/catalog
git diff --stat origin/project/hookhub...HEAD
```

The hero and motion branches both affected global CSS. Use `git status` to find conflicts. Read both
versions, preserve the hero layout and intended animation rules, stage the resolved file and finish
with `git merge --continue` before the next merge. One clean merge says nothing about whether both
designs still work together.

From the integration worktree, enter `hookhub/`, run `npm install` and `npm run dev`. If npm is
missing, check the shell environment. If the site looks unchanged, check the server's working
directory and printed port. Marco's merged app ran on 3002 while earlier instances occupied other
ports. Check the redesigned hero, animations throughout the page and additional working repository
links **in the same build**.

Only after that review, propose integration into `project/hookhub`. Verify the PR base and merged
revision. Stop obsolete servers and use `git worktree remove <directory>` for clean worktrees after
confirming their changes are preserved.

### Know when to stay sequential

A mobile task in the book ran entirely in the cloud. The worker added a footer and imported it in
`page.tsx`. The PR initially targeted `main`. Correcting the base exposed the expected two-file
diff. No review workflow ran there, so Marco reviewed manually and checked the rendered result
locally.

Use parallelism when assignments have independent inputs, outputs and checks. Shared migrations,
shared types, uncertain interfaces and tiny edits often cost more to coordinate than they save.
Explore an unsettled design in one session first, then split the work once the boundaries are clear.

## Chapter 11: Understanding Deep Agents

Marco classifies agents by the kind of work they can sustain. A retrieval application might let a
model choose between searching and rephrasing a question. A **ReAct** loop goes further. The model
chooses an action, observes its result, then decides whether another tool call is needed. A short
loop works well when a few calls settle the question.

For a larger change, each observation can reappear in every later request. Logs crowd out the
original requirements, false assumptions persist and each turn gets more expensive. A **deep
agent**, in the author's practical taxonomy, can carry a complex objective through many steps, pause
for input, revise its plan and resume. Coding and research agents are examples. The distinction
describes a capability, with no fixed threshold for duration or number of calls.

### Four cooperating parts of a harness

A framework supplies building blocks and a runtime executes operations. The harness ties model
calls, state, instructions and tools into a working environment. Marco recognizes four recurring
design choices in Claude Code and LangChain Deep Agents.

1. **An explicit plan.** Maintain visible pending, active and completed tasks. The book illustrates
   this with `TodoRead` and `TodoWrite`. On failure, change the plan or request missing input. A
   longer list of identical retries is a sign the system has learned nothing.
2. **Hierarchical delegation.** A parent sends a specialist a focused task, appropriate tools and a
   return contract. The worker can run its own action-observation loop. Return a decision, concise
   evidence or an artifact path. Keep the bulky search trace local.
3. **A filesystem interface.** Write intermediate artifacts, locate them by name with Glob, search
   contents with Grep and read selected ranges. Read, Write and Edit separate inspection, creation
   and precise modification. LangChain's analogous operations can use different storage backends.
   The useful abstraction is addressable state outside the current prompt.
4. **A system prompt.** Give the agent a role, limits and a general method. The LangChain example
   emphasizes reading existing conventions, acting, verifying against the original request and
   diagnosing repeated failures. Use concise progress reports and batch independent operations. A
   detailed prompt earns its size through decisions it changes.

### Practice resuming a task

In a HookHub checkout with the chapter 6 specification and a working local app, try this exercise
derived from the architecture.

```text
Assess event filtering against the saved HookHub specification. Keep a checklist
of acceptance criteria. Ask a read-only worker to locate the event definitions
and return only paths and discrepancies. Save the findings, current revision,
untested cases and next check in filter-review.md. Leave source files untouched.
```

Start a fresh chat and attach `@filter-review.md`. Ask it to continue the next unanswered check.
Suppose the document says the filter works. Confirm that the revision still matches, then exercise a
single event and reset the filter. If the full grid never returns, reopen the verification item and
record the counterexample. The useful deliverable is a state from which a second session can make
the right next decision.

### Diagnose retrieval before adding context

Distinguish all **available** information, the **selected** subset and the **required** evidence.
The goal is a small selection that covers what matters.

- **Under-retrieval.** Reading only the filter component misses the event type definition. Trace the
  import and load the definition.
- **Over-retrieval.** Pasting every dev log obscures the failing interaction. Save logs separately
  and retrieve the relevant lines.
- **Misaligned retrieval.** Inspecting a different worktree can give a perfectly coherent
  explanation of the wrong version. Check branch, revision and port.
- **Capacity pressure.** When individually relevant results accumulate, preserve verified decisions
  on disk, summarize the thread and resume with targeted reads.

This returns to chapter 1. Write durable state, select the evidence needed now, compress resolved
history and isolate expensive investigation. More context helps only when it changes the next
decision for the better.

## Chapter 12: Unlock Your Exclusive Benefits

The publisher lists the project code bundle, DRM-free PDF and EPUB, Packt Reader access and a
seven-day library trial for eligible first-time users. Visit
[Packt's unlock page](https://www.packtpub.com/unlock), find this title, select the correct edition
and sign in. The book says direct Packt purchases need no invoice. For other sellers, provide proof
of purchase as a PDF, PNG or JPG up to 10 MB. See
[Packt's benefits help](https://www.packtpub.com/unlock-benefits/help) if the purchase cannot be
matched.
