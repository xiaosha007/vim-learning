# Lesson 2: Basic Editing

## Overview

Now that you can navigate, let's learn how to actually edit text. This lesson covers entering Insert mode, basic text manipulation, and the fundamental editing commands.

## Entering Insert Mode

Vim starts in Normal mode. To type text, you must enter Insert mode:

| Command | Action |
|---------|--------|
| `i` | Insert before cursor |
| `a` | Append after cursor |
| `I` | Insert at beginning of line |
| `A` | Append at end of line |
| `o` | Open new line below |
| `O` | Open new line above |

**Remember**: Press `Esc` to return to Normal mode!

## Exiting Insert Mode

| Command | Action |
|---------|--------|
| `Esc` | Return to Normal mode |
| `Ctrl+[` | Same as Esc (useful if Esc is far) |

## Basic Text Operations

### Deleting Text

| Command | Action |
|---------|--------|
| `x` | Delete character under cursor |
| `X` | Delete character before cursor |
| `dw` | Delete word (from cursor to end of word) |
| `de` | Delete to end of word |
| `db` | Delete to beginning of word |
| `dd` | Delete entire line |
| `D` | Delete from cursor to end of line |
| `d$` | Delete from cursor to end of line (same as `D`) |
| `d0` | Delete from cursor to beginning of line |
| `d^` | Delete from cursor to first non-blank |

**Key Concept**: `d` is the delete operator. It works with motions!

### The Operator-Motion Pattern

Vim commands follow a pattern: **operator + motion**

- **Operators**: `d` (delete), `c` (change), `y` (yank/copy)
- **Motions**: `w` (word), `e` (end of word), `$` (end of line), etc.

Examples:
- `dw` = delete word
- `de` = delete to end of word
- `d$` = delete to end of line
- `dgg` = delete to beginning of file

### Changing Text (Delete + Insert)

The `c` (change) command deletes and enters Insert mode:

| Command | Action |
|---------|--------|
| `cw` | Change word (delete word, enter Insert mode) |
| `ce` | Change to end of word |
| `cb` | Change to beginning of word |
| `cc` | Change entire line |
| `C` | Change from cursor to end of line |
| `c$` | Change to end of line |
| `c0` | Change to beginning of line |

**Example**: `cw` deletes the word and lets you type a new one immediately.

### Copying (Yanking)

| Command | Action |
|---------|--------|
| `yy` | Yank (copy) entire line |
| `Y` | Yank entire line (same as `yy`) |
| `yw` | Yank word |
| `ye` | Yank to end of word |
| `y$` | Yank to end of line |
| `y0` | Yank to beginning of line |
| `ygg` | Yank to beginning of file |
| `yG` | Yank to end of file |

### Pasting (Putting)

| Command | Action |
|---------|--------|
| `p` | Put (paste) after cursor/line |
| `P` | Put before cursor/line |

**Note**: 
- `p` pastes after the cursor position
- `P` pastes before the cursor position
- For lines, `p` pastes below, `P` pastes above

## Undo and Redo

| Command | Action |
|---------|--------|
| `u` | Undo last change |
| `Ctrl+r` | Redo (undo the undo) |
| `U` | Undo all changes on current line |

**Important**: Vim has unlimited undo (if `undofile` is set in your config).

## Repeating Commands

| Command | Action |
|---------|--------|
| `.` | Repeat last change |
| `;` | Repeat last `f`, `t`, `F`, `T` command |
| `,` | Repeat last `f`, `t`, `F`, `T` in opposite direction |

**Example**: 
1. Delete a word with `dw`
2. Move to another word
3. Press `.` to delete it again

## Working with Multiple Lines

### Line Operations

| Command | Action |
|---------|--------|
| `dd` | Delete line |
| `yy` | Copy line |
| `cc` | Change line |
| `>>` | Indent line right |
| `<<` | Indent line left |
| `==` | Auto-indent line |

### With Counts

You can prefix commands with numbers:

| Command | Action |
|---------|--------|
| `3dd` | Delete 3 lines |
| `5yy` | Copy 5 lines |
| `2cc` | Change 2 lines |
| `4j` | Move down 4 lines |
| `3w` | Move forward 3 words |

**Example**: `5dd` deletes 5 lines starting from the current line.

## Character-Level Operations

### Finding Characters on a Line

| Command | Action |
|---------|--------|
| `f{char}` | Find next occurrence of character on line |
| `F{char}` | Find previous occurrence of character on line |
| `t{char}` | Find next occurrence, move before it |
| `T{char}` | Find previous occurrence, move after it |
| `;` | Repeat last `f`/`F`/`t`/`T` |
| `,` | Repeat in opposite direction |

**Example**: 
- `f;` finds the next semicolon
- `dt;` deletes until (but not including) the semicolon
- `df;` deletes until (and including) the semicolon

## Text Objects

Text objects are powerful - they let you operate on structured text:

