# Lesson 3: Intermediate Commands

## Overview

Now that you know the basics, let's level up with more powerful commands and techniques that will significantly speed up your editing.

## Advanced Text Objects

### More Text Objects

| Command | Action |
|---------|--------|
| `dit` | Delete inside HTML/XML tag |
| `dat` | Delete around HTML/XML tag |
| `cit` | Change inside tag |
| `di{` | Delete inside `{}` |
| `da{` | Delete around `{}` |
| `di[` | Delete inside `[]` |
| `di(` | Delete inside `()` |

**Example**: In `<div>content</div>`, `cit` changes "content".

### Custom Text Objects (with plugins)

With plugins, you can get text objects for:
- Functions: `dif` (delete inside function)
- Classes: `dic` (delete inside class)
- Comments: `dac` (delete a comment)

## Advanced Search and Replace

### Search and Replace

| Command | Action |
|---------|--------|
| `:%s/old/new/` | Replace first occurrence per line |
| `:%s/old/new/g` | Replace all occurrences |
| `:%s/old/new/gc` | Replace with confirmation |
| `:s/old/new/` | Replace in current line |
| `:s/old/new/g` | Replace all in current line |

**Examples**:
- `:%s/foo/bar/g` - Replace all "foo" with "bar"
- `:%s/foo/bar/gc` - Replace with confirmation (y/n/a/q)
- `:5,10s/foo/bar/g` - Replace in lines 5-10

### Search Patterns (Regex)

Vim uses regex for search:

| Pattern | Meaning |
|---------|---------|
| `^` | Start of line |
| `$` | End of line |
| `.` | Any character |
| `\*` | Zero or more of previous |
| `\+` | One or more of previous |
| `\{n,m}` | Between n and m occurrences |
| `\d` | Digit |
| `\w` | Word character |
| `\s` | Whitespace |

**Example**: `:%s/^\s\+//` removes leading whitespace from all lines.

### Search History

| Command | Action |
|---------|--------|
| `/` then `↑`/`↓` | Navigate search history |
| `:history /` | View search history |
| `q/` | Open search history window |

## Macros

Macros let you record and replay sequences of commands - incredibly powerful!

### Recording Macros

| Command | Action |
|---------|--------|
| `q{register}` | Start recording to register |
| `q` | Stop recording |

**Example**: `qa` starts recording to register `a`, `q` stops.

### Playing Macros

| Command | Action |
|---------|--------|
| `@{register}` | Play macro from register |
| `@@` | Repeat last macro |
| `{count}@{register}` | Play macro count times |

**Example**: `@a` plays macro `a`, `10@a` plays it 10 times.

### Macro Workflow

1. **Record**: `qa` (start recording to register `a`)
2. **Perform actions**: Do your editing
3. **Stop**: `q` (stop recording)
4. **Replay**: `@a` (play macro)

**Tip**: Use `qq` to record to register `q`, then `@@` to repeat easily.

### Editing Macros

1. `"ap` - Paste macro from register `a`
2. Edit the text
3. `"ayy` - Yank the line back into register `a`

### Useful Macro Patterns

**Add semicolon to end of line**:
```
qa
A;
<Esc>
j
q
```

**Comment out lines** (depends on file type):
```
qa
I//
<Esc>
j
q
```

## Registers

Vim has multiple clipboards called "registers":

### Named Registers

| Command | Action |
|---------|--------|
| `"ayy` | Yank to register `a` |
| `"ap` | Paste from register `a` |
| `"a5yy` | Yank 5 lines to register `a` |

**Registers**: `a-z` (lowercase overwrites, uppercase appends)

### Special Registers

| Register | Content |
|----------|---------|
| `"` | Last yank/delete (default) |
| `0` | Last yank only |
| `1-9` | Last 9 deletes |
| `+` | System clipboard (requires `+clipboard`) |
| `*` | Primary selection (X11) |
| `_` | Black hole (deletes without saving) |
| `/` | Last search pattern |

**Example**: `"+yy` copies to system clipboard, `"+p` pastes from it.

### Viewing Registers

| Command | Action |
|---------|--------|
| `:reg` | View all registers |
| `:reg a` | View register `a` |

## Marks

We covered basic marks in Lesson 1. Here are advanced uses:

### Local and Global Marks

| Mark | Type | Scope |
|------|------|-------|
| `a-z` | Local | Current file |
| `A-Z` | Global | Across files |
| `0-9` | Numbered | Last 10 positions |

**Example**: 
- `ma` sets local mark
- `mA` sets global mark (works across files)

### Using Marks with Operators

| Command | Action |
|---------|--------|
| `d'a` | Delete from cursor to mark `a` |
| `y'a` | Yank from cursor to mark `a` |
| `:'a,'b s/old/new/g` | Search/replace between marks |

## Windows and Buffers

### Windows (Splits)

| Command | Action |
|---------|--------|
| `:sp` or `:split` | Split horizontally |
| `:vsp` or `:vsplit` | Split vertically |
| `Ctrl+w s` | Split horizontally |
| `Ctrl+w v` | Split vertically |
| `Ctrl+w w` | Switch between windows |
| `Ctrl+w h/j/k/l` | Move to window |
| `Ctrl+w q` | Close window |
| `Ctrl+w =` | Make windows equal size |
| `Ctrl+w +` | Increase height |
| `Ctrl+w -` | Decrease height |
| `Ctrl+w >` | Increase width |
| `Ctrl+w <` | Decrease width |

### Buffers

