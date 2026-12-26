# carousel-with-drug-and-wheel

Source files: [index.html](index.html).

## Test rapid reversal of the day/night animation

[main.css](main.css) switches between `change-sm` and `change-ms` keyframes for `.moon-sun`, each with a three-second duration and `animation-fill-mode: forwards`. Try changing the checkbox again before the three seconds finish: the animations start from prescribed keyframe states rather than a shared continuously interpolated position. Check for a jump during reversal before relying on the effect in an interactive theme switch.
