# Practical Vim

By Drew Neil

## Chapter 1: The Vim Way

Vim remembers the last change separately from the last search. Neil's "Dot Formula" uses one key to
reach the next target and `.` to repeat a complete edit. You get to decide which occurrences deserve
the change without retyping it.

Start on the first `port` in this line. Only the two variable references should change.

```text
port = read("port") || port
```

1. Press `*` to search for the whole word. The cursor lands inside the quotes. Press `N` to return
   to the first occurrence.
2. Type `cw`, then `endpoint<Esc>`. Vim records deleting the word and typing its replacement as one
   change.
3. Press `n` to inspect the quoted key. Skip it with another `n`, then press `.`. The result is
   `endpoint = read("port") || endpoint`.

Choose the first change with its replay in mind. `A,<Esc>` includes the move to the line end, so
`j.` appends a comma even on a longer line. With `$a,<Esc>`, the separate `$` motion falls outside
the change. On `A=B=C`, start at `A` and use `f=`, then `s = <Esc>` to replace one sign with a
spaced version. Press `;.` to finish, giving `A = B = C`. Back up with `,` after a character search,
`N` after a word search, or `u` after an edit.

## Chapter 2: Normal Mode

Normal mode is where you read, move, and give editing commands. An *operator* says what to do. A
*motion* gives the endpoint, or a *text object* names a unit such as a word. Once you know a new
target, you can use it with every compatible operator.

| Operator | With a target | On the current line |
| --- | --- | --- |
| `d` deletes | `daw` deletes a word with adjoining space | `dd` |
| `c` changes | `ciw` replaces the word under the cursor | `cc` |
| `y` yanks (copies) | `yap` copies a paragraph with its separator | `yy` |
| `gU` uppercases | `gUiw` uppercases the current word | `gUU` |
| `=` reindents | `=G` reindents through the end of the file | `==` |

After an operator, Vim waits for a target. Press `<Esc>` to cancel. Plugins can extend either half
of this grammar.

### Choose what undo should restore

Start on `very` in `very long delay`. Both `d2w` and `dw.` leave `delay`. After `d2w`, one `u`
restores both words. After `dw.`, one `u` restores only `long`. Use a count for one known unit, or
repeat when you want to judge each deletion. When writing, press `<Esc>` at a natural pause to give
each thought its own undo step. Moving with arrow keys during insertion can also split a change.

For arithmetic, `5<C-a>` adds five to the number at or after the cursor on this line. `5<C-x>`
subtracts five. If `007` becomes `010` after adding one, Vim read it as octal. Use `:set nrformats=`
for decimal only.

## Chapter 3: Insert Mode

Insert mode lets you type, correct a slip, or bring in existing text while you compose. Enter it
with `i` before the cursor, `a` after it, `A` at the end of the line, or `o` on a new line below.
For a single Normal command, press `<C-o>`. For example, `<C-o>zz` centers the current line in the
window and returns you to typing.

On an empty line, type `iCost for 8 at $12 = $<C-r>=8*12<CR><Esc>`. The `=` after `<C-r>` opens the
expression register, which evaluates the calculation and inserts `96`. If you see `8*12` in the
text, you missed the expression prompt.

- Use `<C-h>` to erase one character, `<C-w>` for the previous word, and `<C-u>` to erase back
  toward the start of the line. `<C-[>` works like `<Esc>`.
- `<C-r>0` inserts the last ordinary yank. Vim treats the contents as typed input, so wrapping and
  indentation can interfere. Use a Normal mode put for several lines.
- `<C-v><Tab>` inserts a literal tab. `<C-v>u00bf` and the two-character digraph `<C-k>?I` both
  enter `¿`. Look up pairs with `:help digraph-table` or inspect an existing character with `ga` in
  Normal mode.
- From Normal mode, `rX` overwrites one character with `X`. `R` overwrites until `<Esc>`. Use `gR`
  to overwrite display columns when replacing a tab would throw off alignment.

## Chapter 4: Visual Mode

Visual mode lets you inspect a selection before choosing the operation. Use `v` for characters, `V`
for lines, or `<C-v>` for a rectangular block. Move to extend the selection, press `o` to adjust its
other end, and use `c` to replace it. `gv` brings back the last selection.

### Edit a column

Start on the first `d` in these three lines.

```text
dev/api
dev/web
dev/scheduler
```

