# typing-css-effect

Open [index.html](index.html) to inspect the browser exercise.

## Check the full-height wrapper on a short viewport

[main.css](main.css) gives `.wrapper` a height of `100vh` but does not reset the document body margin. Browser default margins can make the page taller than the viewport even when the line itself fits, creating a small vertical scroll range. Inspect the body and wrapper rectangles after the word reveal on a short viewport; use an intentional margin reset or size the wrapper to the actual enclosing layout when reusing it.
