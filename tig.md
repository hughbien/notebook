# Tig

By Jonas Fonseca

## Introduction

[Tig](https://jonas.github.io/tig/) lets you explore a Git repository in the terminal. Each view
answers a different question. The main view lists commits, the diff shows what changed in one
commit, and the status view lets you choose what goes into the next one.

From a Git repository, open up to ten recent commits.

```sh
tig -n 10
```

1. Use `j` and `k` to select a commit. Press `Enter` to see its message, file summary and patch.
2. Press `Down` to review the next commit without closing the patch. Use `j` to read down the patch.
3. Press `q` to close the patch or `Q` to quit Tig. Press `h` to check the keys for your version.

If Git can't find a repository, run `tig -C /path/to/repo`. You can also use Tig as a
pager to scroll through Git output. Try `git show HEAD | tig` to read the latest patch.

## Installation

Tig runs Git commands and uses ncurses to draw the terminal interface. With Git installed, choose
a package below or [build from source](https://jonas.github.io/tig/INSTALL.html) to control the
installation directory and optional features.

| System | Installation |
| --- | --- |
| macOS with Homebrew | `brew install tig` |
| Nix | `nix-env -i tig` |
| FreeBSD | `pkg install tig` |
| Windows | Git for Windows has bundled Tig since 2.14.2. |

To build from an unpacked [release archive](https://github.com/jonas/tig/releases), install a C
compiler, Make, ncurses development headers and iconv. Choose `ncursesw` for UTF-8 support.
Readline adds prompt completion and persistent history. Run these in the source directory.

```sh
make
make install
make install-doc
"$HOME/bin/tig" --version
```

If that prints a version but `tig --version` fails, add `$HOME/bin` to your `PATH`. To install
elsewhere, pass the same `prefix` to the build and install commands. To detect dependencies, run
`./configure` before `make`. In a Git checkout, generate that script with Autoconf and
`make configure`. Use `make install-release-doc` to skip building the docs locally.

## Release notes

The site's [release notes](https://jonas.github.io/tig/NEWS.html) run through **2.5.4**.
Check `tig --version` if a shortcut behaves differently after an upgrade.

- **2.5.x** added the reflog view and the `2` key for staging part of a change. From 2.5.2, pass
  the directory as a separate argument to `-C`. In 2.5.4, Tig started using `.mailmap` by
  default to group author aliases and added `TIG_EDITOR` for opening files.
- **2.2 to 2.4** added XDG configuration paths and persistent Readline history. Since 2.2,
  commands bound to keys run from the repository root, even if you started Tig in a subdirectory.
- **2.0** changed many shortcuts and moved defaults into the system `tigrc`. Old configurations
  may need angle brackets around special keys, such as `<Up>`.

If an upgrade produces warnings about the system `tigrc`, try `TIGRC_SYSTEM='' tig` inside a
repository. This uses the built-in defaults for that launch and still loads your personal
settings. If the warnings disappear, compare the system file with the packaged defaults.

## tig(1)

The [command-line reference](https://jonas.github.io/tig/doc/tig.1.html) describes how to pick
a starting view and limit its contents. Tig passes Git options through to the underlying command.
Put revisions before `--` and paths after it. For example, `tig status` opens the working tree,
while `tig -- status` shows the history of a file named `status`.

| Command | What opens |
| --- | --- |
| `tig` | One row per commit in the current history |
| `tig log` | Full messages and a summary of changes per file |
| `tig show HEAD` | The latest commit and its patch |
| `tig show HEAD:README.md` | The committed contents of `README.md` |
| `tig blame -- README.md` | Each line alongside the commit that last changed it |
| `tig grep -i timeout` | Matching lines in tracked files, ignoring case |
| `tig refs` | Branches, remote-tracking branches and tags |
| `tig reflog` | Local movements of `HEAD`, useful for finding a previous tip |
| `tig stash` | Saved sets of changes |
| `tig status` | Staged, unstaged and untracked files |

### Review a branch

On a topic branch based on `main`, find recent work under `src/` that hasn't reached `main`.

```sh
tig --since=2.weeks -n 20 main..HEAD -- src/
```

Git follows parent links from `HEAD` and excludes commits it can also reach from `main`.
Git shows up to 20 matches for the date and path filters. If the list is empty, try
`tig main..HEAD` first. If Git reports an unknown revision, use `tig refs` to find the base
branch's actual name. Use `tig --all -- src/` to look across all refs.

Use `+42` to select row 42 at startup, as in `tig blame +42 -- README.md`. Leave `--pretty`
alone in the main view because Tig parses a specific log format. Use `tig show --pretty=fuller`
to compare author and committer details.

### Pager mode

Tig can read formatted Git output or a list of commit IDs. Try these commands separately.

```sh
git diff --cached | tig
git rev-list -5 HEAD | tig --no-walk --stdin
```

The first command shows the staged patch. If you haven't staged any changes, the pager will be
empty. The second feeds commit IDs to the main view. `--no-walk` keeps Git from
adding their ancestors. Use `tig show --stdin` for patches from IDs, or `tig --pretty=raw`
for log records already formatted by `git log --pretty=raw`.

## tigrc(5)

A [tigrc file](https://jonas.github.io/tig/doc/tigrc.5.html) stores the settings and shortcuts
you want every time Tig starts. Try `:set main-view-id = yes` in the main view. If seeing the
commit IDs helps, save that command without the leading `:`.

### Find the active configuration

Tig loads system defaults, then your personal file. If `XDG_CONFIG_HOME` is set, use
`$XDG_CONFIG_HOME/tig/config`. Otherwise Tig looks for `~/.config/tig/config` and falls back to
`~/.tigrc`. It also reads Git configuration, including `[tig]` settings in `.git/config` for
one repository. Use `TIGRC_USER` to try a separate file.

### Set up a review shortcut

To try a shortcut without editing your normal settings, save this as `~/review.tigrc`.

```text
set main-view-id = yes
set main-view-date = relative
set ignore-case = smart-case
bind main V :!git show --stat --oneline %(commit)
color diff.diff-chunk cyan default bold
source -q ~/.tig-local
```

Run `TIGRC_USER="$HOME/review.tigrc" tig` in a repository. Select a commit and press `V`. The
pager should show its subject and a breakdown of changes by file. Press `q`, select another
commit and try again. If `V` seems inactive, check that the main view has focus and press `h`
to look for the binding.

- `set` changes an option. Here, lowercase searches ignore case and an uppercase letter makes
  the search case-sensitive. Changing one column preserves the rest of the layout.
- `bind` assigns an action to a key in a view. A view's own binding wins over `generic`.
  `%(commit)` follows the cursor, while `%(head)` identifies the starting point of the history.
  File commands can use `%(file)` and `%(lineno)`.
- `color` sets foreground, background and optional attributes. Here, only the diff view's hunk
  headers become bold cyan, with the terminal background preserved.
- `source` reads another file in place. Later settings win. The `-q` flag allows a missing file.

A binding starting with `:` runs a Tig prompt command. Use `:!` for output in the pager, `!`
for a foreground program, `?` to ask before executing, `+` to show the first output line in
the status bar, or `@` for silent background execution.

For diff formatting, command-line flags take priority over `diff-options`, which takes priority
over `TIG_DIFF_OPTS`. If you need to see which Git commands actually ran, start Tig with
`TIG_TRACE="$HOME/tig-trace.log" tig` and inspect the file after quitting.

## Manual

The [Tig manual](https://jonas.github.io/tig/doc/manual.html) describes how views work together.
The selected row in a parent view determines what its child displays. For example, the main view
selects a commit and the diff view shows its patch. The highlighted title tells you which view
has focus. Check that title before using a shortcut that changes files.

### Navigate a review

Tig's [default shortcuts](https://raw.githubusercontent.com/jonas/tig/tig-2.5.4/tigrc) are
case-sensitive. Use `h` to see your active bindings.

| Task | Keys |
| --- | --- |
| Browse history | `m` main, `l` log, `L` reflog, `d` diff, `r` refs, `y` stash |
| Explore files | `t` tree, `f` file contents, `b` blame, `g` grep, `e` edit |
| Move within a view | `j` down, `k` up, `Space` page down, `-` page up, `Home` first, `End` last |
| Review a split | `Tab` switches focus, `O` maximizes, `Up` and `Down` move in the parent |
| Search by regex | `/` forward, `?` backward, `n` next match, `N` previous match |
| Change the display | `o` options, `#` line numbers, `X` commit IDs, `G` graph in the main view |
| Prepare a commit | `s` status, `c` stage, `M` merge tool on a conflicted file in status |
| Manage loading | `R` refreshes the view, `z` stops background loading |

Press `:` to open the prompt. Use `:42` for a line, `:goto HEAD` for a revision, or
`:!git status --short` to read command output in the pager. Press `q` to return.

### Trace a line

Suppose line 42 of a tracked `README.md` describes a timeout. Run `tig blame +42 -- README.md`
and press `Enter` to see the patch at that line. If the change only reformatted the text,
press `q` to return to blame, then `,` to look at the parent revision. For a merge, choose a
parent. Press `<` to go back. For copied text, try `tig blame -C -- README.md`.

Use `tig grep -i timeout` to find the term in tracked files. To find commits that changed how
often it appears, try `tig -Stimeout -- src/`. When a path filter hides the rest of a commit,
press `%` in the diff to see the other files.

### Stage one change from a file

Git's index holds the snapshot for the next commit. Suppose a tracked file has two unrelated
edits separated by several unchanged paragraphs. Each block of changes, or *hunk*, starts with
an `@@` header in the diff.

1. Run `tig status` or press `s`. Select the **file** under unstaged changes, then press `Enter`
   to open the stage view. Pressing `u` on the file in status would stage the whole file.
2. Press `@` to reach the desired `@@` header. Use `[` and `]` to adjust the surrounding context.
   On the header, press `u` to stage just that hunk. For a single added or removed line, put the
   cursor on that line and press `1`.
3. Press `q` to return to status. The file now appears in both sections. Open its staged entry
   to check what will be committed. To unstage a hunk and keep the edit, use `u` on its header.
4. Check the full index with `:!git diff --cached`. Return to **status** before pressing `C` to
   run `git commit`. In the main view, `C` offers to cherry-pick the selected commit.

**Use `u` to unstage.** The `!` key can discard working tree edits in status or stage. Outside
a hunk in the stage view, `u` can apply the entire displayed diff. If staging fails after hiding
whitespace changes with `W`, enter `:set ignore-space = no` and retry.

## Developer Documentation

The [testing guide](https://jonas.github.io/tig/test/) covers Tig's own test suite. From a Tig
source checkout, run a single test while making changes, then run the full suite to check for
regressions.

### Testing

```sh
TEST_OPTS=verbose make test/tigrc/parse-test
make test
```

The first command shows individual results for configuration parsing. The second runs scripts
ending in `-test` under `test/` and prints a summary. The terminal needs `stty -tostop`.

Use `TEST_OPTS='filter=*:pattern*'` to select cases by name. Filters skip cases but leave
assertions active, so recheck failures without the filter. Add `trace` to inspect execution.
For repeatable interactions, `TIG_SCRIPT` names a file of keystrokes and prompt commands.
`TIG_NO_DISPLAY=1` suppresses terminal output, and `:save-display` captures the screen for
comparison.
