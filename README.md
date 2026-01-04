# Yazi Plugin: DOCX Preview (`doxx.yazi`)

![Yazi Plugin](https://img.shields.io/badge/Yazi-Plugin-yellowgreen)

A preview plugin for the [Yazi](https://github.com/sxyazi/yazi) file manager that renders `.docx`, `.odt`, and other word processing documents using the powerful [`doxx`](https://github.com/bgreenwell/doxx) command-line tool.

This plugin provides a rich, scrollable, and dynamically sized preview right inside the Yazi UI.

## Features

- **Dynamic Width**: The preview automatically adjusts its width to fit the size of your preview pane.
- **Full Scrolling Support**: Smoothly scroll through large documents using Yazi's native keybindings.
- **ANSI Color Rendering**: Displays formatted text with colors, just like `doxx` in the terminal.
- **Graceful Fallback**: If `doxx` is not found or fails, it falls back to Yazi's default text previewer.

## Prerequisites

1.  **Yazi**: You must have the Yazi file manager installed.
2.  **`doxx`**: You need the `doxx` command-line tool installed and available in your system's `PATH`.

You can install `doxx` using Cargo (the Rust package manager):
```bash
cargo install doxx
```

## Installation

To install it with `ya` run:
```sh
ya pkg add nerdyslacker/doxx
```

or

1.  Navigate to your Yazi plugins directory:
    ```bash
    cd ~/.config/yazi/plugins/
    ```

2.  Clone this repository:
    ```bash
    git clone https://github.com/neryslacker/doxx.yazi
    ```

## Configuration

To use this Lua plugin, you must configure it in your `yazi.toml` file.

Add the following block to your `~/.config/yazi/yazi.toml` (on Windows it's `%AppData%\yazi\config\yazi.toml`):

```toml
[plugin]
prepend_previewers = [  
    { name = "*.docx", run = "doxx" }
]
```

After saving the configuration, restart Yazi for the changes to take effect.