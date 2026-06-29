# Face Recognition Attendance System

A full-stack attendance system that uses facial recognition to mark attendance automatically. Built with Python Flask, OpenCV, face_recognition, React, MongoDB, and CSV storage.

## Features

- **Real-time face recognition** via webcam
- **Multi-image training** per person for improved accuracy
- **Anti-spoofing** — blink detection and head movement verification
- **Dual storage** — attendance saved to CSV and MongoDB
- **REST APIs** for attendance logs, training, and recognition
- **React dashboard** with live camera feed and attendance table
- **JWT authentication** for secure API access

## Project Structure

```
Face Recognition Attendance System/
├── backend/
│   ├── app/
│   │   ├── config.py          # Configuration
│   │   ├── __init__.py        # Flask app factory
│   │   ├── models/            # MongoDB connection
│   │   ├── routes/            # API endpoints
│   │   ├── services/          # Business logic
│   │   └── utils/             # Helpers
│   ├── data/
│   │   ├── faces/             # Training images per person
│   │   ├── encodings/         # Trained face encodings
│   │   └── attendance.csv     # CSV attendance log
│   ├── run.py
│   └── requirements.txt
├── frontend/
│   └── src/
│       ├── components/        # Camera, table, navbar
│       ├── pages/             # Login, dashboard, training
│       ├── services/          # API client
│       └── context/           # Auth context
└── README.md
```

## Prerequisites

- **Python 3.10–3.12** (recommended; `face_recognition` / `dlib` often fail on 3.13+)
- Node.js 18+
- MongoDB (optional — system works with CSV only if MongoDB is down)
- Webcam
- **Windows:** Install [Visual Studio Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/) with **Desktop development with C++**, plus [CMake](https://cmake.org/download/), then run `pip install face-recognition`. On Windows use `py` instead of `python` if needed.

## Installation

### 1. Backend Setup

```bash
cd backend

# Create virtual environment (use Python 3.10–3.12)
py -3.11 -m venv venv        # Windows — pick installed 3.11/3.12
venv\Scripts\activate
# source venv/bin/activate   # Linux/Mac

# Install dependencies
pip install -r requirements.txt

# Copy environment config
copy .env.example .env       # Windows
# cp .env.example .env       # Linux/Mac
```

### 2. MongoDB (Optional)

Start MongoDB locally, or update `MONGO_URI` in `.env`. The app runs without MongoDB (CSV-only mode).

### 3. Frontend Setup

```bash
cd frontend
npm install
```

## Running the Application

**Terminal 1 — Backend:**
```bash
cd backend
venv\Scripts\activate
py run.py
```
API runs at `http://localhost:5000`

**Terminal 2 — Frontend:**
```bash
cd frontend
npm run dev
```
Dashboard at `http://localhost:3000`

**Default login:** `admin` / `admin123`

## Usage Workflow

1. **Login** with admin credentials
2. **Train Faces** — Go to "Train Faces", enter a name, capture 5–10 images, click "Train This Person"
3. **Mark Attendance** — On Dashboard, look at the camera, blink once, and move your head slightly
4. **View Records** — Attendance table updates automatically with name, date, and time

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/login` | Login, returns JWT |
| GET | `/api/auth/me` | Current user (auth required) |
| GET | `/api/attendance/logs` | Attendance records |
| GET | `/api/attendance/stats` | Statistics |
| POST | `/api/attendance/mark` | Manual attendance mark |
| GET | `/api/faces/people` | List registered people |
| POST | `/api/faces/capture` | Save training image |
| POST | `/api/faces/train` | Train encodings |
| POST | `/api/recognition/process` | Process camera frame |
| GET | `/api/recognition/status` | Recognition status |

## Anti-Spoofing

Before marking attendance, the system requires:
1. **At least one blink** (Eye Aspect Ratio detection)
2. **Head movement** (face center position change between frames)

This helps prevent photo-based spoofing attacks.

## Configuration

Edit `backend/.env`:

| Variable | Default | Description |
|----------|---------|-------------|
| `CAMERA_INDEX` | 0 | Webcam device index |
| `RECOGNITION_TOLERANCE` | 0.5 | Lower = stricter matching |
| `ATTENDANCE_COOLDOWN_SECONDS` | 60 | Seconds between duplicate marks |
| `MONGO_URI` | mongodb://localhost:27017/ | MongoDB connection |

## Troubleshooting

- **dlib / face_recognition install fails:** Install Visual Studio Build Tools with C++ workload, or use `pip install dlib` pre-built wheel for your Python version.
- **Webcam not working:** Try changing `CAMERA_INDEX` to 1 or 2 in `.env`.
- **MongoDB warning:** Safe to ignore if you only need CSV storage.
- **Low recognition accuracy:** Capture more training images with varied lighting and angles.

## License

MIT
"# Face-Recognition-Attendance-System" 
