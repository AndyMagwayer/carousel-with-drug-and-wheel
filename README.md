# carousel-with-drug-and-wheel

## Cuboid face order is part of the model

Each `.cuboid` in [index.html](index.html) contains six `.side` elements. [main.css](main.css) assigns the face transforms by `nth-of-type(1)` through `nth-of-type(6)` and derives dimensions from `--width`, `--depth` and `--height`. Keep new decorations inside a face rather than inserting another face: a new sibling of the same element type can shift the index, rotating the wrong surface.
