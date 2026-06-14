# 🛡️ DHRISTI VISION — AI Powered Deepfake Detection System

DHRISTI VISION is a full-stack AI-powered platform designed to detect manipulated media across Images, Videos, and Realtime Camera Streams.

The platform combines modern web technologies with Deep Learning models to provide fast and interactive deepfake detection.

---

# ✨ Features

✅ User Authentication

✅ Protected Routes

✅ Image Deepfake Detection

✅ Video Deepfake Detection

✅ Realtime Live Detection

✅ AI Model Integration

✅ Responsive Frontend

✅ Modular Backend Architecture

---

# 🏗️ System Architecture

Frontend (React)

↓

Express Backend

↓

FastAPI AI Servers

↓

Deepfake Detection Models

↓

Prediction Response

---

# 🧠 Detection Flow

## 🖼️ Image Detection

User Upload

↓

React Frontend

↓

Express Backend

↓

Validation

↓

FastAPI AI Server

↓

EfficientNet Model

↓

Prediction

↓

Frontend Result

---

## 🎥 Video Detection

User Upload

↓

React Frontend

↓

Express Backend

↓

File Processing

↓

FastAPI AI Server

↓

Bi-LSTM Model

↓

Prediction

↓

Frontend Result

---

## 🔴 Live Detection (Low Latency)

Realtime Camera Feed

↓

React Frontend

↓

FastAPI AI Server

↓

Realtime Processing

↓

Prediction

↓

Live Result Overlay

Unlike image and video processing, live detection bypasses Express to reduce latency and improve response speed.

---

# 🔐 Authentication Flow

User

↓

Register / Login

↓

Express Server

↓

JWT Generation

↓

Protected Routes

↓

Authenticated Session

---

# 📂 Project Structure

DHRISTI-VISION/

frontend/

backend/

ai-server/

efficientnet-api/

Bi-LSTM/

screenshots/

README.md

.env.example

---

# ⚙️ Tech Stack

## Frontend

* React 19
* Vite
* Tailwind CSS v4
* Framer Motion
* React Router DOM

---

## Backend

* Node.js
* Express.js
* JWT Authentication
* Multer
* Axios

---

## AI Layer

* FastAPI
* PyTorch
* EfficientNet-B4
* Bi-LSTM

---

# 🚀 Installation

Clone repository:

```bash
git clone <repo-url>
```

Move into project:

```bash
cd DHRISTI-VISION
```

---

## Frontend

```bash
cd frontend
npm install
npm run dev
```

---

## Backend

```bash
cd backend
npm install
npm run dev
```

---

## AI Server

```bash
cd ai-server
```

Install requirements:

```bash
pip install -r requirements.txt
```

Run services individually.

---

# 🔌 API Responsibilities

## Express Server

Handles:

* Authentication
* Authorization
* Protected Routes
* Upload Management
* Validation
* Communication with AI Services

---

## FastAPI Server

Handles:

* AI Inference
* Model Execution
* Prediction Generation
* Realtime Detection

---

# 📸 Screenshots

## Home

![Home](screenshots/home.png)

---

## Detection Methods

![Method](screenshots/method.png)

---

## Image Detection

![Image](screenshots/image.png)

---

## Live Detection

![Live](screenshots/live.png)

---

## Video Detection

![Video](screenshots/video.png)

---

## Video Output

![Video Output](screenshots/video1.png)

---

# 🔒 Security

* JWT Authentication
* Protected Routes
* Environment Variables
* Upload Validation
* CORS Protection

---

# 🌍 Future Improvements

* Cloud Deployment
* GPU Inference
* Batch Detection
* Detection History
* Explainable AI
* Analytics Dashboard

---

# 👨‍💻 Author

Utsav Kashyap

DHRISTI VISION — Deepfake Detection System
