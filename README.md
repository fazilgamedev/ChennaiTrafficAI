# Chennai TrafficAI — Real-Time Telemetry & Predictive Analytics

A real-time urban traffic monitoring, route optimization, and AI-powered congestion forecasting dashboard built for **Chennai, India**. It integrates live GPS telemetry, Google Maps Platform, OpenWeatherMap, and Google Gemini AI into a single-file, zero-build web application.

---

## Key Features

- **Real-Time Radius Dashboard:** Automatically locks onto your live device GPS (or major Chennai hubs like Guindy, T. Nagar, Velachery, Sholinganallur OMR, Chennai Central, and Koyambedu) and scans nearby landmarks within a configurable **2–20 km radius**.
- **Live Road-Snapped Traffic Map:** Visualizes active road corridors with Google Maps live traffic overlays and color-coded congestion severity (**Free Flow**, **Moderate**, **Heavy**, **Severe**), complete with automatic OSRM road-geometry fallback.
- **Point-to-Point & Alternative Route Planner:** Search any custom origin and destination across Chennai (by landmark name, address, or `lat,lng` coordinates) or quick-pick scanned hubs to compare travel distance, live duration, delay minutes, and alternative routes on an interactive map.
- **Gemini AI Traffic Intelligence & 24-Hour Trajectory:** Generates real-time bottleneck root-cause explanations, commuter departure recommendations, and a 24-hour congestion forecast curve calibrated against live speed and weather data.
- **AI Scenario Predictor:** Simulate hypothetical traffic volume (`veh/h`), weather conditions (*Clear*, *Light rain*, *Heavy rain*, *Fog / Haze*), and road incidents (*Accident*, *Waterlogging*, *Roadwork*) to project speed drops and receive Gemini AI mitigation advice.
- **Live Congestion Alerts:** Automatically flags severe bottlenecks (`score >= 70` or `delay >= 6 min`) with one-click detour routing.

---

## Project Structure

```text
├── index.html               # Complete single-file application (UI, maps, routing, Gemini AI)
├── MAPSAPIKEY.txt           # Google Maps Platform API key
├── GEMINIAPIKEY.txt         # Google Gemini API key
├── OPENWEATHERAPIKEY.txt    # OpenWeatherMap API key
└── README.md                # Project documentation
```

---

## How to Run

1. **Clone the Repository**
   ```bash
   git clone <your-repository-url>
   cd <your-repository-folder>
   ```

2. **Start the Local Server**
   Because browser geolocation and API requests require an HTTP server, start Python's built-in server in the project directory:
   ```bash
   python3 -m http.server 8000
   ```

3. **Open in Browser**
   Navigate to **`http://localhost:8000`** in Chrome or Edge (allow location permissions when prompted to lock onto your live GPS).

---

## Tech Stack

- **Frontend:** Vanilla HTML5, CSS3 Grid/Flexbox, ES2022+ JavaScript, Custom SVG Data Visualizations
- **Maps & Routing:** Google Maps JavaScript API, Places API (New), Routes API v2, OSRM Driving API (fallback)
- **AI & Weather:** Google Gemini REST API, OpenWeatherMap Current Weather API
