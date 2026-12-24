# Claude Code Masterclass

By Luca Berton

## How to use this book

Berton teaches a way to delegate coding while keeping responsibility for the result. A plausible
patch and a passing test can share the same wrong assumption. Before you accept either, decide what
evidence would convince you that a user can actually do the job.

The [workshop repository](https://github.com/lucab85/Claude-Code-Bootcamp) pairs each lab in
`exercises/part-NN/README.md` with a `solution/` directory. Work in your own `module-NN/` folders.
Compare behavior and trade-offs with the solution after your first attempt. Chapters 9 through 11
form one lab. Chapter 12 is module 10. The commands and product names here follow the July 4, 2026
edition.

## Prerequisites and pre-work

Use a terminal on macOS, Linux, or Windows with WSL2, an editor, Git 2.30+, and an account with
Claude Code access. Use Python 3.11+ for the main track. Install Node.js 20+ for the environment
check and the TypeScript alternatives in modules 2, 4, and 5. On Windows, do the labs inside the
Linux shell. Several examples below use the Python package runner `uv` to keep exercise dependencies
separate. If you prefer a virtual environment, install the packages named by each `--with` option
there and run the command that follows.

```sh
git clone https://github.com/lucab85/Claude-Code-Bootcamp.git
cd Claude-Code-Bootcamp
```

## 01. Setup & the AI-First Mindset

**Plan, implement, test, review, commit.** In the plan, describe a change you can check. Let Claude
implement it. Execute the result against that plan. Read the entire diff as if you were reviewing a
stranger's pull request. Commit one coherent change only when you can explain it. Berton identifies
skipping review as the most common failure. A test can confirm the requested behavior while missing
an unrelated change to another caller.

### Establish a working baseline

The book recommends the native installer. Its npm alternative works with the Node setup above. From
the workshop checkout, install once if needed, then check the toolchain.

```sh
npm install -g @anthropic-ai/claude-code
claude --version
claude doctor
mkdir -p module-01
{ python3 --version; node --version; git --version; } > module-01/environment.txt
cat module-01/environment.txt
claude
```

Follow the sign-in prompt. Check for three version lines. A missing line points to a tool or PATH
problem. If the CLI starts but requests fail, check authentication with `/doctor`. Ask Claude to
explain the five steps, then write your own paragraph in `module-01/loop-notes.md`. Include a bug
that review could catch after a successful test.

| Decision | Control |
|---|---|
| Find commands or diagnose setup | `/help`, `/doctor` |
| Choose a model | `/model`. Start with Sonnet, try Opus for hard design decisions, use Haiku for repetitive work. |
| Manage cost and history | `/cost` measures usage. `/compact` preserves a summary. `/clear` starts a fresh attempt. |
| Establish conventions or review work | `/init` drafts project instructions, `/memory` edits them, `/review` inspects changes. |

## 02. Prompting Like a Tech Lead

A useful prompt is a small specification. **GCOE** means goal, constraints, output format, and
examples. A request like "make a task CLI" leaves the language, dependencies, storage, and exit
codes open. A result can look right on screen while breaking every script that calls it.

In an empty `module-02/` directory, start `claude` and give it a prompt like this.

```text
Goal
Manage tasks across separate terminal sessions. Support add, list, done and delete.

Constraints
Python 3.11, argparse and standard library only. Store tasks in tasks.json in the
working directory. No network or background jobs. Use English messages. Exit 0 on
success, 1 for bad user input and 2 for internal failures.

Output format
Write task.py and a short usage README. List id, status, creation time and text.

Examples
With no tasks, add "Buy rice" prints the new ID 1. After done 1, list shows it
as done. Deleting unknown ID 99 explains the problem on stderr and exits 1.
```

### Verify the contract across processes

```sh
python3 task.py add "Buy rice"
python3 task.py list
python3 task.py done 1
python3 task.py list
python3 task.py delete 99
echo "$?"
python3 task.py delete 1
python3 task.py list
```

Expect status 1 only for the missing ID in this sequence. The last list should be empty. If the
first list is empty, inspect the working directory, saved JSON and reload path. Check empty titles
and unreadable data separately. Python's default `argparse` usage error exits 2, so test malformed
arguments explicitly against your chosen convention.

For TypeScript, specify Node 20, `commander`, `tsx`, `package.json` and `src/index.ts`. Substitute
`npx tsx src/index.ts` for `python3 task.py`. Try removing one constraint in a fresh attempt,
compare the diff, and record what changed in `iteration-notes.md`. This tells you which line of the
prompt earned its place.

## 03. CLAUDE.md Brain Files

Move recurring decisions into a committed `CLAUDE.md` at the repository root. A useful line changes
a future edit. A history of the project rarely does. Berton's five sections separate what is
available, how to write, how to verify, what to avoid, and what local words mean.

### Test a rule you can see

For a standalone checkout of the Python CLI, start with a file like this. Adjust the commands to
match the checkout.

```markdown
# Stack
Python 3.11. Use the standard library at runtime.

# Conventions
Use argparse subcommands. Store timestamps as ISO 8601 in UTC with an explicit offset.

# Commands
Run the CLI with python3 task.py list. Run tests with python3 -m unittest discover.

# Do-not
Never commit the generated tasks.json. Ask before adding a runtime dependency.

# Glossary
An open task is any task that has not been marked done.
```

1. Ask for a function that records when a task was completed. Save the proposed patch without
   applying it. Keep the prompt free of timestamp conventions.
2. Review and commit `CLAUDE.md`. In a fresh chat on the same starting code, repeat the prompt. Look
   for `datetime.now(timezone.utc).isoformat()` or an equivalent timestamp with an explicit UTC
   offset. A naive local time fails this rule.
3. **Trim test.** Temporarily remove Conventions and try again in a fresh chat. Restore the rule. If
   behavior never changes, try a more discriminating request or trim redundant guidance. Record
   which line you could delete and why.

Keep the file under 80 lines. Check for contradictions such as banning a library that the file
requires, or confusing development tools with runtime dependencies. If every rule seems ignored,
check the repository root and start a clean conversation. Save a copy of the committed file in
`module-03/` and a screenshot of the prompt and result as `proof.png`.

## 04. Best-of-N

Generate alternatives when verification is cheap and different designs might matter. Two independent
candidates are enough for this lab. Berton recommends trying three in practice. Use the same prompt,
fresh chats and separate folders. Save the first result in each. Asking for improvements in one
conversation tends to preserve the first design's assumptions.

### Make a fair comparison

Create `module-04/candidate-a/` and `candidate-b/`. Start Claude separately in each. Use one stack
for both runs. The alternative to the Python example is Node 20 with Hono, Zod and `better-sqlite3`.

```text
Build a Notes JSON API in notes_api.py. Use Python 3.11, FastAPI, Pydantic v2 and
sqlite3. Expose app and a configurable DB_PATH. Initialize notes.db on startup.
Give notes an ID, nonblank title, body and UTC created_at and updated_at.
POST /notes returns 201. GET /notes supports optional q search. GET and PATCH
/notes/{id} return 200. Allow partial updates. DELETE returns an empty 204.
Invalid input returns 422. Missing IDs return 404 with {"error":"not found"}.
Include launch instructions.
```

With `uv` installed, run one candidate at a time on an empty test database.

```sh
uv run --with fastapi --with uvicorn uvicorn notes_api:app --port 8765
```

From a second terminal, use the ID returned by the first request in place of 1 if necessary.

```sh
base=http://127.0.0.1:8765/notes
json='Content-Type: application/json'
curl -i -H "$json" -d '{"title":"pear","body":"green"}' "$base"
curl -i "$base"
curl -i "$base?q=pear"
curl -i "$base/1"
curl -i -X PATCH -H "$json" -d '{"title":"apple"}' "$base/1"
curl -i -H "$json" -d '{"title":" ","body":"x"}' "$base"
curl -i -X DELETE "$base/1"
curl -i "$base/1"
```

Expect 201, three 200 reads, 200, 422, 204 and 404. Inspect the bodies. The patch must retain
`green` and the creation timestamp while advancing the update time. A search with no matches returns
an empty list. Stop the first server before testing the second.

### Decide what wins

Score **correctness, simplicity and fit** from 0 to 3 each. Reject unmet requirements before
breaking ties on maintainability. Compare conventions with `CLAUDE.md`. Record the evidence and one
paragraph per candidate in `scoring.md`. Keep the alternatives and put a clean copy of the winner in
`winner/`.

The book's actual Python comparison scored A 8/9 and B 4/9. B used `PUT`, so `PATCH` returned 405. B
also accepted blank titles. Even A returned a 404 payload wrapped in `detail`. If callers expect a
top-level `error`, correct the response handler or explicitly renegotiate the contract before
shipping. A passing status check alone misses this difference.

## 05. Testing & Debugging

Berton describes a generated suite with **30 passing tests that exercised a copy of the API**. The
routes were recreated inside the tests. Claude's review praised this as self-contained. Editing
production code could never break the suite. Read the imports and setup before trusting the count.

### Make a test prove it can fail

Use many fast unit tests, a few complete request paths and deliberate boundary cases. For the Python
winner from module 4, save this example as `module-05/tests/test_notes.py`. It assumes the real app
initializes its schema on startup and reads `DB_PATH` at runtime. Adjust that seam to your
implementation.

```python
from fastapi.testclient import TestClient
import notes_api

def test_absent_note(tmp_path, monkeypatch):
    monkeypatch.setattr(notes_api, "DB_PATH", str(tmp_path / "test.db"))
    with TestClient(notes_api.app) as client:
        response = client.get("/notes/17")
    assert response.status_code == 404
    assert response.json() == {"error": "not found"}
```

From the workshop root, run the suite in-process. Every test should get a fresh database. For Node,
use Vitest against the actual app.

```sh
PYTHONPATH=module-04/winner uv run --with pytest --with fastapi --with httpx \
  python -m pytest -q module-05/tests
```

1. Cover create, list, search, get, update, delete, missing IDs and invalid input. Include empty
   search, whitespace titles and an ID boundary. Resolve real defects until the baseline passes.
2. In a practice copy, seed two defects one at a time. Wrap the missing-note response in `detail`,
   then try allowing blank titles. Expect the corresponding test to fail each time. If it stays
   green, check for a copied app, a mock of the route, or a missing assertion.
3. Give Claude the diff. Ask it to review a stranger's pull request and rank findings by severity.
   Require file, line, triggering input, symptom and smallest fix. Ask for findings before edits.
   Review the diagnosis yourself, fix each bug, and rerun the entire suite.

Write symptom, cause, diagnosis and fix for each in `module-05/bug-fix-notes.md`. Build your own
one-page `module-05/code-review-rubric.md` with five to eight yes/no checks you can answer in under
30 seconds each. Include a personal blind spot. A good first check is "Would a change to the
production route break this test?"

## 06. Git Workflows for Safe AI Dev

A reviewer should be able to understand and reverse each decision independently. Start a feature
branch before organizing your module 5 work. Keep control of publishing and merging.

```sh
git status --short
git switch -c feat/notes-api-validation
git diff
git diff --staged
```

Check new files separately because an unstaged diff omits untracked paths. Select only intended
changes. Give Claude the diff and ask for three to six logical groups, each with its paths or hunks,
a `<type>(<scope>): <summary>` subject of at most 72 characters, and a body explaining the reason.
Review the proposed groups before committing.

For example, for a modified handler in a tracked file, stage just the relevant hunks and inspect the
result.

```sh
git add -p module-04/winner/notes_api.py
git diff --staged
git commit -m "fix(notes): return the missing-note error clients expect" \
  -m "Clients read the error field at the top level of the response."
```

Add new files by explicit path. Separate independent changes, such as search boundary tests and
documentation. If everything is already staged, `git restore --staged -- <path>` lets you regroup a
file while keeping the edits. Aim for at least three coherent commits in the lab.

### Write the pull request from evidence

Review `git log --oneline main..HEAD` and `git diff main...HEAD`, substituting your base branch.
Give Claude that branch diff and actual test results. A prompt describes intent and can omit an
accidental change or claim an unfinished feature.

Save `module-06/branch.txt` with the branch name and log, `commits.md` with proposed and accepted
messages, and `pr.md` with Summary, Why, What changed, How to test, Risk and Rollback. Include exact
commands and three to five yes/no reviewer checks within 40 lines. Simulate the PR or open a draft.
The optional GitHub Action uses `anthropics/claude-code-action@v1` to respond to an authorized
`@claude` mention. Review its permissions and the resulting comment before relying on it.

## 07. Multimodal: Screenshot to UI

A wireframe communicates hierarchy, spacing and relative widths. It rarely tells you which framework
to use, where data comes from, or what a click does. Specify those separately. The plain CSS
constraint forces you to learn the layout primitives that reproduce the design.

### Build a measurable target

Attach `exercises/part-07/wireframe.png` or `wireframe-sketch.png` and start in `module-07/`. Use
the raster image for visual input. The accompanying Mermaid and SVG files are editable sources.

```text
Recreate the attached dashboard at 1280 by 720 in Flask with Jinja and plain CSS.
Use one route, one template and static data. No login, database or UI library.
Keep the sidebar visible. The primary action can be a placeholder. Supply app.py
and document a single launch command. Match the layout before adding decoration.
```

Run `uv run --with flask python app.py` and open the printed address. Streamlit is the alternative,
with `streamlit run app.py` and an explicit `st.sidebar`. Capture the browser viewport at 1280 by
720. Check the header and action, three to five navigation links, three metric cards, five table
rows and footer version.

Attach both images, identifying the target and the render. Ask for up to five discrepancies in
priority order and the smallest fix for each. For example, if one card wraps, inspect the available
width and gaps before changing text size. Patch, rerender at the same dimensions and compare again.
Do one to three rounds. Save `render-final.png` and record observed differences and fixes in
`diff-notes.md`. Leave themes and animation for later.

For text-heavy source documents, the book suggests `markitdown report.pdf > report.md` after
installing `markitdown[all]`. Keep the picture when placement itself is the requirement.

## 08. Refactoring & Documentation at Scale

A request to "clean this up" gives the model room to replace the architecture. Write the boundaries
first. Separate the edit from the documentation so a later handoff describes the reviewed change,
including surprises the prompt never anticipated.

### Pass 1. Preserve the pricing contract

From the workshop checkout, copy the original into a fresh practice folder and establish the
baseline.

```sh
mkdir -p module-08
cp -R exercises/part-08/solution/before module-08/after
(cd module-08/after && uv run --with pytest pytest -q)
```

Write and commit `module-08/constraints.md` before requesting edits. Keep public signatures,
imports, dependencies, file count and observable behavior fixed. Permit local renames, simpler
control flow and comments that explain an unusual decision. Ask for a unified diff confined to
`after/pricing.py`. Review it against each constraint and rerun the same tests.

In the book, `calc(items, country, customer)` skips invalid rows with early exits. It discounts
valid lines, applies country-specific tax to the subtotal, adds shipping and rounds the total. The
revised names and tax table make the rules easier to inspect. Check that VIP takes precedence over
coupons. A discounted subtotal below 50 costs 9.99 to ship, from 50 to below 200 costs 4.99, and 200
or more ships free.

**Additional check.** Both versions pass eight tests. Try this from each directory if the input
contract permits non-Boolean VIP values.

```sh
python3 -c 'from pricing import calc; print(calc([("x",1,100)],"US",{"vip":"false"}))'
```

The original comparison with `True` skips the discount and yields 111.99. The revised truth test
accepts a nonempty string and yields 101.29. Decide whether such data is valid before claiming
equivalence. Even a green refactor needs a diff review.

### Pass 2. Explain what actually changed

Give Claude the final code and
`diff -u exercises/part-08/solution/before/pricing.py module-08/after/pricing.py`. Have it produce
two documents in `module-08/`.

- `HANDOFF.md`, up to 40 lines. Give at most three changes, motivation, risk, rollback and specific
  things to watch.
- `ARCHITECTURE.md`, up to 80 lines. Diagram the data flow, explain each component's purpose, inputs
  and outputs, and list at most five limitations.

Check both against the implementation. Any promise of identical behavior needs evidence.

## 09. Skills & Workflows

A **skill** explains a repeatable procedure. A **hook** triggers a command on an event. A **Model
Context Protocol (MCP) server** exposes an external operation. The workshop connects all three
around the same Notes API. Read chapters 9 through 11 together. First run the skill manually, then
exercise the commit hook in chapter 11, then report the result using chapter 10.

```mermaid
flowchart LR
    A[Invoke skill] --> B[Run smoke checks]
    C[Try a commit] --> B
    B -->|Fail| D[Block commit and inspect failure]
    B -->|Pass| E[Allow commit]
    B --> F[Preview one GitHub issue]
    F -->|Approved| G[Create and save URL]
    F -->|Dry run| H[Save proposed call]
```

### Package the verification

In a fresh standalone Git repository named `module-09/`, put the module 4 winner in `notes_api.py`.
Work from that repository root. Use a fresh test database, a free port and a single-file FastAPI app
named `app`. Keep project paths out of the reusable instructions. Berton's template calls for YAML
metadata plus six sections in this order, with a body under 80 lines.

```markdown
---
name: notes-api-smoke
description: Exercise a Notes API before a commit and report the first failing request.
---

## Purpose
Detect route regressions before integration.

## When to use
Run after an API change or before a commit.

## Body
Start the supplied app, wait for readiness, create a note, and reuse its ID.
Check list, read, partial update, delete and a missing ID. Always stop the server.

## Inputs
App module, unused port and disposable database.

## Outputs
PASS or FAIL per attempted check. Exit nonzero on failure.

## Worked example
Run bash skill/run.sh notes_api 8099 from the exercise root.
```

Save it as `skill/SKILL.md`. The following condensed implementation for `skill/run.sh` uses Bash,
`uv`, Python and `curl`. It assumes a free port and stops at the first failed assertion. Include its
invocation in the worked example.

```bash
#!/usr/bin/env bash
set -eu
mod=$1
port=$2
url="http://127.0.0.1:$port/notes"
body=$(mktemp)
uv run --with fastapi --with uvicorn uvicorn "$mod:app" --port "$port" &
pid=$!
trap 'kill "$pid" 2>/dev/null || true; rm -f "$body"' EXIT
for i in {1..60}; do
  kill -0 "$pid" || exit 1
  if curl -s --max-time 1 -o /dev/null "$url"; then break; fi
  if [ "$i" = 60 ]; then echo "FAIL startup"; exit 1; fi
  sleep 0.5
done
check() {
  label=$1
  expected=$2
  shift 2
  status=$(curl -sS --max-time 5 -o "$body" -w '%{http_code}' "$@") || status=error
  if [ "$status" != "$expected" ]; then
    echo "FAIL $label ($status)"
    exit 1
  fi
  echo "PASS $label"
}
json='Content-Type: application/json'
check create 201 -H "$json" -d '{"title":"smoke","body":"x"}' "$url"
id=$(python3 -c 'import json,sys; print(json.load(sys.stdin)["id"])' < "$body")
check list 200 "$url"
check get 200 "$url/$id"
check patch 200 -X PATCH -H "$json" -d '{"title":"changed"}' "$url/$id"
check delete 204 -X DELETE "$url/$id"
check missing 404 "$url/$id"
echo "RESULT: PASS"
```

Test the script and install the definition in the exercise root.

```sh
bash skill/run.sh notes_api 8099
mkdir -p .claude/skills/notes-api-smoke
cp skill/SKILL.md .claude/skills/notes-api-smoke/
```

Invoke `/notes-api-smoke` with module `notes_api` and port 8099. Capture actual output in
`invocation.md`. Expect six passes. Using the deleted ID for the final probe avoids assuming that
999 is unused. These checks exercise the routing and HTTP statuses. Keep the chapter 5 assertions on
the actual payloads.

For independent candidates, a lead can assign separate workers a checkout, port and database each
and compare results. Berton would skip this for work under about 30 minutes, dependent steps, or
shared mutable state. Two workers writing the same database invalidate the comparison.

## 10. MCP: Connect GitHub

MCP lets Claude request data or actions through named tools. Reading issues and creating one require
different authority. For the module 9 exercise, constrain the server credentials to the target
repository and allow issue writes only if you intend to create an issue.

### Register and inspect the connection

The edition uses a remote HTTP server and assumes Claude Code 2.1.1 or later. Create a scoped
personal access token under GitHub's developer settings. Supply `GITHUB_PAT` through your local
secret environment. Keep credentials out of prompts, transcripts and Git. Ignore local
secret-bearing files such as `.env` and `.mcp.json`.

The book's shell example expands the token into the registration command. This adaptation keeps a
literal variable reference for clients that support environment expansion in MCP headers. If your
client cannot resolve it, use the dry run below.

```sh
claude mcp add-json github '{
  "type": "http",
  "url": "https://api.githubcopilot.com/mcp",
  "headers": {"Authorization": "Bearer ${GITHUB_PAT}"}
}'
claude mcp list
```

Start Claude from the environment containing the variable and inspect `/mcp`. Confirm the server
connects and can read the intended repository. A registered name alone proves little. If
authorization fails, check environment inheritance and repository selection before changing
permissions. Use `claude mcp remove github` to remove the registration when finished.

### Bound a single write

Put this brief at the top of `module-09/mcp-run.md` and replace the example repository with your
own.

```text
Task: report the actual smoke-test result in invocation.md.
Server: GitHub MCP.
Scope: example-team/notes only.
Allowed: preview one issue, then create it only after my approval.
Stop: return its URL, or record an unexecuted request if offline.
```

Preview a title with the observed result and date, plus the real output. For a bug, add location,
steps, expected and actual behavior, and a proposed fix. Redact credentials from logs. Check the
target and payload before approval. Append the issue URL or the exact proposed tool name and
arguments labeled **dry run**. The latter gives evidence of scope without claiming a ticket exists.

## 11. Hooks

A hook makes a check run at an event even when the person prompting forgets it. Use `PreToolUse` to
decide whether to allow an operation and `PostToolUse` to react to a completed edit. The module 9
commit check operates at a separate boundary.

### Format an edited file

The book's formatter expects the path in `$1`, but the printed command never supplies an argument.
This adaptation reads a JSON event containing `tool_input.file_path` from standard input. With Black
installed in the environment, save this as `.claude/hooks/format.py`.

```python
import json
import subprocess
import sys

path = json.load(sys.stdin)["tool_input"]["file_path"]
if path.endswith(".py"):
    subprocess.run(["black", "--", path], check=True)
```

Merge this entry into `.claude/settings.json` for a session launched at the project root.

```json
{
  "hooks": {
    "PostToolUse": [{
      "matcher": "Edit|Write",
      "hooks": [{"type": "command", "command": "python3 .claude/hooks/format.py"}]
    }]
  }
}
```

In a practice checkout, put `x=  1` in `utils.py` and test the script first.

```sh
echo '{"tool_input":{"file_path":"utils.py"}}' | python3 .claude/hooks/format.py
```

Expect `x = 1`. Then ask Claude to add a syntactically valid but unevenly spaced function using Edit
or Write. Inspect the file after the edit. If the direct test works but the edit stays messy,
inspect the loaded hook, actual event fields and process working directory. The book also routes
JavaScript and TypeScript to Prettier.

### Prove that a bad commit fails

Module 9 sketches `.claude/hooks.json` with a `pre_commit` entry but leaves the runner implicit. A
JSON file on its own cannot demonstrate enforcement. Here is an explicit alternative for a **fresh
disposable Git repository** containing `notes_api.py` and `skill/run.sh` from chapter 9. Keep
existing project hooks intact.

```sh
mkdir -p .githooks
printf '%s\n' '#!/bin/sh' 'exec bash skill/run.sh notes_api 8099' > .githooks/pre-commit
chmod +x .githooks/pre-commit
git config --local core.hooksPath .githooks
```

Confirm a good baseline and commit it. Temporarily make the list route return 500, stage only that
change and attempt a commit. Expect `FAIL list (500)`, a nonzero exit and no new commit. Save the
terminal evidence in `hook-fired.md`, undo the deliberate edit, restage and rerun. A warning
followed by exit 0 permits the commit. This example tests working files, so keep staged and working
versions identical for the lab.

## 12. Production Readiness

A running demo proves little about who can use a service, how failures surface, or how to restore
it. Module 10 asks you to decide whether to ship this week. Give the `production-readiness-review`
skill a specific project and target environment. Request a one-page assessment with a status,
evidence, biggest risk and smallest useful action for each axis. Mark unverified claims as such.

### Example decision for a public Notes API

The following illustrates the exercise's five axes. Replace each assumption with an observation from
your own project.

| Axis | Status and risk | Smallest useful action |
|---|---|---|
| Security | Red. Anyone can delete a note. | Require authorization and test a rejected delete. |
| Observability | Red. A failed write leaves no traceable event. | Log request ID, route and status on failure. |
| Deployment | Amber. Only a developer machine has run the service. | Start a clean build from a pinned revision. |
| Runbooks | Amber. Nobody knows how to recover SQLite. | Document and rehearse a restore in a sandbox. |
| Rollback | Amber. An older image exists but data compatibility is unknown. | Test the prior image against a database copy. |

**No-go.** Public deletes and untraceable writes put user data at risk. The API owner should test
unauthorized deletion first.

Save `module-10/production-readiness-report.md`. Keep the verdict rationale within 25 words. The
book's longer sample also asks about secrets, validation, error budgets, duplicate submissions,
latency, backward compatibility, backups, runtime permissions and human sign-off. Use those probes
to support the decision. The chapter text and quiz agree on the five axes above even though the
illustration uses different labels.

Apply the same discipline to Claude. Give it only the tools and paths needed for the assessment,
require approval for consequential commands, and review the diff on a recoverable branch. An
assessment should leave the proposed fixes for a separate implementation decision.

## 13. Q&A & Next Steps

Keep three habits. Plan, implement, test, review and commit for each change. For general work, weigh
correctness 40%, quality 40% and project fit 20%. Before release, make a five-axis readiness
decision. The general weighting serves a different purpose from module 4's three equal score
columns. A known contract violation still blocks acceptance.

If successive "fix it" prompts keep expanding the diff, stop and isolate one failure. With an empty
test database, start the Notes service and run `curl -i http://127.0.0.1:8765/notes/999`. If it
returns 500, supply the observed error and a narrow request.

```text
An absent note raises a server error. The response must be 404 with a top-level
error field. Trace this request, propose the smallest change, and wait for review.
Preserve behavior for existing notes.
```

After the patch, verify both cases, read the diff and decide whether to commit. Repeated conventions
belong in `CLAUDE.md`. Repeated procedures deserve a skill you actually invoke. Write down one next
task, project and stopping condition, such as reviewing the Notes search endpoint until both empty
and nonmatching queries have regression tests.

## Appendix A — Skills Library

The companion repository's `skills/` directory supplies ten reusable workflows. Inspect a definition
before copying it. For project discovery, place a chosen folder under `.claude/skills/` and invoke
the name in its frontmatter. Verify the output against its worked example. Keep paths and versions
in inputs so another project can reuse the procedure.

| When you need to | Skill |
|---|---|
| Capture project conventions | `claude-md-template` |
| Inspect the actual changes | `code-review` |
| Cover behavior and edge cases | `test-generation` |
| Compare independent candidates | `best-of-n` |
| Improve readability within declared limits | `refactor` |
| Group changes from Git history | `release-notes` |
| Apply a security checklist | `security-checklist` |
| Prepare a branch, commits and pull request | `git-workflow` |
| Explain setup, architecture or handoff | `documentation-generation` |
| Decide whether a release can proceed | `production-readiness-review` |

Pick two for real work this week. For example, run `/code-review` on a branch, then use
`/test-generation` to cover the most consequential missed case.

## Appendix B — Knowledge Quiz

The workshop quiz asks two questions per module. Each correct answer earns two points out of 40.
Sixteen correct gives 80%. The quiz contributes 40% of the workshop grade.

Use the left column to test recall before looking at the right. The pairs below condense all 20
prompts.

| Recall both points | Check your reasoning |
|---|---|
| What are the five steps? Which omission is most dangerous? | Plan, implement, test, review, commit. Skipping review lets unnoticed changes through. |
| What does GCOE specify? Where does a vague CLI request fail? | Goal, constraints, output format, examples. Missing constraints invite wrong dependencies, language or exit codes. |
| What earns a line in project memory? Which five sections help? | It changes behavior. Stack, Conventions, Commands, Do-not, Glossary. |
| What makes alternatives independent? How do you score them? | Fresh chats with the same prompt. Correctness, simplicity, fit. |
| How should a self-review be framed? Where does your checklist go? | Review a stranger's PR by severity. Save `module-05/code-review-rubric.md`. |
| What is the commit subject shape? What grounds the PR? | `<type>(<scope>): <summary>` and the actual branch diff. |
| How do you close a visual gap? Why plain CSS? | Compare screenshots and apply small corrections. Practice the underlying layout primitives. |
| Why write constraints first? Why write docs separately? | Bound the refactor, then describe the actual diff instead of the intention. |
| What identifies a skill? What makes it portable? | YAML `name` and `description`. Keep repository-specific details out of the general procedure. |
| What are the release axes? Why require a verdict? | Security, observability, deployment, runbooks and rollback support an explicit shipping decision. |

**Question 10 has a mismatch.** None of the choices gives the student path required in chapter 5.
The file in `exercises/part-05/` is the instructor's sample.
