# GitHub CLI manual

## Getting started

The [GitHub CLI manual](https://cli.github.com/manual/) shows how to use `gh` to work with GitHub
from a terminal or a script. Use Git to commit changes locally and `gh` to open a pull request,
review someone else's changes or find out why a build failed.

| Task | Start with |
| --- | --- |
| Check assignments and mentions | [`gh status`](#watch-for-changes) |
| Find issues assigned to me | [`gh issue list --assignee @me`](#from-issue-to-draft-pull-request) |
| Review a pull request | [`gh pr status`](#review-and-merge) |
| Check the current repository | [`gh repo view`](#repositories-and-forks) |
| Investigate a failed build | [`gh run list --status failure`](#diagnose-a-failed-run) |
| Extract data for a script | [`gh pr list --json number,url`](#get-predictable-output) |

### First run

[Install GitHub CLI](https://github.com/cli/cli#installation) for your platform. On macOS with
[Homebrew](https://formulae.brew.sh/formula/gh), run `brew install gh`. Then try this in a shell.

```bash
gh --version
gh auth login
gh auth status
gh issue list -R cli/cli --limit 5
```

Choose GitHub.com and follow the browser prompts. Check that the active account is yours. The
last command lists up to five open issues in the GitHub CLI repository. If sign-in succeeds but
the command uses the wrong account, check whether `GH_TOKEN` or `GITHUB_TOKEN` overrides your login.

### Choose the target

Most commands follow `gh <object> <action> [flags]`. In
[`gh issue list`](https://cli.github.com/manual/gh_issue_list), `issue` names the object and
`list` is the action. Use `gh issue list --help` to see which flags it accepts.

- Inside a clone, `gh` usually infers the repository from Git remotes. Run `gh repo view` to
  check the target. In a fork, `gh repo set-default` lets you choose among remotes.
- For one command that accepts `-R`, pass `-R OWNER/REPO`. For a script outside a clone, set
  `GH_REPO` to `OWNER/REPO` or `HOST/OWNER/REPO`.
- For GitHub Enterprise Server, run `gh auth login --hostname git.example.com`
  with your server's name. Set `GH_HOST` when the command and Git remotes leave the host unclear.

The [usage examples](https://cli.github.com/manual/examples) show how the same tasks work in
the terminal and browser. In the examples below, substitute your own issue and pull request
numbers, run IDs and filenames. Commands like `create`, `comment` and `merge` make live changes.

## Core commands

Use the [core commands](https://cli.github.com/manual/gh) to take a change from an issue to a
release. An issue tracks the work. A pull request (PR) proposes merging one branch into another
and gives reviewers a place to discuss the changes.

### Accounts, links and remote workspaces

| Task | Command | What to expect |
| --- | --- | --- |
| Change accounts | `gh auth switch --hostname github.com --user NAME` | Selects a saved account for that host. |
| Authenticate Git over HTTPS | `gh auth setup-git` | Configures Git to ask `gh` for credentials on signed-in hosts. |
| Share a line of code | `gh browse README.md:10 --no-browser` | Prints the URL. Omit the flag to open it. |
| Open a remote workspace | `gh codespace code` | Select a codespace to open in VS Code. |

[`gh auth login`](https://cli.github.com/manual/gh_auth_login) uses the system credential store
when available. Check `gh auth status` for the storage location because the fallback is a plain
text file. By default, `gh` requests expiring credentials and refreshes them automatically.

[`gh auth logout`](https://cli.github.com/manual/gh_auth_logout) normally revokes the selected
GitHub CLI OAuth token, so other copies stop working too. Use `--no-revoke` for local removal only.

A [codespace](https://cli.github.com/manual/gh_codespace) is a remote development environment.
Run `gh cs list` to find one, then `gh cs ssh` to connect. The container needs an SSH server.
For a web app listening on port 3000 there, `gh cs ports forward 3000:8080` makes it available
at `127.0.0.1:8080` locally. Use `gh cs stop` when done.

### Discussions and gists

- [Discussions](https://cli.github.com/manual/gh_discussion) are conversation threads. In this
  preview, `gh discussion list --answered=false` finds unanswered questions. Run
  `gh discussion view 12 --comments` for the conversation. Give `gh discussion comment` a
  discussion number to post at the top level or a comment URL to reply.
- A [gist](https://cli.github.com/manual/gh_gist_create) shares files outside a project.
  `gh gist create example.txt` uploads a file and returns a link. Gists are unlisted by default.
  [Anyone with the link](https://docs.github.com/en/get-started/writing-on-github/editing-and-sharing-content-with-gists/creating-gists)
  can read one. Use `--public` to list it publicly.

### From issue to draft pull request

In a clone where you can push, find an open bug and read its history. Suppose issue 42 reports
that the importer rejects an empty file.

```bash
gh issue list --label bug --assignee @me
gh issue view 42 --comments
gh issue develop 42 --name fix-empty-import --checkout
```

[`gh issue develop`](https://cli.github.com/manual/gh_issue_develop) creates a linked branch on
GitHub and `--checkout` switches to it locally. Both `gh issue list` and `gh pr list` show up to
30 open items by default. If a known item is missing, try `--state all`, raise `--limit` or pass
its URL to `view`. Use `gh issue status` for assignments, mentions and issues you opened.

To file a new bug, run [`gh issue create`](https://cli.github.com/manual/gh_issue_create)
interactively or supply `--title` and `--body-file report.md`. If an attachment upload fails,
check for a printed issue URL before retrying. GitHub may have created the issue with only
some attachments. Use `gh issue edit 42 --add-label bug` to add a label later.

After fixing the bug, testing and committing with Git, push the branch. Here `origin` points to
the same repository and `main` is its default branch.

```bash
git push -u origin fix-empty-import
gh pr create --base main --head fix-empty-import --draft \
  --title "Accept empty imports" --body "Fixes #42"
gh pr view
```

The **head** holds the changes. The **base** receives them.
[`gh pr create`](https://cli.github.com/manual/gh_pr_create)
prints a URL. Without `--head`, it can offer to push or fork. Even `--dry-run` can push commits.
Use `--fill` to take the title and description from commits. Explicit title or body flags win.
`gh pr view` without a number shows the current branch's PR. Add `--web` to open it in a browser.

Run `gh pr ready` to mark the draft ready for review. The `Fixes #42`
[closing keyword](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue)
closes issue 42 on merge only if the PR targets the default branch.

### Review and merge

`gh pr status` summarizes your branch, your open PRs and requests for your review. To review PR
57, read the discussion, inspect the changes and wait for required checks. The last command
switches your local checkout to the PR branch, even if the changes come from a fork.

```bash
gh pr view 57 --comments
gh pr diff 57
gh pr checks 57 --required --watch
gh pr checkout 57
```

- [`gh pr checks`](https://cli.github.com/manual/gh_pr_checks) reports the automated tests.
  Without `--watch`, exit code 8 means checks are pending. Use `--watch --fail-fast` to stop
  waiting at the first failure.
- To keep your checkout, replace the last command with `gh pr checkout 57 --worktree ../pr-57`.
  After testing, submit a review with `gh pr review 57 --approve` or
  `gh pr review 57 --request-changes --body "Please test an empty file."`.
- [`gh pr merge 57 --squash`](https://cli.github.com/manual/gh_pr_merge) combines the changes
  into one commit. Other strategies are `--merge` and `--rebase`. Where supported, `--auto`
  waits for requirements. If the branch requires a merge queue, run `gh pr merge 57` without
  a strategy. GitHub queues the PR once required checks pass.

### Organizations and projects

`gh org list` shows your organizations. A [project](https://cli.github.com/manual/gh_project)
tracks work across repositories. If your saved login lacks the `project` permission, run
`gh auth refresh -s project`. For a personal project numbered 3, add the current repository's
issue 42 and check that it appears.

```bash
issue_url=$(gh issue view 42 --json url --jq .url)
gh project item-add 3 --owner @me --url "$issue_url"
gh project item-list 3 --owner @me
```

`--owner` identifies the project owner. The issue can belong to someone else. Use
`gh project item-create` for a draft idea and `gh project item-edit` to change a field.

### Releases

A release pairs a Git tag with notes and downloadable files called assets. With the remote tag
`v1.4.0` and a local build named `app.zip`, prepare an unpublished release.

```bash
gh release create v1.4.0 app.zip --verify-tag --generate-notes --draft
gh release view v1.4.0
```

[`--verify-tag`](https://cli.github.com/manual/gh_release_create) stops if the remote tag is
missing. Without that flag, GitHub creates a missing tag at the tip of the default branch
unless you specify `--target`.
Check the assets before publishing with `gh release edit v1.4.0 --draft=false`. If the repository
uses immutable releases, publication locks the tag and assets.

To fetch the latest ZIP assets, run `gh release download --pattern '*.zip'`. Without a tag,
`download` requires a pattern or `--archive`. For an attested release, use
[`gh release verify-asset v1.4.0 app.zip`](https://cli.github.com/manual/gh_release_verify-asset)
to check that the local file matches the signed release record.

### Repositories and forks

A clone is a local copy. A fork is a separate repository on GitHub where you can push your
changes. Use `gh repo view OWNER/REPO` to read a project's description and README before cloning.

| Starting point | Command | Result |
| --- | --- | --- |
| GitHub repository | `gh repo clone cli/cli` | Creates a local `cli` directory. Pass Git flags after `--`. |
| Local Git repository with commits and no remote | `gh repo create importer --private --source . --remote origin --push` | Creates a private repository, adds the remote and pushes commits. |
| Project you contribute to | `gh repo fork OWNER/REPO --clone` | Creates your fork and clones it. |
| Need just one file | `gh repo read-file README.md -R cli/cli` | Reads from the default branch without cloning (preview). |

When you [clone a fork](https://cli.github.com/manual/gh_repo_clone), `origin` usually points to
your fork and `upstream` to its parent. By default, `gh` targets the parent for issues and PRs.
Check with `gh repo set-default --view` and compare with `git remote -v` before pushing.

[`gh repo sync`](https://cli.github.com/manual/gh_repo_sync) updates the local repository
by default. Give it `OWNER/FORK` to update that fork on GitHub from its parent. A normal sync
can only advance the branch without discarding commits. If it fails because the branches
diverged, inspect the differences. `--force` resets the destination branch to match the source.

### Agent skills

A [skill](https://cli.github.com/manual/gh_skill) packages instructions and files for a coding
agent. The preview command `gh skill preview cli/cli gh` displays the files before installation.
`gh skill install cli/cli gh --agent codex` installs into the current project by default. Use
`--scope user` for all projects and `gh skill update --dry-run` to check for updates.

## GitHub Actions commands

A **workflow** defines automation in a YAML file. A **run** is one execution of that workflow.
A run contains **jobs**, each made up of **steps**. Start with the run ID to find a failed step,
read its log and decide whether the code needs a fix or a job is worth retrying.

### Diagnose a failed run

From the affected repository, list recent failures. Replace `123456` in the next two commands
with the `databaseId` of the run you want to inspect.

```bash
gh run list --status failure --limit 5 --json databaseId,displayTitle,headBranch
gh run view 123456 --log-failed
gh run view 123456 --json jobs --jq '.jobs[] | [.name, .databaseId] | @tsv'
```

The last command prints each job's name and database ID. For a temporary failure such as
a network timeout, run `gh run rerun 123456 --failed` to retry the failed jobs. Then run
`gh run watch 123456 --exit-status` to wait for completion and exit nonzero on failure.
[Watch mode](https://cli.github.com/manual/gh_run_watch) doesn't support fine-grained personal
access tokens.

To [retry one job](https://cli.github.com/manual/gh_run_rerun), run `gh run rerun --job JOB_ID`.
Use the job's `databaseId` from the final command above. Copying the number from a browser URL
can produce a 404.

### Find the right files

| What you need | Command |
| --- | --- |
| Build output uploaded by a specific run | [`gh run download 123456 --dir ./results`](https://cli.github.com/manual/gh_run_download) |
| Cached dependencies available to later runs | [`gh cache list --ref refs/heads/main`](https://cli.github.com/manual/gh_cache_list) |
| Documents and links attached to an issue | [`gh issue artifact list 42`](https://cli.github.com/manual/gh_issue_artifact) (preview) |

### Start a workflow

Run `gh workflow list --all` to include disabled workflows, then
`gh workflow view tests.yml --yaml` to inspect the triggers and inputs. If the enabled workflow
supports manual dispatch (`workflow_dispatch`) and accepts a `suite` input, run it on `main`.

```bash
gh workflow run tests.yml --ref main -f suite=smoke
gh run list --workflow tests.yml --branch main --limit 3 --json databaseId,headBranch,headSha
```

[`gh workflow run`](https://cli.github.com/manual/gh_workflow_run) returns a run URL when
available. Check the branch and commit in the run list before selecting a run to watch.

## Additional commands

The additional commands help you find work across repositories, customize `gh` and call the
GitHub API directly. Save a frequent command as an alias. Use `gh api` when you need a
different endpoint or every page of results.

### Save a search

For a list of open pull requests waiting on your review across GitHub, define a shortcut once.

```bash
gh alias set reviews 'search prs --review-requested=@me --state open'
gh reviews --limit 10
```

[`gh alias set`](https://cli.github.com/manual/gh_alias_set) appends extra arguments unless
you place them explicitly with `$1`, `$2`, etc. Single quotes keep the shell from expanding
those placeholders early. Use `gh alias list` to inspect the expansion.

[`gh search`](https://cli.github.com/manual/gh_search) also finds issues, repositories,
commits and code. Scope it with `--owner` or `--repo` where supported. In Bash, use
`gh search issues --owner cli --state open -- -label:bug` to exclude bugs. The standalone
`--` ends flag parsing. Code search uses an older engine and lacks the website's regex support.

### Call the API

In a clone, list all branch names through the [REST API](https://cli.github.com/manual/gh_api).
The quotes preserve the placeholders for `gh` to fill from the repository.

```bash
gh api --method GET 'repos/{owner}/{repo}/branches' -F per_page=100 \
  --paginate --jq '.[].name'
```

Expect one branch name per line. Adding a field switches the default method from GET to POST.
Here `--method GET` keeps the request read-only and puts `per_page` in the query string.

- `-f` passes text. `-F` recognizes numbers, booleans, `null` and files such as `@notes.md`.
- `--paginate` follows successive pages. Add `--slurp` to wrap the pages in an outer array.
- For GraphQL, try `gh api graphql -f query='{ viewer { login } }'` to see your login.
  Extra fields provide query variables. Pagination needs a `$endCursor` variable and the
  collection's `pageInfo { hasNextPage endCursor }`.

### Settings and extensions

- Inspect settings with [`gh config list`](https://cli.github.com/manual/gh_config). Set an
  editor with `gh config set editor 'code --wait'` if VS Code is on your path. Generate
  Bash completions with [`gh completion -s bash`](https://cli.github.com/manual/gh_completion).
- [Extensions](https://cli.github.com/manual/gh_extension) run programs from other publishers.
  Use `gh extension search` to discover them. Review the source before installing
  `OWNER/gh-NAME` with `gh extension install OWNER/gh-NAME`. Invoke it as `gh NAME`.
  `gh extension upgrade --all --dry-run` lists available updates.
- Preview features can change. [`gh copilot`](https://cli.github.com/manual/gh_copilot) runs
  Copilot CLI and can download it on first use.
  [`gh agent-task`](https://cli.github.com/manual/gh_agent-task)
  creates and tracks tasks. `gh preview prompter` demonstrates interactive prompts.

### Repository administration

| Task | Command | Detail |
| --- | --- | --- |
| Check branch rules | `gh ruleset check --default` | Shows requirements on the default branch. |
| Find a label | `gh label list --search docs` | Searches label names and descriptions. |
| Check a build's origin | [`gh attestation verify app.zip -R OWNER/REPO`](https://cli.github.com/manual/gh_attestation_verify) | Checks a signed claim about the build. Use `--signer-workflow` to require a specific workflow. |
| Inspect account keys | `gh ssh-key list`, `gh gpg-key list` | Repository deploy keys have their own `gh repo deploy-key list`. |
| Inspect licenses | `gh licenses` | Lists libraries in `gh`. Use `gh repo license list` for project license choices. |

[`gh secret set DEPLOY_TOKEN -R OWNER/REPO`](https://cli.github.com/manual/gh_secret_set)
reads a secret interactively or from standard input and encrypts it locally. Give the repository
explicitly in a fork. [`gh repo set-default`](https://cli.github.com/manual/gh_repo_set-default)
doesn't select the target for repository or environment secrets. For ordinary configuration,
use `gh variable set REGION --body west` and read it back with `gh variable get REGION`.
Both commands accept `--env` for a deployment environment or `--org` for an organization.

### Watch for changes

`gh status` summarizes assignments, mentions and review requests across subscribed repositories.
On GitHub.com, accounts with event subscriptions enabled can use
[`gh event listen`](https://cli.github.com/manual/gh_event_listen) to wait for a new review.

```bash
pr_url=$(gh pr view 57 --json url --jq .url)
gh event listen --resource "$pr_url" --event com.github.pull_request.review.submitted.v1
```

This preview prints one JSON event and exits. Add `--follow` for a stream. Earlier events
aren't replayed, so check the PR in another terminal once the listener connects or reconnects.

## Help topics

Run [`gh help`](https://cli.github.com/manual/gh_help) to see commands and topics for your
installed version. For scripts, check how a command selects credentials, formats results and
signals failure so you can tell an empty list from a failed request.

### Get predictable output

In a signed-in shell, list up to five open PRs in the CLI repository, one per line.

```bash
gh pr list -R cli/cli --limit 5 --json number,title,url \
  --jq '.[] | [.number, .title, .url] | @tsv'
```

[`--json`](https://cli.github.com/manual/gh_help_formatting) selects fields. The built-in
`--jq` filter walks the array with `.[]` and separates the three values with tabs. For a
single object, select fields directly, as in `gh pr view 57 --json url --jq .url`. If a field
is unknown, pass `--json` alone to see available names. For a formatted report, `--template`
accepts a Go template.

### Run unattended

- On GitHub.com, [`GH_TOKEN`](https://cli.github.com/manual/gh_help_environment) takes
  precedence over `GITHUB_TOKEN`, then saved credentials. For Enterprise Server, the order is
  `GH_ENTERPRISE_TOKEN`, `GITHUB_ENTERPRISE_TOKEN`, then saved credentials.
- In a GitHub Actions step, set `GH_TOKEN` to `${{ github.token }}` in `env` and grant the
  workflow the permissions it needs. Set `GH_PROMPT_DISABLED=1` to prevent prompts and supply
  required arguments explicitly.
- Check the [exit code](https://cli.github.com/manual/gh_help_exit-codes). Zero means success,
  including an empty list. Code 1 means failure, 2 means cancellation and 4 means authentication
  is required. Check command help for other codes. For a sign-in test, use `gh auth status`.
  With `--json hosts`, account errors can still return zero.

### Troubleshooting

Run `gh help pr create` for one command or `gh help reference` for the
[full reference](https://cli.github.com/manual/gh_help_reference). On Windows, if
[MinTTY](https://cli.github.com/manual/gh_help_mintty) can't display prompts, try
`winpty gh auth login`. To inspect [telemetry](https://cli.github.com/manual/gh_help_telemetry)
locally, set `GH_TELEMETRY=log`. Set `GH_TELEMETRY=0` to disable it.

Ask usage questions in [GitHub CLI Discussions](https://github.com/cli/cli/discussions) and
look up bugs in the [issue tracker](https://github.com/cli/cli/issues).
