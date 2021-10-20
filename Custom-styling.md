To display grid cells, a typical grid statistics visualisation tool would simply go through the list of cells to display, for each of them select the color corresponding to the cell statistical value, and then fill a square with this color at the location of the grid cell. GridViz is designed to allow more advanced visualisation techniques such as the ones presented on [this page](https://github.com/eurostat/gridviz/wiki/Cartography-for-gridded-data).

For this purpose, each visualisation style is designed at the level of a group of cells (and not at the level of each individual cell) through a generic function **draw(cells, style)** where **cells** is the list of cells to display (typically the ones within the viewer viewport) and **style** is an object describing all parameters of the visualisation style.

Developpers can enrich the library of styles by defining new styles.

Note: Maybe this way of doing is not the most suitable with webGL and some of the rendering operations must be transferred at GPU level.

Here are some examples of implementations.

# Examples

## Color

draw(cells, style){
- for each cell:
- get cell color: color = style.legend(cell.value)
- draw cell as a square: drawSquare(toScreenX(cell.x), toScreenY(cell.y), toScreenRes(resolution), color)
}

## Color and size

draw(cells, style){
- for each cell:
- get cell color: color = style.legendColor(cell.value1)
- get cell size: size = style.legendSize(cell.value2)
- compute offset: offset = (toScreenRes(resolution)-size)*0.5
- draw cell as a square: drawSquare(toScreenX(cell.x)+offset, toScreenY(cell.y)+offset, size, color)
}

## Lines

draw(cells, style){
- sort cells by y and x, in ascending order
- for each cell row
- for each pair of consecutive cells in the raw, starting from left to right:
- get height values for both cells: h1 = style.legend(cell1.value); h2 = style.legend(cell2.value);
- draw line for the cells: drawLine(toScreenX(cell1.x), toScreenY(cell1.y) +h1, toScreenX(cell2.x), toScreenY(cell2.y) +h2, style.color, style.width)

}

## Kernel smoothing

draw(cells, style){
- apply kernel smoothing for the cell values to get new values: The new value of a cell becomes the weighted avrage of its neighboring cells. This could rely on an external library.
- draw the cells with these new smoothed values, using color by value legend.
}

## Others

In a similar way, other styles could be defined.

# Requirements

To define style in such a way, there is a need to expose some basic rendering functions to the developper, so that he can use them within his **draw(cells, style)** function. These function include:
- conversion functions from geographical coordinates to screen coordinates
- A function to draw a triangle
- A function to draw squares/rectangles (fill color/texture and stroke color)
- A function to draw lines of a given width and color
- etc.
