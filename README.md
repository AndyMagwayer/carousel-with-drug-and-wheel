# carousel-with-drug-and-wheel

## Window colors use an animated angle

[main.css](main.css) registers `--glass` as an angle using `@property`; the `--luz1`, `--luz2` and `--luz3` variables derive HSL colors from it. If the windows change hue abruptly but the sky still moves, inspect whether the browser supports the registered property and whether its computed angle changes during the transition.
