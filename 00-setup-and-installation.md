# Lesson 0: Setup and Installation

## Overview

This lesson will help you set up Vim on your Mac and configure your environment for optimal learning and productivity.

## Prerequisites

- macOS (any recent version)
- Terminal access
- Homebrew (we'll install it if you don't have it)

## Step 1: Install Homebrew (if needed)

Homebrew is a package manager for macOS that makes installing tools easier.

```bash
# Check if Homebrew is installed
brew --version

# If not installed, run this:
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

## Step 2: Install Vim

macOS comes with an older version of Vim. Let's install the latest version:

```bash
# Install the latest Vim
brew install vim

# Verify installation
vim --version
```

You should see version 9.x or later.

## Step 3: Install Neovim (Optional but Recommended)

Neovim is a modern fork of Vim with better defaults and extensibility. Many developers prefer it:

```bash
# Install Neovim
brew install neovim

# Verify installation
nvim --version
```

**Note**: For this guide, commands work in both Vim and Neovim. We'll use `vim` in examples, but you can substitute `nvim`.

## Step 4: Configure Your Shell

Add Vim to your PATH and set up aliases:

### For Zsh (default on macOS)

Edit your `~/.zshrc` file:

```bash
# Open in your current editor (we'll use Vim later!)
nano ~/.zshrc
```

Add these lines:

```bash
# Vim configuration
export EDITOR=vim
export VISUAL=vim

# Aliases for convenience
alias vi='vim'
alias v='vim'

# If using Neovim
# export EDITOR=nvim
# alias vim='nvim'
```

Reload your shell configuration:

```bash
source ~/.zshrc
```

## Step 5: Create Your Vim Configuration Directory

Vim stores configuration in `~/.vimrc` (or `~/.config/nvim/init.vim` for Neovim).

```bash
# For Vim
touch ~/.vimrc

# For Neovim (optional)
mkdir -p ~/.config/nvim
touch ~/.config/nvim/init.vim
```

## Step 6: Basic Vim Configuration

Let's create a minimal, beginner-friendly configuration. We'll expand this in later lessons.

### For Vim (`~/.vimrc`):

```vim
" Basic Vim Configuration for Learning
" Lines starting with " are comments

" Enable line numbers
set number

" Enable relative line numbers (useful for navigation)
set relativenumber

" Enable syntax highlighting
syntax on

" Enable file type detection and plugins
filetype plugin indent on

" Set tabs to 2 spaces (adjust as needed)
set tabstop=2
set shiftwidth=2
set expandtab

" Show matching brackets
set showmatch

" Highlight search results
set hlsearch

" Incremental search (search as you type)
set incsearch

" Ignore case in searches (use \c for case-sensitive)
set ignorecase
set smartcase

" Enable mouse support (helpful for beginners)
set mouse=a

" Show cursor line
set cursorline

" Better command-line completion
set wildmenu
set wildmode=longest:full,full

" Show status line
set laststatus=2

" Allow backspace over everything
set backspace=indent,eol,start

" Keep 5 lines above/below cursor
set scrolloff=5

" Enable undo file persistence
set undofile
set undodir=~/.vim/undodir
```

### For Neovim (`~/.config/nvim/init.vim`):

Use the same configuration as above, or add this line at the top to use Vim config:

```vim
" Use Vim config
set runtimepath^=~/.vim runtimepath+=~/.vim/after
let &packpath = &runtimepath
source ~/.vimrc
```

## Step 7: Create Undo Directory

```bash
mkdir -p ~/.vim/undodir
```

## Step 8: Test Your Installation

1. Open Vim:
   ```bash
   vim
   ```

2. You should see the Vim welcome screen. Type `:q` and press Enter to quit.

3. Create a test file:
   ```bash
   vim test.txt
   ```

4. Try typing - you'll notice you can't! This is normal - Vim starts in Normal mode. We'll learn about modes in the next lesson.

5. Type `i` to enter Insert mode, type some text, then press `Esc` to return to Normal mode.

6. Type `:wq` and press Enter to save and quit.

## Step 9: Install a Font with Ligatures (Optional)

For better code readability, consider installing a font with ligatures:

```bash
# Install Fira Code (popular choice)
brew install --cask font-fira-code

