# Ochre

Ochre is terminal output for command-line programs written in Cave: styled
text (ANSI colours, attributes and hyperlinks), display width, truncation,
word wrapping, tables, progress lines, and a few small layout helpers
(trees, key-value lists, rules, boxes).

Everything is text generation. A function appends bytes to a buffer you own
and your program decides where to write them, so the library prints nothing,
reads no clock and keeps no state, and every function gives the same bytes
for the same arguments. It is one module written in Cave over the built-in
modules only. It does not read keys or change terminal modes: that is the
built-in `term` module's job.

## Using it

Depend on the package by its source root in your application's
`quarry.manifest`:

```
entry:src/main.cave
dep:ochre=../ochre/src
```

and build with Quarry:

```sh
quarry build --compiler /path/to/cave --manifest my-app/quarry.manifest
```

Call the functions by their qualified names (`ochre::wrap`). Import the
enums whose variants you write: `use ochre::Color`, `use ochre::Align`,
`use ochre::Border`, `use ochre::Overflow`, `use ochre::BarChars`,
`use ochre::Spinner`.

Developed and tested with `cave 0.1.0-beta.1 (commit d50b35b9f8dd)`.

### Conventions

- Text comes in as `&[u8]` and is read as UTF-8. A byte that is not part of
  a valid sequence is kept as it is and counted as one column.
- `append_NAME(out, ...)` builds something from its arguments.
  `NAME(text, ..., out)` transforms `text`.
