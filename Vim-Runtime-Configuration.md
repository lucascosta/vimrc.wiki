#### Cursor movement
Command | Description
--- | ---
`h`| move left
`j`| move down
`k`| move up
`l`| move right
`w`| jump by start of words (punctuation considered words)
`W`| jump by words (spaces separate words)
`e`| jump to end of words (punctuation considered words)
`E`| jump to end of words (no punctuation)
`b`| jump backward by words (punctuation considered words)
`B`| jump backward by words (no punctuation)
`0`| (zero) start of line
`^`| first non-blank character of line
`$`| end of line
`G`| Go To command (prefix with number - 5G goes to line 5)

**Note:** Prefix a cursor movement command with a number to repeat it. For example, 4j moves down 4 lines.

#### Insert Mode - Inserting/Appending text
Command | Description
--- | ---
`i` | start insert mode at cursor
`I` | insert at the beginning of the line
`a` | append after the cursor
`A` | append at the end of the line
`o` | open (append) blank line below current line (no need to press return)
`O` | open blank line above current line
`ea` | append at end of word
`Esc` | exit insert mode

#### Editing
Command | Description
--- | ---
`r` | replace a single character (does not use insert mode)
`J` | join line below to the current one
`cc` | change (replace) an entire line
`cw` | change (replace) to the end of word
`c$` | change (replace) to the end of line
`s` | delete character at cursor and subsitute text
`S` | delete line at cursor and substitute text (same as cc)
`xp` | transpose two letters (delete and paste, technically)
`u` | undo
`Ctrl + Shift + r` | redo
`.` | repeat last command

#### Marking text (visual mode)
Command | Description
--- | ---
`v` | start visual mode, mark lines, then do command (such as y-yank)
`V` | start Linewise visual mode
`o` | move to other end of marked area
`Ctrl+v` | start visual block mode
`O` | move to Other corner of block
`aw` | mark a word
`ab` | a () block (with braces)
`aB` | a {} block (with brackets)
`ib` | inner () block
`iB` | inner {} block
`Esc` | exit visual mode

#### Visual commands
Command | Description
--- | ---
`>` | shift right
`<` | shift left
`y` | yank (copy) marked text
`d` | delete marked text
`~` | switch case

#### Cut and Paste
Command | Description
--- | ---
`yy` | yank (copy) a line
`2yy` | yank 2 lines
`yw` | yank word
`y$` | yank to end of line
`p` | put (paste) the clipboard after cursor
`P` | put (paste) before cursor
`dd` | delete (cut) a line
`dw` | delete (cut) the current word
`x` | delete (cut) current character

#### Exiting
Command | Description
--- | ---
`:w` | write (save) the file, but don't exit
`:wq` | write (save) and quit
`:q` | quit (fails if anything has changed)
`:q!` | quit and throw away changes

#### Search/Replace
Command | Description
--- | ---
`/pattern` | search for pattern
`?pattern` | search backward for pattern
`n` | repeat search in same direction
`N` | repeat search in opposite direction
`:%s/old/new/g` | replace all old with new throughout file
`:%s/old/new/gc` | replace all old with new throughout file with confirmations
`:noh` | turn off search highlighting until the next search
`:set hlsearch!` | toggle search highlighting
`:set nohlsearch` | turn off search highlighting completely

#### Working with multiple files
Command | Description
--- | ---
`:e filename` | Edit a file in a new buffer
`:bnext (or :bn)` | go to next buffer
`:bprev (of :bp)` | go to previous buffer
`:bd` | delete a buffer (close a file)
`:sp filename` | Open a file in a new buffer and split window
`ctrl+ws` | Split windows
`ctrl+ww` | switch between windows
`ctrl+wq` | Quit a window
`ctrl+wv` | Split windows vertically

#### .vimrc
Command | Description
--- | ---
`:so $MYVIMRC` | reload .vimrc
`:so %` | reload .vimrc when editing

## Vim Boostrap

#### File Navigation
Command | Description
--- | ---
`:cd <path>` | Open path */path*
`,.` | Set path working directory
`F2`  | Open tree navigate in actual opened file
`F3`  | Open/Close tree navigate files
`,e` | Find and open files
`,f` | Search in the project

#### Views
Command | Description
--- | ---
`Control+ w + arrows` | Navigate via split panels
`Control + ww` | Alternative navigate vim split panels
`,w or ,x` | Next buffer navigate
`,q or ,z` | previous buffer navigate
`SHIFT+t` | Create a tab
`TAB` | next tab navigate
`SHIFT+TAB` | previous tab navigate
`,b` | Find file on buffer (open file)
`,c` | Close active buffer (clone file)
`,v` | Split vertical
`,h` | Split horizontal

#### Text
Command | Description
--- | ---
`>` | indent to right
`<` | indent to left
`gc` | Comment or uncomment lines that {motion} moves over
`YY` | Copy to clipboard
`P` | Paste
`<Control+y>,` | Activate Emmet plugin

#### Git
Command | Description
--- | ---
`,ga` | Execute *git add* on current file
`,gc` | git commit (splits window to write commit message)
`,gsh` | git push
`,gll` | git pull
`,gs` | git status
`,gb` | git blame
`,gd` | git diff
`,gr` | git remove
`,o` | Open github file/line (website), if used git in **github**

#### Other
Command | Description
--- | ---
`F4` | List all class and method, support for python, go, lua, ruby and php
`,sh` | Open shell.vim terminal inside Vim or NeoVim built-in terminal
`,so` | Open Session
`,ss` | Save Session
`,sd` | Delete Session
`,sc` | Close Session

#### Python

Command | Description
--- | ---
`SHIFT+k` | Open documentation
`Control+Space` | Autocomplete
`,d` | Go to the Class/Method definition
`,r` | Rename object definition
`,n` | Show where command is usage


## More References
[http://www.fprintf.net/vimCheatSheet.html](http://www.fprintf.net/vimCheatSheet.html)