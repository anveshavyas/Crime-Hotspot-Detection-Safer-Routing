# Crime Hotspot Detection & Safer Routing

**A full-stack ML web app that detects crime-prone areas in Los Angeles with K-Means clustering and recommends safer navigation routes that avoid those hotspots.**

## Problem

Standard navigation apps optimise for distance and time, not for safety, so a route can pass straight through areas with a high concentration of reported crime. Crime risk also changes with the time of day. This project uses real LAPD crime data to locate hotspots separately for day and night, then picks the route that crosses the fewest of them.

## What it does

- **Crime Hotspot Detection**: K-Means clustering (k=50) on real LAPD crime data, split by time of day.
- **Day / Night Mode**: separate hotspot models for daytime (5 AM–9 PM) and nighttime (9 PM–5 AM), with an auto mode based on local time.
- **Interactive Map**: Leaflet.js with OpenStreetMap tiles, hotspot polygons, origin/destination pins, and route overlays.
- **Safer Routing**: fetches multiple routes from OSRM, scores each by hotspot intersections using Turf.js, and highlights the safest one.
- **FastAPI Backend**: on-demand hotspot computation from raw CSV.
- **Prebuilt GeoJSON**: static hotspot files for zero-latency frontend-only mode.

### Map legend

- Red polygons = crime hotspot zones (ML-generated)
- Blue line = safest recommended route
- Grey lines = alternative routes (higher risk)

## Tech stack

| Layer | Tools |
|---|---|
| ML / Data | Python, scikit-learn (KMeans), pandas, numpy |
| Backend | FastAPI, Uvicorn |
| Frontend | React 19, Vite |
| Map | Leaflet.js, react-leaflet |
| Routing | OSRM (public API) |
| Geospatial | Turf.js (`@turf/turf`) |
| Geocoding | Nominatim (OpenStreetMap) |
| Data | LAPD Crime Data 2020–Present |

## Project structure

```
Crime-Hotspot-Detection-Safer-Routing/
├── backend/
│   └── main.py                      # FastAPI server: /hotspots/day & /hotspots/night endpoints
├── data/
│   ├── build_hotspots_ml.py         # Script to generate GeoJSON from CSV using K-Means
│   ├── hotspots_day_ml.geojson      # Prebuilt day hotspots (50 clusters)
│   └── hotspots_night_ml.geojson    # Prebuilt night hotspots (50 clusters)
├── frontend/
│   ├── App.jsx                      # Main app: map, routing, geocoding
│   ├── components/
│   │   └── MapWithSaferRouting.jsx  # Alternative component (react-leaflet based)
│   ├── index.html
│   ├── main.jsx
│   ├── style.css
│   ├── package.json
│   └── vite.config.js
├── requirements.txt                 # Backend / data-script Python dependencies
├── .gitignore                       # Python + Node ignores
├── LICENSE                          # MIT License
└── README.md
```

## Setup

### Requirements

Backend:

```bash
pip install fastapi uvicorn pandas numpy scikit-learn
# or: pip install -r requirements.txt
```

Frontend:

```bash
cd frontend
npm install
```

### Option A: Frontend only (static GeoJSON, no backend)

1. Copy the prebuilt GeoJSON files into `frontend/public/` (create the folder first if it does not exist):

   ```bash
   mkdir -p frontend/public
   cp data/hotspots_day_ml.geojson frontend/public/
   cp data/hotspots_night_ml.geojson frontend/public/
   ```

2. Start the dev server:

   ```bash
   cd frontend
   npm run dev
   ```

3. Open `http://localhost:5173`, enter an origin and destination (e.g., place names in LA), and click **Get Safer Route**.

### Option B: Full stack (backend API)

1. **Download the dataset**: [LAPD Crime Data 2020–Present](https://data.lacity.org/Public-Safety/Crime-Data-from-2020-to-Present/2nrs-mtv8) and save it as:

   ```
   data/Crime_Data_from_2020_to_Present.csv
   ```

2. **Start the FastAPI backend:**

   ```bash
   cd backend
   uvicorn main:app --reload
   ```

   The API will be available at `http://127.0.0.1:8000`.

3. **Start the frontend:**

   ```bash
   cd frontend
   npm run dev
   ```

### Regenerating hotspots from CSV

If you update the dataset, regenerate the GeoJSON files:

```bash
python data/build_hotspots_ml.py
```

Output files are written to `frontend/public/`.

## Usage

1. Open the app at `http://localhost:5173`.
2. Enter an origin and a destination as place names (e.g., "Los Angeles City Hall", "LAX Terminal 1").
3. Choose a time mode: **Auto** (based on local time), **Daytime** or **Nighttime**.
4. Click **Get Safer Route**. All candidate routes are drawn in grey and the safest one in blue; a status bar reports the risk score of the chosen route.

### API endpoints

| Method | Endpoint | Returns |
|---|---|---|
| GET | `/hotspots/day` | Daytime crime clusters (GeoJSON FeatureCollection) |
| GET | `/hotspots/night` | Nighttime crime clusters (GeoJSON FeatureCollection) |

## How it works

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

1. **Load and split**: crime records (`DATE OCC`, `TIME OCC`, `LAT`, `LON`) are read from the CSV; `TIME OCC` is parsed to an hour, and hours 21:00–04:59 are labelled night, the rest day.
2. **Cluster**: K-Means (k=50, `random_state=42`) runs separately on day and night coordinates; inputs over 250,000 points are randomly downsampled.
3. **Build polygons**: for each cluster, half the 80th-percentile haversine distance to the centre (clamped to 120–450 m) sets the half-size of a square polygon. Each feature stores the centre, point count and half-size.
4. **Route**: the frontend geocodes origin and destination with Nominatim, requests driving routes with alternatives from the public OSRM API, and counts how many hotspot polygons each route intersects (Turf.js `booleanIntersects`).
5. **Select**: the route with the lowest risk count wins; on a tie, the longer route is chosen to bias away from hotspots.

## Notes

- The main `App.jsx` loads the static GeoJSON files (`/hotspots_day_ml.geojson`, `/hotspots_night_ml.geojson`) from `frontend/public/`. The backend endpoints are called by the alternative `components/MapWithSaferRouting.jsx` component.
- Routing and geocoding use public OSRM and Nominatim services, so an internet connection is required.
- Contributing: pull requests are welcome. For major changes, open an issue first to discuss what you'd like to change.

## License

MIT. See [LICENSE](LICENSE).