Press `<C-v>2j2l` to select three rows and three columns. Type `cprod<Esc>`. All three prefixes
disappear together. You see `prod` on the first line as you type, and the other lines update on
Escape. To append `.log` at each line's own end, start at the top left and use `<C-v>2j$A.log<Esc>`.
The `$` makes the selection follow uneven line endings. Use uppercase `I` to insert at the left
edge.

### Decide whether the shape will repeat

`Vj>.` indents two lines twice. Dot remembers the size of the selection. That's useful for rows, but
`viwU` on `dev` followed by `.` at the start of `scheduler` can leave `SCHeduler`. Start with `gUiw`
instead so Vim finds the whole word each time.

## Chapter 5: Command-Line Mode

Command-Line mode accepts searches, expressions, and Ex commands. An Ex command starts with `:` and
can address whole lines anywhere in the file. A range lets you apply one tested edit to dozens of
lines without counting repeats.

| Range or command | Meaning |
| --- | --- |
| `:.,$p` | Print from the current line through the last, inclusive. |
| `:%p` | Print the entire buffer, the text Vim holds in memory. |
| `:/BEGIN/+1,/END/-1p` | Print the lines inside two markers when starting above them. |
| `:'<,'>p` | Print the lines touched by the last Visual selection. Pressing `:` in Visual mode supplies the range. |
| `:2,4t$` | Copy lines 2 through 4 after the last line, preserving the yank register. |
| `:2,4m0` | Move lines 2 through 4 above line 1. |

### Apply a change to a range

In a list with `Tasks` on line 1 followed by `pack`, `ship`, and `track` on separate lines, press
`2GI- <Esc>` to prefix `pack`. Check `:3,$p`, then run `:3,$normal .`. Each remaining item gains a
dash and a space. Starting the range at 2 would double the first prefix. To append a comma to each
original task instead, supply the keys directly with `:2,$normal A,`.

### Reuse the command line

- `@:` repeats the last Ex command. `q:` opens editable command history, `q/` opens search history,
  and `<C-f>` takes a partly typed command into that window. Press Enter on a line to run it.
- Type a prefix and press Up for matching history. `<C-d>` lists possible completions and Tab cycles
  through them. `<C-r><C-w>` inserts the word under the cursor.
- `:!date` displays shell output. `:read !date` inserts it. `:write !wc -w` sends the buffer to a
  word counter. Keep the space before `!` since `:write!` forces a file write.
- A range turns `!` into a filter. With a header on line 1, `:2,$!sort` replaces only the data lines
  with the program's output. Check the range first and undo with `u` if needed.

## Chapter 6: Manage Multiple Files

A file lives on disk. A buffer holds the editable text in memory. A window shows a buffer, and a tab
page groups windows into a layout. Two windows can show different parts of one buffer, so a change
in either view appears in both.

Start with `vim api.rb api_test.rb` in a project that contains those files. Run
`:vsplit api_test.rb` to see the test beside the code. Cycle between windows with `<C-w>w`, split
the active view horizontally with `<C-w>s`, and equalize sizes with `<C-w>=`. Open
`:tabedit notes.txt` for a separate task. Press `gT` to recover the original layout and `gt` to go
forward.

### Choose which files to act on

- `:ls` lists buffers. Look for `%` (current), `#` (alternate), `h` (hidden), and `+` (modified).
  `<C-^>` toggles the current and alternate files. `:buffer test` works if that fragment identifies
  a single buffer. `:bdelete` removes a buffer from the list and leaves the disk file alone.
- `:args **/*.rb` builds an argument list of Ruby files recursively. Check it with `:args`. Walk it
  with `:next` and `:prev`. `:argdo` runs a command on that list, whereas `:bufdo` visits every
  listed buffer.
- If Vim stops with "No write since last change", save with `:write` or use `:set hidden` to keep
  modified buffers in memory while switching. Review hidden changes before quitting. `:wall` writes
  all modified buffers, including unrelated work. `:edit!` discards the current edits by reloading
  from disk.

## Chapter 7: Open Files and Save Them to Disk

Vim can open a file by path, search for its name, or let you browse to it. Opening a new path gives
you a buffer immediately. Only a successful write creates the file on disk.

- `:pwd` shows the working directory used by `:edit src/api.rb`. From there, `:edit %:h/user.rb`
  opens a sibling. Here `%` means the active filename and `:h` takes its parent directory.