# Or install via Homebrew fonts tap
brew tap homebrew/cask-fonts
brew install --cask font-fira-code
```

Then configure your terminal to use it (Terminal → Preferences → Profiles → Text → Font).

## Step 10: Terminal Configuration

### Recommended Terminal Apps

1. **Ghostty** (modern, fast, recommended for this guide):
   ```bash
   brew install --cask ghostty
   ```
   - Modern terminal with excellent performance
   - Great Vim integration
   - Native macOS feel
   - See [Ghostty-Specific Setup](#ghostty-specific-setup) below for detailed configuration

2. **iTerm2** (highly customizable):
   ```bash
   brew install --cask iterm2
   ```
   - Better customization
   - Split panes
   - Better color support

3. **Alacritty** (fast, minimal):
   ```bash
   brew install --cask alacritty
   ```

### Terminal Color Scheme

Consider installing a color scheme for better syntax highlighting:

- **Solarized**: Popular, easy on the eyes
- **Dracula**: Modern, dark theme
- **Nord**: Cool, professional theme

You can set these in your terminal preferences or use a Vim plugin (covered in Lesson 5).

## Ghostty-Specific Setup

Ghostty is a modern, fast terminal emulator that works excellently with Vim. Here's how to configure it for optimal Vim usage.

### Installation

```bash
# Install Ghostty via Homebrew
brew install --cask ghostty
```

### Configuration File

Ghostty uses a configuration file at `~/.config/ghostty/config`. Create it:

```bash
mkdir -p ~/.config/ghostty
touch ~/.config/ghostty/config
```

### Recommended Ghostty Configuration for Vim

Edit `~/.config/ghostty/config`:

```ini
# Ghostty Configuration for Vim

# Font Configuration
# Install a font with ligatures for better code readability
# Note: Ligatures are handled by the font itself, not a config option
font-family = "Fira Code"
font-size = 14

# Or use other popular fonts with ligatures:
# font-family = "JetBrains Mono"
# font-family = "Cascadia Code"
# font-family = "SF Mono"  # No ligatures, but native macOS font

# Colors - Use a theme that matches your Vim colorscheme
# Gruvbox Dark
background = #282828
foreground = #ebdbb2
cursor = #ebdbb2
selection-background = #3c3836
color0 = #282828
color1 = #cc241d
color2 = #98971a
color3 = #d79921
color4 = #458588
color5 = #b16286
color6 = #689d6a
color7 = #a89984
color8 = #928374
color9 = #fb4934
color10 = #b8bb26
color11 = #fabd2f
color12 = #83a598
color13 = #d3869b
color14 = #8ec07c
color15 = #ebdbb2

# Or use Nord theme:
# background = #2e3440
# foreground = #d8dee9
# color0 = #3b4252
# color1 = #bf616a
# color2 = #a3be8c
# color3 = #ebcb8b
# color4 = #81a1c1
# color5 = #b48ead
# color6 = #88c0d0
# color7 = #e5e9f0
# color8 = #4c566a
# color9 = #bf616a
# color10 = #a3be8c
# color11 = #ebcb8b
# color12 = #81a1c1
# color13 = #b48ead
# color14 = #8fbcbb
# color15 = #eceff4

# Window Settings
window-padding-x = 10
window-padding-y = 10
window-opacity = 1.0

# Cursor
cursor-style = block
cursor-blink = true

# Performance
# Ghostty is already fast, but these help with Vim responsiveness
scrollback-limit = 10000

# Key Bindings (Ghostty-specific)
# These won't interfere with Vim's keybindings
# Cmd+K opens command palette
# Cmd+T opens new tab
# Cmd+W closes tab
# Cmd+, opens preferences

# True Color Support (important for Vim colorschemes)
# Ghostty supports true colors by default, but ensure Vim uses it
```

### Vim Configuration for Ghostty

Add these to your `~/.vimrc` for optimal Ghostty integration:

```vim
" Ghostty-specific Vim configuration

" Enable true colors (Ghostty supports this natively)
if has('termguicolors')
  set termguicolors
endif

" Better terminal integration
set ttyfast
set lazyredraw

" Mouse support (works well in Ghostty)
set mouse=a

" Better scrolling performance
set ttymouse=xterm2

" Clipboard integration (Ghostty supports system clipboard)
if has('clipboard')
  set clipboard=unnamedplus
endif

