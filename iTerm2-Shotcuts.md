### Command line

command | description
--- | ---
`control + a` | go to the start of the command line
`control + e` | go to the end of the command line
`control + q` | delete current line
`control + k` | cut from cursor to the end of the command line to memory
`control + u` | cut current line to memory
`control + w` | cut last word to memory
`control + y` | paste from memory
`control + arrows` | jump words
`control + r` | search the history backwards

### Bash bang (!) substitutions

command | description
--- | ---
`!!` | last command line
`!blah` | most recent command that starts with 'blah'
`!$` | the last word of the previous command
`!$` | previous command except the first word

### Clear screen

command | description
--- | ---
`cmd + k` | clear buffer cmd + k
`control + l` | clear lines (Bash command) 

### Tabs

command | description
--- | ---
`cmd + t` | open new tab
`cmd + shift + ]` | next tab
`cmd + shift + [` | previous tab

### Pane navigation

command | description
--- | ---
`cmd + d` | split pane vertically
`cmd + shift + d` | split horizontally
`cmd + w` | close pane
`cmd + ]` | next pane
`cmd + [` | previous pane
`cmd + alt + i` | input to all panes in current tab


### Zooming / Font Resize

command | description
--- | ---
`cmd + alt + =` | toggle maximize window
`cmd + enter` | toggle full screen
`cmd + +` | make font larger
`cmd + -` | make font smaller

### Other commands

command | description
--- | ---
`source ~/.zshrc` | reload .zshrc
`exec zsh` | restart zsh
`cmd + ,` | settings
`ll`| ls -l