- From the project root, `:set path+=src/**` lets `:find user.rb` search the tree under `src`. Press
  Tab before Enter to disambiguate duplicate names.
- With the bundled netrw plugin loaded, `:edit .` browses the working directory and `:Explore`
  browses the current file's directory. Press Enter to open an item in that window or `-` to go up.

### Recover a failed write

In a writable practice directory, run `:edit drafts/week1/log.txt` and type `iFirst entry<Esc>`. If
`:write` reports `E212` because the parents are missing, run `:!mkdir -p %:h` for this simple path,
then `:write` again. Press `<C-g>` to check the file's status.

`:write!` cannot grant filesystem permissions. For an authorized edit of a protected file in a Unix
terminal, Neil passes the buffer to `sudo tee` using `:write !sudo tee % > /dev/null`. This
overwrites the target externally. Check the path before running it and confirm the write succeeded
before reloading.

## Chapter 8: Navigate Inside Files with Motions

A motion moves the cursor or supplies one endpoint of an edit. A text object identifies both ends
from structure, so you can work from anywhere inside a word, a pair of quotes, or a tag. Pick a
target you can recognize without counting columns.

| Target | Keys |
| --- | --- |
| Nearby position | `h` left, `l` right, `j` down, `k` up. Use `0`, `^`, and `$` for line start, first nonblank, and end. |
| Wrapped screen row | `gj`, `gk`, `g0`, `g^`, and `g$` move by displayed rows within a long line. |
| Word boundary | `w` and `b` find starts, `e` and `ge` find ends. Uppercase `W`, `B`, `E`, and `gE` treat `src/api.rb` as one whitespace-delimited WORD. |
| Character on this line | `f,` lands on the next comma. `t,` stops just before it. `F` and `T` search backward. Repeat with `;` or reverse with `,`. |
| Text farther away | `/done<CR>` finds the next match. `d/done<CR>` deletes up to the match and keeps `done`. |

### Keep the surrounding syntax

Start anywhere inside `draft` in `send("draft", user)`. Type `ci"ready<Esc>` to get
`send("ready", user)`. The `i` in `i"` means inside. Using `a"` would include the quotes. The same
choice applies to parentheses (`i)` or `a)`) and tags (`it` or `at`). Preview with `vi)` if you're
unsure. When editing prose, `daw` takes adjoining space with the word, while `ciw` keeps the spacing
for its replacement.

Set a local mark with `ma`. Return with `'a` for the first nonblank on its line or press backtick
followed by `a` for the exact position. On a bracket, press `%` to reach its partner *before* you
replace either end. Once the pair is broken, the match can fail. The bundled matchit plugin extends
`%` to supported tags and keywords.

## Chapter 9: Navigate Between Files with Jumps

A jump is a move Vim records so you can retrace it. The jump list belongs to the window and crosses
file boundaries. The change list belongs to the buffer and remembers where you edited. Choose the
list according to what you want to return to.

| Goal | Inspect | Back and forward |
| --- | --- | --- |
| Retrace searches, `G` jumps, and file visits | `:jumps` | `<C-o>` and `<C-i>` |
| Visit edits without undoing them | `:changes` | `g;` and `g,` |

`gi` goes straight back into Insert mode where you last stopped typing. Ordinary steps such as `j`
and `w` stay out of the jump list. Be careful remapping Tab, which can also take away `<C-i>`.

### Follow an import and come back

Suppose `main.rb` contains `require 'billing'` and the file lives at `lib/billing.rb`. From the
project root, run `:set path+=lib` and `:set suffixesadd+=.rb`. Put the cursor on `billing`, press
`mB` to set a global mark, then `gf` to open the file. If lookup fails, check the directories in
`:set path?` and the extensions in `:set suffixesadd?`.

Press `<C-o>` to go back one jump. After a long detour, press backtick followed by `B` to return
directly to the saved position. Uppercase marks travel across files. Lowercase marks stay local.

## Chapter 10: Copy and Paste

A register is a place to store text. Vim calls copying a *yank* and pasting a *put*. Deleting cuts
text into a register. A delete can therefore replace the text you planned to paste. The fix is to
choose the register that still holds what you need.

### Reuse a name after a deletion

On `invoice = load(tmp)`, start on `invoice` and type `yiw`. This yanks the word into both the
default (unnamed) register and register zero. Move to `tmp` with `ft` and type `ciw<C-r>0<Esc>`. The
change puts `tmp` into the unnamed register, but zero still contains `invoice`. You get
`invoice = load(invoice)`, and `.` can repeat the replacement on a different word.

