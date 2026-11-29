# AgriIntelPH 🌱

**Field-First Agricultural Intelligence & Engineering Platform for Philippine Farms**

AgriIntelPH is a mobile-first, AI-assisted operational platform built to empower Filipino farmers, agricultural engineers, and field technicians with actionable agronomic calculations, real-time hazard tracking, and precision farm management tools.

---

## 📖 Overview

Traditional agricultural portals often bury critical insights beneath dense academic layouts and slow-loading GIS layers that are difficult to use on a smartphone in the field. **AgriIntelPH** takes a field-first approach—combining agronomic physics, localized Philippine environmental data, and an intuitive, high-contrast interface designed for outdoor usability and intermittent connectivity.

---

## ✨ Key Features

* **💧 Solar Pump & Irrigation Hydraulics Calculator:** Computes total dynamic head (TDH) pressure, flow rates, and pumping requirements tailored for surface flooding and localized field elevations.
* **🔋 Off-Grid Energy & LiFePO4 Sizing:** Sizes solar arrays and LiFePO4 battery banks for reliable farm power and automated irrigation setups.
* **🌀 PAGASA Typhoon & Weather Tracking:** Monitors localized storm paths, rainfall alerts, and climate risks relevant to Philippine agricultural regions (such as CALABARZON).
* **🗺️ Smartphone GPS Farm Boundary Mapping:** Walk and map plot perimeters directly from a mobile device with satellite layer toggles and lightweight client-side state caching.
* **🧪 Soil & Resource Management:** Evaluates localized soil conditions—including soil salinity and post-downpour volcanic clay behavior—to guide irrigation and crop planning.
* **☀️ Field-Ready Mobile UX:** Built with thumb-friendly navigation, high-contrast legibility for bright midday sunlight, and offline-resilient local persistence for rural areas with weak cellular data.

---

## 🛠️ Tech Stack

* **Frontend:** TypeScript, Modern Web UI / Responsive CSS
* **State & Persistence:** Lightweight client-side caching (`localStorage` / `IndexedDB`) for low-bandwidth and offline field reliability
* **Geospatial & Data:** Mobile GPS Geolocation API, Satellite Map Layers, PAGASA Weather Data Feeds

---

## 🚀 Getting Started

### Prerequisites

* [Node.js](https://nodejs.org/) (v18 or higher recommended)
* `npm`, `yarn`, or `pnpm`

### Installation

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/AgriIntelPH.git
   cd AgriIntelPH
