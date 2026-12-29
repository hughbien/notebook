# Modern Vim

By Drew Neil

## Introduction

Vim can serve as the center of a Unix development environment. Let a search tool find matches,
a compiler report errors, and a test runner check behavior. Teach Vim to jump to the file and
line each tool reports. Once that works, the same few keystrokes take you from a problem to
the code that needs fixing.

Each chapter starts with a basic technique and builds on it. The 28 tips assume you know
modal editing. The May 2018 edition targets Vim 8.0 with the huge feature set and Neovim 0.2.2.
The plugin names, setup instructions, and plans in the appendix reflect that period. The examples
use a Unix shell and Git. Some also use Node.js, npm, or ripgrep (`rg`).

### Check the starting configuration

Open a JavaScript file and run these commands in Vim. Press Enter after each one.

```vim
:set compatible?
:filetype
:set filetype?
```

Expect `nocompatible` and `filetype=javascript`. The middle command should report `ON` for
detection, plugins, and indentation. If detection is off, run `:filetype plugin indent on` and
reopen the file. A plugin that depends on the file type can appear broken when Vim simply
hasn't recognized the file.

Read `dw` as two successive keys, `<C-p>` as Ctrl and p together, and `<CR>` as Enter. Substitute
a motion for `{motion}` in `d{motion}`. `<Leader>` defaults to a backslash. To use a comma,
put `let mapleader = ','` before your mappings. Commands starting with `:` run inside the editor.

## 1. Get Modern Vim

Vim 8 and Neovim share an editing language and most Vim script plugins. The choice matters when
a plugin needs to run a job in the background or communicate with another program. The two
editors expose different interfaces for those tasks. You can install both and share a setup.

### Check the build and share a vimrc (tips 1 and 2)

Run `vim --version` in the shell. Look for `+job` to launch processes, `+channel` to talk to them,
`+timers` to schedule work, and `+packages` to load plugins. A minus sign means the build lacks
that feature. On macOS the book uses `brew install vim` or `brew install neovim`. Run `nvim`
to start Neovim. Set `export VISUAL=nvim` if you want other programs to open it too.

| Unix path in the book | Vim | Neovim |
|---|---|---|
| Startup file | `~/.vim/vimrc` or `~/.vimrc` | `~/.config/nvim/init.vim` |
| `$VIMCONFIG` | `~/.vim` | `~/.config/nvim` |
| `$VIMDATA` | `~/.vim` | `~/.local/share/nvim` |

`$VIMCONFIG` and `$VIMDATA` are the author's shorthand. Substitute the paths or export the
variables yourself. Within the editor, `:echo $MYVIMRC` shows which startup file it read.

If Vim already uses `~/.vim/vimrc`, create `~/.config/nvim` and put this in its `init.vim`.

```vim
set runtimepath^=~/.vim runtimepath+=~/.vim/after
let &packpath = &runtimepath
source ~/.vim/vimrc
```

Neovim now searches your Vim files first, applies overrides from `after` last, and searches
the same locations for packages. Restart and check `:scriptnames` for the shared vimrc. If it
fails to load, check the `source` path against the one Vim reported.

### Diagnose a missing provider (tip 3)

A provider connects Neovim to a program it discovers at runtime. For example, the clipboard
provider can call `pbcopy` and `pbpaste` on macOS. Vim 8 exposes many such features through
compile-time options visible in `:version`.

In Neovim, `:py3 print(6 * 7)` should print `42`. If it fails, use `:checkhealth` to identify
the Python interpreter and install the client for that interpreter. Neil's 2018 setup used
`pip3 install --user --upgrade neovim`. Restart and repeat the check. The book also uses the
separate `neovim-remote` package. Its command, `nvr`, lets an external program send requests
to a running editor.

## 2. Installing Plugins

A script is a file of Vim commands. A plugin groups scripts and documentation in a directory.
A package groups plugins and tells Vim when to load them. Once Vim handles loading, you can
manage a few plugins with Git or automate updates with a small plugin manager.

### Separate installation, loading, and help (tips 4 and 5)

`:source path/to/file.vim` runs a script on demand. To make a command available every time Vim
starts, put its script under `plugin/` inside a startup plugin. Try this in a shell for Vim.

```sh
dir="$HOME/.vim/pack/local/start/where/plugin"
mkdir -p "$dir"
printf '%s\n' 'command! Where echo expand("%:p")' > "$dir/where.vim"
```

