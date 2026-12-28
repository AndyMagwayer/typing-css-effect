# typing-css-effect

Open [index.html](index.html) to inspect the browser exercise.

## Keep the text position stable while the box grows

The centered grid in [main.css](main.css) uses `place-items: center`, while `typing` animates the width of the element from zero to its final size. Centering a changing-width child means its left edge also moves during the reveal. In a derivative that needs a fixed first-character position, reserve the final width in an outer wrapper and animate a left-aligned inner reveal box. Compare the left edge at the first and last frames.
