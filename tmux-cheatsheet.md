# tmux Cheat Sheet

Default prefix: **`Ctrl + b`** (press together, release, then press the command key)

## Sessions (Shell Commands)
- `tmux` — Start an unnamed session
- `tmux new -s <name>` — Start a named session
- `tmux new -A -s <name>` — Attach to `<name>` if it exists, or create it
- `tmux ls` — List active sessions
- `tmux attach` or `tmux attach -t <name>` — Reattach to last or named session
- `tmux rename-session -t <old> <new>` — Rename a session
- `tmux kill-session -t <name>` — Kill a specific session
- `tmux kill-server` — Stop the tmux server and close all sessions

## Session Shortcuts (Prefix: `Ctrl + b`)
- `d` — Detach from the current session (keeps processes running)
- `s` — Choose a session interactively
- `\$` — Rename the current session
- `(` / `)` — Switch to previous or next session
- `:` — Open the tmux command prompt
- `?` — List all key bindings (`q` to exit)

## Windows (Prefix: `Ctrl + b`)
- `c` — Create a new window
- `,` — Rename the current window
- `n` / `p` — Switch to next or previous window
- `0`–`9` — Switch to window by index number
- `l` — Toggle the last active window
- `w` — List windows interactively
- `&` — Close the current window

## Panes (Prefix: `Ctrl + b`)
- `%` — Split pane vertically (left/right)
- `"` — Split pane horizontally (top/bottom)
- `Arrow keys` — Move focus between panes
- `o` — Cycle through panes
- `;` — Toggle last active pane
- `q` — Display pane numbers briefly
- `z` — Zoom / unzoom the current pane to full window size
- `!` — Break current pane out into its own window
- `x` — Close the current pane

## Copy Mode (Prefix: `Ctrl + b`)
- `[` — Enter copy/scroll mode (`q` or `Esc` to exit)
- `Space` — Start selection (with `vi` keys enabled)
- `Enter` — Copy selection to tmux buffer
- `]` — Paste buffer contents

## Config (`~/.tmux.conf`)
- `tmux source-file ~/.tmux.conf` — Reload configuration changes
- `set -g mouse on` — Enable mouse clicking, scrolling, and pane resizing
- `setw -g mode-keys vi` — Use vi keybindings in copy/scroll mode


