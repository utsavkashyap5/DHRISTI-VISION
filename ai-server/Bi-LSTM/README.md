# DeepFake Detection API — Setup & Run Guide

**EfficientNetB4 + Bi-LSTM + Temporal Attention | FastAPI | Python 3.10–3.13**

---

## Project structure

```
deepfake_api/
├── app.py                    ← FastAPI application (all endpoints)
├── requirements-gpu.txt      ← GPU (CUDA 11.8) dependencies
├── requirements-cpu.txt      ← CPU-only dependencies
├── README.md                 ← This file
└── checkpoints/
    └── best_model.pth        ← ⬅ Place your trained checkpoint here
```

---

## API Response — what the UI sees

Every detection endpoint returns these key fields:

```json
{
  "label":              "FAKE",
  "confidence_pct":     94.32,
  "confidence_display": "94.32%",
  "probabilities": {
    "fake_pct":  94.32,
    "real_pct":  5.68,
    "fake_raw":  0.9432,
    "real_raw":  0.0568
  },
  "threshold":         0.5,
  "threshold_pct":     50.0,
  "attention_weights": [0.067, 0.071, ...],
  "inference_time_ms": 85.3,
  "device":            "cuda"
}
```

`confidence_pct` and `confidence_display` are the primary display values.

---

## Setup in VS Code (recommended)

### Prerequisites
- Python 3.10, 3.11, 3.12, or 3.13 installed
- VS Code with the **Python** extension installed
- Your trained `best_model.pth` checkpoint

### Step 1 — Open project in VS Code
```
File → Open Folder → select the deepfake_api/ folder
```

### Step 2 — Create a virtual environment
Open the **VS Code Terminal** (`Ctrl+\``) and run:

```bash
# Windows
python -m venv .venv
.venv\Scripts\activate

# Linux / macOS
python3 -m venv .venv
source .venv/bin/activate
```

VS Code will detect `.venv` automatically and ask you to select it as
the Python interpreter. Click **Yes** — or press `Ctrl+Shift+P` →
**Python: Select Interpreter** → choose `.venv`.

---

## GPU Setup (CUDA 11.8 — your training environment)

> Use this if you have an NVIDIA GPU (RTX 2050 / 3060 / 4070 / etc.)

```bash
# Step 1 — Activate venv (if not already active)
.venv\Scripts\activate       # Windows
source .venv/bin/activate    # Linux / macOS

# Step 2 — Install PyTorch for CUDA 11.8 FIRST
pip install torch==2.2.2 torchvision==0.17.2 --index-url https://download.pytorch.org/whl/cu118

# Step 3 — Install remaining dependencies
pip install -r requirements-gpu.txt

# Step 4 — Verify GPU is detected
python -c "import torch; print('CUDA:', torch.cuda.is_available()); print('GPU:', torch.cuda.get_device_name(0) if torch.cuda.is_available() else 'N/A')"
```

Expected output:
```
CUDA: True
GPU: NVIDIA GeForce RTX 2050
```

---

## CPU Setup (no GPU required)

> Use this on any laptop / desktop / server without an NVIDIA GPU

```bash
# Step 1 — Activate venv (if not already active)
.venv\Scripts\activate       # Windows
source .venv/bin/activate    # Linux / macOS

# Step 2 — Install CPU PyTorch FIRST
pip install torch==2.2.2 torchvision==0.17.2 --index-url https://download.pytorch.org/whl/cpu

# Step 3 — Install remaining dependencies
pip install -r requirements-cpu.txt

# Step 4 — Verify
python -c "import torch; print('CUDA:', torch.cuda.is_available(), '— running on CPU')"
```

Expected output:
```
CUDA: False — running on CPU
```

> **Performance on CPU:**
> | Task | Approx. latency |
> |---|---|
> | Image detection | 300–800 ms |
> | Video (15 frames) | 2–5 s |
> | Live webcam frame | 400–700 ms |
> The app still works correctly — just slower than GPU.

---

## Place your checkpoint

```bash
# Create the folder if it doesn't exist
mkdir checkpoints

# Copy your trained model (Windows)
copy C:\Users\abida\CNN+LSTM Results\checkpoints_v3\best_model.pt checkpoints\best_model.pth

# Copy your trained model (Linux / macOS)
cp /path/to/your/best_model.pt checkpoints/best_model.pth
```

The app accepts both `.pth` and `.pt` extensions.
It tries the following checkpoint key formats automatically:
- `model_state`  ← your training notebook uses this
- `model_state_dict`
- `state_dict`
- bare state dict (no wrapper key)

