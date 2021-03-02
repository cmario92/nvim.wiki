# Keyboard Bindings

## Navigation
`$` - Move cursor to the **end** of current line

`0` - Move cursor to the **beginning** of current line

`^` - Moves to the **first** non-whitespace character of the line

----

## Editing
`I` - move cursor to the beginning of current line and switch Vim in insert mode

`a` - move cursor **next by one position** and switch Vim in insert mode

`A` - move cursor to the end of line and switch Vim in insert mode

`o` - insert blank line **below** current line and switch Vim in insert mode

`O` - insert blank line **above** current line and switch Vim in insert mode

`R` - replace mode

----

## Code Jumps
The lowercase variant considers a “word” to be what we intuitively see as one using delimiters like -, / or . to separate one word from another. The uppercase variant considers anything a word that is delimited by whitespace

`w/W` - Move cursor to the **beginning** of the next word

`e/E` - Move cursor to the **end** of the current word

`b/B` - Move cursor to the **beginning** of the previous word

`f` -  Moves the next occurrence of a specific character which lets you make big jumps within a line

`t` -  Moves to right before a character(deleting everything to a character)

Uppercase variants `F` and `T` do the same thing but backwards

`:jumps` - view jump list

`Ctrl + o`  - Jump back to the previous position

`Ctrl + i` - Jump to the next position

`:changes` - all the points in the current buffer where you have recently changed something.

`g;` - to jump to last edit

----

## Cut / Paste
`x` - Delete character from cursor position

`X` - Delete **previous** character from cursor position

`y` - **Copy single character** from cursor position

`yy` - **Copy entire line""

`p` - Paste character **after** cursor position

`P` - Paste character **before** cursor position

`dw` - Delete **word from cursor position**

`D` - Delete **entire line from cursor position**

`dd` - Delete **entire line**

---- 

## Search 

`*` - Search **next occurrence** of current word

`#` - Search **previous occurrence** of current word

`/<expression>` - Search expression in **forward** direction

`//` - Repeat **previous** forward search

`n` - Find **next** occurrence. This is same and find next

`N` - Find **previous** occurrence

## Panels
Alt+arrow Navigation
Alt+left arrow will go one window left, etc.

```
nmap <silent> <A-Up> :wincmd k<CR>
nmap <silent> <A-Down> :wincmd j<CR>
nmap <silent> <A-Left> :wincmd h<CR>
nmap <silent> <A-Right> :wincmd l<CR>
```

----

## Folding
`zc` - **Fold code**, go to any method and execute following command

`zo` - **Open fold** use following command

`zM` - **Close all** folds

`zR` - **Unfold all** fold