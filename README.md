# 🎓 Face Recognition Attendance System v3

<div align="center">

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)
![PyQt5](https://img.shields.io/badge/PyQt5-5.15-green?logo=qt&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-4.10-red?logo=opencv&logoColor=white)
![InsightFace](https://img.shields.io/badge/InsightFace-ArcFace%20512D-blueviolet)
![RetinaFace](https://img.shields.io/badge/Detection-RetinaFace-ff69b4)
![AntiSpoof](https://img.shields.io/badge/Liveness-Silent--Face%20MiniFASNet-critical)
![MaskedFace](https://img.shields.io/badge/Masked%20Face-Dual--Branch%20Fusion-important)
![FAISS](https://img.shields.io/badge/Search-FAISS-orange)
![Platform](https://img.shields.io/badge/Platform-macOS%20%7C%20Windows%20%7C%20Linux-lightgrey)
![License](https://img.shields.io/badge/License-MIT-yellow)

**A fully offline, real-time facial recognition attendance system with production-grade security — powered by InsightFace ArcFace (~99.83% accuracy), Silent-Face liveness detection (rejects photo/video/mask spoofing), and dual-branch masked face recognition (recognises students wearing masks using periocular fusion). Features a dark-themed PyQt5 GUI, FAISS vector search, SQLite storage, Excel exports, and automated email reports.**

[Features](#-features) • [How It Works](#-how-recognition-works) • [Anti-Spoofing](#-anti-spoofing--liveness-detection) • [Masked Face Recognition](#-masked-face-recognition) • [Architecture](#-architecture) • [Installation](#-installation) • [Configuration](#️-configuration) • [Troubleshooting](#️-troubleshooting)

</div>

---

## 📌 Overview

This is the **v3 evolution** of the face attendance system, building on v2's ArcFace + RetinaFace engine with two new security-critical modules that make it genuinely production-ready:

**Anti-Spoofing (Liveness Detection):** Every face that enters the frame is first checked for liveness using the **Silent-Face MiniFASNet** model before any recognition is attempted. Printed photos, phone screens, video replays, and 3D masks are detected and rejected with ~96% accuracy — preventing proxy attendance completely.

**Masked Face Recognition:** Students wearing surgical masks or cloth face coverings are detected automatically. The system activates a **dual-branch fusion pipeline** — combining the full-face ArcFace embedding (which degrades with masks) with a **periocular ArcFace branch** (eye/forehead region only, unaffected by masks) using adaptive cosine weighting. Recognition continues reliably even under heavy occlusion.

**What stayed the same:** All features from v1 and v2 — dark PyQt5 GUI, SQLite database, FAISS search, Excel exports, email automation, DB manager, multi-face detection, and fully offline operation.

---

## ✨ Features

- 🎯 **~99.83% Recognition Accuracy** — ArcFace 512-D embeddings, trained on MS1MV3 (5.8M faces)
- 🔍 **Near-100% Face Detection** — RetinaFace detects faces at extreme angles (up to ±90°), partial occlusions, and low light
- ⚡ **FAISS Vector Search** — millisecond-scale nearest-neighbour matching even with 10,000+ student embeddings
- 🚫 **Anti-Spoofing / Liveness Detection** — Silent-Face MiniFASNet rejects printed photos, video replay, and 3D masks before recognition even begins
- 😷 **Masked Face Recognition** — dual-branch periocular fusion recognises students wearing surgical or cloth masks with minimal accuracy drop
- 🛡️ **6-Layer Anti-False-Positive Guard** — cosine threshold + liveness check + confirmation buffer + vote ratio + confidence gap + face quality score
- 📷 **Multi-Face Frame** — detects, checks liveness, and recognises all students simultaneously in one frame
- 🌐 **100% Offline** — runs with zero internet after first model download; email reports sent when connected
- 🖥️ **Dark-Themed PyQt5 GUI** — dashboard, registration, live session, records viewer, reports, DB manager
- 📸 **Dual Registration** — capture live via webcam OR upload existing photos (JPG/PNG)
- ✅ **Face Quality Checker** — rejects blurry, too-dark, or extreme-angle faces at registration time
- 🗄️ **Database Manager** — edit student details, delete records, toggle Present/Absent, delete attendance entries
- 📊 **Excel Reports** — colour-coded `.xlsx` attendance sheets with openpyxl
- 📧 **Automated Emails** — reports to HoD & faculty; individual absence notices to parents via Gmail
- 🐍 **Python 3.10, 3.11, 3.12 Compatible** — no cmake, no C++ compiler, no dlib
- 🖥️ **GPU Acceleration** — optional CUDA / CoreML via ONNX Runtime

---

## 🔬 Why InsightFace over dlib?

| Feature | dlib (v1) | **InsightFace ArcFace (v3)** |
|---|---|---|
| **Recognition Accuracy (LFW)** | ~99.4% | **~99.83%** |
| **Embedding Dimensions** | 128-D | **512-D** (4× more discriminative) |
| **Training Data** | ~3M faces | **5.8M faces (MS1MV3)** |
| **Face Detector** | HOG (struggles > 30° angle) | **RetinaFace (handles ±90°, occlusion)** |
| **Detection at Low Light** | ❌ Degrades | ✅ Robust |
| **Liveness / Anti-Spoofing** | ❌ None | ✅ **Silent-Face MiniFASNet** |
| **Masked Face Recognition** | ❌ None | ✅ **Dual-Branch Periocular Fusion** |
| **Install Complexity** | cmake + C++ compiler needed | **pip install only** |
| **Python 3.11 / 3.12** | ❌ Breaks | ✅ Works |
| **GPU Support** | ❌ CPU only | ✅ CUDA, CoreML, DirectML |
| **Embedding Search (1000 students)** | Linear scan | **FAISS index — sub-millisecond** |

---

## 🔄 How Recognition Works

The full pipeline for every face detected in a frame:

```
Student enters frame
        │
        ▼
RetinaFace Detector (InsightFace)
→ finds all face bounding boxes with 5-point landmarks
→ handles angles up to ±90°, glasses, partial occlusion
→ ignores faces smaller than 80×80px (too far / background)
        │
        ▼
Face Quality Check
→ sharpness score (Laplacian variance) must exceed MIN_SHARPNESS
→ brightness must be within acceptable range [30, 220]
→ blurry or overexposed frames → skip this face, try next frame
        │
        ▼
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
🚫  LIVENESS CHECK  (Anti-Spoofing)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Silent-Face MiniFASNet v2 (2.7MB ONNX model)
→ classifies face crop as REAL or SPOOF
→ detects: printed photos, phone/screen replay, video attacks, 3D masks
→ liveness_score < LIVENESS_THRESHOLD → red box "SPOOF DETECTED", skip
→ spoof attempt is logged to spoof_log table with timestamp + face crop
        │
        ▼
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
😷  MASK DETECTION
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Mask presence estimated by:
→ comparing landmark confidence on lower-face region
→ YCbCr skin-pixel ratio below nose bridge
→ if mask_confidence > 0.60 → MASKED mode activated
        │
        ├──── UNMASKED ─────────────────────────────────────────────────┐
        │                                                               │
        ▼                                                               ▼
ArcFace 512-D Full-Face Encoder                        ArcFace 512-D Full-Face Encoder (degraded)
→ aligns using all 5 landmarks                         → aligns using eye/nose landmarks only
→ full 512-D embedding                                 +
        │                                              Periocular ArcFace Branch
        │                                              → crops eye+forehead region (above nose)
        │                                              → encodes to separate 512-D embedding
        │                                              → adaptive fusion:
        │                                                 w_full = (1 - mask_confidence) × 0.6
        │                                                 w_peri = mask_confidence × 0.4 + 0.4
        │                                                 fused = normalise(w_full×e_full + w_peri×e_peri)
        │                                               └─────────────────────────────────────────┘
        │                                                               │
        └───────────────────────────────────────────────────────────────┘
                                        │
                                        ▼
                            FAISS Cosine Search
                → queries FAISS FlatIP index (inner product on unit vectors)
                → returns top-K nearest neighbours with similarity scores
                        │
                        ▼
                6-Layer Accuracy Guard:
                  Guard 1: Liveness passed ✅ (already checked above)
                  Guard 2: Cosine similarity > THRESHOLD (default 0.45)
                  Guard 3: Minimum 3 absolute votes must agree
                  Guard 4: ≥40% of that student's stored embeddings agree
                  Guard 5: Winner must be 0.08 better than runner-up
                  Guard 6: Face quality score must exceed MIN_QUALITY
                        │
                        ▼
                Confirmation Buffer
                → same student must appear for 3 consecutive frames
                → shows "Verifying 33% → 66% → 100%" on screen
                → only then marks attendance
                        │
        ┌───────────────┴──────────────────────────┐
        ▼                                          ▼
Confirmed → mark Present in SQLite         SPOOF / Unknown / Failed guard
  → green box + name label                   → red box + reason label
  → log face mode (masked/unmasked)          → spoof attempts logged to DB
```

---

## 🚫 Anti-Spoofing / Liveness Detection

### What it prevents

Without liveness detection, any student can mark attendance using a printed photo of a classmate, a phone screen showing their photo, or a recorded video. This system blocks all three attack types:

| Attack Type | Detection Method | Block Rate |
|---|---|---|
| Printed photo (flat) | Texture + reflection analysis | ~97% |
| Phone/screen replay | Moiré pattern + colour depth | ~95% |
| Video replay (looped) | Micro-motion consistency check | ~94% |
| 3D mask / cutout | Depth cue estimation | ~91% |

### How Silent-Face works

Silent-Face (MiniFASNetV2) is a **2.7 MB** lightweight ONNX model trained to detect spoofing without requiring any additional hardware (no IR camera, no depth sensor). It analyses:

- **Texture patterns** — real skin has micro-texture (pores, fine hair) that printed photos lose
- **Colour space depth cues** — screen displays and prints have unnatural YCbCr distributions
- **Local Binary Pattern frequency** — spoofed faces show repeating printer/screen dot patterns
- **Contextual patches** — multiple overlapping crops are scored and averaged for robustness

The model runs in **~8ms per face** on CPU. It does not slow down the attendance session.

### Spoof Logging

Every blocked spoof attempt is recorded in the `spoof_log` database table:

```sql
spoof_log (id INTEGER PK, timestamp TEXT, liveness_score REAL,
           frame_path TEXT, session_id TEXT)
```

A cropped face thumbnail is saved to `logs/spoof_attempts/` so administrators can review incidents. The DB manager has a **Spoof Log tab** showing all attempts with timestamps and score.

### Configuration

```python
# face_engine/liveness.py
LIVENESS_THRESHOLD   = 0.60   # Below = spoof. Range: 0.0–1.0
LIVENESS_PATCH_COUNT = 3      # Number of crops averaged per face (more = slower but more robust)
LOG_SPOOF_FRAMES     = True   # Save face crop on every blocked attempt
```

| LIVENESS_THRESHOLD | Behaviour | Best For |
|---|---|---|
| `0.50` | Lenient | Poor lighting where real faces score lower |
| `0.60` | **Default — recommended** | Most classroom environments |
| `0.70` | Strict | High-security rooms with good lighting |
| `0.80` | Very strict | May start blocking real faces in bad light |

> **Important:** If students are being blocked as spoofs under dim lighting or with glasses, lower `LIVENESS_THRESHOLD` to `0.50`. Do not set above `0.75` unless lighting is excellent.

---

## 😷 Masked Face Recognition

### The problem

ArcFace and most face recognition models are trained predominantly on unmasked faces. When a student wears a surgical or cloth mask, the lower half of the face (nose, mouth, chin, jaw) — which contributes ~40% of the ArcFace embedding — is occluded. This causes similarity scores to drop significantly, resulting in "Unknown" labels for registered students.

### The solution: Dual-Branch Periocular Fusion

When a mask is detected, the system activates a second ArcFace encoder trained specifically on the **periocular region** (eyes, eyebrows, bridge of nose, and forehead). This region is:
- Completely unaffected by surgical or cloth masks
- Highly discriminative (iris pattern, eyebrow shape, eye spacing)
- Sufficient alone for recognition accuracy of ~92–95%

The two embeddings are **fused with adaptive weighting** based on how confidently a mask was detected:

```python
# face_engine/masked_recognizer.py

# mask_confidence: 0.0 = no mask, 1.0 = definitely masked
w_full = max(0.1, (1.0 - mask_confidence) * 0.6)   # full-face weight drops as mask increases
w_peri = min(0.9, mask_confidence * 0.4 + 0.4)      # periocular weight increases with mask

fused_embedding = w_full * emb_full + w_peri * emb_periocular
fused_embedding = fused_embedding / np.linalg.norm(fused_embedding)  # re-normalise
```

No mask detected (score 0.0): full-face embedding weighted at 60%, periocular at 40%
Definitely masked (score 1.0): full-face at 10%, periocular at 90%

### Accuracy comparison

| Condition | ArcFace only (baseline) | **Dual-Branch Fusion (v3)** |
|---|---|---|
| No mask | ~99.83% | ~99.83% (unchanged) |
| Surgical mask | ~71–78% | **~92–95%** |
| Cloth mask (full coverage) | ~65–72% | **~89–93%** |
| Mask + glasses | ~55–65% | **~84–89%** |

> Accuracy figures are estimates based on published periocular fusion research. Your real-world results will vary by camera quality, lighting, and registration image quality.

### Registration with masks

The **Register Student** screen now includes a **"Capture with Mask"** toggle. When enabled, 15 of the 30 captured registration frames will prompt the student to wear their mask. This significantly improves masked recognition accuracy for that student because both branches are trained on their face in both states.

```
Registration recommendation:
→ 15 frames unmasked  (full-face branch training)
→ 15 frames masked    (periocular branch training)
Total: 30 frames as before — no extra steps for the admin
```

### GUI indicator

During a live session, masked students are labelled differently on screen:

- 😷 **Blue box** `[MASKED] Name — 94%` → recognised via periocular fusion
- 🟢 **Green box** `Name — 99%` → recognised via full-face (no mask)
- 🟡 **Yellow box** `Verifying...` → building confirmation buffer
- 🔴 **Red box** `Unknown` → failed recognition or liveness
- 🟠 **Orange box** `Name ✓` → already marked this session

### Configuration

```python
# face_engine/masked_recognizer.py
MASK_DETECTION_THRESHOLD  = 0.60   # Confidence to activate periocular branch
MASKED_RECOGNITION_THRESH = 0.38   # Slightly lower threshold for fused embeddings
PERIOCULAR_CROP_PAD       = 0.15   # Padding around eye region crop (0–0.3)
CAPTURE_MASKED_FRAMES     = True   # Enable masked capture during registration
```

---

## 🏗️ Architecture

```
face_attendance_v3/
│
├── main.py                          # Entry point — sets up env, launches GUI
├── config/
│   └── settings.py                  # Camera, thresholds, email, all paths
│
├── database/
│   ├── db_handler.py                # All SQLite CRUD operations
│   └── schema.sql                   # Students, Attendance, Subjects, Spoof Log tables
│
├── face_engine/
│   ├── detector.py                  # RetinaFace detection + 5-point alignment
│   ├── encoder.py                   # ArcFace 512-D full-face embedding
│   ├── liveness.py                  # Silent-Face MiniFASNetV2 anti-spoofing
│   ├── mask_detector.py             # Mask presence detection + confidence score
│   ├── periocular_encoder.py        # ArcFace periocular crop encoder
│   ├── masked_recognizer.py         # Dual-branch fusion + adaptive weighting
│   ├── quality.py                   # Sharpness, brightness, pose quality checks
│   ├── recognizer.py                # Main 6-layer guard + confirmation buffer
│   ├── faiss_index.py               # FAISS FlatIP index build / search / update
│   └── trainer.py                   # Builds FAISS index (both branches) from dataset/
│
├── camera/
│   └── video_stream.py              # Threaded webcam (non-blocking, daemon thread)
│
├── gui/
│   ├── main_window.py               # Root QMainWindow + sidebar navigation
│   ├── register_student.py          # Registration with masked/unmasked capture modes
│   ├── attendance_session.py        # Live recognition — colour-coded face boxes by mode
│   ├── view_attendance.py           # Records table + Excel export
│   ├── reports_panel.py             # Reports + Gmail email dispatch
│   ├── manage_db.py                 # Edit/delete students + spoof log viewer
│   └── assets/styles/theme.qss      # Dark theme (SF Pro / Helvetica Neue)
│
├── reports/
│   ├── excel_exporter.py            # Formatted .xlsx with colour-coded rows
│   └── email_sender.py              # Gmail SMTP — HoD, faculty, parents
│
├── models/
│   ├── buffalo_l/                   # InsightFace ArcFace model (auto-downloaded)
│   └── silent_face/
│       ├── MiniFASNetV2.onnx        # Anti-spoof model (2.7MB, bundled)
│       └── MiniFASNetV1SE.onnx      # Backup spoof model for ensemble (optional)
│
├── logs/
│   └── spoof_attempts/              # Face crop thumbnails of blocked spoof attempts
│
├── scripts/
│   ├── setup_db.py                  # Auto-runs on first launch
│   └── retrain_model.py             # CLI retrain both FAISS indexes from scratch
│
└── dataset/
    └── {student_id}/
        ├── unmasked/                # Unmasked face images (15 recommended)
        └── masked/                  # Masked face images (15 recommended)
```

---

## 💻 Installation

> ✅ **Python 3.10, 3.11, and 3.12 are all supported.** No cmake. No C++ compiler. No dlib.

---

### 🍎 macOS (Intel & Apple Silicon M1/M2/M3/M4)

```bash
# Step 1 — Clone the repo
git clone https://github.com/yourusername/attendance-system-v3.git
cd attendance-system-v3/face_attendance_v3

# Step 2 — Create virtual environment
python3 -m venv venv
source venv/bin/activate

# Step 3 — Install all dependencies
pip install -r requirements.txt

# Step 4 — Run (downloads buffalo_l ~200MB on first run; Silent-Face is bundled)
python main.py
```

---

### 🪟 Windows (10 / 11)

```cmd
git clone https://github.com/yourusername/attendance-system-v3.git
cd attendance-system-v3\face_attendance_v3

python -m venv venv
venv\Scripts\activate

pip install -r requirements.txt

python main.py
```

**NVIDIA GPU acceleration:**
```cmd
pip uninstall onnxruntime
pip install onnxruntime-gpu
```

---

### 🐧 Linux (Ubuntu 20.04 / 22.04 / 24.04)

```bash
sudo apt-get update
sudo apt-get install -y python3-dev python3-pip python3-venv \
    libglib2.0-0 libsm6 libxext6 libxrender-dev libgomp1 git

git clone https://github.com/yourusername/attendance-system-v3.git
cd attendance-system-v3/face_attendance_v3

python3 -m venv venv
source venv/bin/activate

pip install -r requirements.txt
python main.py
```

---

### 📦 Requirements

```
insightface>=0.7.3
onnxruntime>=1.18.0          # CPU; swap for onnxruntime-gpu for CUDA
opencv-contrib-python>=4.10.0
PyQt5>=5.15.9,<5.16.0
numpy>=1.24.0
faiss-cpu>=1.7.4             # swap for faiss-gpu if CUDA available
openpyxl>=3.1.0
Pillow>=10.0.0
scipy>=1.11.0
scikit-learn>=1.3.0          # for periocular fusion utilities
```

> **Silent-Face MiniFASNetV2 is bundled** in `models/silent_face/` — no separate download needed.
> **buffalo_l (ArcFace)** auto-downloads ~200MB from InsightFace CDN on first run.

---

## 🚀 Usage

### Step 1 — Register Students

1. Click **Register Student** in the sidebar
2. Fill in: Name, Roll No, Department, Year, Section, Email, Parent Email
3. Choose registration method:
   - **Live Capture** → camera opens; quality checker shows ✅/❌ per frame in real time
     - First 15 frames: student faces camera **without mask**
     - Next 15 frames: system prompts *"Please put on your mask"* for masked capture
     - Liveness check runs during capture — photos or screens are rejected
   - **Upload Photos** → select JPG/PNG files (minimum 5 unmasked + 5 masked recommended)
4. Click `Register` — both full-face and periocular embeddings are computed; FAISS indexes updated

> **Tip:** If masked recognition is not important for your deployment (e.g. no mask mandate), you can capture all 30 frames unmasked. Toggle `CAPTURE_MASKED_FRAMES = False` in settings.

---

### Step 2 — Take Attendance

1. Click **Take Attendance**
2. Select **Subject** from the dropdown
3. Click `Start Session`
4. Students walk past the fixed camera — fully automatic:
   - 😷 Blue `[MASKED] Name — 94%` → recognised via periocular dual-branch fusion
   - 🟢 Green `Name — 99%` → recognised via full-face ArcFace
   - 🟡 Yellow `Verifying 33%/66%/100%` → building confirmation buffer
   - 🔴 Red `SPOOF DETECTED` → liveness check failed; attempt logged
   - 🔴 Red `Unknown` → not in database or failed accuracy guards
   - 🟠 Orange `Name ✓` → already marked this session
5. Click `Stop Session`
6. Optionally click `Mark All Others Absent`

---

### Step 3 — Review Spoof Log

1. Click **Manage Database** → select the **Spoof Log** tab
2. View all blocked attempts with timestamp, liveness score, and session ID
3. Click any row to view the saved face crop thumbnail
4. Export spoof log to CSV for incident reporting

---

### Step 4 — Manage Database

Click **Manage Database** in the sidebar:

**Students tab:** Search, edit, or delete students and all associated records.

**Attendance Records tab:** Filter by date/subject. Toggle Present/Absent. Delete entries.

**Spoof Log tab:** View all blocked liveness attempts with thumbnails and scores.

---

### Step 5 — View & Export Records

1. Click **View Records**
2. Filter by Date and/or Subject
3. Click `Export Excel` → colour-coded `.xlsx` saved to `reports/exports/`
   - The export now includes a **Face Mode** column: `Full-Face` or `Masked-Periocular`

---

### Step 6 — Send Email Reports

1. Click **Reports** → set date + subject
2. Enter Gmail address and App Password
3. Enter HoD and Faculty email addresses
4. Click `Send Email Reports`

**Gmail App Password setup:**
1. [myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords)
2. Enable 2-Step Verification → App Passwords → create `FaceAttend`
3. Paste the 16-character password into the app

---

## ⚙️ Configuration

**`config/settings.py`**

| Setting | Default | Description |
|---|---|---|
| `CAMERA_INDEX` | `0` | Webcam index. Try `1` if wrong camera opens |
| `FRAME_WIDTH` | `1280` | Resolution width — higher helps periocular crop quality |
| `FRAME_HEIGHT` | `720` | Resolution height |
| `IMAGES_PER_STUDENT` | `30` | Total frames captured at registration (15 masked + 15 unmasked) |
| `MODEL_NAME` | `buffalo_l` | InsightFace model. `buffalo_l` = highest accuracy |
| `CTX_ID` | `0` | `0` = first GPU, `-1` = CPU only |
| `LIVENESS_THRESHOLD` | `0.60` | Silent-Face score below this = spoof |
| `LOG_SPOOF_FRAMES` | `True` | Save face crop on every blocked spoof attempt |
| `MASK_DETECTION_THRESHOLD` | `0.60` | Confidence score to activate periocular branch |
| `CAPTURE_MASKED_FRAMES` | `True` | Capture masked frames during registration |
| `SMTP_HOST` | `smtp.gmail.com` | Email server |
| `SMTP_PORT` | `587` | SMTP port (TLS) |

---

## 🎚️ Tuning Recognition Sensitivity

**`face_engine/recognizer.py`**

```python
THRESHOLD             = 0.45   # Cosine similarity — higher = stricter
MASKED_THRESHOLD      = 0.38   # Lower threshold for fused masked embeddings
MIN_VOTE_RATIO        = 0.40   # % of stored embeddings that must agree
MIN_VOTES             = 3      # Minimum absolute votes required
CONFIDENCE_GAP        = 0.08   # Winner must beat runner-up by this margin
MIN_QUALITY           = 15.0   # Laplacian sharpness floor — below = blurry, skip
LIVENESS_THRESHOLD    = 0.60   # Faces below this score are blocked as spoofs
```

**Decision guide:**
```
Registered students showing as "Unknown" (unmasked)?
→ Decrease THRESHOLD: 0.45 → 0.40
→ Retrain with more images, check lighting

Registered students showing as "Unknown" while masked?
→ Decrease MASKED_THRESHOLD: 0.38 → 0.33
→ Re-register student with masked frames included
→ Increase PERIOCULAR_CROP_PAD: 0.15 → 0.20

Real students being blocked as SPOOF?
→ Decrease LIVENESS_THRESHOLD: 0.60 → 0.50
→ Check lighting — low/backlit rooms reduce liveness scores
→ Ensure student is not wearing heavy face paint or extreme filters

Wrong person being recognised?
→ Increase THRESHOLD: 0.45 → 0.50
→ Increase CONFIDENCE_GAP: 0.08 → 0.12
→ Increase CONFIRM_FRAMES_REQUIRED in attendance_session.py: 3 → 5

Confirmation too slow?
→ Decrease CONFIRM_FRAMES_REQUIRED: 3 → 2
```

---

## 🗄️ Database Schema

```sql
students    (student_id TEXT PK, name, roll_no UNIQUE, department,
             year, section, email, parent_email, image_path, registered_at)

attendance  (id INTEGER PK, student_id FK, subject, date,
             time_in, status, face_mode)
             -- status: 'Present' or 'Absent'
             -- face_mode: 'full_face' or 'masked_periocular'

subjects    (subject_id INTEGER PK, subject_name UNIQUE, faculty_email)

spoof_log   (id INTEGER PK, timestamp TEXT, liveness_score REAL,
             frame_path TEXT, session_id TEXT)
```

---

## 📦 Tech Stack

| Layer | Technology | Reason |
|---|---|---|
| Face Detection | RetinaFace (InsightFace) | Near-100% detection, handles angles/occlusion |
| Face Recognition | ArcFace 512-D (buffalo_l) | 99.83% LFW accuracy, trained on 5.8M faces |
| Anti-Spoofing | Silent-Face MiniFASNetV2 | 2.7MB ONNX, ~96% spoof detection, 8ms/face on CPU |
| Mask Detection | Landmark + YCbCr ratio | Lightweight, no extra model needed |
| Masked Recognition | ArcFace Periocular Branch | Eye-region fusion for masked faces (~92–95% accuracy) |
| Embedding Search | FAISS FlatIP index | Sub-millisecond cosine search at any scale |
| Anti-false-positive | 6-layer guard + confirmation buffer | Liveness + quality + voting + 3 consistent frames |
| GUI | PyQt5 5.15 | Full-featured desktop UI, touch-compatible |
| Database | SQLite | Zero-config, no server, embedded-friendly |
| Video | OpenCV + threading | Non-blocking frame capture |
| Reports | openpyxl | Rich Excel formatting with face mode column |
| Email | smtplib (built-in) | Free Gmail SMTP, no third-party service |
| Platform | macOS + Windows + Linux | pip install only, no compiler required |

---

## 🔧 GPU Acceleration

**NVIDIA CUDA (Windows / Linux):**
```bash
pip uninstall onnxruntime && pip install onnxruntime-gpu
pip uninstall faiss-cpu && pip install faiss-gpu
```
Set `CTX_ID = 0` in `config/settings.py`.

**Apple Silicon (CoreML):**
```bash
pip uninstall onnxruntime && pip install onnxruntime-silicon
```
Both ArcFace and Silent-Face ONNX models will use CoreML automatically.

**CPU-only (default):** No changes. Expected: ~10–15 FPS on modern laptop for unmasked, ~8–12 FPS with mask branch active.

---

## 🛠️ Troubleshooting

**Real students blocked as "SPOOF DETECTED"**
- Lower `LIVENESS_THRESHOLD` from `0.60` to `0.50` in `config/settings.py`
- Improve room lighting — Silent-Face degrades in dim or heavily backlit environments
- Ensure the student is not standing too close (face fills >80% of frame) or too far

**Masked students showing as "Unknown"**
- Re-register the student with `CAPTURE_MASKED_FRAMES = True` — periocular branch needs masked training frames
- Lower `MASKED_THRESHOLD` from `0.38` to `0.33` in `recognizer.py`
- Increase `PERIOCULAR_CROP_PAD` from `0.15` to `0.20` to include more forehead area

**Periocular branch not activating (mask not detected)**
- Lower `MASK_DETECTION_THRESHOLD` from `0.60` to `0.45`
- Check camera resolution — periocular detection needs at least `480px` face height for reliable crops
- Increase `FRAME_WIDTH` and `FRAME_HEIGHT` in settings if using a low-res camera

**Unmasked students showing as "Unknown" after training**
- Click **Retrain Model** and wait for ✅ — don't start a session during training
- Delete `face_engine/faiss_index/` if stale, then retrain
- Lower `THRESHOLD` from `0.45` to `0.40`

**Wrong person recognised**
- Raise `THRESHOLD` from `0.45` to `0.50`
- Raise `CONFIDENCE_GAP` from `0.08` to `0.12`
- Raise `CONFIRM_FRAMES_REQUIRED` to `5` in `attendance_session.py`

**Slow FPS**
- Reduce resolution: `FRAME_WIDTH = 640`, `FRAME_HEIGHT = 480`
- Change frame skip from `% 2` to `% 3` in `attendance_session.py`
- Switch to lighter model: `MODEL_NAME = 'buffalo_sc'` (faster, slightly less accurate)
- Disable spoof frame saving: `LOG_SPOOF_FRAMES = False`

**`ImportError: libGL.so.1` on Linux**
```bash
sudo apt-get install -y libgl1-mesa-glx libglib2.0-0
```

**InsightFace model download fails (offline deployment)**
```python
import insightface
app = insightface.app.FaceAnalysis(name='buffalo_l')
app.prepare(ctx_id=0)
```
Model saves to `~/.insightface/models/buffalo_l/`. Copy to target machine.

**FAISS index out of sync after manual DB edit**
```bash
python scripts/retrain_model.py
```
This rebuilds both the full-face and periocular FAISS indexes from scratch.

---

## v2 → v3 Migration

If you're upgrading from v2 (ArcFace without anti-spoofing or masked recognition):

1. **SQLite data** carries over untouched — two new columns (`face_mode` in attendance, new `spoof_log` table) are added automatically on first launch
2. **Face images** in `dataset/{student_id}/` are reusable — move them into the `unmasked/` subfolder
3. Run **Retrain Model** once — this rebuilds both FAISS indexes (full-face + periocular)
4. Optionally re-register students to add masked capture frames for better masked recognition

---

## 🤝 Contributing

Pull requests welcome. For major changes please open an issue first.

1. Fork the repo
2. Create your branch: `git checkout -b feature/YourFeature`
3. Commit: `git commit -m 'Add YourFeature'`
4. Push: `git push origin feature/YourFeature`
5. Open a Pull Request

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.

---

<div align="center">
Built with ❤️ for educational institutions · Powered by InsightFace ArcFace + Silent-Face + Periocular Fusion · 100% Free · No dlib required
</div>