| Command | Action |
|---------|--------|
| `:e file` | Edit file (opens in buffer) |
| `:bnext` or `:bn` | Next buffer |
| `:bprev` or `:bp` | Previous buffer |
| `:bfirst` or `:bf` | First buffer |
| `:blast` or `:bl` | Last buffer |
| `:bdelete` or `:bd` | Delete buffer |
| `:buffers` or `:ls` | List buffers |
| `:b {number}` | Switch to buffer number |
| `:b {name}` | Switch to buffer by name |

**Tip**: Use `:ls` to see buffers, then `:b 2` to switch to buffer 2.

## Tabs

| Command | Action |
|---------|--------|
| `:tabnew` or `:tabe` | New tab |
| `:tabclose` or `:tabc` | Close tab |
| `:tabnext` or `gt` | Next tab |
| `:tabprev` or `gT` | Previous tab |
| `:tabs` | List tabs |
| `:tabfirst` | First tab |
| `:tablast` | Last tab |

## Folds

Folds let you collapse sections of code:

| Command | Action |
|---------|--------|
| `zf{motion}` | Create fold |
| `zo` | Open fold |
| `zc` | Close fold |
| `za` | Toggle fold |
| `zR` | Open all folds |
| `zM` | Close all folds |

**Example**: `zfap` folds a paragraph, `zf}` folds to next `}`.

## Advanced Movement

### Jumping to Matching Brackets

| Command | Action |
|---------|--------|
| `%` | Jump to matching bracket/parenthesis/brace |

**Example**: On `(`, press `%` to jump to matching `)`.

### Jumping to Specific Characters

| Command | Action |
|---------|--------|
| `f{char}` | Find next char on line |
| `F{char}` | Find previous char on line |
| `t{char}` | Find next char, move before it |
| `T{char}` | Find previous char, move after it |

### Jump Lists

Vim tracks your jumps:

| Command | Action |
|---------|--------|
| `Ctrl+o` | Go to older position |
| `Ctrl+i` or `Tab` | Go to newer position |
| `:jumps` | View jump list |

**Jumps occur with**: `G`, `gg`, `/`, `?`, `n`, `N`, `%`, `(`, `)`, `{`, `}`, etc.

## Command-Line Mode Tricks

### Command History

| Command | Action |
|---------|--------|
| `:` then `↑`/`↓` | Navigate command history |
| `q:` | Open command history window |
| `:history :` | View command history |

### Command Completion

| Key | Action |
|-----|--------|
| `Tab` | Complete command/filename |
| `Ctrl+d` | Show all completions |
| `Ctrl+n`/`Ctrl+p` | Next/previous completion |

### Ranges

| Range | Meaning |
|------|---------|
| `:5` | Line 5 |
| `:5,10` | Lines 5-10 |
| `:.` | Current line |
| `:$` | Last line |
| `:%` | All lines |
| `:'a,'b` | Between marks `a` and `b` |
| `:/pattern/` | Next line matching pattern |

**Examples**:
- `:5,10d` - Delete lines 5-10
- `:.,+5d` - Delete current line and next 5
- `:'a,'bs/old/new/g` - Replace between marks

## Practice Exercises

### Exercise 1: Search and Replace

Create a file with repeated words:
```
foo bar foo
baz foo qux
foo foo foo
```

1. `:%s/foo/bar/g` - Replace all
2. `:%s/foo/bar/gc` - Replace with confirmation
3. `:1,2s/foo/bar/g` - Replace in lines 1-2

### Exercise 2: Macros

Create 10 lines of similar code:
```javascript
function test1() {}
function test2() {}
// ... etc
```

1. Record macro: `qa`
2. `I// ` (comment out line)
3. `j` (next line)
4. `q` (stop)
5. `9@a` (apply to remaining 9 lines)

### Exercise 3: Registers

1. `"ayy` - Copy line to register `a`
2. `"byy` - Copy another line to register `b`
3. `"ap` - Paste from `a`
4. `"bp` - Paste from `b`
5. `:reg` - View all registers

### Exercise 4: Windows

1. `:vsp file2.txt` - Split vertically
2. `Ctrl+w w` - Switch windows
3. `Ctrl+w =` - Equalize sizes
4. `:q` - Close window

### Exercise 5: Buffers

1. `:e file1.txt`
2. `:e file2.txt`
3. `:ls` - List buffers
4. `:b 1` - Switch to buffer 1
5. `:bn` - Next buffer

## Tips

1. **Macros for repetitive tasks**: If you do something 3+ times, record a macro
2. **Use registers**: Don't lose your last yank with `"0`
3. **Windows for related files**: Keep related files in splits
4. **Buffers for many files**: Use buffers when you have many files
5. **Marks for navigation**: Set marks at important locations

## Common Patterns

### Refactoring a Variable Name
1. `*` - Search for word
2. `cw` - Change word
3. Type new name
4. `n` - Next occurrence
5. `.` - Repeat change

### Adding to Multiple Lines
1. `Ctrl+v` - Visual block
2. Select lines
3. `I` - Insert at start
4. Type text
5. `Esc` - Applied to all lines!

### Commenting Code
1. `Ctrl+v` - Visual block
2. Select lines
3. `I` - Insert
4. Type `//` (or `#` for Python)
5. `Esc`

## Summary

You now know:
- ✅ Advanced text objects
- ✅ Search and replace with regex
- ✅ Macros for automation
- ✅ Registers for multiple clipboards
- ✅ Windows and buffers
- ✅ Tabs
- ✅ Folds
- ✅ Advanced movement
- ✅ Command-line tricks

## Next Steps

Practice these intermediate commands. They'll dramatically speed up your editing:
➡️ [Lesson 4: Advanced Features](./04-advanced-features.md)

---

**Key Takeaway**: Macros and registers are game-changers. Learn to use them for repetitive tasks!
