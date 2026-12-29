# Orbital Harmony 

![Orbital Harmony Cover](./presentation/presentation_cover.png)

This project contains both the frontend interface and the backend autonomous operations simulation for the **Orbital Harmony** system.

## Workspace Structure

The project has been divided into clean, specialized folders:

```
├── frontend/           # React, Vite, and TanStack Start frontend app
├── backend/            # Python CLI orbital simulation optimization loop
└── presentation/       # Presentation deck images, diagrams, and HTML manuals
```

---

## ⚙️ System Procedure & Operational Workflow

Orbital Harmony protects astronomical observations from satellite constellation interference through an automated, four-step scheduling optimization pipeline:

1. **Observation Queue Ingestion**: 
   The system loads telescope schedules containing coordinates (Right Ascension/Declination) and priority tiers (e.g., Tier 3 for irreplaceable planetary defense vs. Tier 1 for low-priority transits).
2. **Real-time Satellite Propagation**:
   Ingests active two-line element (TLE) catalog data and utilizes Keplerian orbital mechanics (approximating altitude via Kepler's Third Law) to compute precise coordinates relative to the observatories.
3. **Conjunction Assessment & Intersection Check**:
   Calculates telescope field-of-view (FOV) cones. If a satellite's vector intersects a telescope's 1.5° pointing cone while the satellite is above the horizon (>10° elevation), it flags a conflict and computes a collision probability.
4. **Priority-Based Schedule Shift**:
   If conflict probability exceeds tolerance, the optimization engine evaluates alternate time slots. It shifts the observation window (typically 5 to 20 minutes) to resolve the conflict without displacing higher-tier observations, preserving scientific data.

### 🧩 Dual-Engine Simulation Architecture

For maximum decoupling, Orbital Harmony operates two distinct simulation layers:
- **Client-Side Visualizer (TypeScript)**: Runs real-time orbital calculations locally in the browser utilizing `satellite.js` (SGP4) and Three.js to render a smooth, interactive 3D representation of active satellite networks, orbital rings, and observatory pointing cones.
- **Server-Side Optimizer (Python)**: Executes offline optimization runs, parsing satellite TLE records, evaluating line-of-sight horizon/pointing constraints, and running priority scheduling loops to maximize data recovery rate and avoid scheduling conflicts.

---

## 🖥️ Frontend (Vite / React / TanStack Start)

The frontend contains the interactive 3D Orbital Globe, live telemetry HUDs, and the Mission Control interface.

![Interactive 3D Globe](./presentation/globe_dots_telemetry.png)

### Running Frontend Locally

1. Navigate to the `frontend/` directory:
   ```bash
   cd frontend
   ```
2. Install dependencies (using Bun or npm):
   ```bash
   bun install
   # or
   npm install
   ```
3. Run the development server:
   ```bash
   bun run dev
   # or
   npm run dev
   ```
4. Open the displayed URL (typically `http://localhost:3000`) in your browser.

---

## 🐍 Backend (Python CLI Simulation)

The backend is a high-fidelity Python simulation engine that handles Keplerian orbital propagation, Line-of-Sight (LOS) conjunction calculations, and priority-guided timeline optimization. It is built using clean, self-contained modular components.

![Conjunction Diagram](./presentation/conjunction_diagram.png)

### Core Architectural Modules

- **`models.py` (Data Layer)**: Defines strongly typed dataclasses representing the system objects (`Observatory`, `Observation`, `Satellite`, `InterferenceEvent`, and `ScheduleDecision`).
- **`config.py` (Observatory Profiles)**: Stores geographic parameters (Latitude/Longitude, elevation, aperture size) of ground-based telescope networks (e.g., Hanle and Devasthal).
- **`data/` (Ingestion Engines)**:
  - `tle_loader.py`: Ingests satellite orbital catalogs in standard two-line element format (TLE).
  - `observations.py`: Loads tonight's scheduled observation queues.
- **`physics/` (Celestial Mechanics)**:
  - `propagation.py`: Solves orbital geometries. Uses Kepler's Third Law (\(T = 2\pi\sqrt{a^3/\mu}\)) to derive altitude and period, executing circular orbit state propagation over the simulation epoch.
  - `solar.py`: Determines solar elevation angles to check if a satellite is illuminated by the sun (which causes scattering and ruins observations).
  - `interference.py`: Vector math engine. Computes look angles (Azimuth/Elevation) from ground stations. Flags intersections where the angular offset from the telescope's pointing cone is \(< 1.5^\circ\) and the satellite elevation is above the local horizon (\(> 10^\circ\)).
- **`scheduler/` (Heuristics Optimization)**:
  - `optimizer.py`: A priority scheduler. When a conflict is flagged, it runs a constraint search to shift the observation window, ensuring the new window is clear of satellite crossings and does not overwrite higher-tier observations.
  - `explain.py`: Renders natural language logs of the scheduler's decision reasoning trace (e.g. why an shift was applied, confidence levels).
- **`output/` (Telemetry Dashboard & Analysis)**:
  - `dashboard.py`: Renders the terminal HUD displaying autonomous tracking metrics.
  - `metrics.py`: Computes high-level analytics, including the *Scientific Recovery Rate*, *Hours Rescued*, and *Estimated Cost Avoided (USD)* based on aperture operational rates.

---

### Running Backend Locally

1. Navigate to the `backend/` directory:
   ```bash
   cd backend
   ```
2. Run the main simulation loop (requires Python 3.10+):
   ```bash
   python main.py
   ```
3. Run the unit tests suite:
   ```bash
   python -m unittest discover -s tests
   ```



## Getting Started

1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Verify setup and SGP4 propagation:
   ```bash
   python verify_setup.py
   ```
3. Launch the Mission Control server:
   ```bash
   python main.py
   ```
   Then open `http://127.0.0.1:8000` in your browser.
   

No external pip dependencies are required. The simulation is fully self-contained.

### Example CLI Terminal Output

When you run `python main.py`, the autonomous scheduler outputs the following real-time telemetry log:

```text
================================================================================
               ORBITAL HARMONY — AUTONOMOUS MISSION CONTROL CLI v1.0
               Status: UPLINK NOMINAL | Live Telemetry: ACTIVE
================================================================================
[+] Loading observation queue...
[+] Building observatory network profiles...
[+] Ingesting live Celestrak TLE catalog...
    Ingested 3 satellite active state records.

[+] Operating Scheduler Optimization Loop...

[AI OPTIMIZER] Rescheduled 1 observation conflicts:
--------------------------------------------------------------------------------
[STARLINK-5472 CONFLICT] 2024 PT5 — Near-Earth Asteroid (TIER 3 — IRREPLACEABLE) affected.
  Original window  : T+00:05 -> 22 minutes
  Action taken     : Rescheduled to T+00:10 (+5 min shift)
  AI Core Reasoning Trace:
    * Target classified as TIER 3 — Planetary Defense.
    * Conflict probability with STARLINK-5472 = 23.5% over original window.
    * Shifted by +5 min to clear sky window.
    * Evaluated alternate slots; no displacement of higher-tier observations.
    * Schedule committed. Confidence 0.98.
--------------------------------------------------------------------------------

[-][-][-][-][-][-][-][-][-][-] PERFORMANCE SUMMATION CARD [-][-][-][-][-][-][-][-][-][-]
  Total Ingested Observations   : 5
  Interfered Targets Protected  : 1
  Scientific Recovery Rate      : 43.4%
  Recovered Operating Exposure  : 0.37 hours
  Estimated Cost Avoided (USD)  : $1,833.33
================================================================================
```

---

## 👥 Contributors

This project is co-developed and maintained by:
- **amg-xai** (Frontend Architecture)
- **watashiwa01** (Backend Mechanics & Workspace Operations)
