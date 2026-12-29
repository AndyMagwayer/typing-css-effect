# typing-css-effect

Open [index.html](index.html) to inspect this browser exercise.

## Account for the cursor border when measuring a reveal box

The `.typing-demo` in [main.css](main.css) sets a 22ch width and a 3px right border, with no explicit box-sizing rule. Under content-box sizing, the finished outer box is 22ch plus the cursor width. In an integration that globally changes box sizing to border-box, the same 22ch declaration reserves three fewer pixels for the text. Compare content width and border width in Computed styles before diagnosing a clipped final character as a stepping error.
