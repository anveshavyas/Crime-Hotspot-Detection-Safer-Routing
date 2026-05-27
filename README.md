# 🚨 Crime Hotspot Detection & Safer Routing

A full-stack ML-powered web application that detects crime-prone areas in **Los Angeles** using **K-Means clustering** and provides **safer navigation routes** that avoid those hotspots. The app features day/night-aware hotspot analysis, an interactive React + Leaflet map, and real-time routing via OSRM.

---

## 🗺️ Demo

- Red polygons = crime hotspot zones (ML-generated)
- Blue line = safest recommended route
- Grey lines = alternative routes (higher risk)

---

## ✨ Features

- 🔴 **Crime Hotspot Detection** — K-Means clustering (k=50) on real LAPD crime data, split by time of day
- 🌙 **Day / Night Mode** — separate hotspot models for daytime (5 AM–9 PM) and nighttime (9 PM–5 AM), with an auto mode based on local time
- 🗺️ **Interactive Map** — Leaflet.js with OpenStreetMap tiles, hotspot polygons, origin/destination pins, and route overlays
- 🚗 **Safer Routing** — fetches multiple routes from OSRM, scores each by hotspot intersections using Turf.js, and highlights the safest one
- ⚡ **FastAPI Backend** — on-demand hotspot computation from raw CSV
- 📦 **Prebuilt GeoJSON** — static hotspot files for zero-latency frontend-only mode

---

## 🗂️ Project Structure

```
Crime-Hotspot-Detection-Safer-Routing/
├── backend/
│   └── main.py                    # FastAPI server — /hotspots/day & /hotspots/night endpoints
├── data/
│   ├── build_hotspots_ml.py       # Script to generate GeoJSON from CSV using K-Means
│   ├── hotspots_day_ml.geojson    # Prebuilt day hotspots (50 clusters)
│   └── hotspots_night_ml.geojson  # Prebuilt night hotspots (50 clusters)
└── frontend/
    ├── App.jsx                    # Main app — map, routing, geocoding
    ├── components/
    │   └── MapWithSaferRouting.jsx  # Alternative component (react-leaflet based)
    ├── index.html
    ├── main.jsx
    ├── style.css
    ├── package.json
    └── vite.config.js
```

---

## 📦 Requirements

### Backend
```bash
pip install fastapi uvicorn pandas numpy scikit-learn
```

### Frontend
```bash
cd frontend
npm install
```

---

## ⚙️ Setup & Usage

### Option A — Frontend Only (Static GeoJSON, No Backend)

1. Copy the prebuilt GeoJSON files into `frontend/public/`:
   ```bash
   cp data/hotspots_day_ml.geojson frontend/public/
   cp data/hotspots_night_ml.geojson frontend/public/
   ```

2. Start the dev server:
   ```bash
   cd frontend
   npm run dev
   ```

3. Open `http://localhost:5173`, enter an origin and destination (e.g., place names in LA), and click **Get Safer Route**.

---

### Option B — Full Stack (Backend API)

1. **Download the dataset** — [LAPD Crime Data 2020–Present](https://data.lacity.org/Public-Safety/Crime-Data-from-2020-to-Present/2nrs-mtv8) and save as:
   ```
   data/Crime_Data_from_2020_to_Present.csv
   ```

2. **Start the FastAPI backend:**
   ```bash
   cd backend
   uvicorn main:app --reload
   ```
   API will be available at `http://127.0.0.1:8000`
   - `GET /hotspots/day` — daytime crime clusters
   - `GET /hotspots/night` — nighttime crime clusters

3. **Start the frontend:**
   ```bash
   cd frontend
   npm run dev
   ```

---

### Regenerating Hotspots from CSV

If you update the dataset, regenerate the GeoJSON files:

```bash
python data/build_hotspots_ml.py
```

Output files are written to `frontend/public/`.

---

## 🧠 How It Works

```
LAPD Crime CSV (LAT, LON, TIME OCC)
        │
        ▼
  Parse hour → Day / Night split
        │
        ▼
  K-Means (k=50) on each split
        │
        ▼
  Per-cluster: compute 80th percentile radius
  → draw square polygon (120m–450m half-size)
        │
        ▼
  GeoJSON FeatureCollection (hotspot polygons)
        │
   ┌────┴──────────────────────┐
   ▼                           ▼
FastAPI /hotspots/*        Static .geojson
   │                           │
   └────────────┬──────────────┘
                ▼
       React + Leaflet map
                │
                ▼
  User enters origin + destination (place names)
                │
                ▼
  Nominatim geocoding → coordinates
                │
                ▼
  OSRM fetches multiple driving routes
                │
                ▼
  Turf.js scores each route by hotspot intersections
                │
                ▼
  Safest route highlighted in blue
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| ML / Data | Python, scikit-learn (KMeans), pandas, numpy |
| Backend | FastAPI, Uvicorn |
| Frontend | React 19, Vite |
| Map | Leaflet.js, react-leaflet |
| Routing | OSRM (public API) |
| Geospatial | Turf.js (`@turf/turf`) |
| Geocoding | Nominatim (OpenStreetMap) |
| Data | LAPD Crime Data 2020–Present |

---

## 🤝 Contributing

Pull requests are welcome. For major changes, open an issue first to discuss what you'd like to change.

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
