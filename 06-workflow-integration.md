# Lesson 6: Workflow Integration

## Overview

This final lesson covers integrating Vim into your daily workflow: using Vim in terminals, IDEs, and with modern development tools. You'll learn how to use Vim everywhere.

## Vim in Terminal

### Terminal Multiplexers

#### tmux

tmux is a terminal multiplexer - perfect for Vim workflows:

```bash
# Install
brew install tmux

# Basic usage
tmux                    # Start new session
tmux new -s mysession   # Named session
tmux attach -t mysession # Attach to session
```

**tmux + Vim workflow**:
- Split panes: `Ctrl+b %` (vertical), `Ctrl+b "` (horizontal)
- Switch panes: `Ctrl+b arrow keys`
- Vim in one pane, terminal in others

#### iTerm2 Integration

iTerm2 has built-in split panes:
- `Cmd+D` - Split vertically
- `Cmd+Shift+D` - Split horizontally
- `Cmd+[`/`Cmd+]` - Switch panes

### Terminal Vim Tips

```vim
" Better terminal integration
set termguicolors      " True colors
set ttyfast            " Faster redraw

" Mouse support
set mouse=a

" Better scrolling
set ttymouse=xterm2
```

## Vim Mode in Other Editors

### VS Code

Install "Vim" extension by vscodevim:
- Full Vim keybindings in VS Code
- Customizable mappings
- Supports most Vim features

**Settings**:
```json
{
  "vim.useSystemClipboard": true,
  "vim.highlightedyank.enable": true,
  "vim.leader": "<space>"
}
```

### IntelliJ IDEA / WebStorm

Built-in Vim plugin:
- Settings → Editor → Vim
- Enable "Vim emulation"
- Configure key mappings

### Sublime Text

Install "Vintage" package (built-in) or "Vintageous"

### Atom

Install "vim-mode-plus" package

### Emacs

Use "evil-mode" for Vim keybindings in Emacs

## Vim for Git

### Git Commit Messages

Set Vim as your Git editor:

```bash
git config --global core.editor "vim"
```

**Vim workflow for commits**:
1. `git commit` opens Vim
2. Write commit message
3. `:wq` to save and commit

### Git Interactive Rebase

```bash
git rebase -i HEAD~3
```

Opens Vim with commit list:
- `pick` - Use commit
- `reword` - Change message
- `edit` - Edit commit
- `squash` - Combine with previous
- `drop` - Remove commit

Save with `:wq` to apply changes.

### Git Merge Conflicts

Vim opens for merge conflicts:
- Edit conflict markers
- `:wq` to complete merge

## Vim for Code Reviews

### Reviewing Diffs

```bash
# View diff in Vim
git diff | vim -

# View specific file diff
git diff file.txt | vim -
```

### Using vim-fugitive

```vim
" Open git status
:Gstatus

" View file diff
:Gdiff

" Stage file
:Gwrite

" Commit
:Gcommit
```

## Vim for System Administration

### Editing System Files

```bash
# Edit with sudo
sudo vim /etc/hosts

# Or use vim-sudo
" In Vim: :w !sudo tee %
```

### Config Files

Vim is perfect for:
- `~/.zshrc`, `~/.bashrc`
- `~/.gitconfig`
- `~/.ssh/config`
- Any config file!

## Vim for Writing

### Markdown

```vim
" Markdown settings
autocmd FileType markdown setlocal wrap linebreak
autocmd FileType markdown setlocal spell spelllang=en_us

" Toggle spell check
set spelllang=en_us
nnoremap <leader>s :set spell!<CR>
```

**Plugins for writing**:
- `vim-pandoc` - Pandoc integration
- `vim-markdown` - Markdown support
- `goyo.vim` - Distraction-free writing

### LaTeX

```vim
" LaTeX settings
autocmd FileType tex setlocal wrap linebreak
```

**Plugins**:
- `vimtex` - LaTeX support

## Vim for Data Science

### Jupyter Notebooks

Use `jupyter-vim-binding`:
- Vim mode in Jupyter notebooks
- Normal Vim editing in cells

### Python Development

```vim
" Python settings
autocmd FileType python setlocal tabstop=4 shiftwidth=4
autocmd FileType python setlocal textwidth=79

" Python plugins
" Plug 'davidhalter/jedi-vim'  " Autocomplete
" Plug 'vim-syntastic/syntastic'  " Syntax checking
```

## Vim for Web Development

### HTML/CSS/JavaScript

```vim
" Web development settings
autocmd FileType html,css,javascript setlocal tabstop=2 shiftwidth=2

" Emmet (with plugin)
" Plug 'mattn/emmet-vim'
```

### React/TypeScript

```vim
" TypeScript settings
autocmd FileType typescript setlocal tabstop=2 shiftwidth=2

" Plugins
" Plug 'leafgarland/typescript-vim'
" Plug 'peitalin/vim-jsx-typescript'
```

## Vim for DevOps

### Docker

```bash
# Edit Dockerfile
vim Dockerfile

# View logs in Vim
docker logs container | vim -
```

### Kubernetes

```bash
# Edit YAML
vim deployment.yaml

# View config
kubectl get pod -o yaml | vim -
```

### Terraform

```vim
" Terraform settings
autocmd FileType terraform setlocal tabstop=2 shiftwidth=2
```

## Vim Keybindings Everywhere

### Browser Extensions

- **Vimium** (Chrome/Firefox): Vim keybindings for browsing
- **Vimari** (Safari): Vim keybindings
- **Tridactyl** (Firefox): Advanced Vim-like browsing