Restart Vim with a named file and run `:Where`. It prints the absolute path. Vim scans
`pack/*/start` under its package search path (`packpath`), adds each plugin to its runtime
search path (`runtimepath`), then loads startup scripts. You can choose `local` and `where`
freely. If the command is missing, check `:scriptnames` and the directory layout. Scripts under
`ftplugin/`, `indent/`, and `syntax/` have their own file type triggers.

- Clone a Git plugin into `pack/bundle/start/` for daily use. Update with `git pull` in its
  directory. Existing Pathogen users can move their bundles there and retire the loader.
- Put an occasional plugin such as `vim-scriptease` under `pack/bundle/opt/`. Load it for this
  session with `:packadd vim-scriptease`.
- If commands work but `:help` reports `E149`, run `:helptags ALL` after loading the plugin.
  This indexes the anchors in its `doc/` files. In help, follow links with `<C-]>` and return
  with `<C-o>`.

### Let minpac handle updates (tip 6)

Clone `k-takata/minpac` from GitHub into `~/.vim/pack/minpac/opt/minpac`. In the vimrc,
register the manager itself as optional and list the plugins you want it to maintain.

```vim
packadd minpac
call minpac#init()
call minpac#add('k-takata/minpac', {'type': 'opt'})
call minpac#add('tpope/vim-unimpaired')
command! PackUpdate call minpac#update()
command! PackClean call minpac#clean()
```

Save and reload the vimrc with `:source $MYVIMRC`. Run `:PackUpdate` to fetch repositories in
parallel and refresh help tags. Check `:messages` for results and restart to load new plugins.
To remove one, delete its declaration, reload, and review the paths `:PackClean` proposes
before confirming.

## 3. Opening Files

Choose a command based on what you remember. An exact path works with `:edit` and Tab. A few
letters are enough for a fuzzy finder, which matches them in order anywhere in a path. If you
know a file's role or its relationship to the current file, you can teach Vim that convention
once and skip searching altogether.

### Control the list before refining the query (tip 7)

Install `junegunn/fzf` as a startup plugin and run its `install --bin` script. Add the repository's
`bin` directory to your shell's `PATH` and check `fzf --help`. From a project root, open Vim,
run `:FZF`, and type `invjs` to find `src/invoice.js`. Letters can have gaps. Word boundaries
influence ranking, so adding part of a directory name or extension often settles a tie.

Use `<C-j>` and `<C-k>` to move, Enter to open, or `<C-x>`, `<C-v>`, and `<C-t>` for a horizontal
split, vertical split, or tab. Cancel with `<C-c>`. For frequent use, add this to the vimrc.

```vim
nnoremap <C-p> :<C-u>FZF<CR>
```

If dependencies swamp the results, change the **source**, the list fzf receives. With ripgrep
installed, set `export FZF_DEFAULT_COMMAND='rg --files'` before starting Vim. In a Git project
this respects ignore rules and includes new, untracked files. `git ls-files` omits those until
you stage them. If a file never appears, check `:pwd` and the source command first.

The **sink** is the action on the selection. The companion `fzf.vim` plugin can pair a list of
buffers with switching buffers, or command history with rerunning a command.

### Open a file by role or jump to its partner (tips 8 and 9)

Install `tpope/vim-projectionist`. In a project with `src/invoice.js` and `test/invoice.test.js`,
save these rules as `.projections.json` at the root.

```json
{
  "src/*.js": {"type": "module", "alternate": "test/{}.test.js"},
  "test/*.test.js": {"type": "spec", "alternate": "src/{}.js"}
}
```

1. Open a file in the project and run `:Emodule invoice`. The type supplies the command name.
   Its argument fills `*`, opening `src/invoice.js`.
2. Run `:A`. The wildcard matched `invoice`, so Projectionist substitutes it for `{}` and opens
   `test/invoice.test.js`. A second `:A` goes back because you defined the reverse rule too.
3. Run `:Vspec invoice` for a vertical split. `:Sspec` and `:Tspec` take the same argument for a
   horizontal split and a tab. Use `<C-d>` to list completions and Tab to cycle through them.

The active file determines which project's rules apply. Another project could use
`modules/*/index.js` for the same `module` command. Add rules for common trips first. If commands
vanish, check the JSON for trailing commas or duplicate keys and reopen the project file.

## 4. Working with the Quickfix List

