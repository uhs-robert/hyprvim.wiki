# HyprVim Keybindings Reference

**HyprVim** is a comprehensive vim-style navigation and text editing system for Hyprland. This page documents all available keybindings and commands.

> **Navigation:** [Overview](#overview) • [Navigation](#-navigation) • [Operators](#-operators) • [Visual Mode](#-visual-mode) • [Marks](#-marks) • [Registers](#-registers) • [Command Mode](#-command-mode) • [Find/Search](#-find) • [Replace](#-replace)

---

## Overview

HyprVim uses Hyprland's submap system to implement vim-like modal editing globally across all applications. Features include:

- **Modal navigation** - NORMAL, INSERT, VISUAL, V-LINE modes
- **Count support** - Repeat motions/operators (e.g., `5j`, `3dw`)
- **Text objects** - `iw`, `aw`, `ip`, `ap`
- **Marks** - Jump between locations across workspaces
- **Registers** - Multi-clipboard management
- **Command mode** - Window/workspace management, system control
- **Find/Search** - Interactive search with `f`, `t`, `/`, `?`, `*`, `#`

### Activation

- **Default:** `SUPER + ESCAPE` enters NORMAL mode
- **Exit:** `ESC` returns to NORMAL mode, `ALT + ESCAPE` exits vim mode entirely

---

## 📍 Navigation

### Character Movement

- **H** - Move left (with count)
- **BACKSPACE** - Move left (with count)
- **J** - Move down (with count)
- **K** - Move up (with count)
- **L** - Move right (with count)
- **SHIFT+H** - Jump to line start
- **SHIFT+L** - Jump to line end
- **SHIFT+J** - Move down (with count)
- **SHIFT+K** - Move up (with count)
- **CTRL+H** - Ctrl left (with count)
- **CTRL+J** - Ctrl down (with count)
- **CTRL+K** - Ctrl up (with count)
- **CTRL+L** - Ctrl right (with count)

### Text Movement

- **B** - Move back word (with count)
- **E** - Move to word end (with count)
- **W** - Move forward word (with count)
- **SHIFT+B** - Move back WORD (with count)
- **SHIFT+E** - Move to WORD end (with count)
- **SHIFT+W** - Move forward WORD (with count)
- **SHIFT+BRACKETLEFT** - Jump to paragraph start ({)
- **SHIFT+BRACKETRIGHT** - Jump to paragraph end (})

### Line Movement

- **SHIFT+MINUS** - Jump to first non-blank (^)
- **SHIFT+6** - Jump to first non-blank (^)
- **0** - Jump to line start or append digit
- **SHIFT+4** - Jump to line end ($)

### Page/Document Movement

- **SHIFT+G** - Jump to document end
- **SHIFT+GRAVE** - Jump to document end (~)
- **CTRL+D** - Scroll down half page (with count)
- **CTRL+F** - Scroll down full page (with count)
- **CTRL+U** - Scroll up half page (with count)
- **CTRL+B** - Scroll up full page (with count)

### Go Motions (g prefix)

- **E** - Move to end of previous word (ge)
- **SHIFT+T** - Go to previous tab (gT)
- **T** - Go to next tab (gt)
- **G** - Go to document start (gg)
- **SHIFT+G** - Go to document end (G)
- **H** - Show keybindings help (gh)
- **M** - Show marks list (gm)
- **$HYPRVIM_LEADER+N** - Open editor with selection

---

## 🔢 Counts

Type numbers before motions/operators to repeat them:

- `5j` - Move down 5 lines
- `3dw` - Delete 3 words
- `10w` - Move forward 10 words
- `2dd` - Delete 2 lines
- `4yy` - Yank 4 lines

---

## ✂️ Operators

### Delete

- **SHIFT+D** - Delete to line end
- **SHIFT+X** - Delete char before cursor (with count)
- **X** - Delete char under cursor (with count)

### Change (Delete and enter insert)

- **SHIFT+C** - Change to line end

### Yank (Copy)

- **P** - Paste after cursor
- **SHIFT+P** - Paste before cursor

### Operator + Motion

### Text Objects

Text objects allow you to operate on semantic units:

- `iw` - **Inner word** (word without surrounding whitespace)
- `aw` - **Around word** (word with surrounding whitespace)
- `ip` - **Inner paragraph** (paragraph without blank lines)
- `ap` - **Around paragraph** (paragraph with blank lines)

**Example usage:**

```
dw      - Delete word (from cursor to end)
3dw     - Delete 3 words
dd      - Delete line
d$      - Delete to end of line
diw     - Delete inner word (entire word under cursor)
daw     - Delete around word (word + whitespace)
ciw     - Change inner word (delete and enter insert)
caw     - Change around word
yy      - Yank (copy) line
yiw     - Yank inner word
```

---

## ↹ Indent

- **SHIFT+PERIOD** - Indent line (>)
- **SHIFT+COMMA** - Unindent line (<)

---

## 👁️ Visual Mode

- **V** - Enter visual mode
- **SHIFT+V** - Enter line-wise visual mode

**In Visual Mode:**

- Use navigation keys (`h`, `j`, `k`, `l`, `w`, `b`, etc.) to extend selection
- Press `y` to yank selection
- Press `d` to delete selection
- Press `c` to change selection (delete and enter insert)
- Press `ESC` to return to NORMAL mode

---

## 📌 Marks

Marks allow you to save and jump to specific locations across workspaces and monitors.

### Mark Management

- **Set mark:** `m<letter>` - Save current position (e.g., `ma`, `mb`, `m1`)
- **Jump to mark:** `` `<letter> `` - Jump to saved position (e.g., `` `a ``, `` `b ``)
- **List marks:** `gm` - View all saved marks
- **Delete mark:** `dm<letter>` - Remove specific mark (e.g., `dma`)
- **Clear all marks:** `dm` + **Backspace** - Remove all marks

### Supported Marks

- `a-z` - Lowercase letter marks
- `A-Z` - Uppercase letter marks
- `0-9` - Number marks

**Example workflow:**

```
ma          - Set mark 'a' at current location
(navigate elsewhere, switch workspaces)
`a          - Jump back to mark 'a'
gm          - List all marks
dma         - Delete mark 'a'
```

**Note:** Marks are stored in tmpfs and cleared on reboot.

---

## 📋 Registers

Registers provide vim-like multi-clipboard management for storing and retrieving text.

### Using Registers

Prefix any yank, delete, or paste operation with `"<register>`:

- `"ayy` - Yank current line to register **a**
- `"add` - Delete line to register **a**
- `"ap` - Paste from register **a**

### Special Registers

| Register | Name       | Description                                   |
| -------- | ---------- | --------------------------------------------- |
| `""`     | Unnamed    | Default register, syncs with system clipboard |
| `"0`     | Yank       | Last yanked text, preserved during deletes    |
| `"_`     | Black Hole | Delete without affecting clipboard            |
| `"/`     | Search     | Last search term (read-only)                  |
| `"a-z`   | Named      | User-defined storage registers                |
| `"1-9`   | Numbered   | Available for additional storage              |

### Register Workflow Example

```
yy          - Yank line to unnamed ("") and yank (0) registers
dd          - Delete line to unnamed (""), register 0 still has yank
"0p         - Paste the yanked line (not the deleted one)
"ayy        - Yank another line to register a
"_dd        - Delete line without overwriting clipboard
"ap         - Paste from register a
```

**Note:** Registers are stored in tmpfs and cleared on reboot.

---

## ✏️ Insert Mode

- **I** - Insert before cursor
- **A** - Insert after cursor
- **SHIFT+A** - Insert at line end
- **SHIFT+I** - Insert at line start
- **O** - Open line below
- **SHIFT+O** - Open line above
- **CTRL+O** - Open line below (Shift+Enter)
- **CTRL SHIFT+O** - Open line above (Shift+Enter)

**In Insert Mode:**

- Type normally - standard keyboard input
- Press `ESC` to return to NORMAL mode
- All vim navigation is disabled in insert mode

---

## 🔍 Find

- **SLASH** - Search forward (/)
- **SHIFT+SLASH** - Search backward (?)
- **SHIFT+8** - Search word forward (\*)
- **SHIFT+3** - Search word backward
- **F** - Find forward (f)
- **SHIFT+F** - Find backward (F)
- **T** - Find till forward (t)
- **SHIFT+T** - Find till backward (T)
- **N** - Find next match (n)
- **SHIFT+N** - Find previous match (N)
- **SEMICOLON** - Repeat find in same direction (;)
- **COMMA** - Repeat find in opposite direction

### Interactive Find Operations

- `/` - Search forward (opens input dialog)
- `?` - Search backward (opens input dialog)
- `f` - Find character forward (opens input dialog)
- `F` - Find character backward (opens input dialog)
- `t` - Till character forward (opens input dialog)
- `T` - Till character backward (opens input dialog)
- `*` - Search forward for word under cursor
- `#` - Search backward for word under cursor
- `n` - Next match (in search direction)
- `N` - Previous match (opposite direction)

### Configuration

Set `HYPRVIM_PROMPT` environment variable to choose input tool:

```bash
$HYPRVIM_PROMPT = wofi  # or rofi, tofi, fuzzel, dmenu, zenity, kdialog
```

Auto-detection order: rofi → wofi → tofi → fuzzel → dmenu → zenity → kdialog

---

## ⌨️ Command Mode

Command mode provides powerful window management, workspace navigation, and system control.

### File Operations

| Command | Description                                 |
| ------- | ------------------------------------------- |
| `:w`    | Save file (Ctrl+S)                          |
| `:wq`   | Save and quit                               |
| `:q`    | Quit window (allows app to prompt for save) |
| `:q!`   | Force quit window (kill immediately)        |
| `:qa`   | Quit all windows in current workspace       |
| `:qa!`  | Force quit all windows in current workspace |

### Window Management

| Command                  | Description                            |
| ------------------------ | -------------------------------------- |
| `:split`, `:sp`          | Split window horizontally              |
| `:vsplit`, `:vsp`, `:vs` | Split window vertically                |
| `:only`                  | Close all other windows (keep current) |

### Window States

| Command              | Description                  |
| -------------------- | ---------------------------- |
| `:float`, `:f`       | Toggle floating mode         |
| `:fullscreen`, `:fs` | Toggle fullscreen            |
| `:pin`               | Pin window to all workspaces |
| `:center`, `:c`      | Center floating window       |
| `:pseudo`            | Toggle pseudo-tiling         |

### Workspace Navigation

| Command        | Description                                |
| -------------- | ------------------------------------------ |
| `:tabn`, `:tn` | Next workspace                             |
| `:tabp`, `:tp` | Previous workspace                         |
| `:ws <num>`    | Switch to workspace number (e.g., `:ws 3`) |
| `:move <num>`  | Move window to workspace (e.g., `:move 5`) |

### System Control

| Command         | Description            |
| --------------- | ---------------------- |
| `:reload`, `:r` | Reload Hyprland config |
| `:lock`         | Lock screen            |
| `:logout`       | Exit Hyprland          |

### Visual

| Command            | Description                                       |
| ------------------ | ------------------------------------------------- |
| `:opacity <value>` | Set window opacity 0.0-1.0 (e.g., `:opacity 0.8`) |

### App Launching

| Command       | Description               |
| ------------- | ------------------------- |
| `:e`, `:edit` | Open application launcher |
| `:term`, `:t` | Open terminal             |

### Utilities

| Command       | Description                              |
| ------------- | ---------------------------------------- |
| `:help`, `:h` | Show keybindings help                    |
| `:%s`, `:s`   | Open native find/replace dialog (Ctrl+H) |

### Command Examples

```
:w              - Save current file
:wq             - Save and close window
:float          - Toggle floating mode for current window
:ws 3           - Switch to workspace 3
:move 5         - Move current window to workspace 5
:opacity 0.7    - Set window to 70% opacity
:reload         - Reload Hyprland configuration
```

---

## 🔄 Replace

- **R** - Replace character (r<char>)
- **SHIFT+R** - Replace forward (R)

### Replace Operations

| Key        | Description                                             |
| ---------- | ------------------------------------------------------- |
| `r<char>`  | Replace character under cursor instantly (no prompt)    |
| `5r<char>` | Replace 5 characters with same character (prompts once) |
| `R`        | Replace forward with string (prompts for text)          |

### Examples

```
rx              - Replace current character with 'x'
5ra             - Replace next 5 characters with 'aaaaa'
R → "hello"     - Replace next 5 characters with "hello"
```

---

## ✏️ Full Editor Access

- **$HYPRVIM_LEADER+N** - Open editor with selection

### Opening Full Vim/Neovim

Opens vim/nvim in a floating window for advanced editing:

- Automatically grabs selected text (if any)
- Edit with full vim features and your personal config
- On save (`:w`), pastes content back to focused window
- Perfect for complex form fields, multi-line edits, or syntax highlighting

### Configuration

```bash
$HYPRVIM_EDITOR = nvim  # or vim
```

**Flags:**

- `--ask-ext` - Prompt for file extension (enables syntax highlighting)
- `--keystroke-mode` - For terminals that don't accept clipboard paste

---

## ↩️ Undo/Redo

- **U** - Undo
- **CTRL+R** - Redo

**Note:** Undo/redo depends on application support for Ctrl+Z / Ctrl+Y.

---

## 🚪 Exiting

| Key                     | Description                                     |
| ----------------------- | ----------------------------------------------- |
| `ESC`                   | Return to NORMAL mode from any mode             |
| `$HYPRVIM_LEADER + ESC` | Exit vim mode entirely (back to Hyprland)       |
| `ALT + ESC`             | Emergency exit (panic button, always available) |

---

## 💡 Tips & Tricks

### Combining Features

- **Counts + Motions:** `5j`, `3w`, `10k`
- **Counts + Operators:** `3dd` (delete 3 lines), `5yy` (yank 5 lines)
- **Operators + Motions:** `d3w` (delete 3 words), `c$` (change to end of line)
- **Operators + Text Objects:** `diw` (delete inner word), `ciw` (change inner word)
- **Registers + Operations:** `"ayy` (yank to register a), `"ap` (paste from register a)
- **Marks + Navigation:** `ma` (set mark), `` `a `` (jump to mark)

### Common Workflows

**Editing with registers:**

```
"ayy        - Yank line to register a
(move cursor)
"ap         - Paste from register a
```

**Cross-workspace navigation:**

```
ma          - Mark current position as 'a'
:ws 3       - Switch to workspace 3
(do work)
`a          - Jump back to mark 'a' (restores workspace)
```

**Window management:**

```
:split      - Split window
:float      - Make it float
:center     - Center it
:opacity 0.9 - Add transparency
```

### Advanced Features

- **Marks work across workspaces and monitors** - Set a mark in one workspace, jump to it from another
- **Register 0 preserves yanks** - Yank text, delete something, paste the yank with `"0p`
- **Black hole register** - Delete without affecting clipboard using `"_d`
- **Command mode after behavior** - Configure whether commands return to NORMAL or exit vim mode

---

## Configuration

HyprVim can be customized via `~/.config/hypr/hyprvim/settings.conf`:

```bash
# Leader key (default: SUPER)
$HYPRVIM_LEADER = SUPER
$HYPRVIM_ACTIVATE = ESCAPE

# Prompt tool (auto-detects if empty)
$HYPRVIM_PROMPT = wofi  # or rofi, tofi, fuzzel, dmenu

# Editor for :e command
$HYPRVIM_EDITOR = nvim  # or vim

# Lock command
$HYPRVIM_LOCK = hyprlock  # or swaylock, gtklock

# Terminal
$HYPRVIM_TERMINAL = kitty --class floating-help -e

# Mark notifications (1 = enabled)
$HYPRVIM_MARK_NOTIFY = 1

# Debug mode (1 = enabled)
$HYPRVIM_DEBUG =
```

---

## Resources

- **GitHub:** [HyprVim Repository](https://github.com/yourusername/hyprvim)
- **Help Viewer:** Press `gh` in NORMAL mode or use `:help` in command mode
- **Issues:** Report bugs or request features on GitHub

---

**Generated by:** `scripts/generate-wiki-docs.sh`
