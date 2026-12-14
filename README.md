# AI Home Security & Speed Person Tracker

An AI-powered CCTV surveillance and home security platform combining real-time object detection, multi-object tracking, perspective-calibrated speed estimation, and face recognition with a Flask REST API and React dashboard.

> **Demo video:** *Coming soon — walkthrough video in progress.*

---

## Core Capabilities

- **Person & Vehicle Detection (`YOLOv8`)**: Supports PyTorch (`.pt`), ONNX (`.onnx`), and OpenVINO inference backends with automatic backend selection and fallback.
- **Multi-Object Tracking (`DeepSORT`)**: Maintains persistent track IDs across frames (`deep_sort_realtime`) with configurable track lifecycle thresholds.
- **Calibrated Speed Estimation**: Perspective/homography-based speed estimation with camera calibration diagnostics and site calibration tooling (`tools/site_calibration_trainer.py`).
- **Known-Person Face Recognition (`RetinaFace + ArcFace`)**: Extracts 5-point facial landmarks via RetinaFace for geometric alignment and matches embeddings against enrolled templates using ArcFace MobileFaceNet (`w600k_mbf.onnx` on ONNX Runtime).
- **Automated Event Pipeline & Alerts**: Background processing worker and scheduler capture event snapshots, flag unknown-person or speed-threshold alerts, and enforce configurable retention cleanup.
- **Reporting & Analytics**: Generates event summaries and downloadable reports through a full-stack React dashboard.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **AI / Computer Vision** | Ultralytics YOLOv8, DeepSORT (`deep_sort_realtime`), RetinaFace, ArcFace (`onnxruntime`), OpenCV, PyTorch, NumPy |
| **Backend API** | Python, Flask 3, Flask-CORS, SQLAlchemy 2, SQLite (configurable via `DATABASE_URL`) |
| **Frontend Dashboard** | React 19, Vite, Framer Motion, Lucide React |

---

## Project Structure

```text
speed-person-tracker-home-security/
├── backend/
│   ├── app/
│   │   ├── ai_pipeline/      # Detector (YOLO), DeepSORT tracker, speed calc, RetinaFace + ArcFace
│   │   ├── auth/             # Authentication routes and session guard
│   │   ├── known_persons/    # Face template enrollment and management
│   │   ├── processing/       # Background video processing worker & scheduler
│   │   ├── videos/           # Video upload and management routes
│   │   ├── config_routes.py  # Camera calibration & retention configuration
│   │   ├── events_routes.py  # Event timeline & snapshot endpoints
│   │   ├── reports_routes.py # Report generation & export endpoints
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
├── tools/                    # Calibration comparison & site calibration utilities
├── tests/                    # Unit tests for routes, speed calculator, reports, retention
└── docs/                     # Planning notes & event taxonomy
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

Install the AI/CV runtime packages used by `app/ai_pipeline/` if not already present in your environment:

```bash
pip install ultralytics torch deep-sort-realtime retina-face onnxruntime opencv-python numpy
```

Place model weights under `models/` at the repository root (paths configurable in `backend/app/ai_pipeline/config.py`):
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
