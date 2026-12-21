# typing-css-effect

## Tune the cursor separately from the typing

[main.css](main.css) draws the cursor as a 3px right border. The `blink` keyframe changes the border color to transparent and continues independently of the two-second `typing` animation. To show a steady cursor after the reveal, change or remove the blink animation rather than altering the text width.
