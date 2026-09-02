# Intelligent-Health-Monitoring-System
**Overview**

With the aging population, the growing prevalence of chronic diseases, and increasingly stressful lifestyles, real-time health monitoring has become a crucial need. Early detection of abnormal health conditions is essential to prevent medical incidents, particularly among elderly and vulnerable individuals.

This project presents an embedded and AI-based intelligent health monitoring system designed to continuously track vital health parameters and detect anomalies in real time. The system combines low-cost sensors, embedded hardware, and machine learning techniques to provide an affordable and intelligent healthcare solution. 

**Objectives**

Continuous monitoring of vital health parameters

Early detection of abnormal physiological conditions

Real-time processing using embedded systems

Affordable and personalized health monitoring solution for elderly people

# **System Architecture**

The system is built around a Raspberry Pi 3B, connected to multiple biomedical and motion sensors. Sensor data is processed locally and analyzed using an AI-based anomaly detection model deployed on the device.
<img width="1216" height="811" alt="image" src="https://github.com/user-attachments/assets/2853a6ac-fe94-451d-8ce0-50b8c35fafbc" />
<img width="994" height="661" alt="image" src="https://github.com/user-attachments/assets/5d09a979-273e-4125-bda7-bb1e780af2eb" />

**Hardware Components**

Raspberry Pi 3B

DS18B20 – Body temperature sensor

MAX30102 – Heart rate and blood oxygen saturation (SpO₂)

MPU6050 – Motion and fall detection sensor

**Monitored Health Parameters**

Heart rate (BPM)

Body temperature (°C)

Blood oxygen level (SpO₂ %)

Movement and fall detection

# **AI Model**

The anomaly detection system is based on a hybrid Autoencoder + LSTM model.
**Model principle:**

The model is trained exclusively on normal physiological data
It learns to reconstruct normal patterns of vital signals
Anomalies are detected when reconstruction error exceeds a predefined threshold

**Dataset & Models**

This repository provides:

Trained AI models:

.h5 (training and evaluation)

.tflite (embedded deployment)

Dataset used to train the anomaly detection model

Python scripts for data preprocessing and model inference
**Software Environment & Dependencies**
The system is implemented in Python and relies on the following key libraries:

**NumPy 1.23.5**Used for numerical computations, data preprocessing, and array manipulation.

**TensorFlow 2.12.0**Used for training the Autoencoder + LSTM model and for deploying the trained model (.h5 and .tflite) for real-time anomaly detection.

# **Deployment**

Sensor data acquisition using Python
Real-time inference on Raspberry Pi
Direct use of live sensor measurements as model inputs
Local anomaly detection without cloud dependency
