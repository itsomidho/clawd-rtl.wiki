A VTE terminal orders every row with a left-to-right base direction, so a Persian line starts on the left, and a row the chat shares with a side panel can't be flipped as a whole. clawd-rtl draws each message that holds right-to-left text itself, inside the chat column only:

- it wraps the text to the column's width;
- puts each line's runs (Persian words, English words, numbers) in right-to-left order, mirroring brackets between them, and leaves each Persian run as written, because the terminal reverses and joins it;
- pads the line flush right and ends it with a blank braille cell (U+2800), a left-to-right character that draws nothing, so the terminal can't merge the line with a number in the panel beside it, or a Persian run with a number next to it.

Headings and bold text keep their style, lists keep their bullets and numbers on the right, tables list their columns from the right, and code blocks stay left to right. Messages with no right-to-left text are drawn by Claude Code as always.