A quickfix list is a set of locations shared by the whole editor. Each entry can hold a file,
line, column, and message. Once Vim can parse a tool's output, jumping to a failed assertion
works just like jumping to a search match. A window's **location list** gives you a separate
place for warnings about the file you're editing, leaving the project results intact.

### Turn compiler output into jumps (tip 10)

`:!` runs a command and briefly shows its output. `:make` also waits for the command to finish,
but it saves the results. Two options work together. `makeprg` names the program to run and
`errorformat` tells Vim how to read its output.

For a short example, use a system with Clang as `cc`. Save the following deliberately broken
line in `sum.c`. The function refers to an undeclared variable.

```c
int sum(int a, int b) { return a + c; }
```

With `sum.c` open, run these commands. The percent sign in `makeprg` expands to the current
file. In `errorformat`, `%f`, `%l`, `%c`, and `%m` capture file, line, column, and message.

```vim
:setlocal makeprg=cc\ -fsyntax-only\ %
:setlocal errorformat=%f:%l:%c:\ %m
:make
:copen
```

Press Enter on the diagnostic to jump to `c`. Change it to `b`, save, and rerun `:make`.
The error should disappear. If you see output but can't jump, compare the punctuation in the
raw diagnostic with `errorformat`. This simple pattern only recognizes the main diagnostic line.

| Action | Project quickfix | Window locations |
|---|---|---|
| Show the list | `:copen` | `:lopen` |
| First or last entry | `:cfirst`, `:clast` | `:lfirst`, `:llast` |
| Next or previous entry | `:cnext`, `:cprev` | `:lnext`, `:lprev` |

### Choose a tool without losing the default (tip 11)

A compiler plugin sets the command and parser together for a buffer. Neil uses `:compiler tsconfig`
with a custom compiler file to make `:make` run `tsc`. Put overrides in `after/compiler/` under
the configuration directory. Check the active pair with `:setlocal makeprg? errorformat?`.

With `vim-dispatch` and an asynchronous adapter, choose how much of a job to see.

- `:Make` shows progress and opens quickfix on failure. Neil runs it inside tmux for Vim 8
  or uses the Neovim terminal adapter.
- `:Make!` runs in the background. Inspect the results later with Dispatch's `:Copen`.
  Keep reading while a build runs. Saving changes mid-build can change what gets tested.
- `:Dispatch tsc` infers a parser from the executable and leaves the buffer's compiler settings
  alone. A wrapper can hide the real executable. If `npm run lint` runs TSLint, use
  `:Dispatch -compiler=tslint npm run lint` with the matching plugin installed.

For repeated use, register the wrapper in the vimrc.

```vim
let g:dispatch_compilers = get(g:, 'dispatch_compilers', {})
let g:dispatch_compilers['npm run lint'] = 'tslint'
```

Reload and run `:let b:dispatch = 'npm run lint'` in the TypeScript buffer. Now `:make` builds
and `:Dispatch` lints.

### Keep file warnings local (tip 12)

A linter checks for suspicious code and style violations. In a JavaScript project with ESLint
configured, install ALE and add these lines to the vimrc.

```vim
let g:ale_linters = {'javascript': ['eslint']}
nmap [w <Plug>(ale_previous)
nmap ]w <Plug>(ale_next)
```

ALE runs the linter asynchronously, marks lines in the margin, and updates the location list.
The mappings move relative to the cursor. If several assignments to a constant are flagged,
correcting one declaration can clear all the warnings before you save. Use `:ALEInfo` to check
the file type, enabled tools, and executable. ALE prefers the project's copy. Restricting the
list avoids duplicate reports. If feedback while typing distracts you, lint on save or disable
automatic triggers and run `:ALELint` manually.

### Search file contents (tip 13)

With ripgrep on your path, try this from a project containing the word `invoice`.

```vim
:set grepprg=rg\ --vimgrep
:set grepformat=%f:%l:%c:%m
:grep invoice .
:copen
```

Each hit includes a column, so two matches on one line are separate stops. The built-in
`:grep` waits. For background searches, install `vim-grepper` and configure its tools and
mappings in the vimrc.

```vim
let g:grepper = {'tools': ['rg', 'git', 'grep']}
nmap gs <Plug>(GrepperOperator)
xmap gs <Plug>(GrepperOperator)
```

Use Tab at the `:Grepper` prompt to switch tools, or run `:Grepper -cword -noprompt` for the
word under the cursor. Use `gs` with a motion or a Visual selection. Grepper escapes selected
text according to the chosen tool's regular expression syntax.

