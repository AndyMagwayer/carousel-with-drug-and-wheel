# carousel-with-drug-and-wheel

Source: [index.html](index.html).

## Scope the artwork's window-span styles

[main.css](main.css) uses a bare `span` selector to paint absolutely positioned window panels with gradient backgrounds. The markup places the window spans inside cuboid faces. When embedding the scene next to explanatory copy, scope that selector to the scene's window markup; a normal inline span outside the picture should retain ordinary text layout.
