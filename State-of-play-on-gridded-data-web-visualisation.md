This page lists of some existing tools and techniques for inspiration, as examples (good or not so good), on interactive visualisation of gridded statistics.

- http://bl.ocks.org/letmaik/e71eae5b3ae9e09f8aeb288c3b95230b - Starting point for using a canvas grid with Leaflet
- https://dancooksonresearch.carto.com/u/dancookson/viz/49ca276c-adf9-454a-8f64-0ccf0e46eed0/embed_map - Based on raster data - no client side rendering. Mechanisms to allow mouse over tooltips with values (based on UTF grids approach certainly).
- UTF grids:
  - https://blog.mapbox.com/how-interactivity-works-with-utfgrid-3b7d437f9ca9
  - https://github.com/mapbox/utfgrid-spec/blob/master/1.3/utfgrid.md
  - https://github.com/mapbox/utfgrid-spec
- http://www.dwtkns.com/density/# Based on a static image series: http://www.dwtkns.com/density/m.png
- https://deck.gl/ and https://kepler.gl/
- http://blog.mastermaps.com/2015/11/mapping-grid-based-statistics-with.html Code is there: https://github.com/GeoForum/veiledning08
- https://github.com/Viglino/insee-map - Based on OL. No tiling. Generation of multi-resolution pyramid on client-side. Several stat variables. Rendering on canvas (?).
- https://ihcantabria.github.io/Leaflet.CanvasLayer.Field/example_VectorFieldAnim_With_ScalarField.html - Select 'derived magnitude' to see - how an ASCII file is rendered onto the canvas. Code here: https://github.com/IHCantabria/Leaflet.CanvasLayer.Field/blob/master/src/ScalarField.js
- https://www.pixijs.com/ + zoomable https://www.npmjs.com/package/pixi-viewport
- https://threejs.org/
- [cogeo](https://www.cogeo.org/), with [geotiffjs](https://geotiffjs.github.io/).
- [flatgeobuf](https://flatgeobuf.org/)

Some examples of existing grid visualisations:

- AT: https://www.statistik.at/atlas/?mapid=them_bevoelkerung_bevoelkerungsstand&layerid=layer1&sublayerid=sublayer0&languageid=1
- EE: https://estat.stat.ee/StatistikaKaart/VKR
- SI: https://gis.stat.si/#lang=en
- IT: http://gisportal.istat.it/GriAnalyst
- FI: https://kartta.paikkatietoikkuna.fi/?lang=en
- FI: http://www.stat.fi/org/avoindata/paikkatietoaineistot/vaestoruutuaineisto_1km_en.html - Example of an inefficient grid viewer which fails to visualize grid cells at large scales.
- PL: https://geo.stat.gov.pl/imap/?locale=en
- NO: https://kart.ssb.no/
- FR: https://statistiques-locales.insee.fr/#c=indicator&i=filosofi.med&s=2018&view=map10