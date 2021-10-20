To display grid cells, a typical grid statistics visualisation tool would simply go through the list of cells, for each of them select the color corresponding to the statistical value, and then fill a square with this color at the location of the grid cell.

GridViz is designed to allow more advanced visualisation techniques such as the ones presented on [this page](https://github.com/eurostat/gridviz/wiki/Cartography-for-gridded-data).

For this purpose, each visualisation type should be designed at the level of a group of cells (and not at the level of each individual cell) through a generic function **draw(cells, style)** where **cells** is the list of cells to display (typically the ones within the viewer viewport) and **style** is an object describing all parameters of the visualisation style.

TODO





Make contours, from geotiff data: https://observablehq.com/@d3/geotiff-contours-ii

