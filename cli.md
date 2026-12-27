# Command Line Interface

Notes for using common command line tools.

## `cd`

**Summary:** Shell builtin for changing the current working directory.

**Install:** Built into shells such as Bash, Zsh, and Fish.

```sh
cd /var/log          # go to /var/log
cd ~/src/project     # go to ~/src/project
cd ..                # go to parent directory
cd -                 # go to previous directory
```

Useful hack:

```sh
CDPATH=~/src:~/work  # define directories that cd should search
cd project           # find and enter "project" under CDPATH
```

## `ls`

**Summary:** Lists directory contents and file metadata.

**Install:** Included in essentially every Linux base system.

```sh
ls                   # list files in current directory
ls -la               # list all files, including hidden files, with details
ls -lh               # show detailed listing with human-readable file sizes
ls -lt               # sort files by modification time, newest first
ls -lahS             # show all files with details, human sizes, largest first
```

Common flags:

- `-a`: include hidden files
- `-l`: detailed listing
- `-h`: human-readable sizes
- `-t`: sort by modification time
- `-S`: sort by size

## `find`

**Summary:** Recursively searches directory trees by name, type, size, timestamp, permissions, and
other attributes.

**Install:** Included in most Linux distributions via GNU findutils.

Homepage: <https://www.gnu.org/software/findutils/>

```sh
find . -name '*.log'                         # find files/directories ending in .log
find . -type f -size +100M                   # find files larger than 100 MB
find . -type f -mtime -7                     # find files modified within the last 7 days
find . -type f -name '*.tmp' -delete         # find and delete .tmp files
find . -type f -name '*.go' -exec wc -l {} + # count lines across matching Go files
```

Useful hack:

```sh
find . -type f -exec command {} +           # batch many files into each command invocation
```

Prefer `{} +` over `{} \;` when possible because it invokes the command fewer times.

## `xargs`

**Summary:** Converts stdin into command-line arguments for another command.

**Install:** Included in most Linux distributions via GNU findutils.

Homepage: <https://www.gnu.org/software/findutils/>

```sh
printf '%s\n' a b c | xargs echo             # turn stdin lines into arguments for echo
cat files.txt | xargs rm                     # remove files listed in files.txt
printf '%s\n' *.jpg | xargs -n 1 echo        # run echo once per filename
printf '%s\n' *.jpg | xargs -P 8 -n 1 process-image # process up to 8 files in parallel
```

Useful hack for safe filenames:

```sh
find . -type f -print0 | xargs -0 command    # safely handle filenames containing spaces/newlines
```

Easy parallelism:

```sh
xargs -P 8 command                           # run up to 8 command processes concurrently
```

## `sed`

**Summary:** Stream editor for transforming text. Most commonly used for regex search/replace.

**Install:** Included in essentially every Linux base system.

```sh
sed 's/foo/bar/' file                        # replace first "foo" on each line with "bar"
sed 's/foo/bar/g' file                       # replace every "foo" on each line
sed -n '10,20p' file                         # print only lines 10 through 20
sed '/debug/d' file                          # remove lines containing "debug"
sed -E 's/^([^ ]+) .*/\1/' file              # print only the first whitespace-separated field
```

For straightforward replacements, `sd` is usually easier to read.

## `cat`

**Summary:** Concatenates files to stdout. Useful for displaying small files and combining streams.

**Install:** Included in essentially every Linux base system.

```sh
cat file.txt                                 # print file contents
cat file1 file2                              # print two files sequentially
cat file1 file2 > combined.txt               # combine two files into a new file
cat -n file.txt                              # print file with line numbers
```

Avoid unnecessary `cat`:

```sh
grep foo file                                # search file directly for "foo"
```

instead of:

```sh
cat file | grep foo                          # works, but the cat process is unnecessary
```

## `grep`

**Summary:** Searches text for matching lines using regular expressions.

**Install:** Included in essentially every Linux base system.

Homepage: <https://www.gnu.org/software/grep/>

```sh
grep 'error' app.log                         # print lines containing "error"
grep -i 'error' app.log                      # search case-insensitively
grep -R 'TODO' src/                          # recursively search files under src/
grep -n -C 2 'panic' app.log                 # show line numbers plus 2 lines of context
grep -v '^#' config                          # print lines that do not start with #
```

Useful environment variable:

```sh
export GREP_COLORS='ms=01;31'                 # customize grep's match highlighting
```

For code repositories, `rg` is usually a nicer default than `grep -R`.

## `bc`