---

## Run the server

```bash
# Development (with auto-reload)
uvicorn app:app --host 0.0.0.0 --port 8000 --reload

# Production
python app.py

# With a custom checkpoint path
set MODEL_PATH=C:\path\to\best_model.pth && uvicorn app:app --port 8000   # Windows
MODEL_PATH=/path/to/best_model.pth uvicorn app:app --port 8000            # Linux
```

Open the **interactive API docs** at:
```
http://localhost:8000/docs
```

---

## Test the endpoints

### Image detection (curl)
```bash
curl -X POST http://localhost:8000/api/v1/detect/image \
  -F "file=@your_face.jpg"
```

### Video detection (curl)
```bash
curl -X POST http://localhost:8000/api/v1/detect/video \
  -F "file=@your_video.mp4"
```

### Live frame (curl)
```bash
# Encode image to base64 first (Linux/macOS)
B64=$(base64 -w 0 your_face.jpg)
curl -X POST http://localhost:8000/api/v1/detect/live/frame \
  -H "Content-Type: application/json" \
  -d "{\"frame_b64\": \"$B64\", \"session_id\": \"test\"}"
```

---

## Node.js integration

### Image
```javascript
const FormData = require('form-data');
const fs       = require('fs');
const fetch    = require('node-fetch');

async function detectImage(imagePath) {
  const form = new FormData();
  form.append('file', fs.createReadStream(imagePath));
  const res = await fetch('http://localhost:8000/api/v1/detect/image', {
    method: 'POST', body: form, headers: form.getHeaders(),
  });
  const data = await res.json();
  console.log(`${data.label} — ${data.confidence_display}`);
  return data;
}
```

### Video
```javascript
async function detectVideo(videoPath) {
  const form = new FormData();
  form.append('file', fs.createReadStream(videoPath));
  form.append('n_frames', '15');
  const res = await fetch('http://localhost:8000/api/v1/detect/video', {
    method: 'POST', body: form, headers: form.getHeaders(),
  });
  return res.json();
}
```

### Live webcam (browser → Express proxy → Python API)
```javascript
// Express proxy route
app.post('/api/detect/live', async (req, res) => {
  const { frame_b64, session_id } = req.body;
  const response = await fetch('http://localhost:8000/api/v1/detect/live/frame', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ frame_b64, session_id }),
  });
  res.json(await response.json());
});
```

### Browser webcam capture
```javascript
// Capture one frame and send it
async function detectWebcamFrame(videoElement, sessionId = 'session-1') {
  const canvas = document.createElement('canvas');
  canvas.width  = videoElement.videoWidth;
  canvas.height = videoElement.videoHeight;
  canvas.getContext('2d').drawImage(videoElement, 0, 0);

  const frame_b64 = canvas.toDataURL('image/jpeg', 0.85);  // includes data:... prefix

  const res = await fetch('/api/detect/live', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ frame_b64, session_id: sessionId }),
  });

  const result = await res.json();
  console.log(`${result.label}  ${result.confidence_display}`);
  return result;
}

// Poll every 800ms for real-time detection
setInterval(() => detectWebcamFrame(document.getElementById('webcam')), 800);
```

---

## Environment variables

| Variable | Default | Description |
|---|---|---|
| `MODEL_PATH` | `checkpoints/best_model.pth` | Path to `.pth` / `.pt` checkpoint |
| `THRESHOLD` | `0.5` | Decision threshold (0–1) |
| `MAX_VIDEO_FRAMES` | `120` | Max frames read from video |
| `PORT` | `8000` | Server port |

---

## Troubleshooting

**`CUDA: False` on a GPU machine**
- Make sure you installed the `cu118` wheel, not the cpu wheel
- Run: `nvidia-smi` — if it shows your GPU, re-install PyTorch with `--index-url https://download.pytorch.org/whl/cu118`

**`RuntimeError: No recognised state_dict found`**
- Your checkpoint keys are different. Run this to inspect:
  ```python
  import torch
  ckpt = torch.load('checkpoints/best_model.pth', map_location='cpu')
  print(type(ckpt))
  if isinstance(ckpt, dict): print(list(ckpt.keys()))
  ```
  Then set `MODEL_PATH` accordingly or rename the key.

**`opencv-python-headless` install fails on Windows**
- Try: `pip install opencv-python` instead (includes GUI libs, larger download)

**Slow on CPU for live detection**
- Increase the poll interval in the browser to 1500–2000 ms
- Or export the model to ONNX (see comment in `app.py` — ONNX path can be added later)
