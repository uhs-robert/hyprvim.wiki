HyprVim includes many modes from Vim. The goal is to be as faithful as possible for muscle memory from Vim to carry over. But some Hyprland and Desktop-specific conveniences were added for a better experience.

## 👁️ Visual Mode

- **V** - Enter visual mode
- **SHIFT+V** - Enter line-wise visual mode

**In Visual Mode:**

- Use navigation keys (`h`, `j`, `k`, `l`, `w`, `b`, etc.) to extend selection
- Press `y` to yank selection
- Press `d` to delete selection
- Press `c` to change selection (delete and enter insert)
- Press `ESC` to return to NORMAL mode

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

## ⌨️ Command Mode

Press `:` from NORMAL mode to enter COMMAND mode.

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

<!-- Page Nav -->
<div align=right><a href="https://github.com/uhs-robert/hyprvim/wiki/Advanced"><i><b>>> Next:Go to Advanced</b></i></a></div>
<!-- Page Nav -->