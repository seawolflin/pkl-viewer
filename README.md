# pkl-viewer

Interactive tree-structured viewer for Python pickle (.pkl) files.

## Features

- **Tree display**: Dict/list/tuple shown as collapsible tree nodes
- **Numpy smart**: Shows `ndarray(shape=..., dtype=...)` instead of raw values
- **Interactive TUI**: Expand/collapse nodes with keyboard (curses-based)
- **Preview mode**: Static text output for yazi file manager integration

## Usage

```bash
# Interactive mode
pkl-viewer file.pkl

# Preview mode (for yazi)
pkl-viewer file.pkl --preview --depth 2
```

### Interactive Keybindings

| Key | Action |
|-----|--------|
| ↑/k | Move up |
| ↓/j | Move down |
| Space/Enter | Toggle expand/collapse |
| ← | Collapse current node |
| a | Expand all |
| A | Collapse all |
| g/G | Jump to top/bottom |
| PgUp/PgDn | Page up/down |
| q/ESC | Quit |

## Yazi Integration

In `~/.config/yazi/yazi.toml`:

```toml
[[plugin.prepend_previewers]]
url   = "*.pkl"
run   = 'piper -- pkl-viewer "$1" --preview --depth 2'
```

In `~/.config/yazi/keymap.toml`:

```toml
{ on = [ "c", "i" ], run = 'shell --block -- pkl-viewer "$0"', desc = "Interactive pkl viewer" },
{ on = [ "c", "v" ], run = 'shell --block -- sh -c "pkl-viewer \"$1\" --preview --depth 5 | less -R" -- "$0"', desc = "Open pkl tree in less" },
```

## Requirements

- Python 3.8+
- numpy (for ndarray shape display)
