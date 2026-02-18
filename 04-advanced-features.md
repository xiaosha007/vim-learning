# Lesson 4: Advanced Features

## Overview

This lesson covers advanced Vim features that will make you a power user: plugins, advanced editing techniques, and workflow optimizations.

## Visual Block Mode

Visual block mode lets you select rectangular regions - incredibly useful!

### Entering Visual Block Mode

| Command | Action |
|---------|--------|
| `Ctrl+v` | Enter visual block mode |
| `gv` | Reselect last visual selection |

### Visual Block Operations

Once in visual block mode:

| Command | Action |
|---------|--------|
| `I` | Insert at start of block |
| `A` | Append at end of block |
| `c` | Change block |
| `d` | Delete block |
| `y` | Yank block |
| `>` | Indent block |
| `<` | Unindent block |
| `~` | Toggle case |

**Example Workflow**:
1. `Ctrl+v` - Enter visual block
2. `jjj` - Select 3 lines down
3. `lll` - Select 3 characters right
4. `I` - Insert at start
5. Type text
6. `Esc` - Applied to all lines!

### Practical Examples

**Adding commas to list items**:
```
apple
banana
cherry
```
1. `Ctrl+v` - Visual block
2. `jj` - Select 3 lines
3. `$` - To end of lines
4. `A` - Append
5. Type `,`
6. `Esc`

**Commenting multiple lines**:
1. `Ctrl+v` - Visual block
2. Select lines
3. `I` - Insert
4. Type `//`
5. `Esc`

## Advanced Search

### Very Magic Mode

Use `\v` for "very magic" regex (fewer escapes needed):

| Pattern | Normal | Very Magic |
|---------|--------|------------|
| `\(` | Escaped paren | `\v(` |
| `\+` | One or more | `\v+` |
| `\|` | Or | `\v\|` |

**Example**: `/\v(foo|bar)` instead of `/(foo\|bar)`

### Search Options

| Command | Action |
|---------|--------|
| `:set ignorecase` | Case-insensitive search |
| `:set smartcase` | Case-sensitive if uppercase |
| `:set incsearch` | Incremental search |
| `:set hlsearch` | Highlight matches |

### Search and Replace with Regex

**Common patterns**:

```vim
" Remove trailing whitespace
:%s/\s\+$//g

" Add semicolon to end of lines (if missing)
:%s/[^;]$/&;/g

" Replace multiple spaces with single
:%s/\s\+/ /g

" Remove empty lines
:%s/^\s*$\n//g
```

## Advanced Text Objects (with Plugins)

With plugins like `vim-textobj-user`, you can get:

- `dif` - Delete inside function
- `daf` - Delete around function
- `dic` - Delete inside class
- `dip` - Delete inside parameter list

## Multiple Cursors (with plugins)

Plugins like `vim-multiple-cursors` provide:
- `Ctrl+n` - Select next occurrence
- `Ctrl+p` - Skip occurrence
- `Ctrl+x` - Skip occurrence

## Quickfix and Location Lists

### Quickfix List

For compiler errors, search results, etc.:

| Command | Action |
|---------|--------|
| `:make` | Run make, populate quickfix |
| `:copen` | Open quickfix window |
| `:cclose` | Close quickfix window |
| `:cnext` | Next error |
| `:cprev` | Previous error |
| `:cfirst` | First error |
| `:clast` | Last error |
| `:cc {n}` | Go to error n |

**Populate quickfix**:
```vim
" From grep
:grep pattern files
:copen

" From search
:vimgrep /pattern/ files
:copen
```

### Location List

Similar to quickfix but per-window:

| Command | Action |
|---------|--------|
| `:lopen` | Open location list |
| `:lnext` | Next item |
| `:lprev` | Previous item |

## Tags (Code Navigation)

Tags let you jump to function/class definitions:

### Setup

```bash
# Install ctags
brew install ctags

# Generate tags
ctags -R .
```

### Tag Commands

| Command | Action |
|---------|--------|
| `Ctrl+]` | Jump to tag under cursor |
| `Ctrl+t` | Jump back from tag |
| `:tag {name}` | Jump to tag |
| `:tags` | Show tag stack |
| `:tselect {name}` | Select from multiple matches |
| `g]` | Show tag matches |

**Modern alternative**: Use LSP (Language Server Protocol) with plugins.

## Sessions

Save your entire Vim state:

| Command | Action |
|---------|--------|
| `:mksession session.vim` | Save session |
| `vim -S session.vim` | Restore session |
| `:source session.vim` | Load session in current Vim |

**Auto-save session** (add to `.vimrc`):
```vim
" Auto-save session
autocmd VimLeave * mksession! ~/.vim/session.vim
```

## Diff Mode

Compare files side-by-side:

```bash
vimdiff file1.txt file2.txt
# or
vim -d file1.txt file2.txt
```

### Diff Commands

| Command | Action |
|---------|--------|
| `]c` | Next difference |
| `[c` | Previous difference |
| `do` | Diff obtain (get from other file) |
| `dp` | Diff put (send to other file) |
| `:diffupdate` | Refresh diff |

## Advanced Undo

### Undo Tree

With `undotree` plugin or built-in:

