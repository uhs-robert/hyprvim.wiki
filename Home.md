# Overview

**HyprVim** is a comprehensive vim-style navigation and text editing system for Hyprland. This Wiki documents all available keybindings and commands.

HyprVim uses Hyprland's submap system to implement vim-like modal editing globally across all applications. 

## Features

- **Modal navigation** - NORMAL, INSERT, VISUAL, V-LINE modes
- **Count support** - Repeat motions/operators (e.g., `5j`, `3dw`)
- **Text objects** - `iw`, `aw`, `ip`, `ap`
- **Marks** - Jump between locations across workspaces
- **Registers** - Multi-clipboard management
- **Command mode** - Window/workspace management, system control
- **Find/Search** - Interactive search with `f`, `t`, `/`, `?`, `*`, `#`

## Configuration

HyprVim can be customized via `~/.config/hypr/hyprvim/settings.conf`:

> [!TIP]
> Copy the `./settings.conf.example` and rename it to get started quickly.

```bash
## Leader key (default: SUPER)
$HYPRVIM_LEADER = SUPER
$HYPRVIM_ACTIVATE = ESCAPE

## Prompt tool (auto-detects if empty)
$HYPRVIM_PROMPT = wofi  # or rofi, tofi, fuzzel, dmenu

## Editor for :e command
$HYPRVIM_EDITOR = nvim  # or vim

## Lock command
$HYPRVIM_LOCK = hyprlock  # or swaylock, gtklock

## Terminal
$HYPRVIM_TERMINAL = kitty --class floating-help -e

## Mark notifications (1 = enabled)
$HYPRVIM_MARK_NOTIFY = 1

## Debug mode (1 = enabled)
$HYPRVIM_DEBUG =
```

## Resources

- **GitHub:** [HyprVim Repository](https://github.com/yourusername/hyprvim)
- **Help Viewer:** Press `gh` in NORMAL mode or use `:help` in command mode
- **Issues:** Report bugs or request features on GitHub

<div align=right><a href="https://github.com/uhs-robert/hyprvim/wiki/Basics"><i>>> Next: Go to Basics</i></a></div>