### Repeat the test that failed (tip 14)

Start at the project root. If a test runner cannot find its dependencies, check `:pwd` and use
`:lcd` to change just that window's directory. With `vim-test` and the project's runner installed,
put the cursor in a test.

1. Run `:TestNearest`. The plugin can turn a cursor position into a line number for RSpec or a
   name filter for Jasmine.
2. Switch to the implementation, fix it, save, and run `:TestLast` from there.
3. Return to the test file for `:TestFile`, then broaden the check with `:TestSuite`.

With Dispatch installed, set `let test#strategy = 'dispatch'` in the vimrc to send failures to
quickfix. Selecting a runner and parsing its output are separate jobs. If the tests run but
failures aren't navigable, check for a matching compiler plugin.

## 5. Neovim's Built-In Terminal Emulator

A Neovim terminal buffer displays a running process. The process controls the text, and you
choose who gets the keystrokes. In Terminal mode the program receives them. In Normal mode
Neovim lets you search output, copy text, and follow filenames while the process keeps running.

### Put a shell beside a file (tips 15 to 17)

Open `README.md` in Neovim and start a shell in a second window.

```vim
:vsplit | terminal
```

The bar separates two commands. Leaving it out opens a file named `terminal`. Use
`:split | terminal` for a horizontal split or `:tabedit | terminal` for a new tab.

1. Press `i` to enter Terminal mode. Type `echo draft` and leave it unsubmitted. In Bash with
   default bindings, press `<C-a>` to put the shell cursor at the beginning.
2. Press `<C-\><C-n>` for Normal mode and move around the output. Press `A` to resume typing.
   The shell cursor is still at the beginning. All four keys `i`, `I`, `a`, and `A` return to
   the position the program remembers. Use the shell's `<C-e>` to go to the end and press Enter.
3. Return to Normal mode and use `<C-w>w` to change windows. If you map Escape to leave
   Terminal mode, give yourself a way to send a literal Escape to the program too.

```vim
tnoremap <Esc> <C-\><C-n>
tnoremap <C-v><Esc> <Esc>
tnoremap <M-l> <C-\><C-n><C-w>l
```

The last mapping switches to the window on the right in one step. Repeat for `h`, `j`, and `k`
if your terminal passes Alt combinations through.

| Goal | Command |
|---|---|
| Check a short result and dismiss it | `:!pwd` |
| Insert output as editable text below the cursor | `:read !pwd` |
| Watch or interact with a live program | `:terminal top` |

Hiding a terminal leaves its job running. Find it with `:ls` and return with `:buffer N`,
substituting its number. To stop a program, use its own controls, such as `q` for `top` or
`exit` for a shell. Forcing `:bwipeout!` on the terminal destroys the buffer and stops the job.

### Work with scrollback (tip 18)

In the shell, run `find "$PWD" -type f` in a small project. Switch to Normal mode, search for
a filename with `/README`, and press `gf` on its path. The file opens in the same window.
`<C-^>` returns to the terminal. Absolute paths help when the shell and editor have different
working directories.

- Use `gg` and `G` for the oldest and newest output. Scroll a line with `<C-y>` or `<C-e>`,
  half a screen with `<C-u>` or `<C-d>`, or a screen with `<C-b>` or `<C-f>`.
- Yank a word with `yiw`. In a terminal, `p` sends the register to the program at its input
  cursor, even when you're looking at earlier output. `dd` fails because the buffer is read-only.

### Send input from another window (tip 19)

Suppose a project's `npm run server` needs a restart after edits. Start it inside a shell
opened with `:terminal`. In that terminal's Normal mode, capture the shell's job ID and define
a command for this session using the book's `jobsend()` interface.

```vim
:let g:server_shell = b:terminal_job_id
:command! Restart call jobsend(g:server_shell, "\<C-c>npm run server\<CR>")
```

Save an edit in the source window and run `:Restart`. The double-quoted string sends an
interrupt, the command, and Enter. This assumes the shell regains control after the interrupt.
A server launched directly could exit with no shell left to read the command. Job IDs also
change across sessions. A server that watches files for changes can handle reloads itself.

### Keep one editor in charge (tips 20 to 22)

Starting `nvim` inside a terminal creates two sets of modes. Neil's Bash setup checks
`$NVIM_LISTEN_ADDRESS` in the book's Neovim version to give internal shells a distinctive
prompt and an alias for `nvr`. With `neovim-remote` installed, `nvr -O README.md` opens the
file in a vertical split of the parent editor. Use `-o` for a horizontal split, `-p` for a tab,
or `-l` for the last active window.

