### Search
* `*` Search forward for the keyword under the cursor
* `#` Same as "*", but search backward

* `/{pattern}[/]<CR>` Search forward
* `?{pattern}[?]<CR>` Search backward

### Move
`[{` Move to the start of the current block

### Open
* `gf` Edit the file whose name is under or after the cursor
* `C-w gf` Edit the file whose name is under or after the cursor in a new tab

### Alter
    :[range]g[lobal]/{pattern}/[cmd]<CR> where {pattern} matches
    :[range]g[lobal]!/{pattern}/[cmd]<CR> where {pattern} does NOT match

* `C-X` Decrement a number
* `C-A` Increment a number

* `gum` Lowercase text operated on by motion m
* `gUm` Uppercase text operated on by motion m

### Number lines
    %s/^/\=strpart(eval(line('.')-1)." ",0,&ts)

### Format current XML buffer
    :%!xmllint --format -