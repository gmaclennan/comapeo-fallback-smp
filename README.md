# @comapeo/fallback-smp

A global fallback base map for [Comapeo](https://comapeo.app/) packaged as a [Styled Map Package (SMP)](https://github.com/digidem/styled-map-package). This map is designed to provide basic offline mapping functionality when no internet connection is available and users don't have a detailed custom map downloaded for their area.

## Overview

This package contains a simplified global map with essential geographic features, optimized for small file size and offline use. The map data is sourced from [Natural Earth](https://naturalearthdata.com) via the [mapeo-offline-map](https://github.com/digidem/mapeo-offline-map) package and packaged as a Styled Map Package for use in Comapeo.

## Map Features

The fallback map includes the following layers:

### Geographic Features
- **Land masses** - Basic continental outlines in a subtle tan color
- **Ocean** - Light blue background for water bodies
- **Rivers** (1,633 features) - Major rivers and waterways globally, with opacity that varies by zoom level
- **Lakes** (412 features) - Significant lakes and water bodies
- **Boundaries** - Country borders with a subtle gray appearance
- **Graticule** - Latitude/longitude grid lines at 0.1°, 1°, and 10° intervals for reference

### Visual Style
The map uses a simple, clean color scheme:
- Ocean/water: Light blue (`#78bced`)
- Land: Tan/beige (`#ece1cb`)
- Boundaries: Gray (`#828282`)
- Grid lines: Black with varying opacity based on zoom level

All features use appropriate zoom-level filtering and opacity interpolation to ensure the map remains readable at different scales.

## File Size

The packaged map (`comapeo-fallback-map.smp`) contains approximately 14MB of GeoJSON data embedded in the style specification. This size is intentionally kept small to:
- Minimize app bundle size when distributed with Comapeo
- Reduce memory usage when loading the map
- Enable quick loading even on lower-end devices

## Usage

### Installation

```bash
npm install @comapeo/fallback-smp
```

### In Your Application

The main export is the compiled `.smp` file:

```javascript
import fallbackMap from '@comapeo/fallback-smp'
// Path to: dist/comapeo-fallback-map.smp
```

The Styled Map Package can be consumed by applications that support the SMP format. See the [styled-map-package](https://github.com/digidem/styled-map-package) specification for details on how to read and render SMP files.

### Preview

To preview the map locally:

```bash
npm install
npm run preview
```

This will build the map package and open a viewer.

## Development

### Building

The map package is automatically built during the `npm pack` process. To manually build:

```bash
npm run prepack
```

This will:
1. Import the offline map style from `mapeo-offline-map`
2. Package it as a Styled Map Package using the `styled-map-package` library
3. Output the result to `dist/comapeo-fallback-map.smp`

### Build Process

The build script (`scripts/build.js`) uses the following process:

1. Imports the map style from the `mapeo-offline-map` package
2. Creates a Writer instance from `styled-map-package`
3. Streams the packaged map to a `.smp` file

The `.smp` format is a specialized archive containing the Mapbox GL style specification with embedded GeoJSON data sources.

## Data Sources

All geographic data is sourced from [Natural Earth](https://naturalearthdata.com), a public domain map dataset built from a variety of sources. The data is processed and packaged by the [mapeo-offline-map](https://github.com/digidem/mapeo-offline-map) project.

## Technical Details

- **Style Version**: Mapbox GL Style Spec v8
- **Coordinate Precision**: 0.01 degrees (~1.1 km at the equator)
- **Format**: Styled Map Package (`.smp`)
- **GeoJSON Features**: ~2,049 total features across all layers
- **Geometry Types**: LineString, MultiLineString, Polygon, GeometryCollection

## Related Projects

- [Comapeo](https://comapeo.app/) - The main application that uses this map
- [styled-map-package](https://github.com/digidem/styled-map-package) - The SMP format specification and tools
- [mapeo-offline-map](https://github.com/digidem/mapeo-offline-map) - Source of the map data and style

## License

MIT © Gregor MacLennan

Map data from Natural Earth (public domain)
