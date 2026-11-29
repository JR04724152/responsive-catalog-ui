# Responsive Catalog UI (Lab 02)

A two-screen Flutter catalog of computer parts and accessories built with Material 3.

## Layout & Breakpoints

This responsive catalog uses `LayoutBuilder` and Material 3 window size breakpoints (`< 600` dp, `600–839` dp, and `>= 840` dp) based on the actual width available to the catalog body rather than the full device screen. Narrow viewports render a single-column `ListView.builder` with `ProductTile` rows for easy thumb scrolling, medium viewports switch to a two-column `GridView.builder` of `ProductCard` items, and wide viewports expand to three columns to make better use of horizontal space without stretching cards or images.

## Features

- Responsive list (`< 600px`), 2-column grid (`600–839px`), and 3-column grid (`>= 840px`)
- Product detail screen with `SingleChildScrollView` and category `Chip`
- Light and dark Material 3 themes from a single seed color with an `AppBar` toggle
- Image `semanticLabel` attributes, `IconButton` tooltips, and accessible touch targets