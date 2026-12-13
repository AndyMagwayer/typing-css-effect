# CSS typing timing controls

The sample at [index.html](index.html) uses two animations in [main.css](main.css). `typing 2s steps(22)` reveals the line in 22 jumps, and `blink .5s step-end infinite alternate` controls the border used as the cursor.

For a short replacement in the same monospace font, set both the width and the step count to the same character count. For instance, for a 12-character label start with `width: 12ch` and `steps(12)`. Changing the blink duration does not change the reveal speed.
