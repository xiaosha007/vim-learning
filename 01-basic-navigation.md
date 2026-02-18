# Lesson 1: Basic Navigation

## Overview

This lesson covers the fundamental concepts of Vim and how to move around in a file. Understanding Vim's modal nature is crucial before learning editing commands.

## Understanding Vim Modes

Vim is a **modal editor** - it has different modes for different tasks:

1. **Normal Mode** (default): Navigate and execute commands
2. **Insert Mode**: Type text like a normal editor
3. **Visual Mode**: Select text
4. **Command Mode**: Execute commands (like `:w` to save)

**Key Concept**: You'll spend most of your time in Normal mode, only entering Insert mode to type.

## Entering and Exiting Vim

### Opening Files

```bash
# Open a file
vim filename.txt

# Open multiple files
vim file1.txt file2.txt

# Open Vim without a file
vim
```

### Exiting Vim

This is the #1 question beginners ask! Here are the ways:

| Command | Action |
|---------|--------|
| `:q` | Quit (fails if unsaved changes) |
| `:q!` | Quit without saving (discard changes) |
| `:wq` | Write (save) and quit |
| `:x` | Save and quit (same as `:wq`) |
| `ZZ` | Save and quit (Normal mode, no colon) |
| `ZQ` | Quit without saving (Normal mode) |

**Remember**: `:q!` is your emergency exit!

## Basic Movement Commands

Vim uses the keyboard for navigation. Forget the arrow keys - use these instead:

### Character Movement

| Key | Action |
|-----|--------|
| `h` | Move left |
| `l` | Move right |
| `j` | Move down |
| `k` | Move up |

**Mnemonic**: `h` and `l` are on the left/right, `j` has a hook pointing down, `k` points up.

### Word Movement

| Command | Action |
|---------|--------|
| `w` | Move to beginning of next word |
| `W` | Move to beginning of next WORD (ignores punctuation) |
| `e` | Move to end of current/next word |
| `E` | Move to end of current/next WORD |
| `b` | Move to beginning of previous word |
| `B` | Move to beginning of previous WORD |

**Practice**: Navigate through this sentence using `w`, `e`, and `b`.

### Line Movement

| Command | Action |
|---------|--------|
| `0` | Move to beginning of line |
| `^` | Move to first non-blank character |
| `$` | Move to end of line |
| `g_` | Move to last non-blank character |

### Screen Movement

| Command | Action |
|---------|--------|
| `H` | Move to top of screen (High) |
| `M` | Move to middle of screen (Middle) |
| `L` | Move to bottom of screen (Low) |
| `gg` | Move to beginning of file |
| `G` | Move to end of file |
| `{number}G` | Move to line number (e.g., `42G` goes to line 42) |
| `{number}gg` | Same as above (e.g., `42gg`) |

### Scrolling

| Command | Action |
|---------|--------|
| `Ctrl+f` | Scroll forward (page down) |
| `Ctrl+b` | Scroll backward (page up) |
| `Ctrl+d` | Scroll down half page |
| `Ctrl+u` | Scroll up half page |
| `Ctrl+e` | Scroll down one line |
| `Ctrl+y` | Scroll up one line |

## Using Line Numbers

With `set number` in your config, you can:

- Jump to a line: `42G` or `42gg`
- See your current position in the status line
- Use relative numbers (`set relativenumber`) for easier relative jumps

## Search and Navigation

### Basic Search

| Command | Action |
|---------|--------|
| `/pattern` | Search forward for pattern |
| `?pattern` | Search backward for pattern |
| `n` | Next match |
| `N` | Previous match |
| `*` | Search forward for word under cursor |
| `#` | Search backward for word under cursor |

**Example**:
1. Type `/function` and press Enter
2. Press `n` to go to next occurrence
3. Press `N` to go to previous occurrence

### Search Tips

- Use `\c` for case-insensitive: `/pattern\c`
- Use `\C` for case-sensitive: `/pattern\C`
- Clear highlight: `:noh` or `:nohlsearch`

## Marks and Jumps

Vim remembers positions you've visited:

| Command | Action |
|---------|--------|
| `ma` | Set mark 'a' at current position |
| `'a` | Jump to mark 'a' |
| `` `a `` | Jump to exact position of mark 'a' |
| `''` | Jump to previous position |
| `` `` `` | Jump to previous position (same as `''`) |
| `Ctrl+o` | Go to older position in jump list |
| `Ctrl+i` | Go to newer position in jump list |

**Special Marks**:
- `''` - Last position before jump
- `` ` `` - Last edit position
- `[` - Start of last change
- `]` - End of last change

## Practice Exercises

Create a test file and practice:

```bash
vim practice.txt
```

### Exercise 1: Basic Movement
1. Type some text (we'll learn how in the next lesson)
2. Use `h`, `j`, `k`, `l` to move around
3. Use `w`, `e`, `b` to move by words
4. Use `0` and `$` to move to line ends

### Exercise 2: Line Navigation
1. Create a file with 20+ lines
2. Use `gg` to go to top
3. Use `G` to go to bottom
4. Use `42G` to jump to line 42
5. Use `H`, `M`, `L` to move within screen

### Exercise 3: Search
1. Create a file with repeated words
2. Use `/word` to search
3. Use `n` and `N` to navigate matches
4. Use `*` to search for word under cursor

## Common Mistakes

1. **Using arrow keys**: Train yourself to use `h`, `j`, `k`, `l`
2. **Trying to type in Normal mode**: Remember to press `i` first
3. **Forgetting you're in Insert mode**: Press `Esc` to return to Normal mode
4. **Not using word movement**: `w` and `e` are faster than `l` repeated

## Tips for Building Muscle Memory

1. **Disable arrow keys temporarily** (add to `.vimrc`):
   ```vim
   " Disable arrow keys (force learning hjkl)
   noremap <Up> <Nop>
   noremap <Down> <Nop>
   noremap <Left> <Nop>
   noremap <Right> <Nop>
   ```

2. **Practice daily**: Even 10 minutes helps
3. **Use Vim for real work**: Don't just practice - use it
4. **Start slow**: Accuracy before speed

## Keyboard Layout Consideration

If you're using a non-QWERTY layout, you might want to remap keys. However, most Vim users stick with the standard mappings even on different layouts for consistency.

## Summary

You now know:
- ✅ How to open and exit Vim
- ✅ Basic character movement (`h`, `j`, `k`, `l`)
- ✅ Word movement (`w`, `e`, `b`)
- ✅ Line movement (`0`, `$`, `gg`, `G`)
- ✅ Screen movement (`H`, `M`, `L`)
- ✅ Search (`/`, `?`, `n`, `N`)
- ✅ Marks and jumps

## Next Steps

Practice these movements until they feel natural. Then move to:
➡️ [Lesson 2: Basic Editing](./02-basic-editing.md)

---

**Key Takeaway**: Vim is about efficiency. Learning these movements now will make editing much faster later.