" Cursor shape in different modes (Ghostty supports this)
let &t_SI = "\e[6 q"  " Insert mode: line cursor
let &t_EI = "\e[2 q"  " Normal mode: block cursor
let &t_SR = "\e[4 q"  " Replace mode: underline cursor
```

### Ghostty Features Useful for Vim

1. **Command Palette**: Press `Cmd+K` to access Ghostty commands
   - Search for settings
   - Open new tabs/windows
   - Access preferences

2. **Tabs**: `Cmd+T` opens new tab, `Cmd+W` closes
   - Great for multiple Vim sessions
   - Each tab can have different projects

3. **Split Panes**: Use `Cmd+D` (vertical) or `Cmd+Shift+D` (horizontal)
   - Run Vim in one pane, terminal commands in another
   - Perfect for running tests, git commands, etc.

4. **Font Rendering**: Ghostty has excellent font rendering
   - Ligatures work perfectly
   - Smooth text rendering

5. **Performance**: Ghostty is optimized for speed
   - Smooth scrolling in Vim
   - Fast redraw when switching windows

### Ghostty Keyboard Shortcuts (Non-Vim)

These shortcuts work when you're NOT in Vim (or when Vim is in Normal mode and not capturing keys):

| Shortcut | Action |
|----------|--------|
| `Cmd+K` | Command palette |
| `Cmd+T` | New tab |
| `Cmd+W` | Close tab |
| `Cmd+,` | Preferences |
| `Cmd+D` | Split vertically |
| `Cmd+Shift+D` | Split horizontally |
| `Cmd+[` | Previous tab |
| `Cmd+]` | Next tab |

**Note**: When Vim is in Insert mode or Visual mode, these shortcuts are handled by Vim, not Ghostty.

### Testing Ghostty + Vim Setup

1. Open Ghostty
2. Test Vim:
   ```bash
   vim test.txt
   ```
3. Verify true colors work:
   ```vim
   :set termguicolors
   :colorscheme desert
   ```
   Colors should look correct.

4. Test clipboard:
   - In Vim: `"+yy` (yank to system clipboard)
   - Paste in another app: `Cmd+V` should work

5. Test cursor shape:
   - Normal mode: block cursor
   - Press `i`: should change to line cursor
   - Press `Esc`: should return to block cursor

### Ghostty Troubleshooting

#### Issue: Colors look wrong in Vim

**Solution**: Ensure true colors are enabled:
```vim
:set termguicolors
```

Add to your `.vimrc`:
```vim
if has('termguicolors')
  set termguicolors
endif
```

#### Issue: Font ligatures not showing

**Solution**: 
1. Install a font with ligatures (Fira Code, JetBrains Mono, Cascadia Code)
2. Set it in Ghostty config: `font-family = "Fira Code"`
   **Note**: Ligatures are automatically enabled when using a font that supports them. No separate `font-ligatures` config option exists in Ghostty.
3. Restart Ghostty

#### Issue: Mouse not working in Vim

**Solution**: Add to `.vimrc`:
```vim
set mouse=a
```

#### Issue: Cursor shape not changing

**Solution**: Add cursor shape settings to `.vimrc` (see configuration above).

#### Issue: Clipboard not working

**Solution**: 
1. Ensure Vim was compiled with clipboard support: `vim --version | grep clipboard`
2. Should show `+clipboard` or `+xterm_clipboard`
3. If not, install vim with: `brew install vim`
4. Add to `.vimrc`: `set clipboard=unnamedplus`

### Ghostty + Vim Workflow Tips

1. **Multiple Projects**: Use Ghostty tabs for different projects
   - Each tab can have its own Vim session
   - `Cmd+T` to open new tab

2. **Split Workflow**: 
   - Left pane: Vim editing code
   - Right pane: Terminal for running commands, tests, git

3. **Font Size**: Adjust with `Cmd+Plus`/`Cmd+Minus` or in config
   - Find a size comfortable for long coding sessions

4. **Color Scheme Matching**: 
   - Match Ghostty colors to your Vim colorscheme
   - Creates a seamless visual experience

5. **Performance**: 
   - Ghostty is already fast, but disable unnecessary Vim features if you notice lag
   - Use `set lazyredraw` for macros

### Additional Resources

- **[Complete Ghostty Guide](./ghostty-guide.md)** - Detailed Ghostty guide with advanced tips and workflows
- Ghostty GitHub: https://github.com/ghostty-org/ghostty
- Ghostty Documentation: Check `ghostty --help` or the GitHub wiki
- Configuration examples: See Ghostty's example configs on GitHub

## Verification Checklist

- [ ] Vim installed and version 9.x+
- [ ] `~/.vimrc` created with basic configuration
- [ ] Can open Vim with `vim` command
- [ ] Can quit Vim with `:q`
- [ ] Configuration file loads (check with `:set number?` in Vim)

## Common Issues

### Issue: Command not found: vim

**Solution**: Add Vim to your PATH or use full path:
```bash
/usr/local/bin/vim
```

### Issue: Vim opens in compatibility mode

**Solution**: Make sure you're using the Homebrew version, not the system one:
```bash
which vim
# Should show /usr/local/bin/vim or /opt/homebrew/bin/vim
```

### Issue: Configuration not loading

**Solution**: Check file location and permissions:
```bash
ls -la ~/.vimrc
# Should exist and be readable
```

## Next Steps

Once you've completed this setup:

1. ✅ Verify everything works
2. ✅ Familiarize yourself with opening and closing Vim
3. ➡️ Move to [Lesson 1: Basic Navigation](./01-basic-navigation.md)

## Key Takeaways

- Vim is installed and configured
- You have a basic `.vimrc` file
- You understand how to open and close Vim
- Your environment is ready for learning

---

**Ready for the next lesson?** → [01-basic-navigation.md](./01-basic-navigation.md)
