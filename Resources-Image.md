Image/Sprite resource.

## Information

A simple image file, can be indexed or not. The english patch replaces the load
method allowing to load png directly, but it doesn't support indexed pngs, so
failing to load and using the original images. To make images to work with
palettes they must be indexed and placed into a Data Package.
