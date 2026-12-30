# typing-css-effect

Source: [index.html](index.html).

## Count rendered spaces before setting reveal width

The single text node in [index.html](index.html) is indented across lines, but `white-space: nowrap` in [main.css](main.css) collapses ordinary whitespace in addition to preventing wrapping. Do not count indentation and source newlines when sizing the reveal. In a derivative that intentionally needs repeated spaces (for example a command preview), compare `white-space: pre` and the resulting visible width before changing the animation.
