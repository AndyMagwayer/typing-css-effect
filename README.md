# typing-css-effect

Browser exercise. Source: [index.html](index.html), [main.css](main.css).

## Replay versus repeating the effect

The `typing` animation in [main.css](main.css) has no repeat count, unlike the infinite `blink` cursor. Its normal final width comes from `.typing-demo`, not a recurring reveal. If adding a Replay control, restart just the typing animation or reconstruct the animated element; changing the cursor's blink state will not replay the sentence.