A shell alias won't catch programs that launch an editor themselves. Put this in `init.vim`
to direct new child shells to use the existing editor.

```vim
if executable('nvr')
  let $VISUAL = "nvr -cc split --remote-wait +'set bufhidden=wipe'"
endif
```

When Git asks for a commit message, `nvr` opens a temporary buffer and waits until it disappears.
Use `:wq` to finish. `bufhidden=wipe` deletes the buffer when its last window closes, so the
caller won't hang on a hidden buffer. If Git opens another editor, check `git config core.editor`.
Bash's `<C-x><C-e>` also uses an editor for a pending command line and executes it on return.

## 6. Sessions

A session is a Vim script that rebuilds your workspace. Use one to restart after installing
a plugin or to put aside a task involving many windows. Reopening the workspace, recovering
edits, and restarting programs depend on different kinds of saved state.

### Restore a layout (tip 23)

From the project root, open the implementation and test from chapter 3 side by side.

```sh
vim -O src/invoice.js test/invoice.test.js
```

Save any edits, run `:mksession invoice.vim`, then `:qa`. In the same directory, run
`vim -S invoice.vim` or open Vim and run `:source invoice.vim`. The splits, files, and cursor
positions return. Use `:mksession! invoice.vim` to replace that snapshot. With no filename,
`:mksession` and `vim -S` both use `Session.vim`.

- `:set sessionoptions?` shows what the session records. Expect file names, hidden buffers,
  windows, and tabs. Buffer numbers can change. Save file contents separately.
- Vim's `viminfo` and Neovim's ShaDa store information such as registers, marks, and command
  and search histories independently of a session.
- With `vim-obsession`, `:Obsession` tracks layout changes automatically and resumes tracking
  on restore. Repeat to pause or resume. `:Obsession!` stops tracking and deletes the session file.

### Carry undo history across restarts (tip 24)

In Vim, add these settings to the vimrc. Neovim users can keep the default `undodir`.

```vim
if !has('nvim')
  set undodir=~/.vim/undo
endif
call mkdir(&undodir, 'p')
set undofile

augroup skip_temporary_undo
  autocmd!
  autocmd BufWritePre /tmp/* setlocal noundofile
augroup END
```

Restart, open a saved file containing `12`, put the cursor on the number, press `<C-x>` to
decrement it, then save and quit. Reopen it and press `u`. If `12` doesn't return, check
`:setlocal undofile?` and whether the undo directory exists and is writable.

Undo files can retain deleted secrets. The example disables new undo writes for paths matching
`/tmp/*`. Adapt the pattern to the paths your tools actually use.

### Restart the intended process (tip 25)

For Neovim terminal buffers, inspect `:ls` before recording a session. The name
`term://{cwd}//{pid}:{cmd}` tells you what will start again.

- `:terminal` records the shell. Commands typed inside it won't replay.
- `:terminal npm run server` records the server command. Restoring the session launches a fresh
  server if the project defines that script.
- In the book's example, `:file term://npm run server` renames a shell buffer so the next
  restore starts that command.

A restored process starts from scratch. Only save startup commands you want to run again.

## 7. Configuring Vim

A global setting affects the whole editor. A buffer-local setting applies to one open file.
When two JavaScript projects disagree about indentation or linting, put the common default in
your vimrc and apply exceptions at the narrowest scope that explains them.

### Choose when a command should run (tip 26)

An autocommand runs a command when an event occurs and a pattern matches. For example, with
file type detection enabled, put this in your vimrc.

```vim
augroup json_indent
  autocmd!
  autocmd FileType json setlocal expandtab shiftwidth=2
augroup END
```

Reload the vimrc twice, then open `sample.json`. Run `:setlocal expandtab? shiftwidth?` to
check for two-space indentation. `:autocmd json_indent` should list one rule. Definitions
accumulate each time you source a script. `autocmd!` clears the named group first, so choose
a distinct group for each set of rules.

| Trigger | What the pattern matches |
|---|---|
| `BufReadPost` | Name of a file just read from disk |
| `BufNewFile` | Name of a new file that doesn't exist yet |
| `BufWritePre` or `BufWritePost` | Filename before or after a write |
| `FileType` | Detected or assigned type, such as `json` |
| `User` | Event name supplied by a plugin or `:doautocmd` |

