# Ghostty Terminal Guide for Vim Users

## Overview

This guide provides detailed information about using Ghostty terminal with Vim, including advanced configuration, workflows, and tips specifically tailored for Vim users.

## What is Ghostty?

Ghostty is a modern, cross-platform terminal emulator designed for performance and simplicity. It's an excellent choice for Vim users because of its:
- Fast rendering and low latency
- Excellent font rendering (perfect for ligatures)
- Native true color support
- Clean, distraction-free interface
- Great macOS integration

## Installation

### macOS (Homebrew)

```bash
brew install --cask ghostty
```

### Verify Installation

```bash
ghostty --version
```

## Configuration

### Configuration File Location

Ghostty uses a configuration file at:
```
~/.config/ghostty/config
```

Create the directory and file:
```bash
mkdir -p ~/.config/ghostty
touch ~/.config/ghostty/config
```

### Complete Configuration Example

Here's a comprehensive configuration optimized for Vim:

```ini
# ============================================================================
# Ghostty Configuration for Vim Users
# ============================================================================

# Font Configuration
# Note: Ligatures are handled by the font itself, not a config option
# Choose a font that supports ligatures (Fira Code, JetBrains Mono, etc.)
font-family = "Fira Code"
font-size = 14

# Alternative fonts (uncomment to use):
# font-family = "JetBrains Mono"  # Has ligatures
# font-family = "Cascadia Code"   # Has ligatures
# font-family = "SF Mono"         # No ligatures, but native macOS font

# Window Appearance
window-padding-x = 10
window-padding-y = 10
window-opacity = 1.0
window-decorations = native

# Cursor
cursor-style = block
cursor-blink = true
cursor-thickness = 2

# Colors - Gruvbox Dark (matches popular Vim theme)
background = #282828
foreground = #ebdbb2
cursor = #ebdbb2
selection-background = #3c3836

# ANSI Colors
color0 = #282828   # Black
color1 = #cc241d   # Red
color2 = #98971a   # Green
color3 = #d79921   # Yellow
color4 = #458588   # Blue
color5 = #b16286   # Magenta
color6 = #689d6a   # Cyan
color7 = #a89984   # White
color8 = #928374   # Bright Black
color9 = #fb4934   # Bright Red
color10 = #b8bb26  # Bright Green
color11 = #fabd2f  # Bright Yellow
color12 = #83a598  # Bright Blue
color13 = #d3869b  # Bright Magenta
color14 = #8ec07c  # Bright Cyan
color15 = #ebdbb2  # Bright White

# Performance
scrollback-limit = 10000
scrollback-multiplier = 3

# Bell
bell = none

# URL Launcher
url-launcher = open
```

### Alternative Color Schemes

#### Nord Theme

```ini
background = #2e3440
foreground = #d8dee9
cursor = #d8dee9
color0 = #3b4252
color1 = #bf616a
color2 = #a3be8c
color3 = #ebcb8b
color4 = #81a1c1
color5 = #b48ead
color6 = #88c0d0
color7 = #e5e9f0
color8 = #4c566a
color9 = #bf616a
color10 = #a3be8c
color11 = #ebcb8b
color12 = #81a1c1
color13 = #b48ead
color14 = #8fbcbb
color15 = #eceff4
```

#### Dracula Theme

```ini
background = #282a36
foreground = #f8f8f2
cursor = #f8f8f2
color0 = #000000
color1 = #ff5555
color2 = #50fa7b
color3 = #f1fa8c
color4 = #bd93f9
color5 = #ff79c6
color6 = #8be9fd
color7 = #bbbbbb
color8 = #555555
color9 = #ff5555
color10 = #50fa7b
color11 = #f1fa8c
color12 = #bd93f9
color13 = #ff79c6
color14 = #8be9fd
color15 = #ffffff
```

## Vim Integration

### Essential Vim Settings for Ghostty

Add these to your `~/.vimrc`:

