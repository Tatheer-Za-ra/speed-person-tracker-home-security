# HavenTrack — Speed & Person Tracker for Home Security

**Local-first residential CCTV intelligence:** turns recorded CCTV footage into calibrated vehicle speed tracking, resident vs. unknown-person face verification, traffic analytics, and formal PDF/CSV security audit reports—running 100% locally with no cloud uploads.

- **Demo Video & Presentation Deck:** [Watch Full 1080p Demo & Download Slides (Release `v1.0.0`)](https://github.com/Tatheer-Za-ra/speed-person-tracker-home-security/releases/tag/v1.0.0)
- **Project Poster:** [HavenTrack A1 Poster (PDF)](docs/HavenTrack_Poster_A1.pdf)

---

## Product Preview

| Landing Dashboard | Event Timeline & Speed Alerts |
| :---: | :---: |
| ![HavenTrack Dashboard](docs/screenshots/dashboard-overview.png) | ![Event Timeline](docs/screenshots/event-timeline.png) |

| Event Telemetry Modal | Traffic Intelligence & Peak Rush |
| :---: | :---: |
| ![Event Details Modal](docs/screenshots/event-details.png) | ![Traffic Analytics](docs/screenshots/traffic-analytics.png) |

<details>
<summary><strong>View Generated PDF Security Audit Report Sample</strong></summary>

![PDF Security Audit Report](docs/screenshots/audit-report-pdf.png)

</details>

---

## Why HavenTrack

Standard home CCTV systems only record raw video—spotting a speeding vehicle or an unrecognized visitor means scrubbing through hours of footage manually, while cloud-AI cameras introduce subscriptions and privacy concerns. **HavenTrack** processes uploaded footage (`.mp4`, `.avi`, `.mov`, `.mkv`) completely offline with structured event evidence, per-user isolation, and configurable auto-purge retention.

---

## Core Capabilities

- **Person & Vehicle Detection (`YOLOv8`):** Detects people, cars, motorcycles, and trucks across PyTorch (`.pt`), ONNX (`.onnx`), and OpenVINO backends with automatic fallback.
- **Multi-Object Tracking (`DeepSORT`):** Assigns persistent track IDs across frames (`deep_sort_realtime`) to avoid duplicate event triggers.
- **Perspective-Calibrated Speed Estimation:** Estimates real-world `km/h` speeds using saved camera calibration profiles (height, tilt, field of view, perspective map) and flags vehicles exceeding per-category limits.
- **Resident Verification (`RetinaFace + ArcFace`):** Detects 5-point facial landmarks with RetinaFace for geometric alignment and matches embeddings against enrolled resident profiles using ArcFace MobileFaceNet (`w600k_mbf.onnx` via ONNX Runtime).
- **Event Logs, Snapshots & Traffic Analytics:** Captures timestamped evidence frames, surfaces hourly rush patterns, infraction severity bands, and late-night visitor activity.
- **Audit Reports & Retention Policy:** Exports formatted PDF and raw CSV incident audit reports per video or upload session, plus scheduled auto-purge cleanup (7, 14, 30, or 90 days, or disabled).

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **AI / Computer Vision** | Ultralytics YOLOv8 (PyTorch / ONNX / OpenVINO), DeepSORT (`deep_sort_realtime`), RetinaFace, ArcFace (`onnxruntime`), OpenCV, NumPy |
| **Backend API** | Python, Flask 3, Flask-CORS, SQLAlchemy 2, SQLite (configurable via `DATABASE_URL`) |
| **Frontend Dashboard** | React 19, Vite, Framer Motion, Lucide React |

---

<details>
<summary><strong>Architecture, Data Model &amp; REST API Details</strong></summary>

### Processing Flow
1. **Upload** CCTV recordings (single or batch) with optional recording timestamp and first-time camera calibration.
2. **Async Queue** polls every 5 seconds via a background scheduler thread (`ProcessingScheduler`) so uploads never block the UI.
3. **AI Pipeline** runs YOLOv8 detection → DeepSORT tracking → perspective speed estimation + RetinaFace/ArcFace face matching.
4. **Evidence & Audit** persists events, alerts, and snapshots to SQLite/disk for timeline filtering, analytics, and PDF/CSV export.

### SQLAlchemy Data Model (`backend/app/models.py`)
- `users` — user accounts and password hashes
- `known_persons` & `face_templates` — enrolled residents and stored ArcFace embeddings
- `config` & `speed_thresholds` — active camera calibration profiles, retention window, and per-category speed limits
- `upload_batches`, `videos`, & `processing_logs` — batch groupings, uploaded clips, calibration flags, and queue progress
- `events` & `snapshots` — detected track events, estimated speeds, alert flags, and snapshot image paths

### Key REST Endpoints
- **Auth:** `POST /api/auth/signup`, `POST /api/auth/login`, `POST /api/auth/logout`, `GET /api/auth/me`
- **Known Persons:** `GET / POST /api/known-persons`, `PUT / DELETE /api/known-persons/<person_id>`
- **Videos & Processing:** `POST /api/videos/upload`, `GET /api/videos`, `GET /api/videos/<video_id>/status`, `GET /api/videos/logs`, `GET /api/videos/<video_id>/calibration-diagnostic`
- **Events & Analytics:** `GET /api/events`, `GET /api/events/alerts`, `GET /api/events/summary`, `GET /api/events/analytics`
- **Configuration & Retention:** `GET / PUT /api/config/speed-thresholds`, `GET / PUT /api/config/camera-calibration`, `GET / PUT /api/config/retention`, `POST /api/config/retention/run`
- **Reports:** `GET /api/reports/scope-info`, `GET /api/reports/pdf`, `GET /api/reports/csv`

</details>

---

## Project Structure

```text
speed-person-tracker-home-security/
├── backend/
│   ├── app/
│   │   ├── ai_pipeline/      # YOLOv8 detector, DeepSORT tracker, speed calc, RetinaFace + ArcFace
│   │   ├── auth/             # Session-based authentication routes & guard
│   │   ├── known_persons/    # Resident face enrollment & management
│   │   ├── processing/       # Background worker & 5s ProcessingScheduler
│   │   ├── videos/           # Video upload, status & calibration diagnostics
│   │   ├── config_routes.py  # Speed thresholds, camera calibration & retention policy
│   │   ├── events_routes.py  # Event timeline, alerts & traffic analytics
│   │   ├── reports_routes.py # PDF/CSV audit report export
│   │   └── models.py         # SQLAlchemy ORM schema
│   ├── scripts/              # ArcFace template migration utilities
│   ├── init_db.py            # Database schema initializer
│   ├── requirements.txt      # Core Flask/SQLAlchemy backend dependencies
│   └── run.py                # Flask entry point
├── frontend/
│   └── src/
│       ├── api/              # REST API clients
│       ├── components/       # Shared UI components
│       └── features/         # Auth, Dashboard, Known Persons, Video Upload, Logs, Config
├── tools/                    # Calibration comparison & site calibration trainer
├── tests/                    # Unit tests for routes, speed calculator, reports & retention
└── docs/                     # Poster PDF, curated screenshots & planning notes
```

---

## Local Setup

### 1. Backend

```bash
cd backend
python -m venv .venv
# Windows: .venv\Scripts\activate  |  macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

Install the AI/CV runtime packages used by `app/ai_pipeline/`:

```bash
pip install ultralytics torch deep-sort-realtime retina-face onnxruntime opencv-python numpy
```

Place model weights under `models/` at the repository root (configurable in `backend/app/ai_pipeline/config.py`):
- `models/yolov8n.pt` (or `yolov8n.onnx` / `yolov8n_openvino_model`)
- `models/w600k_mbf.onnx` (ArcFace MobileFaceNet)

Optionally create a `.env` file in `backend/` (`SECRET_KEY`, `DATABASE_URL`), initialize the database, and start the API:

```bash
python init_db.py
python run.py
```

### 2. Frontend

```bash
cd frontend
npm install
npm run dev
```

The Vite dev server runs on `http://localhost:5173` and connects to the Flask backend.

### 3. Tests

From the repository root (with `backend` on `PYTHONPATH`):

```bash
pytest tests/
```
