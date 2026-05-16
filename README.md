# Ghostty Configuration

My personal [Ghostty](https://ghostty.org/) terminal emulator configuration.

## Config Location

```
~/.config/ghostty/config
```

## Key Settings

| Setting | Value |
|---------|-------|
| **Theme** | Framer |
| **Font** | Iosevka Slab → JetBrains Mono → Sarasa Mono SC → monospace |
| **Font Size** | 12px, thickened |
| **Cursor** | Block, blinking |
| **Padding** | 10px (both x and y) |
| **Shell Integration** | No cursor override |
| **Term** | xterm-256color |

## Usage

Clone and symlink (if not already at the expected path):

```sh
git clone <repo-url> ~/.config/ghostty
```

Ghostty automatically loads config from `~/.config/ghostty/config`. Changes take effect when opening a new terminal window.

This config is tracked in a standalone git repository for version control.

## License

MIT