### Word Text Objects

| Command | Action |
|---------|--------|
| `diw` | Delete inner word |
| `daw` | Delete a word (including surrounding space) |
| `ciw` | Change inner word |
| `yiw` | Yank inner word |

### Sentence and Paragraph Text Objects

| Command | Action |
|---------|--------|
| `dis` | Delete inner sentence |
| `das` | Delete a sentence |
| `dip` | Delete inner paragraph |
| `dap` | Delete a paragraph |

### Quoted Strings

| Command | Action |
|---------|--------|
| `di"` | Delete inside double quotes |
| `da"` | Delete around double quotes (including quotes) |
| `di'` | Delete inside single quotes |
| `da'` | Delete around single quotes |
| `ci"` | Change inside double quotes |
| `ci'` | Change inside single quotes |

**Example**: 
- `ci"` changes text inside quotes - perfect for editing strings!
- `di(` deletes inside parentheses

### Brackets and Parentheses

| Command | Action |
|---------|--------|
| `di(` or `dib` | Delete inside parentheses |
| `da(` or `dab` | Delete around parentheses |
| `di[` | Delete inside square brackets |
| `di{` or `diB` | Delete inside curly braces |
| `da{` or `daB` | Delete around curly braces |

## Visual Mode

Visual mode lets you select text before operating on it:

| Command | Action |
|---------|--------|
| `v` | Enter Visual mode (character-wise) |
| `V` | Enter Visual line mode |
| `Ctrl+v` | Enter Visual block mode |
| `Esc` or `v` | Exit Visual mode |

### Using Visual Mode

1. Press `v` to start selection
2. Move with navigation keys
3. Press operator (`d`, `c`, `y`) to operate on selection

**Example**: 
- `v` → move with `j` → `d` = delete selected lines
- `V` → select lines → `y` = copy selected lines

## Practice Exercises

### Exercise 1: Basic Editing

Create a file and practice:

```bash
vim editing.txt
```

1. Type `i` to enter Insert mode
2. Type: "Hello world, this is Vim!"
3. Press `Esc`
4. Use `x` to delete characters
5. Use `dw` to delete words
6. Use `dd` to delete lines

### Exercise 2: Change Operations

1. Create text: "The quick brown fox"
2. Position cursor on "quick"
3. Type `cw` and type "slow"
4. Press `Esc`
5. Position on "brown", type `cw`, type "red"

### Exercise 3: Copy and Paste

1. Create 3 lines of text
2. Position on line 1, type `yy`
3. Move to line 3, type `p`
4. Try `5yy` to copy 5 lines

### Exercise 4: Text Objects

Create this code:
```javascript
function hello(name) {
  return "Hello " + name;
}
```

1. Position cursor inside quotes
2. Type `ci"` and change the text
3. Position on `name`, type `ciw` to change it
4. Position inside parentheses, type `ci(` to change parameter

### Exercise 5: Character Finding

Create: `const x = 10; const y = 20;`

1. Position at start
2. Type `f=` to find `=`
3. Type `dt;` to delete until semicolon
4. Type `f;` to find semicolon

## Common Patterns

### Editing a Word
- `ciw` - Change inner word (most common)
- `caw` - Change a word (includes space)

### Editing Inside Quotes
- `ci"` - Change inside double quotes
- `ci'` - Change inside single quotes

### Deleting to Character
- `dt;` - Delete until semicolon
- `df;` - Delete until and including semicolon

### Line Operations
- `dd` then `p` - Move line down
- `dd` then `P` - Move line up
- `yy` then `p` - Duplicate line

## Tips

1. **Use text objects**: They're more precise than motions
2. **Combine operators and motions**: `d` + any motion = delete
3. **Visual mode for complex selections**: Sometimes easier than text objects
4. **Use counts**: `3dw` deletes 3 words
5. **Repeat with `.`**: After making a change, use `.` to repeat

## Common Mistakes

1. **Forgetting to press Esc**: You'll type commands as text!
2. **Using `x` instead of `dw`**: Delete words, not characters
3. **Not using text objects**: `ci"` is better than selecting manually
4. **Overusing Visual mode**: Text objects are often faster

## Summary

You now know:
- ✅ How to enter and exit Insert mode
- ✅ Basic delete operations (`x`, `dw`, `dd`)
- ✅ Change operations (`cw`, `cc`)
- ✅ Copy (`yy`) and paste (`p`)
- ✅ Undo/redo (`u`, `Ctrl+r`)
- ✅ Text objects (`diw`, `ci"`, etc.)
- ✅ Visual mode basics
- ✅ Character finding (`f`, `t`)

## Next Steps

Practice these commands until they're second nature. Then:
➡️ [Lesson 3: Intermediate Commands](./03-intermediate-commands.md)

---

**Key Takeaway**: Vim's power comes from combining operators (`d`, `c`, `y`) with motions and text objects. Master this pattern!
