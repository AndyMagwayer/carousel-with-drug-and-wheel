# carousel-with-drug-and-wheel

Source: [index.html](index.html).

## Duplicate keyframe names override earlier definitions

[main.css](main.css) declares `@keyframes change-ms` twice with the same stops. A later definition with the same name wins rather than merging with the earlier one. If changing the sun-to-moon animation, inspect both declarations and consolidate them in a future source change so a timing edit is not silently overridden.