```vim
" ============================================================================
" Ghostty-Specific Vim Configuration
" ============================================================================

" Enable true colors (Ghostty supports this natively)
if has('termguicolors')
  set termguicolors
endif

" Better terminal integration
set ttyfast
set lazyredraw

" Mouse support
set mouse=a

" Better scrolling
set ttymouse=xterm2

" Clipboard integration
if has('clipboard')
  set clipboard=unnamedplus
endif

" Cursor shape in different modes
let &t_SI = "\e[6 q"  " Insert mode: line cursor
let &t_EI = "\e[2 q"  " Normal mode: block cursor
let &t_SR = "\e[4 q"  " Replace mode: underline cursor

" Better escape delay (Ghostty is fast, so we can reduce this)
set timeoutlen=300
set ttimeoutlen=0
```

### Testing Vim Integration

1. **True Colors Test**:
   ```vim
   :set termguicolors
   :colorscheme desert
   ```
   Colors should render correctly.

2. **Clipboard Test**:
   ```vim
   "+yy    " Yank to system clipboard
   ```
   Then paste in another app with `Cmd+V`.

3. **Cursor Shape Test**:
   - Normal mode: Block cursor
   - Press `i`: Line cursor
   - Press `R`: Underline cursor
   - Press `Esc`: Back to block cursor

## Keyboard Shortcuts

### Ghostty Shortcuts (When Not in Vim)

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
| `Cmd+Plus` | Increase font size |
| `Cmd+Minus` | Decrease font size |
| `Cmd+0` | Reset font size |

### Vim Shortcuts (When in Vim)

These work normally in Vim. Ghostty shortcuts are only active when Vim isn't capturing the keys.

## Workflows

### Workflow 1: Single Project

1. Open Ghostty
2. Navigate to project: `cd ~/projects/myproject`
3. Open Vim: `vim .` or `vim file.js`
4. Use Vim normally

### Workflow 2: Multiple Projects with Tabs

1. Open Ghostty
2. `Cmd+T` to open new tab
3. Each tab = different project
4. Switch between tabs: `Cmd+[` / `Cmd+]`

### Workflow 3: Split Pane Workflow

1. Open Ghostty
2. `Cmd+D` to split vertically
3. Left pane: Vim editing code
4. Right pane: Terminal for:
   - Running tests: `npm test`
   - Git commands: `git status`
   - File operations: `ls`, `find`, etc.

### Workflow 4: Vim + Terminal Commands

1. Open Vim in one pane
2. Use `:!` to run commands:
   ```vim
   :!npm test
   :!git status
   :!ls -la
   ```
3. Or use `:terminal` to open terminal buffer in Vim

## Font Recommendations

### For Code with Ligatures

1. **Fira Code** (Recommended)
   ```bash
   brew install --cask font-fira-code
   ```
   - Excellent ligatures
   - Great readability
   - Good for long coding sessions

2. **JetBrains Mono**
   ```bash
   brew install --cask font-jetbrains-mono
   ```
   - Designed for coding
   - Excellent ligatures
   - Very readable

3. **Cascadia Code**
   ```bash
   brew install --cask font-cascadia-code
   ```
   - Microsoft's coding font
   - Good ligatures
   - Modern look

### For Terminal-Only Use

1. **SF Mono** (macOS system font)
   - No installation needed
   - Native macOS feel
   - Good performance

2. **Monaco**
   - Classic Mac font
   - Good readability
   - No ligatures

## Performance Tips

### For Smooth Vim Experience

1. **Disable unnecessary features** if you notice lag:
   ```vim
   set lazyredraw    " Don't redraw during macros
   set ttyfast       " Fast terminal connection
   ```

2. **Optimize scrollback**:
   ```ini
   # In Ghostty config
   scrollback-limit = 5000  # Reduce if needed
   ```

3. **Use appropriate font size**:
   - Too small: Hard to read, eye strain
   - Too large: Less code visible
   - Recommended: 12-16pt depending on screen

### For Large Files

If editing very large files in Vim:

```vim
" Disable syntax highlighting for large files
autocmd BufReadPost * if getfsize(expand("%")) > 10000000 | set syntax=off | endif
```

## Troubleshooting

### Issue: Colors Look Wrong

**Symptoms**: Colors in Vim don't match the colorscheme

**Solution**:
```vim
:set termguicolors
```

