# Ampere³: HD-sEMG Prosthetic Control

## 🚀 Project Overview
Ampere³ is an advanced project focused on developing a **high-density surface electromyography (HD-sEMG) device** to control a robotic hand and arm. The system captures intricate muscle signals from the forearm, processes them in real-time, and translates these signals into precise movements for a prosthetic hand.

---

## 👤 Team
* Anthony Gamarra
* Arthur Wang
* Aaron Singh

---

## ✨ Features
* **64-Channel HD-sEMG:** High-resolution muscle signal acquisition.
* **Wireless Communication:** The sEMG device acts as a **Wi-Fi TCP access point** for a stable connection to the processing unit.
* **Intelligent Gesture Recognition:** Initially uses a **Linear Discriminant Analysis (LDA) model** to classify specific hand gestures. There is a plan to upgrade to a more advanced **Convolutional Neural Network (CNN) model** if time permits.
* **Robotic Hand Control:** Commands a **6-degrees-of-freedom (6DOF) robotic hand** with individual finger and wrist control.
* **Modular Design:** Potential for future expansion to include a **4-degrees-of-freedom (4DOF) robotic arm**.

---

## 🛠️ Technology Stack
### Hardware
* **HD-sEMG Device (64-channel):** Custom-built for data acquisition.
* **Processing Unit:** Raspberry Pi or STM32MP157F-DK2 board.
* **Robotic Hand:** 6DOF (6 servos).
* **Robotic Arm (Potential):** 4DOF.

### Software
* **Communication Protocol:** Wi-Fi TCP.
* **Machine Learning Model:** Linear Discriminant Analysis (LDA) and potentially a Convolutional Neural Network (CNN) for classification.

---

## 🧠 How It Works
1.  **Signal Capture:** The 64-channel HD-sEMG device is placed on the user's forearm, capturing electrical signals from muscle contractions.
2.  **Wireless Transmission:** The data is sent wirelessly over Wi-Fi TCP to the Raspberry Pi/STM32 board.
3.  **Signal Processing:** The processing unit uses the pre-trained machine learning model (initially LDA, potentially CNN) to interpret the muscle signal patterns and classify them into a specific gesture (e.g., a closed fist, an open hand).
4.  **Robotic Control:** Based on the classified gesture, commands are sent to the servos, directing the robotic hand to perform the corresponding movement.
