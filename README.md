
# 🚨 AcciDetect – AI-Based Accident Detection & Prediction System

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-blue?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Django-4.2-green?style=for-the-badge&logo=django&logoColor=white" />
  <img src="https://img.shields.io/badge/React-19-blue?style=for-the-badge&logo=react&logoColor=white" />
  <img src="https://img.shields.io/badge/YOLOv8-Ultralytics-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/OpenCV-Computer%20Vision-red?style=for-the-badge&logo=opencv" />
</p>

## 📌 Overview

**AcciDetect** is an AI-powered road accident detection and prediction system designed to improve road safety through computer vision and deep learning.

The system uses YOLOv8 object detection to identify and track vehicles in traffic videos and real-time camera feeds. It analyzes vehicle movement and collision risks to help detect potential accidents and generate alerts.

The application combines a Django backend with a React frontend to provide an interactive accident monitoring and analysis platform.

## ✨ Key Features

- 🚗 **Vehicle Detection:** Detects vehicles using YOLOv8.
- 📹 **Video Analysis:** Upload and analyze traffic videos.
- 🔴 **Real-Time Detection:** Supports live webcam/CCTV stream processing.
- 🎯 **Vehicle Tracking:** Tracks vehicles and their movement across frames.
- ⚡ **Collision Risk Analysis:** Estimates potential collision probability using vehicle movement information.
- 🚨 **Accident Alerts:** Generates alerts when accident risk exceeds the configured threshold.
- 📊 **Analytics Dashboard:** Displays accident analysis and vehicle-related information.
- 📁 **Output Generation:** Provides annotated video and analysis results.

## 🛠️ Tech Stack

### AI / Machine Learning
- Python
- YOLOv8
- Deep Learning
- Computer Vision
- OpenCV
- PyTorch

### Backend
- Django
- Django REST Framework
- Django Channels
- WebSockets

### Frontend
- React.js
- JavaScript
- HTML
- CSS
- Recharts

### Tools
- Git
- GitHub
- VS Code
- Jupyter Notebook

## 🏗️ System Architecture

```text
       Traffic Video / Live Camera
                  |
                  v
          Django Backend
                  |
                  v
          YOLOv8 Detection
                  |
                  v
          Vehicle Detection
                  |
                  v
           Vehicle Tracking
                  |
                  v
       Collision Risk Analysis
                  |
                  v
          Accident Detection
                  |
                  v
          Accident Alerts
                  |
                  v
          React Dashboard
```

## 📂 Project Structure

```text
AcciDetect/
│
├── backend/
│   ├── accident_detection/
│   ├── detection/
│   ├── manage.py
│   └── requirements.txt
│
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
└── README.md
```

## 🚀 Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/divya05-m/Accidetect.git
cd Accidetect
```

### 2. Backend Setup

```bash
cd backend

python -m venv venv
```

Activate the virtual environment:

**Windows:**
```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### 3. Download YOLOv8 Weights

```python
from ultralytics import YOLO

model = YOLO("yolov8n.pt")
```

### 4. Run Database Migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

### 5. Start Backend Server

```bash
python manage.py runserver
```

Backend runs at:

`http://127.0.0.1:8000/`

### 6. Frontend Setup

Open another terminal:

```bash
cd frontend
npm install
npm start
```

Frontend runs at:

`http://localhost:3000/`

## 🎯 Project Objectives

- Improve road safety through AI-based accident detection.
- Identify and track vehicles in traffic footage.
- Analyze vehicle movement to identify potential collision risks.
- Support real-time accident monitoring.
- Provide an interactive dashboard for accident analysis.

## 🔮 Future Enhancements

- Integration with emergency response services.
- Improved accident prediction accuracy.
- GPS-based accident location tracking.
- Cloud-based video processing.
- Advanced vehicle tracking and analytics.

## 👩‍💻 Author

**Divya Mahajan**

- GitHub: [@divya05-m](https://github.com/divya05-m)

## 📄 License

This project is developed for educational and research purposes.

---

<p align="center">
  Made with ❤️ using Python, YOLOv8, Django and React.
</p>

