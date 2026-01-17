# 🗺️ GeoArchitect Pro

![React](https://img.shields.io/badge/React-18-blue?logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue?logo=typescript)
![Vite](https://img.shields.io/badge/Build-Vite-yellow?logo=vite)
![Leaflet](https://img.shields.io/badge/Map-Leaflet-green?logo=leaflet)
![Turf.js](https://img.shields.io/badge/Spatial-Turf.js-orange)

**GeoArchitect Pro** is a production-grade geospatial application built with React and TypeScript. It allows users to draw, manage, and validate map geometries with advanced spatial logic. It ensures data integrity by preventing overlapping shapes through auto-trimming and blocking invalid containments.

---

## 🚀 Key Features

### 1. Advanced Drawing Tools
- **Supported Shapes:** Polygon, Rectangle, Circle, and LineString.
- **Smart Conversion:** Circles are automatically approximated as Polygons (64 segments) to ensure consistent GeoJSON compatibility and spatial calculations.

### 2. Spatial Logic Engine (Turf.js)
- **Auto-Trim (Overlap Protection):** If a new shape overlaps an existing one, the overlapping area is automatically removed (difference operation).
- **Containment Blocking:** Prevents the creation of shapes that are fully inside an existing polygon.
- **LineString Freedom:** Linear features are exempt from collision rules, allowing paths to cross zones.

### 3. Production Capabilities
- **GeoJSON Export:** Download the current map state as a standard `.json` file.
- **Persistence:** Automatically saves your work to Browser LocalStorage.
- **Configurable Limits:** Enforce maximum counts per shape type.
- **Robust Error Handling:** Toast notifications for limits, errors, and validation warnings.

---

## 🛠️ Tech Stack

- **Core:** React 18, TypeScript, Vite
- **Mapping:** Leaflet, React-Leaflet, Leaflet-Draw
- **Spatial Math:** Turf.js (v7)
- **State Management:** React Hooks (Custom)
- **Styling:** CSS Modules & Leaflet Default Styles

---

## ⚡ Getting Started

### Prerequisites
- Node.js (v18 or higher)
- npm or yarn

### Installation

1. **Clone the repository**
   ```bash
   git clone [https://github.com/your-username/geo-architect-pro.git](https://github.com/your-username/geo-architect-pro.git)
   cd geo-architect-pro


Install Dependencies

Bash

npm install