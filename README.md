# CARLA Edge Navigation Server — Node 2

**Node 2** is the lightweight Edge Navigation & Mission Server of a **Distributed Edge AI Autonomous Vehicle System** for **CARLA Simulator**.  
It offloads road-graph construction, shortest-path routing, turn-by-turn maneuver guidance, and arrival tracking from **Node 1 (the vehicle PC)**—and hosts a live **Tap-Anywhere Web/Mobile Dashboard** (`/dashboard`) so you can monitor and reroute the vehicle in real time from any browser or Android phone.

---

## Key Features

* **Zero CARLA / PyTorch Overhead:** Runs purely on Python, FastAPI, Uvicorn, and NetworkX (`< 80 MB` RAM)—ideal for running on a standard laptop or Google Colab.
* **Single-Map Lazy Caching:** Loads only the active CARLA map's road graph into memory and evicts the previous one automatically.
* **Dynamic Standing Origin:** Automatically routes from wherever the vehicle is currently standing in CARLA.
* **Tap-Anywhere-on-the-Map (`/dashboard`):** Interactive HTML5 `<canvas>` map where clicking/tapping any spot snaps to the nearest reachable road (`POST /set_destination`) and pushes the new route to Node 1 mid-drive.
* **Automatic Off-Route Replanning:** Detects lateral route deviation (`> 4.5 m`) and recomputes a fresh path from the vehicle's live position.

---

## Tech Stack

* **API & Server:** FastAPI + Uvicorn + Pydantic v2
* **Graph Routing:** NetworkX (`nx.Graph`, `nx.shortest_path` with 2.0 m road-segment snapping)
* **Control & Tracking:** Pure Pursuit + Stanley (`RouteFollower`), `ArrivalManager` FSM, `GPSTracker`
* **Dashboard UI:** Self-contained HTML5 Canvas + Vanilla JavaScript (zero external CDNs; works offline over local Wi-Fi)

---

## Project Structure

```text
Node2/
├── edge_server.py               # FastAPI Edge server & REST endpoints
├── schemas.py                   # Pydantic v2 request/response models
├── dashboard.html               # Live mobile/desktop map & tap-to-reroute UI
├── navigation/
│   ├── offline_router.py        # CARLA-free lazy road-cache graph router
│   ├── route_follower.py        # Pure Pursuit + Stanley steering & speed controller
│   ├── gps_tracker.py           # Odometry, GPS & route progress tracker
│   ├── arrival_manager.py       # Destination approach & stop FSM
│   ├── router.py                # RoutePlan dataclass & live CARLA adapter
│   ├── fixed_route.py           # Steering blender & Town03 helpers
│   └── checkpoints.py           # Town03 checkpoint definitions
├── visualization/
│   ├── minimap.py               # 2D OpenCV minimap renderer
│   └── hud.py                   # OpenCV HUD helper
├── config/                      # Pre-cached road networks (Town01–Town10HD, OpenDriveMap)
├── tests/                       # FastAPI TestClient & offline unit tests
└── requirements.txt
```

---

## Installation & Running

1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Start the Edge server:
   ```bash
   uvicorn edge_server:app --host 0.0.0.0 --port 8000
   ```
3. Open the live dashboard in any browser (on this laptop or an Android phone on the same Wi-Fi/Hotspot):
   * **Same laptop:** `http://127.0.0.1:8000/dashboard`
   * **Another device (Phone / Tablet):** `http://<YOUR_IP>:8000/dashboard`
   * **Interactive API Docs (Swagger):** `http://127.0.0.1:8000/docs`

*(On Windows, if another laptop cannot connect, allow TCP port `8000` in Windows Firewall.)*

---

## REST API Endpoints

| Method | Endpoint | Purpose |
| :--- | :--- | :--- |
| `GET` | `/health` | Returns server status, loaded map in RAM, and active sessions |
| `GET` | `/maps` | Lists all supported CARLA maps in `config/` |
| `GET` | `/map_roads/{map_name}` | Returns map bounds and road segments for canvas rendering |
| `GET` | `/dashboard` | Serves the live mobile/desktop control dashboard |
| `POST` | `/plan_route` | Plans a route from vehicle's standing `origin` to `destination` |
| `POST` | `/set_destination` | Snaps tapped `[x, y]` (or random road point) and queues live reroute |
| `POST` | `/navigation/step` | Returns per-tick `nav_steer`, `throttle_hint`, `brake_hint`, `maneuver`, `nav_state` |
| `GET` | `/telemetry/latest` | Live telemetry + route polyline for the dashboard |

---

## Running Tests

All 45 tests run completely offline (no CARLA server needed):
```bash
python -m unittest discover -s tests -v
```
