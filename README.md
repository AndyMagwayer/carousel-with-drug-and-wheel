# carousel-with-drug-and-wheel

Source: [index.html](index.html).

## Keep the theme switch large enough on small screens

The visible switch in [main.css](main.css) is `13vmin` wide and `5vmin` high, with its highlight rendered by pseudo-elements. On a 320px-wide portrait viewport the label itself is nominally just 16px high. For an embedded version, give the actual switch a practical minimum hit area and test tapping near both ends at that width, separately from the animated highlight.
