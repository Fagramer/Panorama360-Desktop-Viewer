# System Architecture — Panorama 360° Desktop GIS Viewer

## 1. Zero-Dependency Standalone Packaging

Unlike browser-hosted GIS prototypes that require terminal commands, local Python installations, or manual `http://localhost:PORT` navigation, **Panorama 360° Desktop GIS Viewer** runs as a single native Windows application (`PanoramaViewer.exe`):

- **Native Window Host:** Uses `pywebview` backed by the built-in Windows **Microsoft Edge WebView2** runtime — eliminating browser address bars, tabs, and localhost exposure.
- **Conflict-Free Ephemeral Server:** Automatically binds an internal OS-assigned ephemeral loopback port (`127.0.0.1:0`), allowing multiple standalone instances to run cleanly alongside ArcGIS Pro or background bridge services with zero port collisions.
- **On-Demand Image Resampling:** Streams full-resolution equirectangular panoramas or fast downscaled `2K` frames on demand with local disk caching for snappy frame-to-frame street scrubbing.

## 2. Scalable Vector Overlay Engine (87,000+ GIS Features)

To overlay massive city-scale inventories (e.g., `87,203` street lighting poles and utilities) without browser lag:

- **Unified Ingestion Parser:** Automatically parses **GeoJSON**, **Excel (`.xlsx`)**, **CSV**, and **Shapefile (`.shp`/`.zip`)**, auto-detecting coordinate columns (`Lat`/`Lon`, `X`/`Y`, `Easting`/`Northing`) and projecting them into a unified spatial index.
- **Distance-Filtered Spherical Projection:** Only features within the user's configured `Range` (e.g. `55 m`) around the active camera station are projected into 3D spherical `(yaw, pitch)` coordinates and rendered as crisp interactive street markers with dynamic attribute labels (such as pole height).
- **Bidirectional Selection & Inspection:** Clicking any feature either on the 2D Map or directly inside the 360° panorama highlights it across both views and displays its full tabular attributes.

## 3. Single-Camera Photogrammetric Measurement

- **Horizontal Distance:** Projects clicked start and end rays onto the local calibrated ground plane (`z = z_cam - Cam_H`) to measure road widths, setbacks, and spans directly in meters.
- **Vertical Height (Poles, Signs, Facades):** Anchors the lower click on the ground plane to compute horizontal distance `D`, then intersects the vertical plane at range `D` with the upper click ray to calculate true vertical height `H = D * (tan(pitch_top) - tan(pitch_base))`.
- **3D Distance:** Combines horizontal and vertical deltas to measure oblique spans directly from a single calibrated 360° frame.
