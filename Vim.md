### Tips
* [VIM Quick Reference Card](http://tnerual.eriogerg.free.fr/vimqrc.html)
* [Vimdoc](http://vimdoc.sourceforge.net/)
* [Vim Tips wiki](http://vim.wikia.com/wiki/Main_Page)
* [Vim Notes](http://www.swaroopch.com/notes/Vim)
* [Best of Vim Tips](http://rayninfo.co.uk/vimtips.html)
* [Quick Reference](http://docstore.mik.ua/orelly/unix/vi/appa_01.htm)
* [Vim Cookbook](http://www.oualline.com/vim-cook.html)
* [Graphical vi-vim Cheat Sheet and Tutorial](http://www.viemu.com/a_vi_vim_graphical_cheat_sheet_tutorial.html)
* [Linux Productivity Magazine - VI and Vim](http://www.troubleshooters.com/lpm/200212/200212.htm)

### Search
* `*` Search forward for the keyword under the cursor
* `#` Same as "*", but search backward

* `/{pattern}[/]<CR>` Search forward
* `?{pattern}[?]<CR>` Search backward

### Multiline match
    :%s/\_. -> /, /gc
    /<\(\w\+\)>\_s*<\/\1> 

### Move
`[{` Move to the start of the current block

### Open
[Open file under cursor](http://vim.wikia.com/wiki/Open_file_under_cursor)
* `gf` Edit the file whose name is under or after the cursor
* `C-w f` Edit the file whose name is under or after the cursor in a new window
* `C-w gf` Edit the file whose name is under or after the cursor in a new tab

[File completion](http://vim.wikia.com/wiki/Line/word/file/whatever_completion)
* `<C-X><C-F>` filenames completion

### Tab vs Space
* `tabstop` (ts) (8)
* `expandtab` (et) (`noexpandtab`)
* `shiftwidth` (sw) (8)
* `softtabstop` (sts) (0) (useful only when shiftwidth <> tabstop)

```vim
"no tab
set et sw=2 sts=2 (set expandtab shiftwidth=2 softtabstop=2)
set et sw=2 sts=2 ts=7

"tab
set noet sw=2 sts=0 ts=2
set noet sw=7 sts=0 ts=7
```
### Swith between Tab or Space
```vim
map \M <Esc>:set noet sw=8 sts=0 ts=8<CR>
map \m <Esc>:set et sw=2 sts=2<CR>
```
### Modeline
```vim
<!-- vim: set encoding=utf-8: -->
# vim: set expandtab softtabstop=2 shiftwidth=2:
```
### Global command
    :[range]g[lobal]/{pattern}/[cmd]<CR> where {pattern} matches
    :[range]g[lobal]!/{pattern}/[cmd]<CR> where {pattern} does NOT match

### Alter
* `C-X` Decrement a number
* `C-A` Increment a number

[Switching case of characters](http://vim.wikia.com/wiki/Switching_case_of_characters)
* `gum` Lowercase text operated on by motion m
* `gUm` Uppercase text operated on by motion m
* `g~m` Switch case

### Append line numbers
    %s/^/\=strpart(eval(line('.')-1)." ",0,&ts)

### Format current XML buffer
    :%!xmllint --format -
### Reformat code
`gg=G` or `G=gg`
### Customize vimdiff
    :set diffopt=filler,iwhite
### Transform diff/patch
    :%g/^\d\+/d^M:%g/^---/d^M:%s/^> /+;/^M:%s/^< /-;/^M:w
### Customize Perl
    :compiler perl
    :set makeprg=/path/to/perl\ -c\ -W\ %
    autocmd BufRead *.pl,*.pm compiler perl | set makeprg=/path/to/perl\ -c\ -W\ %
### Tags
    ctags -R -V --exclude='.svn'
    :set tags+=$MY_REP/tags,$OTHER_REP/tags

### Windows keys
`C-Q` = `C-V` [doc](http://vimdoc.sourceforge.net/htmldoc/gui_w32.html)