| Keys | Use |
| --- | --- |
| `:registers` | Inspect what each register contains. |
| `"ayiw`, `"Ayy`, `"ap` | Save a word to `a`, append a line to it, put from it. |
| `"_diw` | Delete into the black hole register, preserving previous copies. |
| `viwp` | Replace the selected word. The displaced word becomes the next default put. |
| `"+yy`, `"+p` | Copy to and put from the system clipboard if Vim supports it. |

`p` puts after a character or below a whole line. `P` puts before or above. That explains why `xp`
swaps adjacent characters, `ddp` swaps adjacent lines, and `yyp` duplicates a line. `gp` and `gP`
leave the cursor after the pasted text.

If a terminal paste causes each successive line to indent farther, undo it. Use `"+p` or enable
`:set paste`, paste in Insert mode, then leave Insert mode and restore `:set nopaste`.

## Chapter 11: Macros

A macro records keystrokes in a register. It replays several motions and changes as a unit, even
when dot remembers only the final change. For reliable playback, start from a known position, find a
recognizable target, and let the search fail before you change anything unexpected.

### Make a macro tolerate missing fields

Start anywhere on line 1 of this buffer.

```text
id: red
comment
owner: green
```

1. Type `qa` to record into register `a`. Press `0f:` to find the first colon from the line start,
   `r=` to replace it, then `wgUiw` to uppercase the next word. Press `q` to stop.
2. Line 1 already reads `id= RED`. Inspect the keys with `:reg a`. Run `:2,$normal @a` to play the
   macro independently on the remaining lines.
3. The search fails on `comment`, so that line stays intact. The final line becomes `owner= GREEN`.
   This works because the colon check comes before the first edit. A later failure would leave
   earlier edits in place.

### Choose when to stop

- Use `@a` once or `@@` to repeat the last macro. For serial playback, include a final `j` in the
  recording and use a count like `10@a`. A failed motion stops the remaining repetitions. This is
  useful when you want to inspect the first exception.
- For independent runs, leave out `j` and let `:normal` visit each line. Neil calls this parallel
  playback. Vim still runs one line at a time. Across files, check `:args`, enable `:set hidden`,
  undo the trial edits, then run `:argdo normal @a`. Review the files before writing them.
- To number items, initialize `:let i=1`, then type `qaI<C-r>=i<CR>. <Esc>:let i += 1<CR>q` on the
  first line. Run `:2,$normal @a` on the rest. Each playback inserts the current number and advances
  it for the next line.

`qAjq` appends a downward step to register `a`. For a change in the middle, use `:put a` on a
scratch line, edit the keys, then type `0"ay$`. That copies the macro back without an extra newline.

## Chapter 12: Matching Patterns and Literals

A pattern describes the text Vim must find. The match is the portion Vim highlights and can replace.
Separating the two lets you require context while changing only the part inside it. Search,
substitution, and `:global` share this pattern language.

- `/\Vv1.2<CR>` treats the dot literally. Without `\V`, a dot also matches the `x` in `v1x2`. Even
  in literal mode, escape backslashes and the delimiter (`/` forward, `?` backward).
- `\v` enables "very magic" syntax. Parentheses group and capture text, `+` means one or more, and
  `<` and `>` mark word boundaries. In the default syntax the boundaries are `\<` and `\>`.
- `/\v<(\w+)\_s+\1><CR>` finds repeated words such as `is is`. `\1` requires the same text as the
  first capture. `\_s+` accepts whitespace including a line break. Use `%()` in very magic mode to
  group without spending a capture number.
- `:set ignorecase smartcase` ignores case until the pattern contains an uppercase letter. Override
  one pattern with `\c` to ignore case or `\C` to require it.

On `size=12px width=12px size=8em`, enable `:set hlsearch` and run `/size=\zs\d\+\zepx<CR>`. Only
the first `12` lights up. `\zs` starts the match after `size=`, and `\ze` ends it before `px`. Run
`:%s//16/g` to get `size=16px width=12px size=8em`. A search for digits alone would also change
unrelated values.

## Chapter 13: Search

A search is a motion you can refine. Its pattern determines which text qualifies, and an *offset*
determines where the cursor lands. Put the cursor where the next change should begin so that `n.`
works across different words.

