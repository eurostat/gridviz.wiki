# Multi-scale visualisation

The application should be able to render different data layers depending on the zoom level: Usually, detailled data layers, with high resolution, should be shown for large scales - more aggregated data layers, with large resolution should be shown for small layers.

A good indicator to determine when a data layer is no longer pertinent for a zoom level is the size of a data pixel, compared to a screen pixel:
- If the cells get smaller than the screen pixels, then lower resolution data should be shown instead
- If the cells get too large (more than 50 screen pixels for example), then higher resolution data should be shown (if available of course).

TODO
2 approaches:
- continuous zoom levels
- discrete zoom levels

TODO
Limit: for very high resolution, need for tiling

# Tiling

TODO explain principle

TODO requirements
tiling scheme
format

