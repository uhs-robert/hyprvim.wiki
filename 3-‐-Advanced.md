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

```text
yy          -- Yank line to unnamed ("") and yank (0) registers
dd          -- Delete line to unnamed (""), register 0 still has yank
"0p         -- Paste the yanked line (not the deleted one)
"ayy        -- Yank another line to register a
"_dd        -- Delete line without overwriting clipboard
"ap         -- Paste from register a
```

**Note:** Registers are stored in tmpfs and cleared on reboot.

## ✏️ Insert Mode

| Key         | Description          |
| ----------- | -------------------- |
| **I**       | Insert before cursor |
| **A**       | Insert after cursor  |
| **SHIFT+A** | Insert at line end   |
| **SHIFT+I** | Insert at line start |

| Key              | Description                   |
| ---------------- | ----------------------------- |
| **O**            | Open line below               |
| **SHIFT+O**      | Open line above               |
| **CTRL+O**       | Open line below (Shift+Enter) |
| **CTRL SHIFT+O** | Open line above (Shift+Enter) |

**In Insert Mode:**

- Type normally - standard keyboard input
- Press `ESC` to return to NORMAL mode
- All vim navigation is disabled in insert mode

## 🔍 Find

| Key             | Description                       |
| --------------- | --------------------------------- |
| **SLASH**       | Search forward (/)                |
| **SHIFT+SLASH** | Search backward (?)               |
| **SHIFT+8**     | Search word forward (\*)          |
| **SHIFT+3**     | Search word backward              |
| **F**           | Find forward (f)                  |
| **SHIFT+F**     | Find backward (F)                 |
| **T**           | Find till forward (t)             |
| **SHIFT+T**     | Find till backward (T)            |
| **N**           | Find next match (n)               |
| **SHIFT+N**     | Find previous match (N)           |
| **SEMICOLON**   | Repeat find in same direction (;) |
| **COMMA**       | Repeat find in opposite direction |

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

## ⌨️ Command Mode

Press `:` from NORMAL mode to enter COMMAND mode.

Command mode provides powerful window management, workspace navigation, and system control.

See [Commands](https://github.com/uhs-robert/hyprvim/wiki/Commands) for a list of all commands.

<!-- Page Nav -->
<div>
<div align=left><a href="https://github.com/uhs-robert/hyprvim/wiki/3-%E2%80%90-Modes"><i><b><< Previous: Return to Modes</b></i></a></div>
<div align=right><a href="https://github.com/uhs-robert/hyprvim/wiki/4-%E2%80%90-Tips-and-Tricks"><i><b>>> Next:Go to Tips</b></i></a></div>
</div>
<!-- Page Nav -->