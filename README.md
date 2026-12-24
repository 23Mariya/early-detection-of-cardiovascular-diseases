# ❤️ Early Detection of Cardiovascular Disease
 
**A wearable health monitoring and AI-based prediction system**
 
Final Year Major Project (Phase II), Department of Artificial Intelligence & Machine Learning,
PES Institute of Technology & Management, Shivamogga
 
![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-Keras-FF6F00?logo=tensorflow&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-Mobile-61DAFB?logo=react&logoColor=black)
![Firebase](https://img.shields.io/badge/Firebase-Realtime_DB-FFCA28?logo=firebase&logoColor=black)
 
---
 
## 📌 Overview
 
Cardiovascular diseases are the leading cause of death worldwide, and occasional check-ups can miss early warning signs. This project explores continuous, low-cost heart monitoring by combining a custom wearable, machine learning and a mobile app.
 
The wearable records **heart rate, SpO₂ and ECG** signals and sends them to the cloud. The backend analyses the data, flags possible risk, and uses an LLM to turn the results into easy-to-read health insights shown in the app.
 
> ⚠️ **Disclaimer:** This is an academic prototype, not a certified medical device. Its output must not be used for diagnosis or treatment. Please consult a doctor for medical concerns.
 
## 🎯 Objectives
 
1. Build a compact, IoT-enabled wearable for cardiac sensing.
2. Screen vital signs and user health details to flag cardiovascular risk.
3. Present live readings, ECG interpretation and lifestyle guidance in a mobile app.
 
## ✨ Key Features
 
- **Live vitals:** heart rate, SpO₂ and ECG from the wearable
- **Arrhythmia classification:** CNN + LSTM model trained on the MIT-BIH Arrhythmia dataset
- **Risk prediction:** Logistic Regression on clinical details (age, BP, cholesterol, glucose, smoking and more)
- **AI insights:** Gemini-generated health summaries and lifestyle suggestions
- **Reports:** daily and weekly health summaries
- **Secure accounts:** JWT authentication and OTP-based password reset
 
## 🏗️ System Architecture
 
```mermaid
flowchart LR
    A[MAX30102 PPG] --> C[ESP32-C3]
    B[MAX30003 ECG] --> C
    C --> D[(Firebase Realtime DB)]
    D --> E[FastAPI Backend]
    F[React Native App] -->|User health details| E
    E <--> G[(MongoDB)]
    E --> H[ML Models]
    E --> I[Gemini API]
    E -->|Vitals, risk and insights| F
```
 
**How it works**
 
1. The sensors capture signals and the ESP32-C3 uploads them to Firebase.
2. The user enters health details in the mobile app.
3. FastAPI syncs the sensor data into MongoDB and runs the models.
4. The LLM summarises the results into plain-language advice.
5. The app displays vitals, ECG reports and recommendations.
 
## 🔧 Hardware
 
| Component | Purpose |
|---|---|
| ESP32-C3 | Microcontroller with Wi-Fi for processing and upload |
| MAX30102 | PPG sensor for heart rate and SpO₂ |
| MAX30003 | ECG signal acquisition |
| OLED display | On-device readings and waveform |
| LiPo battery | Portable power |
| 3D-printed case | Wearable enclosure |
 
| PCB Design | Wearable Device |
|:---:|:---:|
| ![PCB design](images/pcb-design.png) | ![Wearable device](images/wearable-device.png) |
 
📄 [Detailed hardware documentation](https://docs.google.com/document/d/1jCtjUZlMCq8EOS6rEezqeu3t8Kw1eHbKTaZjXdLoMpY/edit?usp=sharing)
 
## 🧠 Machine Learning
 
### ECG arrhythmia model
A CNN + LSTM network. The CNN layers learn the shape of each heartbeat, and the LSTM layers learn how the signal changes over time. It is trained on the MIT-BIH Arrhythmia dataset.
 
### Cardiovascular risk model
A Logistic Regression classifier trained on the Framingham dataset. Missing values are filled using KNN imputation, and balanced class weights handle class imbalance.
 
| Accuracy | Precision | Recall | F1 Score | ROC AUC |
|:---:|:---:|:---:|:---:|:---:|
| 67.3% | 25.8% | 61.2% | 36.3% | 0.70 |
 
**Why Logistic Regression?** Missing a high-risk person matters more than raw accuracy, so we compared recall for the high-risk class:
 
| Model | Accuracy | Recall (high risk) |
|---|:---:|:---:|
| Stacking Ensemble | 85% | 0.06 |
| Random Forest | 75% | 0.31 |
| **Logistic Regression** | 67% | **0.61** |
 
The low precision means many false alarms, which is a key area for improvement.
 
## 🛠️ Tech Stack
 
| Layer | Technologies |
|---|---|
| Hardware | ESP32-C3, MAX30102, MAX30003 |
| Machine Learning | Python, TensorFlow/Keras, scikit-learn |
| Backend | FastAPI, MongoDB |
| Cloud | Firebase Realtime Database |
| Mobile | React Native |
| Services | Gemini API, Resend (email OTP) |
 
## 📂 Backend Structure
 
```text
backend/
├── app/
│   ├── core/
│   ├── models/
│   ├── routes/
│   └── main.py
├── models/            # trained model, scaler values and labels
├── finalsmodel.py
├── hardware_test.py
└── requirements.txt
```
 
## 🚀 Getting Started
 
### Prerequisites
- Python 3.10+
- MongoDB
- Firebase project with a service account key
- LLM API key and Resend API key
- The wearable device, for live data
 
### Installation
 
```bash
git clone https://github.com/23Mariya/early-detection-of-cardiovascular-diseases.git
cd early-detection-of-cardiovascular-diseases
 
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```
 
### Configuration
 
Create a `.env` file in the project root. Never commit it to GitHub.
 
```env
# Database
MONGO_URL=mongodb://localhost:27017
MONGO_DB_NAME=theapp
 
# Authentication
JWT_SECRET=change-me
JWT_ALGO=HS256
SERVICE_SYNC_TOKEN=change-me
 
# Firebase
FIREBASE_CRED_PATH=/path/to/service-account.json
FIREBASE_DB_URL=https://your-project.firebaseio.com
 
# External services
OPENAI_API_KEY=your-llm-key
RESEND_API=your-resend-key
 
# Model files (downloaded on first run if missing)
MODEL_URL=https://example.com/model_final.h5
SCALER_MEAN_URL=https://example.com/scaler_mean.npy
SCALER_SCALE_URL=https://example.com/scaler_scale.npy
LABELS_URL=https://example.com/labels.json
GITHUB_TOKEN=optional
SAMPLE_RATE=360
```
 
### Run the server
 
```bash
uvicorn app.main:app --reload
```
 
Open `http://127.0.0.1:8000/docs` for the interactive API documentation.
 
## 🔌 API Endpoints
 
| Method | Endpoint | Description |
|---|---|---|
| POST | `/user/register` | Create an account |
| POST | `/user/login` | Log in and receive a token |
| GET | `/user/me` | View profile |
| PATCH | `/user/update` | Update account and health details |
| DELETE | `/user/delete` | Delete account |
| POST | `/user/forgot-password/send-otp` | Send a reset OTP |
| POST | `/user/forgot-password/verify` | Verify OTP and reset password |
| GET | `/user/stayin-alive` | Keep-alive check |
| POST | `/med/sync/hr/{user_id}` | Sync heart-rate data |
| POST | `/med/sync/ecg/{user_id}` | Sync ECG and run prediction |
| POST | `/med/daily-summary` | Generate a daily summary |
| GET | `/med/weekly-summary` | Get the weekly summary |
| POST | `/llm/weekly-llm-report` | Generate a weekly AI report |
| GET | `/llm/weekly-report` | Get the latest AI report |
 
User and report routes need a JWT bearer token. Sync routes use `SERVICE_SYNC_TOKEN`.
 
## 🔮 Future Enhancements
 
- Run predictions on the wearable itself (edge AI)
- Alert doctors or caregivers about abnormal readings
- Improve precision and validate readings against clinical devices
- Make the device smaller and more power efficient
 
## 👥 Team
 
| Name | USN |
|---|---|
| Anvith D B | 4PM22AI005 |
| Mariya Kounain | 4PM22AI023 |
| Nidhi V | 4PM22AI028 |
| Sufiyan Ahmed SA | 4PM22AI049 |
 
**Guide:** Dr. Likewin Thomas, Head of Department, AIML
**Project Coordinator:** Mrs. Poornima B P, Assistant Professor, AIML
 