# carousel-with-drug-and-wheel

Browser prototype. Source: [index.html](index.html), [main.css](main.css), [main.js](main.js), [package.json](package.json).

## Separate glow from depth when changing the artwork

The scene stylesheet combines `transform-style: preserve-3d` with multiple `drop-shadow()` filters on different layers. When a replacement looks too flat or too bright, disable the filters temporarily in DevTools to distinguish a lighting problem from a layer-position problem.
