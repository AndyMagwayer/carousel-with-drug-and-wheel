# carousel-with-drug-and-wheel

Source: [index.html](index.html).

## Keep the theme checkbox focusable

[main.css](main.css) hides every input with `display: none`, including the `#day-night` checkbox used by the adjacent label in [index.html](index.html). The label can toggle it with a pointer but is not a native keyboard focus target. In a future source change, visually hide rather than remove the checkbox from focus order, then check Space operation and a visible focus indicator on the switch.
