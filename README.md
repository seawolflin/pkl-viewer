# pkl-viewer

Interactive tree-structured viewer for Python pickle (.pkl) files.

## Features

- **Tree display**: Dict/list/tuple shown as collapsible tree nodes
- **Numpy smart**: Shows `ndarray(shape=..., dtype=...)` instead of raw values
- **Interactive TUI**: Expand/collapse nodes with keyboard (curses-based)
- **Vim-like search**: `/` to search, `n`/`N` to navigate matches
- **Filter mode**: `f` to filter tree to matching nodes only
- **Help overlay**: `?` or `F1` to show keybindings
- **Preview mode**: Static text output for yazi file manager integration

## Usage

```bash
# Interactive mode
pkl-viewer file.pkl

# Preview mode (for yazi)
pkl-viewer file.pkl --preview --depth 2
```

### Interactive Keybindings

Vim-style operation:

| Key | Action |
|-----|--------|
| **Navigation** | |
| k / ↑ | Move up |
| j / ↓ | Move down |
| h / ← | Collapse node / move to parent |
| l / → / Space | Expand / toggle node |
| g | Jump to top |
| G | Jump to bottom |
| Ctrl+u | Half page up |
| Ctrl+d | Half page down |
| PgUp / PgDn | Page up/down |
| **Search** | |
| / | Start forward search |
| n | Next match |
| N | Previous match |
| Esc | Clear search |
| **Filter** | |
| f | Start filter mode |
| Esc | Clear filter |
| **Tree** | |
| a | Expand all nodes |
| A | Collapse all nodes |
| o | Expand one more depth level |
| **General** | |
| ? / F1 | Toggle help |
| q | Quit |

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
