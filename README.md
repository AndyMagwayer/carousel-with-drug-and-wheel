# carousel-with-drug-and-wheel

## Two prototypes are not connected

The day/night scene in [index.html](index.html) does not load [main.js](main.js), and the page has no `image-track` element. The separate script expects that element for mouse and touch dragging. Loading it alone will not turn this scene into a carousel; test the checkbox and any drag prototype independently.