1. Start on the first letter of `Use config and configs`. Run `:set incsearch hlsearch`. Incremental
   search previews the first match as you type, and highlighting shows the others. Escape cancels a
   preview.
2. Search with `/config/e<CR>`. The `e` offset lands on the final `g`. Run `:%s///gn` to count two
   matches without editing the text. Keep all three slashes so `n` is a flag. The count can move the
   cursor. Press `0//e<CR>` to land on the first `g` again.
3. Type `auration<Esc>`, then `n.` to produce `Use configuration and configurations`. Moving to the
   end of the second *word* would have put the suffix after the plural `s`. Stop before the search
   wraps back to the first match.

`n` preserves direction and offset. `N` reverses direction. `//e<CR>` reuses the pattern with an end
offset, and `//<CR>` goes to a match start again. From the start of a multi-character match,
`gU//e<CR>` uppercases through its end. `:nohlsearch` clears the highlighting until the next search.

Refine a pattern with `/<Up>` for live feedback or `q/` for full Normal mode editing. Test quoted
text against two strings on one line and a word containing an apostrophe. A greedy pattern can span
both strings, while an overly strict one can stop at the apostrophe. Neil's optional Visual-mode
mapping yanks a selection, escapes special characters and line breaks, and searches for it
literally. In the book's setup, plain `*` searches for the word under the cursor.

## Chapter 14: Substitution

Substitution applies a replacement to a pattern within a range. The range chooses the lines and the
flags choose the matches on each line. Test the search first, especially when the replacement
depends on parts of the original text.

| Command | Scope with standard settings |
| --- | --- |
| `:s/old/new/` | First occurrence on this line |
| `:s/old/new/g` | All occurrences on this line |
| `:%s/old/new/g` | All occurrences on every line |
| `:%s//new/gc` | Reuse the last search and confirm each change. Use `y` to replace, `n` to skip, `a` for all remaining, or `q` to stop. |

An empty search field reuses the current pattern. An empty replacement deletes matches. For a
command you can recall later without depending on the current pattern, insert it with `<C-r>/`.
Immediately after a substitution, `g&` extends it to the whole file. Use `:'<,'>&&` to repeat with
the same flags on selected lines. Plain `&` drops the flags.

### Reorder or calculate the replacement

For lines like `Ada,London` and `Grace,New York`, try `/\v^([^,]+),([^,]+)$<CR>` and check the
highlights. Each group captures a nonempty field. Run `:%s//\2: \1/` to produce `London: Ada` and
`New York: Grace`. This simple pattern cannot parse quoted commas.

- `&` in the replacement stands for the complete match. `\r` starts a new line. `\=@0` evaluates the
  yank register as data, which keeps an ampersand in copied text literal.
- `:%s/retry=\zs\d\+/\=submatch(0)+1/g` changes `retry=3` to `retry=4`. The expression sees just the
  digits.

To swap two words, match both in one pass. Two successive substitutions would also change the first
one's output. This command turns `left right left` into `right left right`. The dictionary looks up
each matched word and returns its opposite. The `\C` keeps the lookup case-sensitive.

```vim
:%s/\v\C<(left|right)>/\={'left':'right','right':'left'}[submatch(0)]/g
```

### Limit a project-wide change

From a project root, use `:args docs/**/*.txt`, verify `:args`, then run `:set hidden` and
`:argdo %s/\<colour\>/color/ge`. The `e` flag suppresses absent-pattern errors in files with no
matches. Review with `:first` and `:next` before `:argdo update` writes modified files in the list.
For a large tree, Neil's custom `:Qargs` command builds the list from distinct filenames returned by
`:vimgrep`.

## Chapter 15: Global Commands

`:global` selects lines by pattern, then runs an Ex command once on each selected line. Vim marks
all the qualifying lines before doing the work. That explains why `:g/TODO/t$` copies each matching
line to the end once, even though the copies also contain `TODO`.

By default `:g` scans the entire buffer. Preview matching lines with `:g/DEBUG/p`. Use `:g/DEBUG/d`
to delete those lines or `:v/DEBUG/d` to keep only them. A leading range such as `:5,20g/DEBUG/d`
limits the scan.

### Collect a list without changing the source

With two lines containing `TODO` and an ordinary line between them, choose an expendable register,
say `a`. Run `:call setreg('a', [])` to clear it. The book's shorter `qaq` can leave a leading blank
line in some builds. Run `:g/TODO/yank A`, then `:reg a`. Both matching lines appear in order.
Lowercase `a` would overwrite the register each time, leaving only the last line. Run `:new` and
`:0put a` to insert the list in a fresh window. If Vim leaves a blank line at the bottom, press
`Gdd` to remove it.

