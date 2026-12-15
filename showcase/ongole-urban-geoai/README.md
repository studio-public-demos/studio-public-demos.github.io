# Ongole Urban GeoAI

GeoAI pilot for Ongole Municipal Corporation (C&DMA, Govt. of Andhra Pradesh)

> **Redirect Notice:** This project is published as part of the Studio Demo Showcase. Please visit the official demonstration at https://studio-public-demos.github.io/ongole-urban-geoai/

---

## Overview

This project delivers a GeoAI (Geospatial Artificial Intelligence) pilot for Ongole Municipal Corporation, demonstrating automated analysis of urban infrastructure using high-resolution drone imagery and multi-model AI systems.

**Pilot Area:** ~1 km² AOI (Area of Interest)  
**Imagery Resolution:** 3 cm GSD (Ground Sample Distance)  
**Projection:** EPSG:32644 (WGS 84 / UTM Zone 44N)

---

## Key Features

- **Building Extraction** — Multi-model ensemble building footprint detection
- **Road Network Intelligence** — Automated road centerline extraction and topology analysis
- **Geometry Refinement** — Cadastre-registered polygon correction and validation
- **Spatial Analytics** — Density, proximity, and network metrics
- **Change Detection** — Multi-epoch comparison for monitoring urban dynamics

---

## Technology Stack

| Component | Technology |
|-----------|------------|
| Segmentation Models | SAM 3, osam (Open Segmentation Models) |
| GIS Platform | QGIS, Nebula Cloud Studio |
| Processing Framework | Python, GeoAI Workbench |
| Data Infrastructure | Nebula Cloud Studio, Studio Demo Showcase |

---

## Data Sources

- **Drone Imagery** — 3 cm GSD multispectral imagery (2024 epoch)
- **Department Register** — Ongole Municipal Corporation cadastral records
- **OpenStreetMap** — Public context layers for reference

---

## Architecture Notes

The Ongole GeoAI pilot operates on a two-stack framework:

- **Stack 1: Nebula/XUNet** — Early development track using RAMP XUNet ONNX models
- **Stack 2: SAM3** — Current production track with Segment Anything Model v3

Both stacks are maintained for historical reference and corroboration. SAM3 is the active development focus.

---

## License

Commercial use of building extraction outputs derived from the XUNet stack is not cleared (CC-BY-NC). SAM3 outputs follow the project's authorized public distribution guidelines.

---

## Contact

For commercial inquiries or collaboration opportunities, please reach out through the Studio Demo Showcase contact form.