- A function that can make its output much larger than its input returns
  `bool`. It is `false` only when the result would not fit in a buffer
  (see [Limits](#limits)), and then `out` is unchanged. In ordinary use the
  result can be ignored, as the snippets below do.
- Column counts are clamped to 0..65535. No function traps on any argument.
- ANSI escape sequences in text take no columns and are never split.
  `wrap`, `truncate` and everything built on them (tables, boxes, key-value
  lists) make every output line self-contained: colours, attributes and a
  hyperlink still active at the end of a line are closed there, and opened
  again on the next line.

## Guide

Every snippet here is a complete program; each was compiled and run, and
the output shown is what it printed.

### Styles and the colour switch

A `Style` is a small value built from `style()` with `fg`, `bg`, `bold`,
`dim`, `italic`, `underline`, `inverse` and `strike`. `append_styled`
writes one SGR sequence, the text and a reset. The `_if` forms take the
colour switch as an argument and write the text alone when it is off.

```cave
use ochre::Color

fn main() -> i32 {
    let color = ochre::detect_color(1)      // or your own --color option
    let warn = ochre::bold(ochre::fg(ochre::style(), Color::Yellow))

    var out: bytes = seq_new()
    ochre::append_styled_if(&mut out, color, warn, &std::bytes_from_str("warning"))
    std::append_str(&mut out, ": disk is 91% full, see ")
    ochre::append_link_if(&mut out, color, &std::bytes_from_str("https://example.com/disk"), &std::bytes_from_str("the guide"))
    push(out, '\n')
    let w = fs::write_all(1, &out)
    return 0
}
```

On a terminal `warning` is bold yellow and `the guide` is a link; through a
pipe, or with `NO_COLOR` set, the output is plain:

```text
warning: disk is 91% full, see the guide
```

Colours are `Color::Red` and the other seven basic names,
`Color::BrightRed` and the other seven bright ones, `Color::Indexed(n)` for
the 256-colour palette and `Color::Rgb(r, g, b)`. `append_sgr` and
`append_reset` write the two halves separately.

**Who decides about colour.** The library never looks: you pass `enabled`.
`ochre::detect_color(fd)` is a ready-made answer that follows the usual
conventions (`color_allowed` is the same rule as a pure function):

1. `NO_COLOR` set and not empty: no colour ([no-color.org](https://no-color.org));
2. `FORCE_COLOR` or `CLICOLOR_FORCE` set, not empty and not `0`: colour;
3. `TERM=dumb`: no colour;
4. otherwise colour exactly when `fd` is a terminal.

Cave has no function for environment variables. `detect_color` reads
`/proc/self/environ` with `fs::read_all` (Linux; it holds the environment
the process started with) and asks `fs::is_terminal(fd)`. Where
`/proc/self/environ` cannot be read, only the terminal test decides. A
program with its own `--color` option should let that win.

### Display width, stripping and truncation

`width` counts terminal columns, not bytes or code points. `strip_ansi`
removes escape sequences. `truncate` cuts to a width without splitting a
character or an escape sequence, and closes what the cut left open.

```cave
fn main() -> i32 {
    let text = std::bytes_from_str("\x1b[1m日本語\x1b[0m text, naïve café")
    print(len(text))                        // 36 bytes
    print(ochre::width(&text))              // 23 columns

    var plain: bytes = seq_new()
    ochre::strip_ansi(&text, &mut plain)
    print(&plain)                           // 日本語 text, naïve café

    var short: bytes = seq_new()
    ochre::truncate(&text, 12, &std::bytes_from_str("…"), &mut short)
    print(ochre::width(&short))             // 12
    var shown: bytes = seq_new()
    ochre::strip_ansi(&short, &mut shown)
    print(&shown)                           // 日本語 text…
    return 0
}
```

```text
36
23
日本語 text, naïve café
12
日本語 text…
```

How `width` counts:

| Text | Columns |
| --- | --- |
| ASCII, Latin and most other characters | 1 |
| East Asian Wide and Fullwidth characters (CJK, kana, Hangul syllables, fullwidth forms) and emoji that are wide by default | 2 |
| Combining marks, zero-width space and joiner, variation selectors and other format characters (categories Mn, Me, Cf) | 0 |
| Escape sequences (CSI, OSC and the other forms `escape_len` knows) | 0 |
| Control characters other than tab and line feed | 0 |
| Tab | to the next multiple of 8, counted from the start of the line |
| Line feed | starts a new line; the result is the widest line |
| A byte that is not valid UTF-8 | 1 |

The tables were generated from the Unicode 16.0 character database
(East_Asian_Width and General_Category) and checked against Python's
`unicodedata` for every code point; see [Tests](#tests). They are an
approximation of what a terminal draws:

- East Asian Ambiguous characters count 1.
- An emoji sequence joined with U+200D is counted emoji by emoji (a family
  of three is 6), though many terminals draw one glyph of 2.
- U+FE0F after a text-style symbol does not widen it (U+2764 U+FE0F is 1).
- Emoji skin-tone modifiers count 2 on their own.
- Spacing combining marks (category Mc) count 1.
- The soft hyphen U+00AD and the Arabic and Syriac prefix marks count 1;
  Hangul medial and final jamo count 0, so a decomposed syllable is 2.

`escape_len(text, at)` gives the length of the escape sequence at an
offset (0 if there is none) and never fails: a malformed sequence ends
before the first byte that cannot belong to it, and a truncated one at the
end of the text.

### Wrapping, padding and fitting

```cave
fn main() -> i32 {
    let text = std::bytes_from_str("- Greedy word wrapping keeps existing line feeds, breaks words that are longerthanthewholeline, and counts columns.\n- A second item.")
    var opts = ochre::wrap_options(28)
    opts.hanging = 2                        // continuation lines line up under the text
    var out: bytes = seq_new()
    ochre::wrap(&text, opts, &mut out)
    push(out, '\n')
    let w = fs::write_all(1, &out)
    return 0
}
```

```text
- Greedy word wrapping keeps
  existing line feeds,
  breaks words that are
  longerthanthewholeline,
  and counts columns.
- A second item.
```

`wrap` fills lines greedily. `WrapOptions` has `columns`, `indent` (first
line of each paragraph), `hanging` (the other lines) and `break_long`.
Existing line feeds are kept. Spacing inside a line is kept; spacing at a
break and at the end of a line is dropped; a tab counts as one space. A
word wider than a whole line is cut into line-sized pieces, or left whole
when `break_long` is `false`.

`pad(text, columns, align, out)` pads with spaces to a width, by display
width; `fit(text, columns, align, ellipsis, out)` truncates or pads to
exactly that width.

### Tables

```cave
use ochre::Align
use ochre::Border
use ochre::Overflow

fn main() -> i32 {
    var t = ochre::new_table()
    ochre::add_column(&mut t, &std::bytes_from_str("File"), Align::Left)
    ochre::add_column(&mut t, &std::bytes_from_str("Lines"), Align::Left)
    ochre::add_column(&mut t, &std::bytes_from_str("About"), Align::Left)

    ochre::add_row(&mut t)
    ochre::add_cell_str(&mut t, "ochre.cave")
    ochre::add_cell_i64(&mut t, 3480)
    ochre::add_cell_str(&mut t, "The library: one module, no dependencies.")
    ochre::add_row(&mut t)
    ochre::add_cell_str(&mut t, "ochre_test.cave")
    ochre::add_cell_i64(&mut t, 1650)
    ochre::add_cell_str(&mut t, "Byte-exact tests.")

    ochre::align_numbers(&mut t)            // "Lines" holds only numbers: right-align it
    t.max_columns = 50                      // the widest column gives way and wraps

    var out: bytes = seq_new()
    ochre::render_table(&t, &mut out)       // Border::Unicode is the default
    t.border = Border::Markdown
    ochre::render_table(&t, &mut out)
    t.border = Border::Plain
    ochre::set_limit(&mut t, 2, 16, Overflow::Truncate)
    ochre::render_table(&t, &mut out)
    let w = fs::write_all(1, &out)
    return 0
}
```

```text
┌─────────────────┬───────┬──────────────────────┐
│ File            │ Lines │ About                │
├─────────────────┼───────┼──────────────────────┤
│ ochre.cave      │  3480 │ The library: one     │
│                 │       │ module, no           │
│                 │       │ dependencies.        │
│ ochre_test.cave │  1650 │ Byte-exact tests.    │
└─────────────────┴───────┴──────────────────────┘
| File            | Lines | About                                     |
| --------------- | ----: | ----------------------------------------- |
| ochre.cave      |  3480 | The library: one module, no dependencies. |
| ochre_test.cave |  1650 | Byte-exact tests.                         |
File             Lines  About
ochre.cave        3480  The library: on…
ochre_test.cave   1650  Byte-exact test…
```

- **Columns** have a header, an alignment (`Align::Left`, `Right`,
  `Center`) and, with `set_limit`, a widest width and a choice between
  `Overflow::Wrap` and `Overflow::Truncate` for cells that exceed it.
- **Cells** are bytes. They may hold line feeds (the row grows as tall as
  its tallest cell) and escape sequences (which take no columns). Tabs are
  expanded when the cell is added. A row may have fewer cells than there
  are columns; a cell beyond the last column adds a column.
- **Widths** are the widest cell line or header of each column, by display
  width. If `t.max_columns` is set and the table would be wider, every
  column above a common width is narrowed to it, so the widest columns
  give way and narrow ones keep their width. `table_widths` returns the
  result without drawing.
- **Borders**: `Border::Unicode` (the default), `Border::Ascii`,
  `Border::Plain` (two spaces between columns, no trailing spaces) and
  `Border::Markdown` (a pipe table with an alignment row; `|` in a cell is
  written `\|`, a line feed `<br>`; width limits are ignored).
- **Drawing fields** set directly on the `Table`: `border`, `max_columns`,
  `show_header`, `row_lines` (a line between rows), `ellipsis`, and
  `color` with `header_style` and `border_style` (off until `color` is
  set).
- `align_numbers(&mut t)` right-aligns every column whose cells all read
  as numbers (`is_numeric`).

### Progress and status lines

`append_progress` renders one line from the amount done, the total and the
milliseconds elapsed. The library has no clock: pass the time since the
work began, from `net::monotonic_millis()`.

```cave
use ochre::BarChars
use ochre::Spinner

fn main() -> i32 {
    let total: i64 = 3 * 1048576
    var opts = ochre::progress_options()
    opts.bar_columns = 16
    opts.chars = BarChars::Smooth
    opts.as_bytes = true
    opts.rate = true

    var frame: bytes = seq_new()
    ochre::append_hide_cursor(&mut frame)
    let start = net::monotonic_millis()
    var done: i64 = 0
    while done < total {
        let elapsed = net::monotonic_millis() - start
        done = elapsed * 4096                           // pretend: 4 MiB a second
        if done > total {
            done = total
        }
        ochre::append_clear_line(&mut frame)            // "\r" and erase the line
        ochre::append_spinner(&mut frame, Spinner::Dots, elapsed / 80)
        push(frame, ' ')
        ochre::append_progress(&mut frame, done, total, elapsed, opts)
        let w = fs::write_all(1, &frame)
        frame = seq_new()
        proc::sleep_ms(50)
    }
    ochre::append_show_cursor(&mut frame)
    push(frame, '\n')
    let w = fs::write_all(1, &frame)
    return 0
}
```

One frame, as it appears on the terminal:

```text
⠴ |███████▎      |  52% 1600/3072 KiB 3.9 MiB/s ETA 0:01
```

`ProgressOptions` selects the pieces, which are written in this order, one
space apart:

| Field | Piece | Example |
| --- | --- | --- |
| `bar`, `bar_columns`, `chars` | the bar, exactly `bar_columns` wide | `[#####-----]`, `█████░░░░░`, `\|███▌    \|` |
| `percent` | the percentage, always 4 columns, rounded down | ` 50%` |
| `count` | done and total; with `as_bytes` in one binary unit | `512/1024 KiB` |
| `rate` | the average rate since the start | `1.2 MiB/s` |
| `eta` | the estimated time left | `ETA 0:03` |
| `elapsed` | the time spent | `1:05` |

The bar is full and the percentage is 100 only when `done >= total`. More
than the total shows a full bar and more than 100%. When the total is not
known (0 or less) the bar becomes a segment that moves back and forth with
the elapsed time, the percentage is ` --%` and the time left is `ETA --:--`.

The pieces are also available on their own: `append_bar`,
`append_bar_unknown`, `append_percent`, `append_spinner`, `append_size`
(`1.5 MiB`), `append_count` (`1.2M`), `append_duration` (`2m05s`),
`append_clock` (`1:02:03`) and `append_rate`.

To redraw in place, begin each frame with `append_clear_line` (a carriage
return and `ESC[2K`). `append_cursor_up(out, n)` followed by
`append_clear_below` does the same for a block of `n` lines.
`append_hide_cursor` and `append_show_cursor` stop the cursor flickering;
show it again on every way out of the program.

### Rules, key-value lists, trees and boxes

```cave
fn text(s: &str) -> bytes {
    return std::bytes_from_str(s)
}

fn main() -> i32 {
    var out: bytes = seq_new()

    ochre::append_rule(&mut out, 32, &text("Summary"), false)
    push(out, '\n')

    var keys: [bytes] = seq_new()
    var values: [bytes] = seq_new()
    push(keys, text("Package"))
    push(values, text("ochre 0.1.0"))
    push(keys, text("Size"))
    var size: bytes = seq_new()
    ochre::append_size(&mut size, 123456)
    push(values, size)
    push(keys, text("Built in"))
    var took: bytes = seq_new()
    ochre::append_duration(&mut took, 83500)
    push(values, took)
    ochre::key_values(&keys, &values, &text(": "), 0, &mut out)

    var depths: [i32] = seq_new()
    var labels: [bytes] = seq_new()
    push(depths, 0)
    push(labels, text("ochre"))
    push(depths, 1)
    push(labels, text("src"))
    push(depths, 2)
    push(labels, text("ochre.cave"))
    push(depths, 1)
    push(labels, text("README.md"))
    ochre::tree(&depths, &labels, false, &mut out)

    ochre::boxed(&text("Nothing here writes to the terminal: it all lands in `out`."), 34, false, &mut out)
    let w = fs::write_all(1, &out)
    return 0
}
```

```text
── Summary ─────────────────────
Package : ochre 0.1.0
Size    : 120.6 KiB
Built in: 1m23s
ochre
├── src
│   └── ochre.cave
└── README.md
┌────────────────────────────┐
│ Nothing here writes to the │
│ terminal: it all lands in  │
│ `out`.                     │
└────────────────────────────┘
```

`tree` takes the nodes in the order they are printed, each with its depth,
and works out the guides; `append_tree_prefix` writes the guides for one
line if you walk your own structure. `tree`, `append_tree_prefix`,
`append_rule` and `boxed` take `ascii: bool` for output without
box-drawing characters.

## API

### Styles

| Function | Does |
| --- | --- |
| `style() -> Style` | The plain style. |
| `fg(s: Style, c: Color) -> Style` | `s` with a foreground colour. |
| `bg(s: Style, c: Color) -> Style` | `s` with a background colour. |
| `bold(s: Style) -> Style` | `s` with bold. Likewise `dim`, `italic`, `underline`, `inverse`, `strike`. |
| `is_plain(s: Style) -> bool` | Whether `s` has no colour and no attribute. |
| `append_sgr(out: &mut bytes, s: Style)` | The one SGR sequence that turns `s` on; nothing for the plain style. |
| `append_reset(out: &mut bytes)` | `ESC[0m`. |
| `append_styled(out: &mut bytes, s: Style, text: &[u8])` | SGR, text, reset. |
| `append_styled_if(out: &mut bytes, enabled: bool, s: Style, text: &[u8])` | `append_styled` when `enabled`, else the text. |
| `append_link(out: &mut bytes, url: &[u8], text: &[u8])` | The text as an OSC 8 hyperlink. |
| `append_link_if(out: &mut bytes, enabled: bool, url: &[u8], text: &[u8])` | `append_link` when `enabled`, else the text. |

### Escape sequences and width

| Function | Does |
| --- | --- |
| `escape_len(text: &[u8], at: i32) -> i32` | Length of the escape sequence at `at`, or 0. |
| `strip_ansi(text: &[u8], out: &mut bytes)` | The text without escape sequences. |
| `codepoint_width(cp: i32) -> i32` | Columns of one code point: 0, 1 or 2. |
| `width(text: &[u8]) -> i32` | Columns of the widest line of `text`. |
| `expand_tabs(text: &[u8], tab_columns: i32, out: &mut bytes) -> bool` | Tabs replaced by spaces up to each tab stop. |
| `truncate(text: &[u8], max_columns: i32, ellipsis: &[u8], out: &mut bytes) -> bool` | Each line cut to a width, ending in the ellipsis if cut. |

### Wrapping and padding

| Function | Does |
| --- | --- |
| `wrap_options(columns: i32) -> WrapOptions` | Options for a width: no indents, long words broken. |
| `wrap(text: &[u8], opts: WrapOptions, out: &mut bytes) -> bool` | Greedy word wrap. |
| `pad(text: &[u8], columns: i32, align: Align, out: &mut bytes) -> bool` | Each line padded with spaces to a width. |
| `fit(text: &[u8], columns: i32, align: Align, ellipsis: &[u8], out: &mut bytes) -> bool` | Each line truncated or padded to exactly a width. |

### Tables

| Function | Does |
| --- | --- |
| `new_table() -> Table` | An empty table: Unicode border, header shown, no colour. |
| `add_column(t: &mut Table, header: &[u8], align: Align) -> i32` | Add a column; returns its index. |
| `set_align(t: &mut Table, column: i32, align: Align) -> bool` | Change a column's alignment; `false` if there is no such column. |
| `set_limit(t: &mut Table, column: i32, max_columns: i32, overflow: Overflow) -> bool` | Limit a column's width and say whether wider cells wrap or are cut. |
| `add_row(t: &mut Table) -> i32` | Start a row; returns its index. |
| `add_cell(t: &mut Table, text: &[u8])` | Add a cell to the last row. |
| `add_cell_str(t: &mut Table, text: &str)` | `add_cell` for a `str`. |
| `add_cell_i64(t: &mut Table, value: i64)` | `add_cell` for an integer. |
| `is_numeric(text: &[u8]) -> bool` | Whether text reads as a number (`-1,234.5`, `50%`). |
| `align_numbers(t: &mut Table)` | Right-align the columns that hold only numbers. |
| `table_widths(t: &Table, widths: &mut [i32])` | The text width each column will get. |
| `render_table(t: &Table, out: &mut bytes) -> bool` | Draw the table. |

### Numbers for people

| Function | Does |
| --- | --- |
| `append_size(out: &mut bytes, bytes_count: i64)` | `0 B`, `1.5 KiB`, `8.0 EiB`: binary units, one decimal. |
| `append_count(out: &mut bytes, count: i64)` | `999`, `1.5k`, `1.2M`: decimal units, one decimal. |
| `append_duration(out: &mut bytes, millis: i64)` | `250ms`, `1.2s`, `2m05s`, `1h00m`, `3d04h`. |
| `append_clock(out: &mut bytes, millis: i64)` | `0:03`, `59:59`, `1:00:00`. |
| `append_rate(out: &mut bytes, amount: i64, elapsed_millis: i64, as_bytes: bool)` | `1.2 MiB/s` or `12.0/s`; `--/s` when unknown. |

### Progress

| Function | Does |
| --- | --- |
| `append_bar(out: &mut bytes, done: i64, total: i64, columns: i32, chars: BarChars) -> bool` | A bar exactly `columns` wide. |
| `append_bar_unknown(out: &mut bytes, tick: i64, columns: i32, chars: BarChars) -> bool` | A bar with a segment that moves with `tick`. |
| `append_percent(out: &mut bytes, done: i64, total: i64)` | The percentage in 4 columns. |
| `spinner_frames(spinner: Spinner) -> i32` | How many frames a spinner has. |
| `append_spinner(out: &mut bytes, spinner: Spinner, index: i64)` | One frame; the index wraps. |
| `progress_options() -> ProgressOptions` | Bar of 22 columns, percentage, count, time left. |
| `append_progress(out: &mut bytes, done: i64, total: i64, elapsed_millis: i64, opts: ProgressOptions) -> bool` | One progress line. |
| `append_clear_line(out: &mut bytes)` | Carriage return and `ESC[2K`. |
| `append_clear_below(out: &mut bytes)` | `ESC[J`: erase to the end of the screen. |
| `append_cursor_up(out: &mut bytes, lines: i32)` | `ESC[nA`; nothing for 0 or less. |
| `append_cursor_down(out: &mut bytes, lines: i32)` | `ESC[nB`; nothing for 0 or less. |
| `append_hide_cursor(out: &mut bytes)` | `ESC[?25l`. |
| `append_show_cursor(out: &mut bytes)` | `ESC[?25h`. |

### Trees, lists, rules, boxes

| Function | Does |
| --- | --- |
| `append_tree_prefix(out: &mut bytes, lasts: &[bool], ascii: bool)` | The guides before one tree line, from "is the last child" per level. |
| `tree(depths: &[i32], labels: &[bytes], ascii: bool, out: &mut bytes) -> bool` | A tree from nodes in print order with their depths. |
| `key_values(keys: &[bytes], values: &[bytes], separator: &[u8], max_columns: i32, out: &mut bytes) -> bool` | Keys padded to one width, then the separator and the value. |
| `append_rule(out: &mut bytes, columns: i32, title: &[u8], ascii: bool) -> bool` | A horizontal rule, with an optional title. |
| `boxed(text: &[u8], max_columns: i32, ascii: bool, out: &mut bytes) -> bool` | The text in a box, wrapped if a width is given. |

### The process and its terminal

These three are the only functions that are not pure.

| Function | Does |
| --- | --- |
| `color_allowed(environ: &[u8], is_terminal: bool) -> bool` | The colour conventions, as a pure function of an environment block. |
| `detect_color(fd: i32) -> bool` | `color_allowed` for this process and descriptor. |
| `terminal_columns(fallback: i32) -> i32` | The terminal's width from `term::size()`, or the fallback. |
| `max_columns() -> i32` | 65535, the largest column count used. |
| `max_output() -> i32` | 2147483647, the largest length a checked function lets `out` reach. |

### Types

| Type | Is |
| --- | --- |
| `Color` | `Default`, `Black`, `Red`, `Green`, `Yellow`, `Blue`, `Magenta`, `Cyan`, `White`, the same eight with `Bright` in front, `Indexed(i32)`, `Rgb(i32, i32, i32)`. |
| `Style` | `fg`, `bg`, `attrs`; copyable. |
| `Align` | `Left`, `Right`, `Center`. |
| `WrapOptions` | `columns`, `indent`, `hanging`, `break_long`; copyable. |
| `Border` | `Plain`, `Ascii`, `Unicode`, `Markdown`. |
| `Overflow` | `Wrap`, `Truncate`. |
| `Table`, `Column`, `Row` | A table and its parts; `Table` owns its text and is move-only. |
| `BarChars` | `Ascii`, `Blocks`, `Smooth`. |
| `Spinner` | `Line`, `Dots`, `Circle`. |
| `ProgressOptions` | `bar`, `bar_columns`, `chars`, `percent`, `count`, `rate`, `eta`, `elapsed`, `as_bytes`; copyable. |

The doc comment above each item in `src/ochre.cave` gives the exact rules.

## Errors

There is no error type, because nothing here can fail on its input: every
byte string is accepted, and every number is clamped to a range that makes
sense (negative widths are 0, widths above 65535 are 65535, colour parts
are 0 to 255, an index into a spinner wraps). The two kinds of result
that are not output:

- `set_align` and `set_limit` return `false` for a column that does not
  exist.
- The functions that return `bool` for the output limit, below.

## Limits

- **Output size.** A `bytes` holds at most 2147483647 bytes, and `len`
  traps beyond that. A function that pads, repeats, indents or re-applies
  styles checks before it appends, returns `false` if the result would
  pass that length, and leaves `out` as it was. The check is conservative
  (it allows three bytes for every column of a line it draws, plus a
  little), so a call may also be refused when its result would end just
  short of the limit. Functions that only
  copy their input or append a short fixed text do not check, as
  `std::append_bytes` does not.
- **Width is an approximation**, as described under
  [Display width](#display-width-stripping-and-truncation). There is no
  grapheme cluster segmentation: `truncate` and `wrap` keep combining
  marks with their base character but may separate the parts of an emoji
  sequence.
- **Escape sequences.** Seven-bit sequences only; the 8-bit C1 forms are
  not recognised. Text that moves the cursor will not lay out correctly.
  Across line breaks the library re-applies bold, dim, italic, underline,
  inverse, strikethrough, the foreground and background colours and an
  OSC 8 hyperlink. Other SGR attributes (blink, overline, the
  colon-separated forms such as `4:3` and `38:2::r:g:b`) are passed
  through but not carried to the next line.
- **Wrapping** breaks at spaces and tabs only. It does not hyphenate and
  does not break between CJK characters unless a run of them is wider
  than the line.
- **Tabs.** `width` and `truncate` use tab stops every 8 columns from the
  start of the line; `wrap` treats a tab as one space; table cells have
  their tabs expanded.
- **Tables** keep every cell in memory and render in time proportional to
  the output. Markdown output ignores width limits.
- **`detect_color`** reads the environment from `/proc/self/environ`, so
  it sees `NO_COLOR` only on Linux, and only as it was when the process
  started.
- **Right-to-left text** is measured but not reordered.

## Examples

- `examples/demo` prints a titled rule, a table with a wrapped column and
  wide characters, a paragraph with a hanging indent and a style across
  line breaks, a key-value list, a tree and a box.
  `demo [--color | --no-color] [--width COLUMNS]`.
- `examples/progress` animates a spinner and a progress bar for two
  seconds using `net::monotonic_millis()` and `proc::sleep_ms`.
  `progress [--ascii]`.

```sh
quarry build --compiler /path/to/cave --manifest examples/demo/quarry.manifest
./examples/demo/quarry-out --width 60
```

## Tests

```sh
cave test tests/ochre_test.cave --dep ochre=src
cave test tests/limit_test.cave --dep ochre=src --release
```

`ochre_test.cave` has 327 tests. Every expectation is a byte-for-byte
comparison: SGR sequences for every colour and attribute; `escape_len` and
`strip_ansi` on well-formed, malformed and truncated sequences; widths of
representative code points and of invalid UTF-8; truncation and wrapping
edge cases (width 0 and 1, long words, trailing spaces, wide characters,
styles and hyperlinks across line breaks); every border style, column
limits and shrinking; sizes, durations and rates at their rounding
boundaries and at the ends of the `i64` range; progress lines at 0%, 100%,
over 100% and with no total; trees, lists, rules and boxes. Several tests
check a property over a range of widths, for example that no wrapped line
and no table is wider than asked, and three run every function over
pseudo-random bytes rich in escape characters and invalid UTF-8.

`limit_test.cave` has 4 tests of the output limit. Each fills a buffer to
just under 2^31 bytes, so they need a little over 2 GB of free memory; they take
about 15 seconds with `--release` and about two minutes without.

The width tables were also checked outside the test suite: a Cave program
printed `codepoint_width` for all 1114112 code points and a Python script
compared them with `unicodedata` (Unicode 16.0). They agree everywhere
except the 248 code points where Ochre departs on purpose: the soft
hyphen and 13 visible format characters count 1, 232 Hangul medial and
final jamo count 0, and the line and paragraph separators count 0.

## License

MIT or Apache-2.0, at your option.