The inner command can take its own range. For nonempty, flat blocks with one sortable entry per
line, `:g/{/ .+1,/}/-1 sort` starts below each opening brace and stops above the next closing brace.
Check one block first. Nested braces or entries whose order matters make this a poor fit.

## Chapter 16: Index and Navigate Source Code with ctags

ctags scans source code and builds a plain-text index of definitions. A tag associates a name with a
file and an address, often a search pattern. That pattern can still find a function after someone
adds lines above it. Renaming the function can invalidate the entry.

With ctags installed, save these two files in a scratch directory.

```c
/* parse.c */
int parse_order(void) {
    return 42;
}
```

```c
/* call.c */
extern int parse_order(void);
int main(void) { return parse_order(); }
```

Start `vim call.c` in that directory and run `:!ctags *.c` to generate `tags`. Put the cursor on the
call to `parse_order` in `main`. Press `<C-]>` to jump to the definition in `parse.c` and `<C-t>` to
return via the tag stack. You can also use `:tag parse_order` from elsewhere.

For an entire tree, Neil uses `:!ctags -R` with Exuberant Ctags. The BSD version bundled with macOS
lacks that recursive flag.

- If several classes define that name, `g<C-]>` offers a choice. `:tselect` reopens the choices,
  while `:tnext` and `:tprev` cycle through matches.
- If Vim misses a definition, check `:set tags?` and rebuild the index. The book's defaults look in
  the current file's directory and the working directory.
- Rebuilding on every save can slow large projects. Repository hooks after commits, merges, and
  checkouts catch many changes at lower cost. Keep generated indexes out of version control.

## Chapter 17: Compile Code and Navigate Errors with the Quickfix List

The quickfix list turns tool output into locations you can visit. Each entry has a message,
filename, line, and sometimes a column. `:make` runs a program and parses its output, so you can use
the same navigation for a compiler, linter, or test runner.

### Follow a diagnostic

With GCC or Clang available as `cc`, save the following intentionally broken line in `trial.c`.

```c
int main(void) { return missing; }
```

Run `:setlocal makeprg=cc\ -fsyntax-only\ %` and `:make`. Vim should take you to the undeclared
name. Use `:make!` to collect results without jumping. Replace `missing` with `0`, write the file,
and run `:make` again. The error should disappear. The tool reads the saved file, so an unsaved fix
can produce the same error again.

- `:copen` displays the list. Press Enter on a row to visit it, `:cnext` or `:cprev` to step, and
  `:cnfile` to skip to the next file. `:cclose` hides the window.
- `:colder` and `:cnewer` recall earlier and later result sets. They do not rerun the command. For
  separate results in each window, use `:lmake`, `:lopen`, and `:lnext` with the window's location
  list.
- If messages appear but jumps fail, inspect `errorformat`. A format such as `%f:%l:%c:%m` describes
  filename, line, column, and message. A `:compiler` plugin can set both the program and the parser
  for you.

## Chapter 18: Search Project-Wide with grep, vimgrep, and Others

A project search fills the quickfix list with matching locations. `:grep` delegates to an external
program, which is often faster on large trees. `:vimgrep` uses Vim's pattern syntax, so a search you
tested inside a file works across the project.

From the project root, suppose `src/a.rb` contains `load(id, id)` and `src/b.rb` contains `user_id`.
Try `/\<id\><CR>` in the first file, then run the following command.

```vim
:vimgrep /\<id\>/gj src/**/*.rb
```

Open `:copen`. Expect two entries for the first line and none for `user_id`. The `g` flag records
every occurrence on a line. The `j` flag keeps the cursor in place until you choose a result. Use
`##` in place of the file glob to search the argument list. Insert a tested pattern with `<C-r>/` to
avoid retyping it.

For a simple case-insensitive lookup in the current directory, try `:grep -i invoice *.rb`. If
results print but Vim cannot navigate them, compare `grepprg` (the external command) with
`grepformat` (how to parse its output). Check the tool's pattern syntax if a Vim expression
unexpectedly finds nothing.

## Chapter 19: Dial X for Autocompletion