Use `BufNewFile,BufReadPost` together when a filename rule must catch both cases. If the
language matters, `FileType` also catches a manual `:set filetype=json`. Inside a handler,
`expand('<afile>')` gives the event's filename and `expand('<amatch>')` gives the matched value.

### Share formatting rules with other editors (tip 27)

With EditorConfig support enabled, put a `.editorconfig` in the repository and check it into
version control. Neil uses `sgur/vim-editorconfig`, written in Vim script.

```ini
root = true

[*]
charset = utf-8
end_of_line = lf
insert_final_newline = true

[*.{js,json}]
indent_style = space
indent_size = 2

[Makefile]
indent_style = tab
```

Open a JavaScript file and a Makefile in separate windows. Inspect `:setlocal expandtab?` in
each. JavaScript should expand tabs to spaces, while the Makefile should preserve literal tabs.
`:windo set list` makes the difference visible in existing text.

EditorConfig searches up from the file's directory until it sees `root = true` or reaches the
filesystem root. It applies matching rules from the farthest directory to the nearest, so a
subdirectory can override one property and inherit the rest. A home directory file can provide
personal defaults where the project permits inheritance. If you stop the search at the project,
specify all the defaults your team relies on there.

### Select a linter by project (tip 28)

A file type alone can't tell you which of two JavaScript projects uses JSHint. With Projectionist
and ALE installed, keep ESLint as the default. Add this `.projections.json` to the project that
has JSHint installed.

```json
{
  "*.js": {"linters": ["jshint"]}
}
```

The custom key `linters` stores data. In the vimrc, tell ALE to use it when Projectionist
finishes attaching the project's rules to a buffer.

```vim
let g:ale_linters = {'javascript': ['eslint']}

function! s:ProjectLinters() abort
  let matches = projectionist#query('linters')
  if !empty(matches)
    let b:ale_linters = {&filetype: matches[0][1]}
  endif
endfunction

augroup project_linters
  autocmd!
  autocmd User ProjectionistActivate call s:ProjectLinters()
augroup END
```

Restart and open a JavaScript file in each project. `:ALEInfo` should show JSHint in one and
ESLint in the other. If it doesn't, inspect `:echo projectionist#query('linters')`. Each match
is a `[root, value]` pair, nearest directory first. `[0][1]` takes the closest value. With no
match the global default still applies.

Projectionist already understands `path` for `gf` and `:find`, `make` for builds, `dispatch` and
`start` for tasks, and `type` and `alternate` for navigation. Generic custom keys let you change
plugins by editing one handler. Neil favors keeping these preferences as data because sourcing
a repository's local vimrc would execute code supplied by that repository.

## A1. What's Next for Modern Vim?

Neil closes with a question about how to divide the work of a development environment.
A language server can analyze the code, Vim can interpret editing commands, and a graphical
application can draw the interface. The appendix describes experiments and expectations as of
May 2018.

### Share language knowledge

Jumping to a definition takes more than finding a word. A TypeScript tool must resolve imports
and work out which declaration a name refers to. The Language Server Protocol (LSP) gives
editors and separate language processes a common way to exchange requests and answers.

For example, a client sends a document and cursor position for a definition request. The server
resolves the name and returns a location. The editor opens that file at the right place.
Asynchronous jobs keep it responsive while the server works. The same approach supports
completion, signatures, and documentation. Neil discusses several early clients and leaves
the choice open.

### Decide what the editor owns

Vim 8's experimental `:terminal` opened the possibility of running interactive tools such as fzf
inside GVim. Neil cautions that a shared command name doesn't guarantee compatible Vim and
Neovim interfaces.

Neovim also explored letting a graphical front end draw individual controls. To see why this
matters, type `peach pear pe` in Insert mode in an empty buffer and press `<C-n>`. Vim can
suggest both earlier words. A graphical completion menu could show where each suggestion came
from and use its own spacing. If completion finds nothing, check that the buffer contains
matching words. Tabs, split borders, and status lines offer similar freedom in presentation.

Finally, a host editor can delegate editing to an embedded Neovim process. Neil describes
ActualVim for Sublime Text and an early VSCodeVim integration that delegated Ex commands such
as `:substitute`. The hard part is deciding who owns overlapping features. The host might manage
splits and tabs while Neovim handles text changes. Pick one undo history so that pressing `u`
has a predictable effect.
