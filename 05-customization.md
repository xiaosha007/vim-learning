# Lesson 5: Customization

## Overview

Now that you understand Vim's core functionality, let's customize it to match your workflow. This lesson covers configuration, plugins, themes, and creating your perfect editing environment.

## Understanding Vim Configuration

### Configuration Files

- **Vim**: `~/.vimrc`
- **Neovim**: `~/.config/nvim/init.vim` or `~/.config/nvim/init.lua`

### Configuration Syntax

```vim
" Comments start with double quote

" Boolean options
set number          " Enable line numbers
set nonumber        " Disable (or use set number!)

" Options with values
set tabstop=4       " Tab width
set shiftwidth=2    " Indent width

" Toggle options
set number!         " Toggle line numbers
set invnumber       " Invert (toggle)
```

## Essential Configuration Options

### Display Options

```vim
" Line numbers
set number
set relativenumber  " Show relative line numbers

" Syntax highlighting
syntax on
syntax enable

" Color scheme
colorscheme desert  " or your preferred scheme

" Show matching brackets
set showmatch
set matchtime=2

" Cursor line
set cursorline

" Status line
set laststatus=2    " Always show status line
set statusline=%F%m%r%h%w\ [FORMAT=%{&ff}]\ [TYPE=%Y]\ [POS=%l,%v][%p%%]\ %{strftime(\"%d/%m/%y\ -\ %H:%M\")}
```

### Editing Options

```vim
" Indentation
set tabstop=4       " Visual width of tab
set shiftwidth=4    " Indent amount
set expandtab       " Use spaces instead of tabs
set smarttab        " Smart tab handling
set autoindent      " Auto-indent new lines
set smartindent     " Smart auto-indenting

" Wrapping
set wrap            " Wrap long lines
set linebreak       " Wrap at word boundaries
set textwidth=80    " Wrap at 80 characters

" Backspace
set backspace=indent,eol,start  " Allow backspace over everything
```

### Search Options

```vim
" Search
set incsearch       " Incremental search
set hlsearch        " Highlight search results
set ignorecase      " Case-insensitive search
set smartcase       " Case-sensitive if uppercase in search

" Clear highlight with leader
nnoremap <leader><space> :noh<CR>
```

### File Options

```vim
" File encoding
set encoding=utf-8
set fileencoding=utf-8

" File format
set fileformat=unix  " Unix line endings

" Backup and swap
set nobackup
set noswapfile
set nowritebackup

" Persistent undo
set undofile
set undodir=~/.vim/undodir
```

### Behavior Options

```vim
" Mouse
set mouse=a         " Enable mouse in all modes

" Clipboard
set clipboard=unnamedplus  " Use system clipboard (if available)

" Completion
set wildmenu        " Better command-line completion
set wildmode=longest:full,full

" History
set history=1000    " Command history

" Timeouts
set timeoutlen=500  " Time to wait for mapped sequence
set ttimeoutlen=0   " No timeout for key codes
```

## Plugin Management

### Vim-Plug (Recommended)

Vim-Plug is a minimalist plugin manager:

#### Installation

```bash
# For Vim
curl -fLo ~/.vim/autoload/plug.vim --create-dirs \
    https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim

# For Neovim
sh -c 'curl -fLo "${XDG_DATA_HOME:-$HOME/.local/share}"/nvim/site/autoload/plug.vim --create-dirs \
       https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim'
```

#### Usage

Add to your `.vimrc` or `init.vim`:

```vim
" Specify a directory for plugins
call plug#begin('~/.vim/plugged')

" Plugin examples
Plug 'tpope/vim-sensible'        " Sensible defaults
Plug 'tpope/vim-surround'         " Surround text objects
Plug 'scrooloose/nerdtree'        " File explorer
Plug 'junegunn/fzf.vim'           " Fuzzy finder
Plug 'airblade/vim-gitgutter'     " Git diff in gutter

" Initialize plugin system
call plug#end()
```

Then:
```bash
# Install plugins
vim +PlugInstall +qall

# Update plugins
vim +PlugUpdate +qall

# Remove plugins
vim +PlugClean +qall
```

### Essential Plugins

#### File Navigation

```vim
" NERDTree - File explorer
Plug 'preservim/nerdtree'
nnoremap <leader>n :NERDTreeToggle<CR>

" fzf - Fuzzy finder (requires fzf binary)
Plug 'junegunn/fzf', { 'do': { -> fzf#install() } }
Plug 'junegunn/fzf.vim'
nnoremap <leader>f :Files<CR>
nnoremap <leader>b :Buffers<CR>
```

