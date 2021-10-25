Gridded statistics are most of the time shown using color shade variations. This page lists possible more advanced cartographic technics for more advanced visualisation, especially for multivariate visualisation.

# Color and size

Grid cells can be shown with different colors, size or both combined (when showing 2 variables):

![](https://github.com/eurostat/gridviz/raw/master/docs/wiki/img/size_bertin.jpg)

![](https://github.com/eurostat/gridviz/raw/master/docs/wiki/img/size_color.jpg)

![](https://github.com/eurostat/gridviz/raw/master/docs/wiki/img/bivariate.png)

![](https://github.com/eurostat/gridviz/raw/master/docs/wiki/img/bivariate2.jpg)

To show the spatial relation between two or several variables, several symbols can also be shown next to each other:

![](https://bostonography.com/wp-content/uploads/2013/11/HalftoneMayorElect2013_sm.jpg)

See http://bostonography.com/2013/halftones-walsh-connolly/

NB: Different cell shapes (square, circle, diamond, rectangle, triangle, etc.) could also be used to differentiate them.

# Composition

For statistical variables showing a breakdown of a total (example: population by gender, age group, GDP per NACE code, etc.) such composition can be shown by decomposing the grid cell symbol into different pieces and showing them differently.

![](https://github.com/eurostat/gridviz/raw/master/docs/wiki/img/composition_ring.png)

Possible implementations:
- Pie charts
- Donuts
- Flags
- Stripped circles

(TODO insert image)

# Line/spike/ridge maps

Grid cells are displayed by raw, as a line.

![](https://github.com/eurostat/gridviz/raw/master/docs/wiki/img/lines_bertin.png)

![](https://github.com/eurostat/gridviz/raw/master/docs/wiki/img/spike.png)

See https://observablehq.com/@d3/spike-map?collection=@observablehq/county-maps

![](https://raw.githubusercontent.com/riatelab/linemap/master/img/mordor2.png)

![](https://camo.githubusercontent.com/69feb21aeb13f1b04f4bd9e3f1e9beea93c3f94f6b3bea765bf71260ee97777d/68747470733a2f2f6d746d782e6769746875622e696f2f626c6f672f636172746f5f6c69676e65735f66696c65732f6669677572652d68746d6c2f6c796f6e5f706f702d312e706e67)

See https://github.com/riatelab/linemap

![](https://miro.medium.com/max/2400/1*Ykyf7xIIvXh9GiuMdTI8AQ.png)

See https://github.com/ColCarroll/ridge_map and https://towardsdatascience.com/beautiful-ridge-maps-with-python-640906a30e10



# Kernel smoothing / contour / heat map

Kernel smoothing allows showing major trends in a spatial distribution. Such map is sometimes called "heat map". The smoothed values can be shown using hypsometric tints or contour lines, or both combined.

![](https://github.com/eurostat/gridviz/raw/master/docs/wiki/img/kernel_smoothing.png)

See https://www.insee.fr/en/statistiques/fichier/3635545/imet131-l-chapitre-8.pdf and https://www.researchgate.net/publication/262605807_Kernel_density_estimation_and_hotspot_mapping_Examining_the_influence_of_interpolation_method_grid_cell_size_and_bandwidth_on_crime_forecasting

![](https://github.com/eurostat/gridviz/raw/master/docs/wiki/img/kernel_smoothing2.png)

See https://www.inwt-statistics.com/read-blog/the-representation-of-corona-incidence-figures-in-space-and-time.html and https://www.inwt-statistics.com/read-blog/covid-19_heat-map_of-local_7-day_incidences_over_time.html and https://cran.r-project.org/web/packages/Kernelheaping/index.html

See https://observablehq.com/@uwdata/fast-kde

Contour maps

![](https://github.com/eurostat/gridviz/raw/master/docs/wiki/img/contours.png)

See https://observablehq.com/collection/@d3/d3-contour

![](https://raw.githubusercontent.com/riatelab/tanaka/master/img/circle.png)

See https://github.com/riatelab/tanaka

See another possibility: http://www.dwtkns.com/density/




# Orientation - stream - animation

Orientation can be used to show changes. The orientation of the symbol (typically a segment) can be proportional to a variation. The width and color of the segment can be used to show other variables.

![](https://github.com/eurostat/gridviz/raw/master/docs/wiki/img/orientation.png)

See https://www.washingtonpost.com/graphics/politics/2016-election/election-results-from-coast-to-coast/

Animations: Screen symbols may be animated, the amplitude and direction of the movement being linked to a change of a variable.

![](https://github.com/eurostat/gridviz/raw/master/docs/wiki/img/animation.png)

See https://ihcantabria.github.io/Leaflet.CanvasLayer.Field/example_VectorFieldAnim_With_ScalarField.html




# 3D

![](https://github.com/eurostat/gridviz/raw/master/docs/wiki/img/3d.png)

NB: These visualisations "hide" part of the data, which are located behind peeks.
