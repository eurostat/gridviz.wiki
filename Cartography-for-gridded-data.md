Gridded statistics are most of the time shown using color shade variations. This page lists possible more advanced cartographic technics for more advanced visualisation, especially for multivariate visualisation.

# Color and size

Grid cells can be shown with different colors, size or both combined.

![](https://github.com/eurostat/gridviz/raw/master/docs/wiki/img/size_bertin.jpg)

Bivariate maps:

![](https://github.com/eurostat/gridviz/raw/master/docs/wiki/img/size_color.jpg)

![](https://github.com/eurostat/gridviz/raw/master/docs/wiki/img/bivariate.png)

![](https://github.com/eurostat/gridviz/raw/master/docs/wiki/img/bivariate2.jpg)

[](https://bostonography.com/wp-content/uploads/2013/11/HalftoneMayorElect2013_sm.jpg)

See: http://bostonography.com/2013/halftones-walsh-connolly/

Shape can also be used to differenciate the cells.

# Composition

At each grid cell, show a symbol (like a pie chart) giving some composition. For example, the population composition by age.

![](https://github.com/eurostat/gridviz/raw/master/docs/wiki/img/composition_ring.png)

Possible implementations:
- Donuts
- Pie charts
- Flags
- Stripped circles

# Line/spike/ridge maps

![](https://github.com/eurostat/gridviz/raw/master/docs/wiki/img/lines_bertin.png)

![](https://github.com/eurostat/gridviz/raw/master/docs/wiki/img/spike.png)

See: https://observablehq.com/@d3/spike-map?collection=@observablehq/county-maps

![](https://raw.githubusercontent.com/riatelab/linemap/master/img/mordor2.png)

![](https://camo.githubusercontent.com/69feb21aeb13f1b04f4bd9e3f1e9beea93c3f94f6b3bea765bf71260ee97777d/68747470733a2f2f6d746d782e6769746875622e696f2f626c6f672f636172746f5f6c69676e65735f66696c65732f6669677572652d68746d6c2f6c796f6e5f706f702d312e706e67)

See: https://github.com/riatelab/linemap

[](https://miro.medium.com/max/2400/1*Ykyf7xIIvXh9GiuMdTI8AQ.png)

See: https://github.com/ColCarroll/ridge_map and https://towardsdatascience.com/beautiful-ridge-maps-with-python-640906a30e10



# Kernel smoothing - contours

Kernel smoothing allows showing major trends in spatial distribution. Such map is sometimes called "heat map".

![](https://github.com/eurostat/gridviz/raw/master/docs/wiki/img/kernel_smoothing.png)

See https://www.insee.fr/en/statistiques/fichier/3635545/imet131-l-chapitre-8.pdf and https://www.researchgate.net/publication/262605807_Kernel_density_estimation_and_hotspot_mapping_Examining_the_influence_of_interpolation_method_grid_cell_size_and_bandwidth_on_crime_forecasting

![](https://github.com/eurostat/gridviz/raw/master/docs/wiki/img/kernel_smoothing2.png)

See https://www.inwt-statistics.com/read-blog/the-representation-of-corona-incidence-figures-in-space-and-time.html and https://www.inwt-statistics.com/read-blog/covid-19_heat-map_of-local_7-day_incidences_over_time.html and https://cran.r-project.org/web/packages/Kernelheaping/index.html

Contour maps

![](https://github.com/eurostat/gridviz/raw/master/docs/wiki/img/contours.png)

See https://observablehq.com/collection/@d3/d3-contour

[](https://raw.githubusercontent.com/riatelab/tanaka/master/img/circle.png)

See https://github.com/riatelab/tanaka

See http://www.dwtkns.com/density/



# 3D

![](https://github.com/eurostat/gridviz/raw/master/docs/wiki/img/3d.png)

# Orientation - stream - animation

Orientation can be used to show changes.

![](https://github.com/eurostat/gridviz/raw/master/docs/wiki/img/orientation.png)

See: https://www.washingtonpost.com/graphics/politics/2016-election/election-results-from-coast-to-coast/

![](https://github.com/eurostat/gridviz/raw/master/docs/wiki/img/animation.png)

See: https://ihcantabria.github.io/Leaflet.CanvasLayer.Field/example_VectorFieldAnim_With_ScalarField.html
