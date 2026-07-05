````markdown
# 🧤 ALISA – Smart Glove for Industrial Object Recognition using Deep Learning

> A real-time wearable AI system that combines force sensor data and indoor localization to recognize hand gestures, identify picked objects, and monitor industrial pick-and-place operations.

![Python](https://img.shields.io/badge/Python-3.10-blue)
![PyTorch](https://img.shields.io/badge/PyTorch-Deep%20Learning-red)
![Deep Learning](https://img.shields.io/badge/AI-Time%20Series-green)
![Sensor Fusion](https://img.shields.io/badge/Sensor-Fusion-orange)

---

# 📖 Project Overview

ALISA is an industrial AI project developed for intelligent pick-and-place assistance using a **smart sensor glove** equipped with force resistive sensors and an indoor localization system.

The system combines **wearable sensing**, **deep learning**, and **sensor fusion** to recognize hand gestures, classify picked objects, and verify whether the correct object has been retrieved from the appropriate storage location.

Unlike traditional vision-based systems, ALISA relies primarily on **time-series force sensor data**, making it suitable for environments where cameras are impractical or obstructed.

---

# ✨ Key Features

- 🧤 Smart glove with four force resistive sensors
- 📍 Indoor localization using ultrasonic positioning
- 🧠 Deep learning-based object recognition
- ✋ Gesture recognition (Idle / Picked-Up)
- 🔄 Real-time sensor fusion
- ⚡ Parallel asynchronous processing
- 📊 Multiple deep learning architectures evaluated
- 🏭 Industrial pick-and-place verification

---

# 🛠 Technologies Used

## Hardware

- Smart Force Sensor Glove
- Wristband Interface
- Ultrasonic Indoor Positioning System
- Industrial Shelf with Zone IDs
- Central Computing Unit

## Software

- Python
- PyTorch
- NumPy
- AsyncIO
- YAML
- Conda
- CSV Data Processing

---

# 🧠 System Architecture

```text
Force Sensors
      │
      ▼
 Smart Glove
      │
      ▼
 Sensor Data (40 Hz)
      │
      ├─────────────┐
      ▼             │
 Deep Learning      │
                    │
Location Data (9 Hz)
      │             │
      ▼             │
Zone Detection      │
      └─────────────┤
                    ▼
             Sensor Fusion
                    │
                    ▼
Object + Gesture Recognition
                    │
                    ▼
 Industrial Pick Verification
```

---

# 🔍 Processing Pipeline

```text
Raw Sensor Data
        │
        ▼
Data Cleaning
        │
        ▼
Sliding Window (35 Samples)
        │
        ▼
Normalization
        │
        ▼
Deep Learning Model
        │
        ▼
Object Prediction
Gesture Prediction
        │
        ▼
Sensor Fusion
        │
        ▼
GUI Output
```

---

# 📂 Dataset

The dataset consists of multichannel force sensor data collected from four smart gloves.

## Object Classes

- Idle
- Cylinder
- Foot Stand
- Mud Guard
- Tyres
- Fixtures

Each training sample consists of:

- **4 sensor channels**
- **35 time steps**
- Normalized sensor readings
- Timestamp information
- Location information

Multiple gloves were used to investigate robustness across hardware variations and sensor degradation.

---

# 🤖 Deep Learning Models

Several architectures were implemented and compared.

### CNN-LSTM

- Convolutional feature extraction
- Temporal sequence modeling with LSTM
- Stable learning curves
- Best overall real-time performance

### Inception Network

- Multi-scale temporal feature extraction
- Slightly improved classification accuracy
- Residual variant also evaluated

### Transformer

- Self-attention architecture
- Sinusoidal positional encoding
- Good performance but required larger datasets

### Spatio-Temporal Transformer

- Separate spatial and temporal attention blocks
- Explored for multivariate sensor learning
- Computationally more complex with limited gains

---

# 🔄 Sensor Fusion

A major contribution of this project is the sensor fusion framework.

The system combines:

- Force sensor predictions
- Gesture recognition
- Indoor positioning
- Shelf zone information

to determine:

- Which object was picked
- Whether it was picked from the correct location
- Confidence of the prediction

Predictions are buffered and fused with localization timestamps to improve reliability during real-time inference.

---

# 📊 Results

The project compared several deep learning architectures for object recognition and gesture classification.

### Highlights

- CNN-LSTM provided the most stable training and inference performance.
- Inception achieved competitive object classification accuracy.
- Transformer models demonstrated good generalization but required larger datasets.
- Multi-sensor configurations consistently outperformed single-sensor setups.
- Sensor fusion significantly improved confidence in industrial pick verification.

---

# 💡 Engineering Challenges

Some of the key engineering challenges addressed include:

- Processing multichannel time-series sensor data
- Real-time inference under strict latency requirements
- Synchronizing asynchronous sensor streams
- Robust object recognition despite glove wear and sensor degradation
- Sensor fusion between force sensing and indoor localization
- Deployment for industrial workflows

---

# 🚀 Future Improvements

Potential future work includes:

- Additional object categories
- Larger training datasets
- Improved Transformer architectures
- Wireless low-power edge deployment
- Online continual learning
- Integration with robotic manipulators
- Multi-user smart glove support

---

# 📁 Repository Structure

```text
.
├── datasets/
├── models/
├── training/
├── inference/
├── sensor_fusion/
├── configs/
├── gui/
├── scripts/
├── results/
├── docs/
└── README.md
```

*(Update this structure according to your repository.)*

---

# 📸 Demonstration

Include screenshots or GIFs showing:

- Smart glove hardware
- Sensor waveforms
- Training curves
- GUI output
- Real-time object recognition
- Industrial shelf setup

Visual demonstrations significantly improve the presentation of this repository.

---

# 👨‍💻 About This Project

This project demonstrates practical experience in:

- Deep Learning
- Time-Series Machine Learning
- Wearable Computing
- Sensor Fusion
- Industrial AI
- Embedded Systems
- Human Activity Recognition
- Real-Time Machine Learning

The project covers the complete development pipeline—from sensor design and data collection to model development, deployment, and real-time industrial inference.

---

# 📜 License

This repository is intended for educational and research purposes.

---

# ⭐ Acknowledgements

Developed as part of the **ALISA Project**, focusing on intelligent industrial assistance through wearable sensing and deep learning.
````
