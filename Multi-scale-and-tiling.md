# Multi-scale visualisation

The application should be able to render different gridded datasets depending on the zoom level: Higher resolution grids should be shown for larger scales - and larger resolution grids should be shown for small scales.

A good indicator to determine when a gridded dataset is no longer pertinent for a zoom level is its resolution compared to screen pixel size:
- If the grid cells are smaller than the screen pixels, then a lower resolution grid should be shown instead.
- If the grid cells are too large (more than 50 screen pixels for example), then a higher resolution grid should be shown (if available of course). In such case, it gets also possible to show more information for each grid cell, such as for example a composition or a combination of several values.

For multi-scale visualisation, two approaches are possible:

### Discrete zoom levels


### Continuous zoom levels



TODO
Limit: for very high resolution, need for tiling

# Tiling

TODO explain principle

TODO requirements
tiling scheme
format