Insert mode completion builds a list of candidates from a prefix. Choosing a specific source can
shorten a long menu of suggestions. Generic `<C-n>` and `<C-p>` can draw on several buffers,
included files, and tags. Prefix a second key combination with `<C-x>` to narrow the source.

| Keys | Source |
| --- | --- |
| `<C-x><C-n>` | Words in this buffer |
| `<C-x><C-i>` or `<C-x><C-]>` | Included files or the tags index |
| `<C-x><C-k>` | A word list from `dictionary` or the active spelling dictionary |
| `<C-x><C-l>` | Whole lines matching the prefix, ignoring leading indentation |
| `<C-x><C-f>` | Filenames relative to the working directory. Check `:pwd` if the path looks wrong. |
| `<C-x><C-o>` | Context from a filetype plugin, such as valid CSS values for the current property |

Try this in a buffer containing a single line, `request_timeout = 30`. Type `orequ<C-x><C-l>`. The
new line should fill in as `request_timeout = 30`. Word completion would supply only the identifier.
Whole-line completion saves a trip back to the source line.

Use `<C-n>` and `<C-p>` to cycle, `<C-y>` to accept, and `<C-e>` to recover the original prefix.
With the book's menu settings, `<C-n><C-p>` brings up suggestions and returns to your prefix so you
can type more to filter them. If `ignorecase` suggests unwanted capitalization, try
`:set infercase`.

## Chapter 20: Find and Fix Typos with Vim’s Spell Checker

Vim checks words against a spelling dictionary and can suggest corrections. Choose a language for
the buffer before reviewing the flags. A regional spelling that looks wrong in one document may be
right in another.

In a plain-text buffer with the English spell files available, enter the deliberate typo in
`The adress is correct.` Run `:setlocal spell spelllang=en_us`. From the start of the line, press
`]s` to reach `adress`, then `z=`. Choose the number for `address` and press Enter. `1z=` accepts
the first proposal directly, so use it only when you know what it will be. `[s` goes back to the
previous error.

In Insert mode, `<C-x>s` looks back for a misspelling and opens the correction menu. Neil often
leaves checking off while drafting and enables it for a final pass.

Use `en_gb` for British spelling or `en` to accept multiple English variants. `zg` saves a valid
word, `zw` flags a word as wrong, and `zug` reverses a mistaken entry. Keep technical vocabulary in
a separate project word list. When `spellfile` lists a personal file first and a project file
second, `2zg` adds the term to the project file.

## Chapter 21: Now What?

Neil recommends practicing one recurring task until the commands come to mind while you think about
the text. Learn the built-in behavior first, then keep only customizations you understand and can
explain.

Try adding commas to three lines of different lengths. On the first line, type `A,<Esc>` once.
Follow it with `j.` twice. Undo the three changes with `3u` and try `:1,3normal A,`. Both give the
same result. Now imagine the middle line should stay untouched. The first approach lets you skip it,
while a range pays off when every line qualifies.

## Appendix 1: Customize Vim to Suit Your Preferences

An option controls Vim's behavior. Test it in the current session, check whether it belongs to a
window, a buffer, or the whole editor, and save useful settings in your vimrc, the startup file Vim
reads on launch.

- `:set ignorecase?` inspects a setting. `:set ignorecase` enables it, `:set noignorecase` disables
  it, `:set ignorecase!` toggles it, and `:set ignorecase&` restores its default.
- `:setlocal number` changes line numbering in this window. `:setlocal tabstop=4` changes tab
  display in this buffer. `:windo` and `:bufdo` extend local commands to the current tab's windows
  or to listed buffers.
- Use `:edit $MYVIMRC` for an existing startup file, or `~/.vimrc` on Unix if starting from scratch.
  Omit the leading colon in the file. After saving, use `:source $MYVIMRC` or `:source %` while
  editing it.

### Keep indentation rules local

To use two spaces in Ruby files, enable `filetype plugin on` in your vimrc. Put this line in
`~/.vim/after/ftplugin/ruby.vim` so it runs after the bundled Ruby settings.

```vim
setlocal tabstop=2 softtabstop=2 shiftwidth=2 expandtab
```

Open a fresh `.rb` file and check `:setlocal shiftwidth?`. Expect `shiftwidth=2`. Pressing `>>` on
an unindented line should add two spaces. If nothing changes, check `:set filetype?` for `ruby` and
make sure filetype plugins are enabled. For a single setting you can also use a `FileType`
autocommand in your vimrc.
