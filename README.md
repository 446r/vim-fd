# vim-fd

Use fd in Vim.

## Installation インストール

Clone

```
cd ~/.config/vim/pack/xxx/start/
git clone https://github.com/446r/vim-fd.git
```

vimrc

```
autocmd VimEnter * call vim_fd#Setup()
```

Customize.

```
autocmd VimEnter * call vim_fd#Setup({'command': 'Fd', 'options': ['-H', '-I']})
```

```
autocmd VimEnter * call vim_fd#Setup({'command': 'Fd', 'options': ['-t f', '-I']})
```

## Usage 使い方

```
:Fd keyword
```

```
:Fd keyword target_dir
```

```
:Fd -e extension
```

```
:Fd -t d keyword
```

```
:Fd --help
```

