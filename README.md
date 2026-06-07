# Smart ID Verification & Forgery Detection System

AI-powered identity document verification system combining ArcFace face matching, CRAFT + CRNN OCR, and multi-factor forgery detection. Provides end-to-end verification with a FastAPI backend and React SaaS frontend.

## Features

- **Face Verification** — ArcFace (insightface) with RetinaFace detection for face matching between ID photo and selfie
- **OCR Text Recognition** — CRAFT text detection + CRNN (CTC loss) for accurate text extraction from documents
- **Forgery Detection** — Multi-factor ensemble combining ELA (Error Level Analysis), SIFT copy-move detection, and edge/noise inconsistency analysis
- **Explainable Results** — Spatial heatmaps and attention maps visualizing forgery indicators
- **Full-Stack SaaS** — React frontend with dark/light theme, drag-and-drop upload, JWT authentication, role-based access (admin/user)
- **HTML Report** — Self-contained downloadable verification report with all results and visualizations

## Architecture

```
User Uploads ID + Selfie
        │
        ▼
   FastAPI Backend
        │
        ├── Face Match ──── RetinaFace Detection → ArcFace Embedding → Cosine Similarity
        │
        ├── OCR Pipeline ── CRAFT Text Detection → CRNN Recognition → Field Extraction
        │
        ├── Forgery ──────── ELA + SIFT Copy-Move + Edge/Noise Analysis
        │
        └── Explainability ─ Multi-factor Heatmap + Attention Map
                │
                ▼
         React Frontend
    (Dashboard, Report, Download)
```

## Tech Stack

### Backend
- FastAPI
- PyTorch
- OpenCV
- SQLite (dev) / MySQL (production)

### Frontend
- React + TypeScript
- Vite
- Tailwind CSS
- Framer Motion

### AI/ML
- InsightFace ArcFace (face verification)
- CRAFT (text detection)
- CRNN + CTC Loss (text recognition)
- ResNet-50 (forgery classification)
- SIFT + ELA (forgery heuristics)

## Project Structure

```
smartidverification/
├── backend/
│   ├── app/
│   │   ├── auth/           # JWT auth, login, register
│   │   ├── db/             # Database connection & models
│   │   ├── utils/          # Logging, encryption, file ops
│   │   ├── verification/   # Core AI pipeline
│   │   │   ├── face_match.py        # ArcFace verification
│   │   │   ├── craft_detector.py    # CRAFT text detection
│   │   │   ├── text_detector.py     # Text detection orchestrator
│   │   │   ├── text_recognizer.py   # CRNN text recognition
│   │   │   ├── ocr_extract.py       # OCR pipeline & field extraction
│   │   │   ├── forgery_detection.py # Forgery analysis
│   │   │   ├── explainability.py    # Heatmaps & attention maps
│   │   │   └── routes.py            # Verification API endpoints
│   │   └── config.py
│   ├── .env.example
│   ├── main.py
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── pages/          # Landing, Login, Register, Dashboard, Verify, History, Admin
│   │   ├── features/       # Auth & verification state management
│   │   ├── shared/ui/      # Reusable UI components
│   │   └── lib/            # API client, theme, utilities
│   └── package.json
├── models/                  # Pretrained model weights (download separately)
└── README.md
```

## Installation

### Clone Repository

```bash
git clone https://github.com/sathvikagudise/smartidverification.git
cd smartidverification
```

### Backend Setup

```bash
cd backend
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### Download Model Weights

Download the following pretrained models and place them in the `models/` directory:

| Model | Source | File |
|-------|--------|------|
| CRAFT text detection | [CRAFT-pytorch](https://github.com/clovaai/CRAFT-pytorch) | `craft_mlt_25k.pth` |
| CRNN text recognition | [meijieru/crnn.pytorch](https://github.com/meijieru/crnn.pytorch) | `crnn.pth` |

### Run Backend

```bash
cp .env.example .env  # Configure environment variables
python main.py
# Server starts at http://127.0.0.1:8080
```

### Frontend Setup

```bash
cd frontend
npm install
npm run dev
# App starts at http://localhost:3000
```

### Default Test Users

| Username | Role |
|----------|------|
| admin | Administrator |
| demo | Regular user |

Default password is set via the `TEST_USER_PASSWORD` environment variable.

## Results

The verification pipeline produces a composite score (0–1) weighing face match (45%), forgery trust (35%), and OCR confidence (20%). Verification succeeds when score ≥ 0.6 and forgery score < 0.6.

Each verification generates:
- Face similarity score with liveness indicators
- Extracted text fields (name, DOB, ID number, etc.)
- Forgery probability with detailed rationale
- Spatial heatmap (ELA + SIFT copy-move + edge/noise)
- Downloadable HTML report

## Screenshots

*Screenshots to be added.*

## Future Improvements

- Fine-tune CRNN on printed document text for higher OCR accuracy
- Fine-tune forgery classifier on synthetic forged documents for meaningful Grad-CAM
- Docker deployment with docker-compose
- PRNU sensor noise analysis for high-end forgery detection
- Liveness / anti-spoofing for selfie verification
- Kubernetes deployment for production scale

---

Author: Gudise Sathvika  
LinkedIn: [linkedin.com/in/sathvikayadav](https://linkedin.com/in/sathvikayadav)  
GitHub: [github.com/sathvikagudise](https://github.com/sathvikagudise)  
Email: sathvikayadav3@gmail.com
