# Tempo API

Tempo API is a high-performance weather data visualization and analysis service. It provides weather maps, isolines, and statistics for various meteorological parameters such as temperature, wind, precipitation, and pressure. The API is built with FastAPI and uses ECMWF OpenData as its data source.

## Features

- Retrieves global forecast data from ECMWF OpenData
- Generates color weather maps and isolines (contour lines)
- Provides metadata and statistics for each weather parameter
- Offers easy-to-use REST API endpoints
- Includes interactive documentation at /docs (Swagger UI)
- Supports Docker and Python execution
- Optimized performance with efficient caching and vectorized operations
- Automatic cache management with configurable expiration
- Error handling and fallback mechanisms for data retrieval

## Performance Optimizations

The API has been optimized for better performance and reliability:

- Vectorized palette application using optimized NumPy operations
- Efficient NaN handling with early detection and optimized replacement
- Chunked GRIB file reading for reduced memory usage
- Smart caching with automatic cache validation and error recovery
- Optimized image processing with conditional resizing
- Improved isoline generation with adaptive smoothing for large datasets
- Better error handling throughout the codebase
- Type hints for improved code quality and IDE support

## Getting Started

### Prerequisites

- Python 3.11 or higher
- Docker and Docker Compose (optional, for containerized deployment)

### Installation

1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

2. Run the API:
   ```bash
   python main.py
   ```

3. Or use Docker (recommended):
   ```bash
   docker-compose up --build
   ```

4. Access the interactive documentation:
   Navigate to localhost:3000/docs in your browser

The API will be available at localhost:3000 by default.

## API Endpoints

### Main Endpoints

- `/[layer]/{timestamp}/data.color.webp` - Weather map image (WebP, colorized)
- `/[layer]/{timestamp}/data.byte.webp` - Byte array image (WebP, for WebGL)
- `/[layer]/{timestamp}/isolines.geojson` - Isolines (GeoJSON, only for pressure)
- `/[layer]/{timestamp}/info` - Metadata and statistics
- `/themes.json` - List of available layers and palettes
- `/health` - Health check endpoint
- `/v1/` - API v1 information
- `/v1/themes` - Available weather themes
- `/v1/health` - Health check for v1 API

### Available Layers

Replace `{layer}` with one of:
- `temperature` - 2-meter temperature in Kelvin
- `mean_sea_level_pressure` - Mean sea level pressure in Pascals
- `total_precipitation` - Total precipitation in millimeters
- `wind` - 10-meter wind speed in meters per second

### Timestamp Format

Replace `{timestamp}` with a string in format YYYYMMDDHH (e.g., `2025091312` for September 13, 2025 at 12:00 UTC).

The API accepts timestamps within -120 hours to +120 hours from the current UTC time.

## Usage Examples

### Vue + Deck.gl Integration

```vue
<script setup>
import { ref, onMounted } from "vue";
import axios from "axios";
const apiBaseUrl = "http://localhost:3000";
const weatherLayers = ref([]);
const loadWeatherThemes = async () => {
  const response = await axios.get(`${apiBaseUrl}/themes.json`);
  weatherLayers.value = Object.keys(response.data);
};
onMounted(loadWeatherThemes);
</script>
<template>
  <div>
    <div v-for="layer in weatherLayers" :key="layer">
      <code>{{ layer }}</code>
    </div>
  </div>
</template>
```

### Temperature Layer

```js
import { BitmapLayer } from "@deck.gl/layers";
const imageUrl = `${apiBaseUrl}/temperature/{timestamp}/data.color.webp`;
const bounds = [-180, -90, 180, 90];
const temperatureLayer = new BitmapLayer({
  id: "temperature-layer",
  image: imageUrl,
  bounds,
  opacity: 0.6,
  pickable: true,
  visible: true,
  _imageCoordinateSystem: 1,
  autoHighlight: false,
});
deckOverlay.setProps({ layers: [temperatureLayer] });
```

### Mean Sea Level Pressure Layer

```js
import { BitmapLayer, GeoJsonLayer } from "@deck.gl/layers";
const imageUrl = `${apiBaseUrl}/mean_sea_level_pressure/{timestamp}/data.color.webp`;
const geojsonUrl = `${apiBaseUrl}/mean_sea_level_pressure/{timestamp}/isolines.geojson`;
const bounds = [-180, -90, 180, 90];
const mslLayer = new BitmapLayer({
  id: "msl-layer",
  image: imageUrl,
  bounds,
  opacity: 0.6,
  pickable: true,
  visible: true,
  _imageCoordinateSystem: 1,
  autoHighlight: false,
});
const isolinesLayer = new GeoJsonLayer({
  id: "msl-isolines",
  data: geojsonUrl,
  stroked: true,
  filled: false,
  getLineColor: [255, 255, 255],
  getLineWidth: 2,
});
deckOverlay.setProps({ layers: [mslLayer, isolinesLayer] });
```

