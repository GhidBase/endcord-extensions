# endcord-extensions

A collection of extensions for [endcord](https://github.com/SparkLost/endcord), a Discord TUI client.

## Extensions

### [endcord-vim](https://github.com/GhidBase/endcord-vim)
Vim-style navigation and editing for endcord. Adds normal/insert mode, count prefixes, word motions (`w`/`b`/`e`), operators (`d`/`c`/`x`), marks, half-page scrolling, channel tree search (`/`), and more.

Requires `vim_mode: true` in your endcord config.

---

### [endcord-better-images](https://github.com/GhidBase/endcord-better-images)
Inline image and custom emoji rendering using the Kitty terminal graphics protocol. Displays images and emoji directly in the chat area.

Requires a Kitty-compatible terminal (Kitty, Ghostty, WezTerm).

---

### [endcord-message-grouping](https://github.com/GhidBase/endcord-message-grouping)
Groups consecutive messages from the same author Discord-style, reducing visual clutter in active channels.

---

### [endcord-bugfixes](https://github.com/GhidBase/endcord-bugfixes)
Fixes gateway stability issues in endcord.

---

### [endcord-notifications](https://github.com/GhidBase/endcord-notifications)
Browse channels and DMs with mentions or unread messages. Press `B` in vim normal mode to open an interactive list, filter by mentions/unreads/DMs, and jump directly to the channel.

Requires endcord-vim.

---

## Installation

Each extension follows the same pattern — copy the `.py` file into your endcord extensions directory:

```
~/.local/share/endcord/Extensions/<extension_name>/<extension_name>.py
```

See each repo's README for extension-specific setup.
