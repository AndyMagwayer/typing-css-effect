# typing-css-effect

Open [index.html](index.html) to inspect this browser exercise.

## Treat the animation as visual text rather than live typing

The entire phrase is already a text node in [index.html](index.html); [main.css](main.css) only changes the width of its visible box. Assistive technology does not need the string to be re-announced one character per CSS step. In a reuse, leave the complete meaningful text available and avoid adding live-region announcements just to reproduce the visual cursor.
