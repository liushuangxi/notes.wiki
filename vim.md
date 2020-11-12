## 插件管理器
* [Vundle](https://github.com/VundleVim/Vundle.vim)
* [Vim-Plug](https://github.com/junegunn/vim-plug)

## 插件
* [Ctags](http://ctags.sourceforge.net/)
* [LeaderF](https://github.com/Yggdroot/LeaderF)
<pre>
let g:Lf_ShowDevIcons=0
let g:Lf_WindowPosition = 'popup'
let g:Lf_PreviewInPopup = 1
let g:Lf_StlSeparator = { 'left': "\ue0b0", 'right': "\ue0b2", 'font': "DejaVu Sans Mono for Powerline" }
let g:Lf_PreviewResult = {'Function': 0, 'BufTag': 0 }

let g:Lf_UseCache = 0
let g:Lf_UseMemoryCache = 0

map lf :Leaderf file <cr>
map lt :Leaderf tag<cr>
map lb :Leaderf buffer<cr>
</pre>
* [TagBar](http://www.vim.org/scripts/script.php?script_id=3465)
<pre>
let g:tagbar_ctags_bin='/usr/local/bin/ctags'
let g:tagbar_width=30
map tb :TagbarToggle <cr>
autocmd BufReadPost *.php,*.c,*.cc,*.h call tagbar#autoopen()
</pre>
* [ag](https://github.com/rking/ag.vim)
* [ack.vim](https://github.com/mileszs/ack.vim)
* [neocomplete](https://github.com/Shougo/neocomplete.vim)
* [vim-fugitive](https://github.com/tpope/vim-fugitive)
* [use_vim_as_ide](https://www.bookstack.cn/books/use_vim_as_ide)

## 使用技巧
* [链接](https://github.com/liushuangxi/notes/blob/master/Vim%E5%AE%9E%E7%94%A8%E6%8A%80%E5%B7%A7.pdf)
* [Go-Ide](https://github.com/BroQiang/vim-go-ide)

## \.Vimrc
<pre>
set tabstop=4
set expandtab
set ignorecase
</pre>