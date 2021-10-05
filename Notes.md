Options as format for served data:
- https://www.cogeo.org/
- https://flatgeobuf.org/ - https://github.com/flatgeobuf/flatgeobuf

To read geotiff on client side: https://geotiffjs.github.io/

Make contours, from geotiff data: https://observablehq.com/@d3/geotiff-contours-ii


### Some high-level requirements

- A visualisation tool for gridded statistics on the web based on vector web-mapping approach (dynamic client-side on-the-fly rendering).
- High level of genericity: The tool should be reusable for any kind of gridded statistics. It should comply with grids defined in any CRS, for any resolution (rounded) and any geographical extent (European or national).
- Only squared grid cells.
- Fast visualisation (reduced loading and rendering time).
- Pan and zooming functionality. Possibly, a zoom threshold could be defined in order to shift from raster to vector visualisation mode. This threshold should depend on performance considerations and grid resolution.
- When a grid cell is passed-over, its value should be shown in a tooltip text.
- For developer users: A developer reusing the tool should be able to specify which data source is used for each zoom level. These datasources could be entire CSV files or tiled CSVs, depending on the zoom level. Different styles should be proposed (dee below some proposals). Ad-hoc specifications for the input data consumed could be defined and should be documented (here). It should certainly follow tiling principles. - Tools/services to support production of these data should be provided.
- The maps will be shown as a coverage. No background will be used to ensure no visual bias is introduced by the changing darkness of the background. In-- formation on the geographic context will be limited to foreground layers such as geographical names (main cities) and administrative borders.
- The tool should be based on open-source technologies to ensure wide sharing and reuse. The intention is to share it among the ESS to encourage the production and dissemination of gridded statistics.
...

### Some design principles and possible technological choices

- For performance reasons, the visualisation should be performed in the CRS of the grid (no reprojection on client side). It should especially not be constrained to the web mercator projection.
- The tool could be designed as a new Leaflet layer type and published as a plugin.
- First test with existing gridded statistics: Geostat population grid (2006 and 2011), accessibility grids, tourism attractivity grids. National datasets at sub-km resolutions could be used. The longer term objective is to be ready for the publication of the census 2021.
- Rendering based on SVG elements added on the fly to the DOM should be forgotten - strong performance limits are expected for large number of cells. Possible rendering techniques: Canvas, openGL.
...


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





### Tiled grid statistics

To ensure sufficient performance of the grid visualisation, it is necessary to tile the input cell statistics in order to request and render only the cells that are within the viewport.

Such tiled dataset for geostat population is available on: \\s-est-tpol\workspace\gridstat\data\pop_grid_tiled\pop_grid_<year>_<res>km\<x>\<y>.csv

where:

<year> is the year, 2011 or 2006,
<res> is the grid resolution in km, among {100,50,20,10,5,2,1},
<x> and <y> are the position of the tile in the tile frame. The axis orientation is from left to right and bottom to top. The origin position of the tiling frame is (0,0), the origin position of the LAEA CRS,
Each tile contains a maximum of 256*256 grid cells.

Each file lists the x,y and value of the grid cells contained in the tile. The x and y coordinates are expressed in the tile space (this is to ensure the file size is reduced).

Conversion formula
The viewer need to retrieve the tiles that are within the viewport (xGeoMin, yGeoMin, xGeoMax, yGeoMax). The tiles (Tx,Ty) to retrieve are those within [TxMin,TxMax] x [TyMin,TyMax] set, where:

TxMin = E( (xGeoMin - origin.x ) / (res * 256 )

TxMax = E( (xGeoMax - origin.x ) / (res * 256 ) +1

where res is the cell resolution, origin.x is the x coordinate of the origin point.  For TyMin and TyMax, similar formula can be used.



The formula to compute the cell geographic coordinates from its coordinates in the tile is:

xGeo = res * ( Tx * 256 + x ) + origin.x

where res is the cell resolution, x is the coordinate of the cell in the tile, Tx is the x position of the tile in the tiling frame, and origin.x is the x coordinate of the origin point of the tiling frame (usually (0,0) ). For Ygeo, a similar formula can be used.

Code
Tool to produce tiled datasets of gridded statistics: https://github.com/eurostat/JGiscoTools/blob/master/src/main/java/eu/europa/ec/eurostat/jgiscotools/gridstat/tiling/GridStatTiler.java

Process to produce tiled geostat population grid: https://github.com/eurostat/JGiscoTools/blob/master/src/main/java/eu/europa/ec/eurostat/jgiscotools/zzz/grid/PopGridTiling.java