### Shell Integration

#### Zsh Vim Mode

Add to `~/.zshrc`:
```bash
# Vim mode in zsh
set -o vi
bindkey -v

# Better vim mode
bindkey '^R' history-incremental-search-backward
```

Now you can use Vim commands in your shell!

#### Bash Vim Mode

Add to `~/.bashrc`:
```bash
set -o vi
```

### Readline Vim Mode

Many CLI tools use readline (Python REPL, etc.):
```bash
# In ~/.inputrc
set editing-mode vi
```

## Productivity Workflows

### Daily Coding Workflow

1. **Open project**: `vim .` or `vim file.js`
2. **Navigate files**: Use NERDTree or fzf
3. **Edit**: Use all Vim commands
4. **Search**: `/pattern` or `:grep`
5. **Save**: `:w` or `<leader>w`
6. **Quit**: `:q` or `<leader>q`

### Code Review Workflow

1. `git diff | vim -` - Review changes
2. Navigate with `j`/`k`
3. Search with `/`
4. Take notes in another buffer

### Debugging Workflow

1. Open log file: `vim app.log`
2. Search for errors: `/ERROR`
3. Navigate with `n`/`N`
4. Use marks to bookmark important lines

### Refactoring Workflow

1. Find all occurrences: `:vimgrep /oldName/ **/*.js`
2. Review in quickfix: `:copen`
3. Navigate and edit: `cw` to change each occurrence
4. Or use search/replace: `:%s/oldName/newName/gc`

## Advanced Workflows

### Multi-file Editing

```bash
# Open multiple files
vim file1.js file2.js file3.js

# Navigate buffers
:bn  " Next buffer
:bp  " Previous buffer
:ls  " List buffers
```

### Project-wide Search and Replace

```vim
" Search in all files
:vimgrep /pattern/ **/*.js

" Open quickfix
:copen

" Replace in all files (with confirmation)
:cfdo %s/old/new/gc | update
```

### Code Generation with Macros

1. Record macro for repetitive code
2. Apply to multiple locations
3. Save time on boilerplate

### Session Management

```vim
" Save session
:mksession ~/project.vim

" Load session
vim -S ~/project.vim
```

## Vim with Modern Tools

### LSP (Language Server Protocol)

```vim
" Using coc.nvim
Plug 'neoclide/coc.nvim', {'branch': 'release'}

" Features:
" - Autocomplete
" - Go to definition
" - Hover documentation
" - Format on save
" - Linting
```

### Debugging

```vim
" vimspector for debugging
Plug 'puremourning/vimspector'
```

### Testing

```vim
" Run tests from Vim
:!npm test
:!pytest
:!go test
```

## Tips for Daily Use

1. **Start small**: Use Vim for one task, expand gradually
2. **Use it daily**: Consistency builds muscle memory
3. **Customize**: Make Vim work for your workflow
4. **Learn shortcuts**: One new command per day
5. **Don't fight it**: Embrace modal editing

## Common Workflows Summary

### Editing Config Files
```bash
vim ~/.zshrc
# Edit, save, source
source ~/.zshrc
```

### Git Workflow
```bash
vim file.js
# Edit
:w
:!git add %
:!git commit -m "message"
```

### Code Review
```bash
git diff | vim -
# Review, navigate, search
```

### Log Analysis
```bash
tail -f app.log | vim -
# Or
vim app.log
# Search for errors: /ERROR
```

## Troubleshooting

### Vim is Slow

```vim
" Disable plugins
:set nolazyredraw

" Check syntax
:syntax off

" Check for large files
:set synmaxcol=200
```

### Vim Not Responding

- `Ctrl+c` - Interrupt
- `Ctrl+z` - Suspend (use `fg` to resume)
- Close terminal if needed

### Configuration Issues

```bash
# Test config
vim -u ~/.vimrc.test

# Check for errors
vim --version

# View messages
:messages
```

## Summary

You now know:
- ✅ Using Vim in terminals and multiplexers
- ✅ Vim mode in other editors
- ✅ Vim for Git workflows
- ✅ Vim for different development tasks
- ✅ Vim keybindings in other tools
- ✅ Productivity workflows
- ✅ Integrating Vim with modern tools

## Next Steps

1. ✅ Start using Vim for daily tasks
2. ✅ Customize to your workflow
3. ✅ Practice regularly
4. ✅ Explore plugins for your stack
5. ✅ Share your config and learn from others

## Resources

- **Vim Adventures**: https://vim-adventures.com/ (Game to learn Vim)
- **Vim Golf**: https://www.vimgolf.com/ (Practice challenges)
- **Vim Tips Wiki**: https://vim.fandom.com/
- **r/vim**: https://reddit.com/r/vim (Community)
- **Vimcasts**: http://vimcasts.org/ (Screencasts)

## Final Thoughts

Congratulations on completing the Vim learning guide! You now have:

- ✅ Solid foundation in Vim basics
- ✅ Understanding of intermediate features
- ✅ Knowledge of advanced techniques
- ✅ Ability to customize Vim
- ✅ Skills to integrate Vim into your workflow

**Remember**: 
- Practice makes perfect
- Start simple, add complexity gradually
- Customize to your needs
- Have fun with it!

Vim is a powerful tool that will make you more efficient. The investment in learning it pays off over time.

---

**Happy Vimming! 🎉**

---

**Back to**: [README.md](./README.md)
