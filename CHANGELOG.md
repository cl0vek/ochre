# Changelog

## 0.1.0

First version.

- Styles: `Style` and `Color` (basic, bright, 256-colour, 24-bit; bold, dim,
  italic, underline, inverse, strikethrough), `append_sgr`, `append_reset`,
  `append_styled`, OSC 8 hyperlinks with `append_link`, and the `_if` forms
  that take the colour switch.
- Escape sequences: `escape_len`, `strip_ansi`.
- Display width: `width`, `codepoint_width` (Unicode 16.0 tables),
  `expand_tabs`, `truncate`.
- Layout: `wrap` with indents and long-word breaking, `pad`, `fit`.
- Tables: `Table` with `add_column`, `add_row`, `add_cell`, column limits,
  `align_numbers`, `table_widths` and `render_table` in four border styles.
- Numbers for people: `append_size`, `append_count`, `append_duration`,
  `append_clock`, `append_rate`.
- Progress: `append_bar`, `append_bar_unknown`, `append_percent`,
  `append_spinner`, `append_progress`, and the cursor and erase sequences.
- `tree`, `append_tree_prefix`, `key_values`, `append_rule`, `boxed`.
- `color_allowed`, `detect_color`, `terminal_columns`.
- Examples: `demo`, `progress`.
