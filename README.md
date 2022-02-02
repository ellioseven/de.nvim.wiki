Vim based development environment - used as a daily driver for TypeScript & Rust development.

## Dependencies

- [docker](https://docs.docker.com/)
- [docker-compose](https://docs.docker.com/compose/)

## Bundled

- [neovim](https://neovim.io/)
- [node](https://nodejs.org/en/)
- [typescript](https://www.typescriptlang.org/)
- [rust](https://www.rust-lang.org/)
- [rg](https://github.com/BurntSushi/ripgrep)

**nvim**

- [packer.nvim](https://github.com/wbthomason/packer.nvim)
- [tokyonight.nvim](https://github.com/folke/tokyonight.nvim)
- [coc.nvim](https://github.com/neoclide/coc.nvim)
- [telescope.nvim](https://github.com/nvim-telescope/telescope.nvim)
- [telescope-coc.nvim](https://github.com/fannheyward/telescope-coc.nvim)
- [telescope-fzf.nvim](https://github.com/nvim-telescope/telescope-fzf-native.nvim)
- [lualine.vim](https://github.com/nvim-lualine/lualine.nvim)
- [tree.nvim](https://github.com/kyazdani42/nvim-tree.lua)
- [lightspeed.nvim](https://github.com/ggandor/lightspeed.nvim)
- [gitsigns.nvim](https://github.com/lewis6991/gitsigns.nvim)
- [which-key.nvim](https://github.com/folke/which-key.nvim)
- [indent-blankline.nvim](https://github.com/lukas-reineke/indent-blankline.nvim)
- [zen-mode.nvim](https://github.com/folke/zen-mode.nvim)
- [diffview.nvim](https://github.com/sindrets/diffview.nvim#configuration)
- [autopairs.nvim](https://github.com/windwp/nvim-autopairs)

## Cheat Sheet

**General:**

- [movement](https://github.com/ibhagwan/vim-cheatsheet#navigation)
- [editing](https://github.com/ibhagwan/vim-cheatsheet#editing)
- [folding](https://github.com/ibhagwan/vim-cheatsheet#folding)

**Modes:**

- [insert](https://github.com/ibhagwan/vim-cheatsheet#insert-mode)
- [visual](https://github.com/ibhagwan/vim-cheatsheet#visual-mode)
- `[c] <c-b>` go to front
- `[c] <c-e>` go to back
- `[c] <c-w>` delete word under cursor
- `[c] <c-u>` delete from cursor to front

**IntelliSense:**

- `<leader>di` diagnostics
- `<leader>dn` diagnostics next
- `<leader>dp` diagnostics previous
- `<leader>re` references
- `<leader>gd` go to definition
- `<leader>de` definitions
- `<leader>gt` go to type definition
- `<leader>gi` go to implementation
- `<leader>im` implementations
- `<leader>rn` rename
- `<leader>ca` code action on selected
- `<leader>do` show documentation
- `<leader>ou` show outline
- `<leader>fo` fold
- `<leader>sy` symbols
- `<leader>cl` codelens action

**Jump:**

- `<leader>s` lightspeed forward
- `<leader>S` lightspeed backward

**Search:**

- `<leader>ff` find files
- `<leader>fsf` search in files
- `<leader>fsb` search in buffer
- `<leader>fwf` search cursor word in files
- `<leader>fgs` find changed files in `HEAD`

**Windows, Tabs & Buffers:**

- [files & windows](https://github.com/ibhagwan/vim-cheatsheet#files-and-windows)
- [tabs](https://github.com/ibhagwan/vim-cheatsheet#tabs)
- `:bp` previous buffer
- `:bn` next buffer
- `:qall!` close vim
- `<leader>fb` buffers
- `<c-g>` show current file name

**Git:**

- `<leader>hf` next hunk
- `<leader>hb` previous hunk
- `<leader>hs` stage hunk
- `<leader>hu` undo stage hunk
- `<leader>hr` reset (hard) hunk
- `<leader>hS` stage buffer
- `<leader>hR` reset (hard) buffer
- `<leader>hp` preview hunk

**Diff:**

See [`diffview.nvim`](https://github.com/sindrets/diffview.nvim#configuration) for defaults.

- `<leader>dvc` close diff view
- `<leader>dvf` toggle diff view files
- `:DV <ref>` open diff, [DiffviewOpen](https://github.com/sindrets/diffview.nvim#usage) alias
- `:DVF <path>` open file diff history, [DiffviewFileHistory](https://github.com/sindrets/diffview.nvim#usage) alias
- `:DV <branch>...HEAD` open diff, compare `<branch>` with `HEAD`

**Sidebar:**

See [defaults](https://github.com/kyazdani42/nvim-tree.lua#keybindings)

**Marks:**

- `m{key}` create mark
- `<leader>mk` show marks

**Various:**

- `<leader>sp` show spelling corrections
- `<leader>zm` zen mode
- `<leader>li` ESLint Fix
- `:term` start terminal emulator

## Notes

**iTerm2:**

General:

- Ensure `option` is mapped to `ESC+`

Copy & paste:

- Use `:IndentBlanklineToggle` to disable whitespace marks
- Use `option+command` with mouse drag to make selection
- Use `command+c` to copy
- Use `command+v` to paste

**Search:**

Interactive search & replace:

- Use `telescope` to search to quick list (`TAB` + `<m-q>`)
- Use `:cfdo` to run search replace on quick list (`%s/<search>/<replace>/gc`)

**Buffers:**

Create a new scratch file:

- Use `:enew` to create a new buffer
- Use `:bufdo setlocal filetype=typescript` to set file type
- use `:write <path>` to save the buffer

Close selected buffers:

- Use `<leader>fb` to show open buffers
- Use `TAB` to select buffers
- Use `<m-q>` to send buffers to quickfix list
- Use `:cfdo bd | b 1` to close buffers

## Articles

- [Find and replace multiple files](https://www.reddit.com/r/vim/comments/n8x2xr/til_find_and_replace_multiple_files_with_and/)
- [Lists, Vim and You](https://thoughtbot.com/blog/lists-vim-and-you)

