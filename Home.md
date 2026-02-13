# Overview

**HyprVim** brings the power of Vim keybindings and motions to your entire Hyprland desktop environment.

Built on Hyprland’s native submap system, uses standard keyboard shortcut macros to emulate Vim-style navigation and text editing.

This Wiki documents how to use HyprVim, configuration, all available keybindings and commands, and how to use those commands outside of HyprVim as well. Think of this as your man page.

## Features
- **🚦 Vim Modes** - NORMAL, INSERT, VISUAL, V-LINE, and COMMAND modes
- **🧭 Navigation** - Character (`hjkl`), word (`w/b/e`), line (`0/$`), paragraph (`{}`), page (`Ctrl+d/u`), document (`gg/G`)
- **✂️ Operators** - Delete (`d`), change (`c`), yank (`y`) with motion and text object support
- **📝 Text Objects** - Inner/around word (`iw/aw`), inner/around paragraph (`ip/ap`)
- **🔢 Count Support** - Repeat any motion or operator (e.g., `5j`, `3dw`, `2yy`)
- **📌 Marks** - Save and jump to positions across workspaces/monitors (`m{mark}`, `` `{mark} ``)
- **📋 Registers** - Multi-clipboard with named (`"a-z`) and special registers (`"0`, `"_`, `"/`)
- **🔍 Find/Search** - Interactive search (`/`, `?`, `f`, `t`, `*`, `#`) with next/previous (`n/N`)
- **🔄 Replace** - Character (`r`) and string replacement (`R`)
- **↩️ Undo/Redo** - Standard undo/redo (`u`, `Ctrl+r`)
- **⌨️ Command Mode** - Execute commands (`:w`, `:q`, `:split`, `:float`, `:workspace`, `:reload`, etc.)
- **Open Vim/Nvim Anywhere** - Press `$HYPRVIM_LEADER + N` to open selected text in Vim/Nvim for complex editing. Save/close to paste.

> [!WARNING]
> Just like real Vim, you also need to know how to exit HyprVim: press `$HYPRVIM_LEADER + ESC` or `ALT+ESC`

## Configuration

HyprVim can be customized via `~/.config/hypr/hyprvim/settings.conf`:

> [!TIP]
> Copy the [./settings.conf.example](https://github.com/uhs-robert/hyprvim/blob/main/settings.conf.example) and rename it to `settings.conf` to get started quickly. All configuration operations are explained in that file.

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

> [!NOTE]
> For further customization, see extras: [waybar hyprsubmap indicator](https://github.com/uhs-robert/hyprvim/tree/main/extras/waybar), [keyboard-driven mouse control](https://github.com/uhs-robert/hyprvim/tree/main/extras/wl-kbptr), [other hyprland submaps](https://github.com/uhs-robert/hyprvim/tree/main/extras/hyprland-basics), [web browser Vim navigation](https://github.com/uhs-robert/hyprvim/tree/main/extras/vimium), and [even more](https://github.com/uhs-robert/hyprvim/tree/main/extras).

## Resources

- **GitHub:** [HyprVim Repository](https://github.com/yourusername/hyprvim)
- **Help Viewer:** Press `gh` in NORMAL mode or use `:help` in command mode
- **Issues:** Report bugs or request features on GitHub

<div align=right><a href="https://github.com/uhs-robert/hyprvim/wiki/Basics"><i>>> Next: Go to Basics</i></a></div>