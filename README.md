# carousel-with-drug-and-wheel

Source: [index.html](index.html).

## Retain the chosen day/night state when reducing animation

[main.css](main.css) uses three-second scene animations and the moon/sun switches with forwards fill. For a reduced-motion variant, ensure the checked and unchecked selectors assign their final transforms and colors directly before removing transitions or animations; suppressing keyframes alone may stop the checkbox from showing the intended theme.