**Summary:** Arbitrary-precision command-line calculator. Useful when shell integer arithmetic is
insufficient.

**Install:**

```sh
brew install bc                              # install bc with Homebrew
```

Homepage: <https://www.gnu.org/software/bc/>

```sh
echo '2 + 2' | bc                            # calculate 2 + 2
echo 'scale=3; 10 / 3' | bc                  # divide with 3 decimal places
echo '2^100' | bc                            # calculate 2 to the 100th power
bc                                           # start interactive calculator
bc -l                                        # start calculator with math library enabled
```

Useful in shell scripts:

```sh
percent=$(echo 'scale=2; 42 / 137 * 100' | bc) # calculate percentage with 2 decimal places
```

## `numfmt`

**Summary:** Converts numbers between raw and human-readable forms such as `1048576` and `1.0M`.

**Install:** Part of GNU coreutils and normally available on GNU/Linux.

On macOS:

```sh
brew install coreutils                       # install GNU coreutils, including numfmt
```

Homepage: <https://www.gnu.org/software/coreutils/manual/html_node/numfmt-invocation.html>

```sh
numfmt --to=si 500000                        # convert 500000 to SI form, e.g. 500K
numfmt --to=iec 1048576                      # convert bytes to IEC form, e.g. 1.0M
numfmt --from=iec 10M                        # convert 10M to its raw numeric value
numfmt --from=auto --to=iec 1GB              # parse input suffix and convert to IEC notation
```

Useful for formatting command output:

```sh
du -B1 * | numfmt --field=1 --to=iec         # make byte counts from du human-readable
```

## `fd`

**Summary:** Fast, ergonomic alternative to `find`. Has simpler syntax, sensible defaults, colors,
and respects `.gitignore`.

**Install:**

```sh
brew install fd                              # install fd with Homebrew
```

Homepage: <https://github.com/sharkdp/fd>

```sh
fd config                                    # find paths whose names match "config"
fd '\.go$'                                   # find paths ending in .go
fd -e go                                     # find files with the .go extension
fd -t d cache                                # find directories matching "cache"
fd -H '.env'                                 # search hidden files for names matching .env
```

Run commands on results:

```sh
fd -e jpg --exec convert {} {.}.png          # run convert for each JPG and create a PNG
```

Useful combination:

```sh
fd -t f | fzf                                # fuzzy-select from all files found by fd
```

On Debian/Ubuntu, the package may be called `fd-find` and the executable may be `fdfind`.

## `sd`

**Summary:** Simple replacement-focused alternative to `sed`. Uses modern regex syntax and
straightforward in-place editing.

**Install:**

```sh
brew install sd                              # install sd with Homebrew
```

Homepage: <https://github.com/chmln/sd>

```sh
echo 'hello world' | sd world universe       # replace "world" with "universe" from stdin
sd 'foo' 'bar' file.txt                      # replace "foo" with "bar" directly in file.txt
sd '\s+$' '' file.txt                        # remove trailing whitespace
sd -F 'foo.bar' 'baz' file.txt               # replace literal "foo.bar" instead of treating . as regex
sd '(\w+),(\w+)' '$2,$1' file.txt            # swap two comma-separated fields
```

Preview changes:

```sh
sd -p 'foo' 'bar' file.txt                   # print replacement output instead of modifying file
```

Across many files:

```sh
fd -e go --exec sd 'oldName' 'newName'       # rename a symbol across all Go files
```

## `fzf`

**Summary:** Interactive fuzzy finder. Turns files, history, processes, git branches, and arbitrary
lists into searchable menus.

**Install:**

```sh
brew install fzf                             # install fzf with Homebrew
```

Homepage: <https://junegunn.github.io/fzf/>

```sh
fzf                                          # fuzzy-select from files in the current tree/default source
fd -t f | fzf                                # fuzzy-select a file from fd results
git branch | fzf                             # fuzzy-select a Git branch
vim "$(fd -t f | fzf)"                       # fuzzy-select a file and open it in Vim
ps -ef | fzf                                 # interactively search running processes
```

Useful preview:

```sh
fzf --preview 'bat --color=always {}'        # preview the currently selected file with bat
```

Useful global configuration:

```sh
export FZF_DEFAULT_OPTS='--height 40% --layout=reverse --border' # set default fzf UI options
```

Use `fd` as the default file source:

```sh
export FZF_DEFAULT_COMMAND='fd --type f --hidden --exclude .git' # use fd for fzf file discovery
```

## `rg`

