## Configuration

HyprVim can be customized via `~/.config/hypr/hyprvim/settings.conf`:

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

> [!TIP]
> Copy the [./settings.conf.example](https://github.com/uhs-robert/hyprvim/blob/main/settings.conf.example) and rename it to `settings.conf` to get started quickly. All configuration operations are explained in that file.

## Advanced

You can customize even more in the Extras!

> [!NOTE]
> See extras: [waybar hyprsubmap indicator](https://github.com/uhs-robert/hyprvim/tree/main/extras/waybar), [keyboard-driven mouse control](https://github.com/uhs-robert/hyprvim/tree/main/extras/wl-kbptr), [other hyprland submaps](https://github.com/uhs-robert/hyprvim/tree/main/extras/hyprland-basics), [web browser Vim navigation](https://github.com/uhs-robert/hyprvim/tree/main/extras/vimium), and [even more](https://github.com/uhs-robert/hyprvim/tree/main/extras).

<div align=right><a href="https://github.com/uhs-robert/hyprvim/wiki/Basics"><i>>> Next: Go to Basics</i></a></div>