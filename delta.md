# Delta

By Dan Davison

## 1. Introduction

[Delta](https://dandavison.github.io/delta/introduction.html) is a pager for Git, `diff` and
`grep`. It lets you read terminal output one screen at a time, colors code by language and
highlights the edits within each line. You can keep Git's familiar layout, add line numbers or
put the old and new versions side by side.

With [Delta installed](#5-installation), try both layouts in a Git repository. These commands
show the latest commit without changing your settings.

```sh
git show | delta --line-numbers
git show | delta --side-by-side
```

For a hands-on review, `delta tui` lets you stage individual lines in either layout, run Git
commands, discuss changes with a coding agent and review GitHub pull requests.

## 2. Get started

Git can [send patches to Delta](https://dandavison.github.io/delta/get-started.html) automatically.
A patch describes the edits between two versions of a file. To try Delta for one command, run
`GIT_PAGER=delta git show` in a terminal. To keep it, merge these settings into `~/.gitconfig`.

```gitconfig
[core]
    pager = delta

[interactive]
    diffFilter = delta --color-only

[delta]
    navigate = true
```

Run `git log -p` to read the patches in commit order. Press `n` or `N` to jump forward or back
between files and commits, and `q` to quit. With `git add -p`, Git needs each input line to stay
in place so it can stage the right change. `--color-only` preserves that structure.

If `git diff` is empty, check `git diff --cached`. The first shows unstaged edits to tracked files.
The second shows what you have already staged for the next commit.

## 3. Features

Delta [pairs nearby deleted and added lines](https://dandavison.github.io/delta/features.html)
by estimating how many edits turn one into the other. It can find several changes within one
line, even when a replacement adds extra lines.

To see this outside Git, compare two short files in an empty directory.

```sh
printf 'connect(host, timeout=30, retries=2)\n' > old.py
printf 'connect(host, timeout=60, retries=4)\n' > new.py
delta old.py new.py
```

Look for separate highlights on the timeout and retry count. Delta hides leading `+` and `-`
by default so you can copy the code. Use `--keep-plus-minus-markers` if the colors alone make
additions and deletions hard to distinguish. Like `diff`, this comparison returns exit status 1
when the files differ.

## 4. TUI mode

The experimental [terminal interface](https://dandavison.github.io/delta/tui.html) lets you act
on the change under the cursor. A hunk is a group of nearby edits in a file. Where you place
the cursor determines whether you stage a file, a hunk or a single line.

### Stage one addition

1. In a repository with unstaged changes, run `delta tui` to open the status view.
2. Select a modified file with `j` or `k` and press `Right` to unfold it. Move to an added line,
   such as a new `debug = False` setting.
3. Press `?` to check the available actions. Close help with `q`, then press `s` to stage the line.
4. Check that only the selected addition moved into the staged section. To unstage it, select
   the staged line and press `u`. Be careful with `K`, which discards the edit itself.

| Action | Default keys |
| --- | --- |
| Move between files, hunks or commits | `Ctrl+Down` and `Ctrl+Up` |
| Fold or unfold a section | `Tab` |
| Open a commit or edit the file at a line | `Enter` |
| Search the view, then visit matches | `/`, then `n` or `N` |
| Toggle side-by-side view or line numbers | `S` or `L` |
| Go back, then quit at the first view | `q` |

To open this interface for `git diff` automatically, set `diff = delta tui` under `[pager]`.
Use `l l` for the log, `c` for commit options and `b` for branches.

If a large patch ends with a truncation notice, narrow the diff to one file. The TUI limits
how much input it reads. Check `max-input-bytes` in `delta tui --show-config`.

### Review a branch

Press `R R` to compare the branch with its base. Press `i` on a line to comment and `Enter`
to save. `R t` finds threads. To discuss one with an agent, start the agent separately in the
same worktree, ask it to run `delta tui threads listen` and press `@` in the thread.

For a GitHub pull request, sign in with `gh` and make sure the remote branch is up to date.
Comments start locally. Press `p` to keep a comment local when you sync. `R s` sends eligible
draft comments to a pending review. Submit the review separately on GitHub.

## 5. Installation

Most [package managers](https://dandavison.github.io/delta/installation.html) call the package
`git-delta`. The executable is `delta`. On macOS with Homebrew, install it with a recent copy
of `less`, the program that handles scrolling.

```sh
brew install git-delta less
delta --version
less --version
```

Other options include `cargo install git-delta`, `winget install dandavison.delta` on Windows
and the project's prebuilt binaries. If the shell cannot find `delta`, check that the package
manager's executable directory is on `PATH`.

## 6. Configuration

Delta reads [Git configuration](https://dandavison.github.io/delta/configuration.html) even when
you compare files outside a repository. Most flags become settings under `[delta]` when you drop
the leading `--`. For example, `--line-numbers` becomes `line-numbers = true`.

With Delta set as Git's pager, test a setting for a single command before saving it.

```sh
git -c delta.line-numbers=true show
```

Look for two number columns. If the output is unchanged, run `git var GIT_PAGER` to see which
pager Git selected.

To keep settings in a separate file, put `path = ~/.delta.gitconfig` under `[include]` in
`~/.gitconfig`. For Jujutsu, set `pager = "delta"` and `diff-formatter = ":git"` under `[ui]`
in `~/.config/jj/config.toml`.

## 7. Environment variables

There are two [pager settings](https://dandavison.github.io/delta/environment-variables.html)
to check when output looks wrong. Git chooses what formats the patch. Delta then chooses what
scrolls the result.

```sh
GIT_PAGER=delta DELTA_PAGER='less -R' git log -p
```

If that restores color, check whether `GIT_PAGER` overrides `core.pager`. For scrolling, Delta
checks `DELTA_PAGER`, `BAT_PAGER` and `PAGER` in that order, then falls back to `less -R`.
The `-R` flag lets colors through. `LESS` can supply extra options.

## 8. How delta works

Git [starts its pager](https://dandavison.github.io/delta/how-delta-works.html) when it sends
output to a terminal. A pipe or redirect bypasses the pager. This lets scripts read ordinary
Git output even when you use Delta for every interactive diff.

With unstaged edits, save a patch and read it back.

```sh
git diff > changes.patch
delta changes.patch
```

The file keeps Git's patch headers and markers. Delta adds color when you open it. To format
a stream explicitly, use `git diff | delta`. Keep the original patch for `git apply`.

## 9. Usage

Delta can [read a unified diff](https://dandavison.github.io/delta/usage.html), the format that
shows removed and added lines together with their surrounding code. Start with that layout in a
narrow terminal. Use two columns when it helps to line up old code with its replacement.

### Choose a layout

In a repository with unstaged edits, try a layout that adapts to the changes and window size.

```sh
git diff | delta --side-by-side=hunk,120
```

At 120 columns or more, hunks with both deletions and additions appear
[side by side](https://dandavison.github.io/delta/side-by-side-view.html). Pure additions and
deletions use the full width. Below 120 columns, everything uses one column. In a split view,
long lines wrap and line numbers appear automatically. In a unified view, `--line-numbers`
gives deletions an old number, additions a new one and unchanged lines both.

### Follow a change

| Question | Command | What to look for |
| --- | --- | --- |
| Who last changed a line? | `git blame client.py` | Lines grouped by commit color |
| Did a block move? | `git diff --color-moved` | Git's distinct colors for relocated code |
| Which commit introduced an edit? | `git log -p -- client.py` | Use `n` and `N` with `navigate` |

Replace `client.py` with a tracked file. To [search](https://dandavison.github.io/delta/grep.html)
for a setting with two lines of context on either side, use ripgrep.

```sh
rg --json -C 2 timeout . | delta
```

Ripgrep's JSON distinguishes filenames, line numbers and matches even when the text contains
separators. Delta also reads `git grep` and ordinary `grep`.

For [merge conflicts](https://dandavison.github.io/delta/merge-conflicts.html), set
`conflictStyle = zdiff3` under Git's `[merge]` before merging. Git includes the common ancestor
in the conflict markers. In the standard pager, Delta can show what each side changed from that
shared starting point.

### Save a review layout

A [feature](https://dandavison.github.io/delta/features-named-groups-of-settings.html) is a
named group of settings. Add this one to `~/.gitconfig` to open numbered lines in VS Code
from a terminal that supports [links](https://dandavison.github.io/delta/hyperlinks.html).

```gitconfig
[delta "review"]
    line-numbers = true
    hyperlinks = true
    hyperlinks-file-link-format = "vscode://file/{path}:{line}"
    file-style = bold cyan
```

Run `DELTA_FEATURES=+review git show`. The leading `+` adds the group to your usual features.
Without it, the list replaces them. Later custom features win ties, but a value set directly
in `[delta]` takes priority over custom features. If links fail, check for `less -R` version
581 or newer and, inside tmux, tmux 3.4 or newer with hyperlink support.

### Adjust colors

A syntax theme colors code. A [Delta theme](https://dandavison.github.io/delta/custom-themes.html)
can also change backgrounds, borders and headings. Preview both with `delta --show-syntax-themes`
and `delta --show-themes`. For the project's collection, include its `themes.gitconfig` in Git
config. Set separate defaults under `[delta "light"]` and `[delta "dark"]`.

A style lists the text color first and background second. In `plus-style = syntax "#153522"`,
`syntax` keeps language colors over a green background. Quote hex codes so Git reads the `#`.
For moved code, Git 2.17 or newer supplies the colors. Inspect them with
`git diff --color-moved --color=always | delta --parse-ansi` before remapping with `map-styles`.

## 10. Tips & tricks

The [terminal and pager](https://dandavison.github.io/delta/tips-and-tricks.html) affect how
Delta looks. To isolate a display problem, try a temporary override in the same terminal.

```sh
DELTA_FEATURES=+side-by-side git show
DELTA_FEATURES=+-side-by-side git show
```

The second command disables the split even if your config enables it. Both overrides expire
after one command.

- **Colors look wrong.** Try `--light` or `--dark` when automatic detection fails. For 24-bit
  color, check that `COLORTERM` reports `truecolor` or `24bit`. If gradients look smooth outside
  tmux or GNU Screen, check the multiplexer's color support.
- **Scrolling fails.** Check `less --version` and try `DELTA_PAGER='less -R'`.
  On Windows, check which `less.exe` appears first on `PATH`.
- **Share a colored patch.** With `aha` installed, run `git show | delta | aha > review.html`
  and print the page to PDF from a browser. Links and box decorations may render poorly.
- **Enable completion.** Run `source <(delta --generate-completion bash)` in Bash. Delta also
  generates scripts for Zsh, Fish, Elvish and PowerShell.

## 11. Comparisons with other tools

The [comparison screenshots](https://dandavison.github.io/delta/comparisons-with-other-tools.html)
show why the size of an edit matters. In one Python method, a new parameter stands out in Delta,
diff-so-fancy and GitHub. In the next method, several new lines follow the changed signature.
Delta still pairs the signatures and highlights the added parameter.

Compare `git --no-pager show` with `git show | delta --light` on a commit that edits a function.
For a familiar layout, try `--diff-highlight` or `--diff-so-fancy` in place of `--light`.
Both use Delta's own matching algorithm.

## 12. Build delta from source

A [source build](https://dandavison.github.io/delta/build-delta-from-source.html) lets you try
unreleased changes. With Git and the Rust toolchain installed, build a separate executable.

```sh
git clone https://github.com/dandavison/delta.git
cd delta
cargo build --release
./target/release/delta --version
```

Use the explicit path to check the new build. A bare `delta` may still run the installed release.
Homebrew users can install the development version with `brew install --HEAD git-delta`.

## 13. Related projects

Delta uses [libraries from other projects](https://dandavison.github.io/delta/related-projects.html)
for syntax highlighting. It ships with bat's language definitions and themes. Lazygit can use
Delta to display diffs. In Emacs, `magit-delta` adds the same capability to Magit.

Run `delta --list-languages` to check which file extensions Delta recognizes. To add a custom
syntax, install it in bat and run `bat cache --build`, then check the list again. Match bat to
the version in your Delta release's `Cargo.toml` to avoid incompatible caches.

## 14. Full --help output

Use the [option reference](https://dandavison.github.io/delta/full---help-output.html) to look
up defaults. To find out why your output differs, compare the settings Delta actually loaded
with the same options without Git configuration.

```sh
delta --show-config
delta --no-gitconfig --show-config
```

For example, check `side-by-side` if the layout changes unexpectedly. If the setting matches,
check the width. `--width` overrides `COLUMNS`, which overrides the terminal measurement.

| Symptom | Option to try |
| --- | --- |
| Wrapped lines lose their ends | `--wrap-max-lines=unlimited` |
| Syntax colors stop at 400 characters | `--max-syntax-highlighting-length=0`, can slow rendering |
| An editor opens a second pager | `--paging=never` |
| A file has no recognizable extension | `--default-language=python` for Python code |

## 15. Delta configs used in screenshots

The [screenshot settings](https://dandavison.github.io/delta/delta-configs-used-in-screenshots.html)
combine a split view, numbered lines, the Dracula syntax theme and separate colors for additions
and deletions. Try this shorter version on a dark background without editing your config.

```sh
git show | delta --dark --side-by-side --syntax-theme=Dracula \
  --plus-style='syntax #003800' --minus-style='syntax #3f0001'
```

Look for green and red backgrounds with the code still colored by language. If the theme is
unavailable, choose one from `delta --list-syntax-themes`.