| Command | Action |
|---------|--------|
| `:undolist` | Show undo history |
| `g-` | Older undo state |
| `g+` | Newer undo state |

### Persistent Undo

Already in your config:
```vim
set undofile
set undodir=~/.vim/undodir
```

This persists undo history across sessions!

## Command-Line Window

Edit and reuse commands:

| Command | Action |
|---------|--------|
| `q:` | Open command-line window |
| `q/` | Open search history window |
| `q?` | Open search history (backward) |

In the window:
- Edit commands
- Press Enter to execute
- Normal Vim editing works!

## Expression Register

Evaluate expressions:

| Command | Action |
|---------|--------|
| `"=5+3<Enter>p` | Paste result of 5+3 |
| `"=@a<Enter>p` | Paste contents of register a |

**In Insert mode**: `Ctrl+r =` then type expression.

## Abbreviations

Auto-expand text:

| Command | Action |
|---------|--------|
| `:abbreviate {lhs} {rhs}` | Create abbreviation |
| `:unabbreviate {lhs}` | Remove abbreviation |
| `:abbreviate` | List abbreviations |

**Example**:
```vim
:abbreviate @@ limweixiang@example.com
:abbreviate cfn console.log(
```

**Types**:
- `:ab` - Works in Insert and Command mode
- `:iab` - Insert mode only
- `:cab` - Command mode only

## Auto-Commands

Run commands automatically:

```vim
" Auto-save on focus loss
autocmd FocusLost * :wa

" Remove trailing whitespace on save
autocmd BufWritePre * %s/\s\+$//e

" Set filetype-specific settings
autocmd FileType python setlocal tabstop=4
autocmd FileType javascript setlocal tabstop=2
```

### Event Types

- `BufRead` - File loaded
- `BufWrite` - File written
- `BufEnter` - Enter buffer
- `FileType` - File type detected
- `InsertLeave` - Leave Insert mode

## Custom Commands

Create your own commands:

```vim
" Simple command
command! W w

" Command with range
command! -range=% RemoveEmptyLines <line1>,<line2>g/^\s*$/d

" Command with arguments
command! -nargs=1 Grep vimgrep /<args>/ **/*.js
```

**Usage**: `:RemoveEmptyLines` or `:5,10RemoveEmptyLines`

## Key Mappings

### Map Types

| Type | Mode | Description |
|------|------|-------------|
| `map` | Normal, Visual, Operator-pending | All modes |
| `nmap` | Normal | Normal mode only |
| `imap` | Insert | Insert mode only |
| `vmap` | Visual | Visual mode only |
| `cmap` | Command | Command mode only |

### Recursive vs Non-Recursive

| Type | Recursive? | Use When |
|------|------------|----------|
| `map` | Yes | Mapping to other commands |
| `noremap` | No | Mapping to keys directly |

**Example**:
```vim
" Recursive (can cause issues)
map j gj

" Non-recursive (safer)
noremap j gj
```

### Leader Key

Use a leader for custom mappings:

```vim
" Set leader to space
let mapleader = " "

" Now use <leader> in mappings
nnoremap <leader>w :w<CR>
nnoremap <leader>q :q<CR>
```

Common leaders: `\` (default), `,`, `<Space>`

## Useful Custom Mappings

Add these to your `.vimrc`:

```vim
" Quick save
nnoremap <leader>w :w<CR>

" Quick quit
nnoremap <leader>q :q<CR>

" Clear search highlight
nnoremap <leader><space> :noh<CR>

" Better window navigation
nnoremap <C-h> <C-w>h
nnoremap <C-j> <C-w>j
nnoremap <C-k> <C-w>k
nnoremap <C-l> <C-w>l

" Move lines up/down
nnoremap <A-j> :m .+1<CR>==
nnoremap <A-k> :m .-2<CR>==

" Duplicate line
nnoremap <leader>d yyP

" Select all
nnoremap <leader>a ggVG
```

## Practice Exercises

### Exercise 1: Visual Block

Create:
```
name1
name2
name3
```

1. `Ctrl+v` - Visual block
2. Select all lines
3. `A` - Append
4. Type `,`
5. `Esc`

### Exercise 2: Quickfix

1. `:vimgrep /function/ **/*.js`
2. `:copen`
3. Navigate with `:cnext`
4. Jump to definitions

### Exercise 3: Abbreviations

1. `:iabbrev @@ test@example.com`
2. Type `@@` in Insert mode
3. See it expand

### Exercise 4: Custom Commands

1. Add to `.vimrc`: `command! W w`
2. Use `:W` to save

## Summary

You now know:
- ✅ Visual block mode
- ✅ Advanced search techniques
- ✅ Quickfix and location lists
- ✅ Tags for code navigation
- ✅ Sessions
- ✅ Diff mode
- ✅ Advanced undo
- ✅ Command-line window
- ✅ Abbreviations
- ✅ Auto-commands
- ✅ Custom commands and mappings

## Next Steps

Customize Vim to your workflow:
➡️ [Lesson 5: Customization](./05-customization.md)

---

**Key Takeaway**: Visual block mode and custom mappings can dramatically speed up repetitive tasks. Master them!
