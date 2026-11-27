# tmux Cheat Sheet

Prefix: **`Ctrl + Space`** (press together, release, then press the command key)

## Sessions (Shell Commands)
- `tmux` — Start an unnamed session
- `tmux new -s <name>` — Start a named session
- `tmux new -A -s <name>` — Attach to `<name>` if it exists, or create it
- `tmux ls` — List active sessions
- `tmux attach` or `tmux attach -t <name>` — Reattach to last or named session
- `tmux rename-session -t <old> <new>` — Rename a session
- `tmux kill-session -t <name>` — Kill a specific session
- `tmux kill-server` — Stop the tmux server and close all sessions

## Session Shortcuts (Prefix: `Ctrl + Space`)
- `d` — Detach from the current session (keeps processes running)
- `s` — Choose a session interactively
- `$` — Rename the current session
- `(` / `)` — Switch to previous or next session
- `:` — Open the tmux command prompt
- `?` — List all key bindings (`q` to exit)
- `r` — Reload `~/.tmux.conf`

## Windows (Prefix: `Ctrl + Space`)
- `c` — Create a new window
- `,` — Rename the current window
- `n` / `p` — Switch to next or previous window
- `1`–`9` — Switch to window by index (numbering starts at 1)
- `l` — Toggle the last active window
- `w` — List windows interactively
- `&` — Close the current window

## Panes (Prefix: `Ctrl + Space`)
- `|` — Split left/right (keeps the current directory)
- `-` — Split top/bottom (keeps the current directory)
- Arrow keys — Move focus between panes
- `o` — Cycle through panes
- `;` — Toggle last active pane
- `q` — Display pane numbers briefly
- `z` — Zoom / unzoom the current pane to full window size
- `!` — Break current pane out into its own window
- `x` — Close the current pane

## Copy Mode (Prefix: `Ctrl + Space`)
- `[` — Enter copy/scroll mode (`q` or `Esc` to exit)
- `Space` — Start selection (vi keys)
- `Enter` — Copy selection to tmux buffer
- `]` — Paste buffer contents

## Config (`~/.tmux.conf`)
- Prefix is `Ctrl + Space` (`C-b` is unbound)
- `set -g mouse on` — Mouse click, scroll, and pane resize
- `setw -g mode-keys vi` — Vi keys in copy/scroll mode
- Windows and panes start at 1 and renumber when one is closed
- `tmux source-file ~/.tmux.conf` — Reload from the shell (or prefix, then `r`)
