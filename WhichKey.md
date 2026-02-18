## 🛟 WhichKey

The which-key HUD displays available keybindings for the current submap. It requires `eww` and `socat`.

It works for submaps in HyprVim and your submaps as well!

Enable and configure it in `settings.conf`:

```bash
$HYPRVIM_WHICH_KEY_ENABLED  = 1             # enable the HUD (disabled by default)
$HYPRVIM_WHICH_KEY_POSITION = bottom-right  # bottom-right | bottom-center | top-center | bottom-left | top-right | top-left | center
```

The HUD auto-shows when entering any transient submap and can be toggled manually with `?` from any mode. To control which submaps auto-show:

```bash
$HYPRVIM_WHICHKEY_AUTO_SHOW_DENY  = NORMAL,VISUAL,V-LINE  # never auto-show for these
$HYPRVIM_WHICHKEY_AUTO_SHOW_ALLOW =                       # force auto-show even for sticky submaps
```

> [!TIP]
> If you don't want whichkey to autoshow for some of your submaps, add them to the DENY list in your settings.

<!-- Page Nav -->
<div align=right><a href="https://github.com/uhs-robert/hyprvim/wiki/Tips-and-Tricks"><i><b>>> Next: Go to Tips and Tricks</b></i></a></div>
<!-- Page Nav -->