#### Text Editing

```vim
" vim-surround - Surround text with brackets/quotes
Plug 'tpope/vim-surround'
" Usage: cs"' changes " to ', ds" deletes "

" vim-commentary - Comment/uncomment
Plug 'tpope/vim-commentary'
" Usage: gcc toggles comment, gc{motion}

" vim-repeat - Repeat plugin commands
Plug 'tpope/vim-repeat'
```

#### Git Integration

```vim
" vim-fugitive - Git wrapper
Plug 'tpope/vim-fugitive'
" Usage: :Gstatus, :Gcommit, :Gblame

" vim-gitgutter - Git diff in gutter
Plug 'airblade/vim-gitgutter'
```

#### Language Support

```vim
" vim-polyglot - Language pack
Plug 'sheerun/vim-polyglot'

" coc.nvim - LSP client (requires Node.js)
Plug 'neoclide/coc.nvim', {'branch': 'release'}
```

#### Appearance

```vim
" Colorschemes
Plug 'morhetz/gruvbox'
Plug 'dracula/vim', { 'as': 'dracula' }
Plug 'arcticicestudio/nord-vim'

" Status line
Plug 'vim-airline/vim-airline'
Plug 'vim-airline/vim-airline-themes'

" Indent guides
Plug 'Yggdroot/indentLine'
```

## Color Schemes

### Installing Themes

With vim-plug:
```vim
Plug 'morhetz/gruvbox'
```

Then:
```vim
colorscheme gruvbox
set background=dark  " or light
```

### Popular Themes

- **Gruvbox**: Warm, retro
- **Dracula**: Modern, dark
- **Nord**: Cool, professional
- **Solarized**: Classic, easy on eyes
- **One Dark**: Atom-inspired

### Terminal Colors

For true colors in terminal:

```vim
" Enable true colors
if has('termguicolors')
  set termguicolors
endif
```

Configure your terminal to support true colors (iTerm2, Alacritty support this).

## Custom Key Mappings

### Leader Key

```vim
" Set leader to space (most common)
let mapleader = " "
let maplocalleader = "\\"
```

### Useful Mappings

```vim
" Save and quit
nnoremap <leader>w :w<CR>
nnoremap <leader>q :q<CR>
nnoremap <leader>wq :wq<CR>

" Clear search
nnoremap <leader><space> :noh<CR>

" Better window navigation
nnoremap <C-h> <C-w>h
nnoremap <C-j> <C-w>j
nnoremap <C-k> <C-w>k
nnoremap <C-l> <C-w>l

" Resize windows
nnoremap <leader>+ :vertical resize +5<CR>
nnoremap <leader>- :vertical resize -5<CR>

" Move lines
nnoremap <A-j> :m .+1<CR>==
nnoremap <A-k> :m .-2<CR>==

" Duplicate line
nnoremap <leader>d yyP

" Select all
nnoremap <leader>a ggVG

" Quick escape
inoremap jk <Esc>
inoremap kj <Esc>

" Stay in visual mode when indenting
vnoremap < <gv
vnoremap > >gv
```

## File Type Specific Settings

```vim
" Python
autocmd FileType python setlocal tabstop=4 shiftwidth=4 expandtab
autocmd FileType python setlocal textwidth=79

" JavaScript/TypeScript
autocmd FileType javascript,typescript setlocal tabstop=2 shiftwidth=2 expandtab

" Markdown
autocmd FileType markdown setlocal wrap linebreak

" YAML
autocmd FileType yaml setlocal tabstop=2 shiftwidth=2 expandtab

" JSON
autocmd FileType json setlocal tabstop=2 shiftwidth=2 expandtab
```

## Auto-Commands

```vim
" Remove trailing whitespace on save
autocmd BufWritePre * %s/\s\+$//e

" Auto-save on focus loss
autocmd FocusLost * :wa

" Return to last position
autocmd BufReadPost * if line("'\"") > 1 && line("'\"") <= line("$") | exe "normal! g`\"" | endif

" Auto-create directories for new files
autocmd BufNewFile * :call mkdir(expand('<afile>:p:h'), 'p')
```

## Custom Functions

```vim
" Toggle number/relativenumber
function! ToggleNumber()
  if(&relativenumber == 1)
    set norelativenumber
    set number
  else
    set relativenumber
  endif
endfunc
nnoremap <leader>tn :call ToggleNumber()<CR>

" Remove all trailing whitespace
function! TrimWhitespace()
  let save_cursor = getpos(".")
  %s/\s\+$//e
  call setpos('.', save_cursor)
