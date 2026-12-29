# carousel-with-drug-and-wheel

Source: [index.html](index.html).

## Avoid the initial star-field position snap

[main.css](main.css) animates `.content:after` with `start-stars` from `top: -100%` to `top: 0%`, but its unchecked resting declaration is `top: -16vmin` and the animation has no forwards fill mode. Compare the star field just before and after the three-second intro; synchronize the resting position with the final keyframe if a jump is visible.
