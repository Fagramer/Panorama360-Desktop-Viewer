<div align="center">

![Panorama 360° Desktop GIS Viewer Hero Banner](assets/hero_banner.png)

# Panorama 360° Desktop GIS Viewer — Standalone Windows Application

**A Self-Contained Native Windows Desktop Application for Synchronized Map + 360° Street Imagery, 87K+ GeoJSON/Excel/Shapefile AR Overlay, Interactive Asset Inspection & Vertical Photogrammetric Measurement — Zero Browser or GIS License Required.**

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0078D6?style=for-the-badge&logo=windows&logoColor=white)](#overview)
[![Runtime](https://img.shields.io/badge/Desktop-Native%20WebView2%20EXE-38BDF8?style=for-the-badge)](#system-architecture)
[![Data Formats](https://img.shields.io/badge/GIS%20Data-GeoJSON%20%7C%20Excel%20%7C%20SHP-10B981?style=for-the-badge)](#supported-gis--imagery-formats)
[![Scale](https://img.shields.io/badge/Tested%20Scale-87%2C200%2B%20GIS%20Features-F59E0B?style=for-the-badge)](#visual-showcase)
[![Portfolio](https://img.shields.io/badge/Type-Portfolio%20Showcase-8B5CF6?style=for-the-badge)](#license--contact)

[Key Capabilities](#-key-capabilities) •
[Visual Showcase](#-visual-showcase) •
[System Architecture](#-system-architecture) •
[Supported Formats](#-supported-gis--imagery-formats) •
[Related Project](#related-project) •
[Contact](#-author--contact)

</div>

---

## Overview

**Panorama 360° Desktop GIS Viewer** is a true standalone Windows desktop application (`PanoramaViewer.exe`) built for field engineers, urban asset auditors, utility teams, and QA/QC reviewers who need fast, zero-setup access to 360° mobile mapping imagery and GIS asset inventories — **without needing ArcGIS Pro, QGIS, Python, or manual `localhost` browser configuration**.

Launch the `.exe`, point it to any local mission folder or remote Cloud Bridge link, overlay tens of thousands of GIS assets from **GeoJSON, Excel (`.xlsx`/`.csv`), or Shapefiles (`.shp`)**, inspect attributes directly inside the 360° street view, and measure true pole heights and road dimensions in seconds.

> **Portfolio Showcase Repository:** This repository presents the architecture, geospatial capabilities, and visual demonstrations of **Panorama 360° Desktop GIS Viewer**. Source code is proprietary; live demos and licensing inquiries are welcome via email below.

---

## ✨ Key Capabilities

| Capability | Engineering Highlights |
| :--- | :--- |
| **True Standalone Windows App** | Packaged as a single native desktop executable (`pywebview` + embedded **Microsoft Edge WebView2**) with ephemeral internal port allocation — zero browser address bars, zero port conflicts, zero dependencies. |
| **Synchronized Dual-Pane Workspace** | Interactive 2D Satellite / Street Map (left) coupled in real time with a high-resolution Equirectangular 360° Street Panorama (right), live camera heading cone, and sequence playback. |
| **Massive GIS Overlay (87K+ Assets)** | Import **GeoJSON, Excel (`.xlsx`), CSV, and Shapefile (`.shp` / `.zip`)** datasets and project them simultaneously onto BOTH the 2D satellite map AND directly inside the 360° street panorama with custom attribute labels (e.g., pole height). |
| **Click-to-Inspect 3D Asset Popups** | Click any overlaid asset right inside the 360° panorama to open a structured **Attribute Inspector** displaying coordinates, elevation, pole height, lamp count, street, district, and full GIS fields. |
| **Direct Photogrammetric Measurement** | Measure **Vertical heights** (streetlight poles, traffic signs, clearances — e.g. `12.06 m`), **Horizontal widths**, and **3D distances** straight from the 360° image with synchronized map footprint visualization. |
| **Split View & Live Alignment Controls** | Toggle **With Data**, **Without Data**, or **Split Comparison**, with live controls for visibility range (`Range`), `Cam H`, `Yaw`, `Pitch`, `Labels`, and `Fast 2K` / `Full Original` resolution modes. |
| **Local + Remote Cloud Streaming** | Built-in multi-mission folder browser for local/network drives plus one-click connection to **Remote PC Cloud Bridge** streams and Synology NAS archives. |

---

## 📸 Visual Showcase

### 1. Synchronized Dual-Pane Map + 360° Panorama Workspace
> Real-time synchronization between the 2D satellite map (`1,890+` indexed Ladybug 360° camera stations) and high-resolution interactive street panorama.

![Dual-Pane Satellite Map and 360 Panorama Viewer](assets/01_dual_map_360_viewer.png)

---

### 2. High-Scale GIS Vector Overlay (87,203 Features Live in 360° View)
> Seamless rendering of **87,203 municipal street-lighting GIS assets** loaded from GeoJSON/Excel/Shapefile onto BOTH the satellite map and projected directly onto their real-world poles inside the 360° panorama.

![87,203 GIS Assets Overlaid on Map and 360 Street Panorama](assets/02_gis_data_overlay_87k.png)

---

### 3. Interactive 3D Attribute Inspector Popup Inside the Panorama
> Click any pole or asset directly on the street image to inspect complete GIS attributes, coordinates, elevation, height, and metadata without leaving the 360° view.

![Interactive GIS Attribute Inspector in 360 Panorama](assets/03_attribute_inspector_popup.png)

---

### 4. Direct Vertical Pole Height & Horizontal 3D Measurement
> Photogrammetric vertical height measurement (`12.06 m`) directly on a street lighting pole with ground-plane anchoring, Undo/Clear controls, and live 2D map sync.

![Photogrammetric Vertical Pole Height Measurement](assets/04_vertical_pole_measurement.png)

---

### 5. Built-In Multi-Mission Folder Browser & Instant Indexing
> Zero configuration needed — browse local drives or network folders directly inside the app to index multi-folder panorama missions automatically.

![Built-In Panorama Mission Folder Browser](assets/05_folder_browser_loader.png)

---

## 🏗 System Architecture

```mermaid
flowchart TB
    subgraph SOURCES["Imagery & GIS Inputs"]
        S1["360° Panoramas (Ladybug / Pegasus / TopoDOT .iprj)"]
        S2["GIS Layers (GeoJSON / Excel .xlsx / CSV / Shapefile)"]
        S3["Remote Cloud Bridge / Synology NAS"]
    end

    subgraph APP["PanoramaViewer.exe (Standalone Native Windows App)"]
        A1["pywebview Native Shell<br/>(Embedded Edge WebView2 — Zero Browser Chrome)"]
        A2["Embedded Local Engine<br/>(Ephemeral Port + Fast Trajectory & CRS Indexer)"]
        A3["2D Map Engine<br/>(Satellite + Track Layer + FOV Cone + Clustered GIS)"]
        A4["360° Spherical Projection Engine<br/>(Equirectangular Viewer + AR Labels + 3D Ray-Cast Measure)"]
    end

    S1 & S3 --> A2
    S2 --> A2
    A2 <--> A1
    A1 --- A3
    A1 --- A4
    A3 <-->|Live Sync: Station, FOV Cone, Click & Measure| A4
```

For deeper engineering notes, see [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) and [`docs/FEATURES.md`](docs/FEATURES.md).

---

## 📂 Supported GIS & Imagery Formats

| Category | Supported Formats |
| :--- | :--- |
| **360° Imagery & Trajectories** | Equirectangular `.jpg`/`.png`, Ladybug 360°, Leica Pegasus, TopoDOT `.iprj`, CSV/TXT GPS trajectories, multi-folder missions |
| **Vector & Tabular GIS Overlays** | **GeoJSON (`.geojson`/`.json`)**, **Excel (`.xlsx`)**, **CSV (`.csv`)** with Lat/Lon or UTM Easting/Northing columns, **Shapefile (`.shp` / `.zip`)** |
| **Coordinate Reference Systems** | Automatic **WGS84 (`EPSG:4326`)**, **UTM Zones** (e.g., `EPSG:32638`, `EPSG:32639`), and **Qatar QND95 (`EPSG:2932`)** exact 7-parameter transformation |
| **Remote Connectivity** | Local SSD/HDD, UNC Network Shares, Synology Share Links, and **Panorama Cloud Bridge** encrypted HTTPS links |

---

## Related Project

Need native **ArcGIS Pro 3.3 – 3.8** integration with live `Pro Layers` projection and direct 3D feature digitization into your geodatabase?

👉 Check out the companion showcase repository: **[Panorama360-ArcGISPro-AddIn](https://github.com/Fagramer/Panorama360-ArcGISPro-AddIn)**

---

## 👩‍💻 Author & Contact

**Eng. Fagr Abdel Fattah Amer**
*GIS & Geospatial Software Engineer — Mobile Mapping, Desktop GIS & 360° Photogrammetry Solutions*

- 📧 Email: **fagrabdlftahamer@gmail.com**
- 💼 LinkedIn: **[Eng. Fagr Abdel Fattah Amer](https://www.linkedin.com/in/fagr-abdel-fattah-amer-62015b337/)**

---

## License & Contact

© 2026 **Eng. Fagr Abdel Fattah Amer**. All Rights Reserved.
This repository is published strictly for **portfolio demonstration and technical documentation**. Interested in a live demo, enterprise deployment, or custom geospatial desktop software? Reach out at **fagrabdlftahamer@gmail.com**.
