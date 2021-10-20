### State of play

List of some existing tools and techniques for inspiration, as examples (good or bad), on interactive visualisation of gridded statistics.

http://bl.ocks.org/letmaik/e71eae5b3ae9e09f8aeb288c3b95230b - Starting point for using a canvas grid with Leaflet
https://dancooksonresearch.carto.com/u/dancookson/viz/49ca276c-adf9-454a-8f64-0ccf0e46eed0/embed_map - Based on raster data - no client side rendering. Mechanisms to allow mouse over tooltips with values (based on UTF grids approach certainly).
UTF grids:
https://blog.mapbox.com/how-interactivity-works-with-utfgrid-3b7d437f9ca9
https://github.com/mapbox/utfgrid-spec/blob/master/1.3/utfgrid.md
https://github.com/mapbox/utfgrid-spec
http://www.dwtkns.com/density/# Based on a static image series: http://www.dwtkns.com/density/m.png
https://deck.gl/ and https://kepler.gl/
http://blog.mastermaps.com/2015/11/mapping-grid-based-statistics-with.html Code is there: https://github.com/GeoForum/veiledning08
https://github.com/Viglino/insee-map - Based on OL. No tiling. Generation of multi-resolution pyramid on client-side. Several stat variables. Rendering on canvas (?).
https://ihcantabria.github.io/Leaflet.CanvasLayer.Field/example_VectorFieldAnim_With_ScalarField.html - Select 'derived magnitude' to see how an ASCII file is rendered onto the canvas. Code here: https://github.com/IHCantabria/Leaflet.CanvasLayer.Field/blob/master/src/ScalarField.js
https://www.pixijs.com/ + zoomable https://www.npmjs.com/package/pixi-viewport
https://threejs.org/
http://www.stat.fi/org/avoindata/paikkatietoaineistot/vaestoruutuaineisto_1km_en.html - Example of an inefficient grid viewer which fails to visualize grid cells at large scales.
TODO: list existing initiatives in NSIs on grid visualisation.

National gridded stats:

NO: https://ogc.ssb.no/wfs.ashx?service=WFS&request=GetCapabilities
FR: https://www.insee.fr/fr/statistiques/4176290?sommaire=4176305
NL: https://www.cbs.nl/nl-nl/dossier/nederland-regionaal/geografische-data/kaart-van-100-meter-bij-100-meter-met-statistieken and https://www.cbs.nl/nl-nl/dossier/nederland-regionaal/geografische-data/kaart-van-500-meter-bij-500-meter-met-statistieken.

International gridded stats:

CORINE https://land.copernicus.eu/pan-european/corine-land-cover/lcc-2012-2018?tab=download
NASA Earth Data: https://sedac.ciesin.columbia.edu/search/data?contains=Gridded


See: https://www.eea.europa.eu/data-and-maps/explore-interactive-maps/land-take-2000-2018 Here is an example of extremely rich and detailled gridded dataset which cannot be visualised properly with current techniques. This provides an interesting application case for the future viewer.

