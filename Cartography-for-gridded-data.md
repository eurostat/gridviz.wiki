Gridded statistics are most of the time shown using color shade variations. This page lists possible more advanced cartographic technics for more advanced visualisations.

TODO


![](https://github.com/eurostat/gridviz/raw/master/docs/wiki/img/3d.png)
![](https://github.com/eurostat/gridviz/raw/master/docs/wiki/img/bivariate.png)
![](https://github.com/eurostat/gridviz/raw/master/docs/wiki/img/bivariate2.png)
![](https://github.com/eurostat/gridviz/raw/master/docs/wiki/img/composition_ring.png)
![](https://github.com/eurostat/gridviz/raw/master/docs/wiki/img/kernel_smoothing.png)
![](https://github.com/eurostat/gridviz/raw/master/docs/wiki/img/lines_bertin.png)
![](https://github.com/eurostat/gridviz/raw/master/docs/wiki/img/size_bertin.png)
![](https://github.com/eurostat/gridviz/raw/master/docs/wiki/img/size_color.png)


# Kernel smoothing / heat map

This allow showing major trends in spatial distribution, removing the MAUP effect.

The user could be offered to switch among different representations and adjust parameters (class breaks, color ramps, kernel radius, symbol shapes, etc.) to allow improved exploration of the data.

See:

https://www.insee.fr/en/statistiques/fichier/3635545/imet131-l-chapitre-8.pdf

https://www.researchgate.net/publication/262605807_Kernel_density_estimation_and_hotspot_mapping_Examining_the_influence_of_interpolation_method_grid_cell_size_and_bandwidth_on_crime_forecasting

# Proportional symbols (aka "bubble maps")
Image result for bertin visualisation lines
Combination size/color
bivariate legend key

 

# Bivariate color scale - size/color


# 3D

Image result for population map 3d

Other similar example: https://observablehq.com/@d3/spike-map?collection=@observablehq/county-maps

Equivalent in R:
https://github.com/riatelab/linemap
https://github.com/riatelab/tanaka

# Orientation / color value / size
On the use of orientation to show changes: https://www.washingtonpost.com/graphics/politics/2016-election/election-results-from-coast-to-coast/

# Composition
At each grid cell, show a symbol (like a pie chart) giving some composition. For example, the population composition by age.

# Graduated symbol map

http://bostonography.com/2013/halftones-walsh-connolly/