**Summary:** `ripgrep`. Very fast recursive text search designed for source-code repositories.
Respects `.gitignore` automatically.

**Install:**

```sh
brew install ripgrep                         # install ripgrep with Homebrew
```

Homepage: <https://github.com/BurntSushi/ripgrep>

```sh
rg 'TODO'                                    # recursively search for TODO
rg -i 'error'                                # search case-insensitively
rg 'foo' -g '*.go'                           # search only Go files
rg -l 'foo'                                  # print only filenames containing matches
rg -C 3 'panic'                              # show 3 lines of context around each match
```

Search hidden files:

```sh
rg --hidden -g '!.git' 'foo'                 # search hidden files while excluding .git
```

Useful with `fzf`:

```sh
rg --line-number --no-heading . | fzf        # fuzzy-search lines from the entire project
```

## `choose`

**Summary:** Human-friendly alternative to `cut` and simple `awk` expressions. Selects fields using
zero-based indexes and ranges.

**Install:**

```sh
brew install choose-rust                     # install choose with Homebrew
```

Homepage: <https://github.com/theryangeary/choose>

```sh
echo 'one two three' | choose 0              # print the first field
echo 'one two three' | choose 1              # print the second field
echo 'one two three four' | choose 1:2        # print fields in the selected range
echo 'one two three' | choose -1             # print the final field
echo 'a:b:c:d' | choose -f ':' 0 2           # select fields 0 and 2 using : as delimiter
```

Useful replacement for:

```sh
ps aux | awk '{print $2}'                     # extract the second whitespace-separated column with awk
```

with:

```sh
ps aux | choose 1                             # extract the second whitespace-separated column with choose
```

Negative indexes are especially useful:

```sh
echo 'foo bar baz' | choose -1               # select the last field without knowing its position
```

## `calc`

**Summary:** Interactive arbitrary-precision calculator with a richer mathematical language than
shell arithmetic or `bc`.

**Install:**

```sh
brew install calc                            # install calc with Homebrew
```

Homepage: <http://www.isthe.com/chongo/tech/comp/calc/>

```sh
calc '2+2'                                   # calculate 2 + 2
calc '2^100'                                 # calculate 2 to the 100th power
calc 'sqrt(2)'                               # calculate the square root of 2
calc '1/3'                                   # calculate an exact or high-precision fraction
calc                                         # start an interactive calculator session
```

Useful when you want arbitrary-precision or exact calculations rather than normal shell arithmetic.

## `AGENTS.md`

**Summary:** A README for coding agents. Provides persistent instructions about how to work
with a project. Standard Markdown with no required headings or fields.

**Install:** Create `AGENTS.md` in the repository root or run `/init` inside Codex CLI to generate one.

Homepage <https://agents.md/>

Useful things to include:

- Project structure and architecture
- Build, test, lint, and formatting commands
- Coding conventions and preferred libraries
- Common mistakes and non-obvious behavior
- Files that should never be modified
- Commit and pull request conventions

Example `AGENTS.md`:

```markdown
# Project instructions

## Development

- Run `make setup` to install dependencies.
- Run `make check` before finishing changes.
- Run `make test` to execute the full test suite.

## Code style

- Prefer the standard library.
- Follow existing naming conventions.
- Ask before adding dependencies.

## Restrictions

- Do not modify generated files.
- Do not commit unless explicitly requested.
```

Agents load instructions in order:

```text
~/.codex/AGENTS.md              # personal defaults across all projects
project/AGENTS.md               # repository-wide instructions
project/src/AGENTS.md           # directory-specific instructions
project/src/api/AGENTS.md       # more specific instructions
```

- Agents walk from the repository root down to the current working directory.
- More specific instructions take precedence when rules conflict.
- `AGENTS.override.md` replaces `AGENTS.md` in the same directory.

Keep instructions concise. Focus on things the agent would otherwise get wrong.
Update the file whenever you find yourself repeatedly correcting the same behavior.

## Summary

```text
find              -> fd       # find files
grep              -> rg       # search inside files
sed               -> sd       # replace text
cut / simple awk  -> choose   # select columns
manual selection  -> fzf      # interactively select anything

shell arithmetic  -> bc/calc  # perform calculations
raw numbers       -> numfmt   # format numbers for humans
```

For interactive daily use:

```text
fd + rg + sd + choose + fzf   # modern ergonomic Unix CLI toolkit
```

Still know `find`, `grep`, `sed`, and `xargs`, because they are available on almost every Unix/Linux
machine.