endfunction
command! TrimWhitespace call TrimWhitespace()
```

## Complete Example Configuration

Here's a complete, well-organized `.vimrc`:

```vim
" ============================================================================
" Vim Configuration
" ============================================================================

" Plugin Management
call plug#begin('~/.vim/plugged')

" Essential
Plug 'tpope/vim-sensible'
Plug 'tpope/vim-surround'
Plug 'tpope/vim-commentary'
Plug 'tpope/vim-repeat'

" Navigation
Plug 'preservim/nerdtree'
Plug 'junegunn/fzf', { 'do': { -> fzf#install() } }
Plug 'junegunn/fzf.vim'

" Git
Plug 'tpope/vim-fugitive'
Plug 'airblade/vim-gitgutter'

" Appearance
Plug 'morhetz/gruvbox'
Plug 'vim-airline/vim-airline'

" Language Support
Plug 'sheerun/vim-polyglot'

call plug#end()

" ============================================================================
" General Settings
" ============================================================================

set number relativenumber
set syntax on
set mouse=a
set clipboard=unnamedplus
set encoding=utf-8
set fileencoding=utf-8
set backspace=indent,eol,start
set history=1000
set undofile
set undodir=~/.vim/undodir

" ============================================================================
" Search Settings
" ============================================================================

set incsearch
set hlsearch
set ignorecase
set smartcase

" ============================================================================
" Indentation
" ============================================================================

set tabstop=2
set shiftwidth=2
set expandtab
set smartindent
set autoindent

" ============================================================================
" Appearance
" ============================================================================

colorscheme gruvbox
set background=dark
set cursorline
set showmatch
set laststatus=2

" ============================================================================
" Key Mappings
" ============================================================================

let mapleader = " "

" Save/Quit
nnoremap <leader>w :w<CR>
nnoremap <leader>q :q<CR>

" Clear search
nnoremap <leader><space> :noh<CR>

" Window navigation
nnoremap <C-h> <C-w>h
nnoremap <C-j> <C-w>j
nnoremap <C-k> <C-w>k
nnoremap <C-l> <C-w>l

" NERDTree
nnoremap <leader>n :NERDTreeToggle<CR>

" fzf
nnoremap <leader>f :Files<CR>
nnoremap <leader>b :Buffers<CR>

" ============================================================================
" File Type Settings
" ============================================================================

autocmd FileType python setlocal tabstop=4 shiftwidth=4
autocmd FileType javascript,typescript setlocal tabstop=2 shiftwidth=2

" ============================================================================
" Auto-Commands
" ============================================================================

autocmd BufWritePre * %s/\s\+$//e
autocmd FocusLost * :wa
```

## Organizing Your Config

For larger configs, split into files:

```bash
~/.vim/
├── vimrc          " Main config
├── config/
│   ├── plugins.vim
│   ├── mappings.vim
│   ├── settings.vim
│   └── autocmds.vim
```

Then in `~/.vimrc`:
```vim
source ~/.vim/config/plugins.vim
source ~/.vim/config/settings.vim
source ~/.vim/config/mappings.vim
source ~/.vim/config/autocmds.vim
```

## Testing Your Configuration

1. Open Vim: `vim`
2. Check for errors: `:messages`
3. Test plugins: `:PlugStatus`
4. Test mappings: Try your custom keys

## Backup and Sync

### Backup Your Config

```bash
# Backup
cp ~/.vimrc ~/.vimrc.backup

# Or use git
cd ~
git init
git add .vimrc
git commit -m "Initial vim config"
```

### Sync Across Machines

Use a git repository or dotfiles manager:
- GitHub dotfiles repo
- GNU Stow
- rcm

## Tips

1. **Start minimal**: Add features gradually
2. **Read plugin docs**: Understand what plugins do
3. **Test changes**: Reload with `:source ~/.vimrc`
4. **Keep it organized**: Comment your config
5. **Version control**: Track your config in git

## Summary

You now know:
- ✅ Essential configuration options
- ✅ Plugin management with vim-plug
- ✅ Popular plugins and their uses
- ✅ Color schemes
- ✅ Custom key mappings
- ✅ File type specific settings
- ✅ Auto-commands
- ✅ Organizing large configs

## Next Steps

Customize Vim to your needs, then:
➡️ [Lesson 6: Workflow Integration](./06-workflow-integration.md)

---

**Key Takeaway**: Customize gradually. Start with essentials, add plugins as needed, and keep your config organized and documented.
