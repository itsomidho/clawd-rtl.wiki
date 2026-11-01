## Use

There is nothing to turn on: once installed, every message that holds Persian, Arabic or Hebrew is drawn right to left, Claude's replies and the prompts you send alike. Messages with no right-to-left text, tool output and code blocks are drawn by Claude Code as always. To stop it, disable the plugin in `/plugin`.

## Limits

- The prompt box you type in stays left to right: Claude Code draws it, and a mod can't change it. Your message reads right to left once sent.
- Terminals that don't turn right-to-left runs themselves (Alacritty, kitty, most macOS terminals) show Persian runs reversed. clawd-rtl is for VTE terminals.
- Copying text from the terminal copies the blank cells (U+2800) too.
- Markdown is drawn by clawd-rtl, not by Claude Code, in these messages: no syntax colors in code blocks, and links show their text without the address.