### Total Precipitation Layer

```js
import { BitmapLayer } from "@deck.gl/layers";
const imageUrl = `${apiBaseUrl}/total_precipitation/{timestamp}/data.color.webp`;
const bounds = [-180, -90, 180, 90];
const precipLayer = new BitmapLayer({
  id: "precip-layer",
  image: imageUrl,
  bounds,
  opacity: 0.6,
  pickable: true,
  visible: true,
  _imageCoordinateSystem: 1,
  autoHighlight: false,
});
deckOverlay.setProps({ layers: [precipLayer] });
```

### Wind Layer

```js
import { BitmapLayer } from "@deck.gl/layers";
const imageUrl = `${apiBaseUrl}/wind/{timestamp}/data.color.webp`;
const bounds = [-180, -90, 180, 90];
const windLayer = new BitmapLayer({
  id: "wind-layer",
  image: imageUrl,
  bounds,
  opacity: 0.6,
  pickable: true,
  visible: true,
  _imageCoordinateSystem: 1,
  autoHighlight: false,
});
deckOverlay.setProps({ layers: [windLayer] });
```

## Using the /info Endpoint for Tooltips

Before rendering a layer or handling tooltips/clicks, always fetch `/[layer]/{timestamp}/info`. This endpoint provides the correct bounds, image size, and statistics for each layer and time. Use these values to map coordinates to pixels and retrieve the correct weather value.

Example:

```js
// Fetch info before rendering or handling clicks
const infoData = await axios.get(`${apiBaseUrl}/temperature/{timestamp}/info`);
const bounds = infoData.data.spatial_info.bounds;
const width = infoData.data.spatial_info.data_shape[1];
const height = infoData.data.spatial_info.data_shape[0];

// Use these in your tooltip logic
const handleClick = async (info, layerId) => {
  if (!selectedLayer.value || !info?.picked || !info?.coordinate) return;
  const [lon, lat] = info.coordinate;
  const [minLon, minLat, maxLon, maxLat] = bounds;
  // Calculate pixel position
  const normalizedLon = (lon - minLon) / (maxLon - minLon);
  const normalizedLat = (maxLat - lat) / (maxLat - minLat);
  const px = Math.max(
    0,
    Math.min(width - 1, Math.floor(normalizedLon * width))
  );
  const py = Math.max(
    0,
    Math.min(height - 1, Math.floor(normalizedLat * height))
  );
  // Get value from image data (see your palette mapping)
  const realValue = await getRealValueAtPixel(layerId, px, py, paletteMap);
  if (realValue === null) return;
  const formatFn = config.formatTooltip || ((v) => v.toFixed(2));
  const displayValue = formatFn(realValue);
  // Show extra info from /info if you want
  showTooltip({
    value: displayValue,
    units: config.units,
    coordinate: [lon, lat],
    min: infoData.data.data_statistics.min_value,
    max: infoData.data.data_statistics.max_value,
    timestamp: infoData.data.timestamp,
  });
};
```

This ensures your tooltips are always accurate and provide useful information to users.

## Caching

The API implements intelligent caching to improve performance:

- GRIB files are cached in `static/grib/` directory
- Generated images and GeoJSON files are cached in `static/` directory
- Cache files are automatically cleaned after 24 hours (configurable)
- Cache validation ensures corrupted files are automatically re-downloaded
- Cache keys include parameters, timestamps, and dimensions for proper invalidation

## Error Handling

The API includes comprehensive error handling:

- Automatic fallback to alternative forecast cycles when data is unavailable
- Graceful handling of missing or corrupted cache files
- Validation of timestamp ranges and formats
- Clear error messages for debugging
- Automatic retry mechanisms for data downloads

## Data Source

This API uses ECMWF OpenData (European Centre for Medium-Range Weather Forecasts) as its data source. The API automatically handles:

- Finding the appropriate forecast cycle for requested timestamps
- Normalizing forecast steps to available intervals (multiples of 3 hours)
- Falling back to previous cycles when current data is unavailable
- Handling timezone conversions and UTC normalization

## Configuration

Weather themes and color palettes are configured in `themes.json`. Each theme includes:

- Variable name(s) for ECMWF parameters
- Color palette with value-to-color mappings
- Units of measurement
- Image type (SCALAR or VECTOR)

## Development

### Project Structure

- `main.py` - Main FastAPI application and endpoint definitions
- `themes.json` - Weather theme configurations
- `requirements.txt` - Python dependencies
- `Dockerfile` - Docker container configuration
- `docker-compose.yml` - Docker Compose configuration
- `start.sh` - Startup script for containerized deployment

### Code Quality

The codebase includes:

- Type hints for improved code maintainability
- Comprehensive error handling
- Optimized NumPy operations for performance
- Efficient memory management with chunked file reading
- Clear function documentation

## License

See LICENSE file for details.
