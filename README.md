# 🎧 SmartSound AI
### 🔊 Intelligent Audio-Based Transport Safety Monitoring System

<p align="center">
  ![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python)
  ![Flask](https://img.shields.io/badge/Flask-Backend-black?logo=flask)
  ![ML](https://img.shields.io/badge/Machine%20Learning-SVM-green)
  ![MFCC](https://img.shields.io/badge/Audio%20Processing-MFCC-purple)
</p>

<p align="center">
  **Turning everyday sounds into intelligent insights! 🚀**
</p>

---

## 🌟 About SmartSound AI

SmartSound AI is a machine learning-based web application that analyzes audio recordings and classifies them into different sound categories using MFCC feature extraction and a Support Vector Machine (SVM) model.

## 🎯 Sound Categories

| Sound | Description |
|---|---|
| 🚸 Children Playing | Children playing sound proxy |
| 🚨 Emergency Alarm | Emergency alarm sounds |
| 🚗 Engine Idling | Engine idling sound proxy |
| 📢 Vehicle Horn | Vehicle horn sounds |

## ✨ Key Features

- 🎵 Upload audio recordings.
- ▶️ Preview audio before analysis.
- 🤖 AI-powered sound classification.
- 📊 View predicted category and confidence score.
- 📁 Maintain prediction history.
- 📈 Access previous analysis results.

## ⚙️ How It Works

```text
Audio Upload
     ↓
Audio Preprocessing
     ↓
MFCC Feature Extraction
     ↓
80 Numerical Features
     ↓
Feature Scaling
     ↓
SVM Classification
     ↓
Prediction + Confidence Score
```

## 🧠 Technologies Used

| Component | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Python, Flask |
| Audio Processing | Librosa, SoundFile |
| Feature Extraction | MFCC |
| ML Algorithm | Support Vector Machine |
| Data Processing | NumPy, Pandas |
| Model Management | Scikit-learn, Joblib |
| Database | SQLite |

## 🔬 Machine Learning Approach

**MFCC – Feature Extraction**
- Extracts 40 MFCC coefficients.
- Calculates mean and standard deviation.
- Produces 80 numerical features for each audio recording.

**SVM – Audio Classification**
- Uses the extracted audio features.
- Learns patterns from training data.
- Predicts the corresponding sound category.

## 🚀 Run the Project Locally

**1. Clone the repository**

```bash
git clone https://github.com/sinchana-source/SmartSoundAI.git
```

**2. Navigate to the project folder**

```bash
cd SmartSoundAI
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Run the application**

```bash
python app.py
```

**5. Open in your browser**

```text
http://127.0.0.1:5000
```

## 📂 Project Structure

```text
SmartSoundAI/
│
├── app.py
├── requirements.txt
├── audio_svm_new.pkl
├── audio_scaler_new.pkl
├── audio_encoder_new.pkl
│
├── train_new_model.py
├── extract_mfcc.py
├── test_new_model.py
│
├── templates/
│   └── index.html
│
└── static/
    ├── script.js
    └── style.css
```

## 👥 Our Team

| Team Member | Technical Contribution |
|---|---|
| Uday KR | Frontend Development |
| Pallavi MV | Frontend Development |
| Sinchana A | Backend Development |
| Shreyas NS | Backend Development |

## 🔮 Future Enhancements

- Real-time audio monitoring.
- Support for additional sound categories.
- Improved classification performance.
- Mobile application integration.
- Real-world transport safety deployment.

## 🎯 Project Objective

To develop an intelligent audio classification system that recognizes different sound categories and provides useful insights through a user-friendly web application.

---

<p align="center">
  ⭐ If you find this project interesting, consider starring this repository!
</p>

<p align="center">
  **SmartSound AI — Listen. Analyze. Identify. 🚀**
</p>

<p align="center">
  <a href="https://github.com/sinchana-source/SmartSoundAI">View Project on GitHub</a>
</p>