Add to `.vimrc`:
```vim
if has('termguicolors')
  set termguicolors
endif
```

### Issue: Font Ligatures Not Showing

**Symptoms**: Code ligatures (like `->`, `=>`) appear as separate characters

**Solution**:
1. Install a font with ligatures:
   ```bash
   brew install --cask font-fira-code
   ```
2. Set in Ghostty config:
   ```ini
   font-family = "Fira Code"
   ```
   **Note**: Ligatures are automatically enabled when using a font that supports them. No separate config option is needed.
3. Restart Ghostty

### Issue: Mouse Not Working in Vim

**Symptoms**: Can't click to position cursor in Vim

**Solution**:
Add to `.vimrc`:
```vim
set mouse=a
```

### Issue: Cursor Shape Not Changing

**Symptoms**: Cursor stays the same in all Vim modes

**Solution**:
Add to `.vimrc`:
```vim
let &t_SI = "\e[6 q"  " Insert: line
let &t_EI = "\e[2 q"  " Normal: block
let &t_SR = "\e[4 q"  " Replace: underline
```

### Issue: Clipboard Not Working

**Symptoms**: `"+yy` doesn't copy to system clipboard

**Solution**:
1. Check Vim clipboard support:
   ```bash
   vim --version | grep clipboard
   ```
   Should show `+clipboard` or `+xterm_clipboard`

2. If not, reinstall Vim:
   ```bash
   brew install vim
   ```

3. Add to `.vimrc`:
   ```vim
   set clipboard=unnamedplus
   ```

### Issue: Slow Scrolling in Vim

**Symptoms**: Vim feels laggy when scrolling

**Solution**:
1. Reduce scrollback in Ghostty config:
   ```ini
   scrollback-limit = 5000
   ```

2. In Vim:
   ```vim
   set lazyredraw
   set ttyfast
   ```

### Issue: Key Repeat Too Fast/Slow

**Symptoms**: Holding keys repeats too fast or slow

**Solution**:
Adjust macOS key repeat settings:
1. System Settings → Keyboard
2. Adjust "Key Repeat" and "Delay Until Repeat"
3. Test in Vim (hold `j` to move down)

## Advanced Configuration

### Custom Key Bindings

Ghostty doesn't support custom key bindings in the config file yet, but you can use macOS system shortcuts or Vim mappings.

### Integration with tmux

Ghostty works great with tmux:

```bash
# Install tmux
brew install tmux

# Use normally
tmux
```

Vim + tmux + Ghostty = powerful combination for remote development.

### Integration with SSH

Ghostty handles SSH connections well. For Vim over SSH:

1. Ensure remote Vim has same colorscheme
2. Use `set termguicolors` on both local and remote
3. Consider using tmux for persistent sessions

## Best Practices

1. **Match Colors**: Use the same color scheme in Ghostty and Vim for visual consistency

2. **Font Size**: Find a comfortable size (usually 12-16pt) and stick with it

3. **Ligatures**: Enable them for better code readability

4. **True Colors**: Always enable `termguicolors` in Vim

5. **Cursor Shape**: Use different cursor shapes for different Vim modes

6. **Tabs**: Use Ghostty tabs for different projects, not Vim tabs

7. **Split Panes**: Use Ghostty splits for terminal + Vim, Vim splits for multiple files

## Resources

- **Ghostty GitHub**: https://github.com/ghostty-org/ghostty
- **Ghostty Documentation**: Check `ghostty --help`
- **Issue Tracker**: https://github.com/ghostty-org/ghostty/issues
- **Fonts**: https://www.nerdfonts.com/ (collection of coding fonts)

## Quick Reference

### Configuration File
```
~/.config/ghostty/config
```

### Reload Configuration
Restart Ghostty (close and reopen)

### Test True Colors
```vim
:set termguicolors
:colorscheme desert
```

### Test Clipboard
```vim
"+yy    " Copy
"+p     " Paste
```

### Test Cursor Shape
- Normal: Block
- Insert (`i`): Line
- Replace (`R`): Underline

---

**Back to**: [00-setup-and-installation.md](./00-setup-and-installation.md) | [README.md](./README.md)
