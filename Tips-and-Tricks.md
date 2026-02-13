There are a lot of tips we can offer here. If you've already read everything else in the Wiki, then the next best place to go is to [check out the extras](https://github.com/uhs-robert/hyprvim/tree/main/extras).

Specifically, start with [Hyprland Basics](https://github.com/uhs-robert/hyprvim/tree/main/extras/hyprland-basics), which covers **how to use these keybinds outside of vim-mode**. Some keybinds I would recommend grabbing are: "Set Mark", "Jump Mark", "Open Vim Anywhere", and "Open Command Mode". I personally like to have these available at all times. 

The extras also include Submaps for "Resize", "Move", and even [keyboard-driven mouse movement](https://github.com/uhs-robert/hyprvim/tree/main/extras/wl-kbptr). There's a lot to learn from another configuration setup, even if you already have many of these things.

Back to vim-mode, here are some tips and tricks if you're feeling stuck...

## Combining Features

- **Counts + Motions:** `5j`, `3w`, `10k`
- **Counts + Operators:** `3dd` (delete 3 lines), `5yy` (yank 5 lines)
- **Operators + Motions:** `d3w` (delete 3 words), `c$` (change to end of line)
- **Operators + Text Objects:** `diw` (delete inner word), `ciw` (change inner word)
- **Registers + Operations:** `"ayy` (yank to register a), `"ap` (paste from register a)
- **Marks + Navigation:** `ma` (set mark), `` `a `` (jump to mark)

## Common Workflows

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

## Advanced Features

- **Marks work across workspaces and monitors** - Set a mark in one workspace, jump to it from another
- **Register 0 preserves yanks** - Yank text, delete something, paste the yank with `"0p`
- **Black hole register** - Delete without affecting clipboard using `"_d`
- **Command mode after behavior** - Configure whether commands return to NORMAL or exit vim mode