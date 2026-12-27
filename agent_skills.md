# Agent Skills

## Agent Skills Overview

[Agent Skills](https://agentskills.io/home) is an open format for sharing workflows across
[compatible agents](https://agentskills.io/clients). A skill is a folder containing instructions
for one task, such as reviewing a migration or drafting a commit message. A team can version
those instructions alongside its code and review changes together.

When you ask for a commit message, the agent loads information in stages. This is called
**progressive disclosure**.

1. **Discovery.** The agent sees a catalog of skill names and descriptions.
2. **Activation.** The request matches `draft-commit`, so the agent reads its `SKILL.md`.
3. **Execution.** The agent inspects the staged changes and drafts a subject. It loads any
   supporting files only when the instructions call for them.

This keeps unrelated instructions out of the conversation. Put **when to use the skill** in
the description. The agent sees the body only after it has chosen the skill.

## Specification

The [specification](https://agentskills.io/specification) defines one required file,
`SKILL.md`. It starts with a YAML header between two `---` lines, followed by Markdown instructions.

| Field | What to put there |
| --- | --- |
| `name` (required) | Match the folder name. Use 1 to 64 lowercase letters, digits or hyphens. |
| `description` (required) | Describe the task and when it applies. Use 1 to 1,024 characters. |
| `license` | Name the license or point to a bundled license file. |
| `compatibility` | List special requirements like Git or network access in up to 500 characters. |
| `metadata` | Store extra details as string keys and values. |
| `allowed-tools` | List preapproved tools separated by spaces. Support is experimental. |

Leading, trailing and doubled hyphens are invalid. With the reference tool installed, run
`skills-ref validate ./draft-commit` from the parent directory to check the header and name.
For example, `draft--commit` fails validation.

Keep the main file short. The guide suggests fewer than 500 lines and 5,000 tokens. Link directly
from `SKILL.md` to optional scripts in `scripts/`, detailed notes in `references/` and templates in
`assets/`. Use paths relative to the skill folder.

## Quickstart

To [try a skill](https://agentskills.io/skill-creation/quickstart), choose a directory your agent
scans. Common locations are `.agents/skills/` in a project and `~/.agents/skills/` for personal use.
Each agent chooses its search paths and invocation syntax.

Save the following as `draft-commit/SKILL.md` under that directory. The 50-character limit is an
example team convention.

```markdown
---
name: draft-commit
description: >
  Use when asked to suggest a Git commit message or subject line
  for staged changes. Return a one-line draft.
compatibility: Requires Git and read access to the repository.
---

1. Run `git diff --cached` in the target repository. If Git fails, report it and stop.
2. If the diff is empty, say that nothing is staged and stop.
3. Describe only the staged changes. Start with a verb and use at most 50 characters.
4. Return the subject alone. Do not stage files or create a commit.
```

In a test repository, change `timeout_seconds = 5` to `timeout_seconds = 10` in `client.py`.
Run `git add client.py`, then edit `README.md` without staging it. Start a fresh session and ask
"Can you suggest a commit message for what's staged?"

A good answer is `Increase the timeout to 10 seconds`. If the answer mentions the README, check
whether the agent loaded the skill and whether it ran `git diff --cached`. Plain `git diff` shows
the unstaged edits.

## Best practices for skill creators

[Start with a task](https://agentskills.io/skill-creation/best-practices) you have already
completed. Gather the corrections you made, the project rules you supplied and an example of a
good result. Those details usually help more than a tutorial on the underlying tool.

- **Keep one clear purpose.** Drafting a commit subject and publishing a release need different
  inputs and permissions. Give each its own skill.
- **Be precise where a mistake matters.** Specify the exact Git command. Leave the wording of
  the subject to the agent. If a first draft exceeds 50 characters, shorten it and count again.
- **Say when to read extra material.** If only reverts need a special format, write "For a revert,
  read `references/reverts.md`." Keep easily missed rules in the main file.
- **Check work before acting.** For a batch rename, list the proposed paths, check for collisions,
  revise the plan and only then rename the files.

## Optimizing skill descriptions

A [description](https://agentskills.io/skill-creation/optimizing-descriptions) should help the agent
distinguish similar requests. "Help with Git" could match all three prompts below.

| Prompt | Load `draft-commit`? |
| --- | --- |
| "Write a commit message for the staged patch." | Yes |
| "What should I call this commit?" | Yes |
| "Review my staged patch for bugs." | No |

Try about 20 realistic prompts, split evenly between matches and near misses. Run each three
times in fresh sessions and check the activity log for a read of `SKILL.md` or an activation
event. Two loads in three runs give a 67% activation rate. With a majority threshold, that
passes the first test and fails the last.

Use about 60% of the prompts to revise the description. Reserve the rest to check whether the
new wording works on unseen requests. Keep both groups balanced.

## Evaluating skill output quality

[Test the result separately](https://agentskills.io/skill-creation/evaluating-skills). An agent
can load the right skill and still describe the wrong changes.

Run the same prompt in fresh sessions with identical repository state, once with the skill and
once without it or with the previous version. Save the answers and tool logs separately.

| Test case | Evidence of success |
| --- | --- |
| Only the timeout changed | The subject describes the increase and fits in 50 characters. |
| The README also has unstaged edits | The subject still covers only the timeout change. |
| Nothing is staged | The agent reports this and leaves the repository untouched. |

Check length mechanically and review meaning by hand. For example, `Update client` passes the
length check but tells a reviewer little. Compare pass counts, elapsed time and token use. Read
the logs for misses, revise the instructions and rerun all cases to catch regressions.

## Using scripts in skills

Keep simple commands in `SKILL.md`. When the agent repeatedly writes the same code,
[bundle a script](https://agentskills.io/skill-creation/using-scripts) and test it once for reuse.

For a repeatable length check, save this as `scripts/check_subject.py` in the skill folder.

```python
import argparse

parser = argparse.ArgumentParser(description="Check a Git subject against the team limit.")
parser.add_argument("subject")
subject = parser.parse_args().subject
if not subject.strip() or subject.splitlines() != [subject]:
    parser.error("Provide a single nonempty line.")
if len(subject) > 50:
    parser.error(f"Expected at most 50 characters, got {len(subject)}.")
print(len(subject))
```

Tell the agent to run the check from the skill folder before returning its draft.

```sh
python3 scripts/check_subject.py "Increase the timeout to 10 seconds"
```

This prints `34`. Given a 51-character subject, the script reports the limit on standard error
and exits with status 2. The agent can shorten the text and retry. Add Python 3.6+ to
`compatibility` if you use this check.

Keep scripts noninteractive. Pin external dependencies, separate results from diagnostics and
offer a dry run for commands that change state. Account for retries so a second run won't
duplicate an action.

## How to add skills support to your agent

The [implementation guide](https://agentskills.io/client-implementation/adding-skills-support)
shows how to let the model choose a skill from a small catalog and load its contents on demand.

1. Search trusted project and user directories, or provision skills in the remote workspace.
   Resolve duplicate names consistently. The guide recommends preferring the project's version
   and warning about the conflict.
2. Parse the YAML and record each skill's name, description and location. Report malformed files
   and skip entries with no usable description. Hide disabled skills.
3. Give the model the catalog and a way to open a skill by file path or name. Resolve bundled
   paths from the directory containing `SKILL.md`.
4. Preserve active instructions when shortening conversation history. Avoid loading duplicates.

For example, if a personal copy of `draft-commit` allows 72 characters and the project's copy
allows 50, activate the skill in a trusted checkout. Under the suggested policy, the log should
show the project path and the agent should apply the 50-character limit.
