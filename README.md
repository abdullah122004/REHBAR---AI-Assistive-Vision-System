# 👁️ REHBAR (رہبر) - AI Assistive Vision System

> **"Digital Vision for the Visually Impaired"**

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![OpenCV](https://img.shields.io/badge/opencv-%23white.svg?style=for-the-badge&logo=opencv&logoColor=white)
![SQLite](https://img.shields.io/badge/sqlite-%2307405e.svg?style=for-the-badge&logo=sqlite&logoColor=white)

Rehbar is a real-time, AI-powered computer vision application designed specifically to assist blind and visually impaired individuals in navigating their environments. Acting as a digital guide, the system uses a camera to detect objects in the user's path and provides instant auditory feedback, significantly enhancing independence and spatial awareness.

---

## ✨ Key Features

*   **Real-Time Object Detection:** Powered by the lightweight and highly efficient **YOLO** (You Only Look Once) architecture, capable of identifying 80+ everyday objects with high accuracy.
*   **Intelligent Audio Feedback:** Converts visual data into spoken alerts using offline Text-to-Speech (TTS). 
*   **Smart Repetition Cooldown:** Implements a 5-second "smart delay" to prevent audio spam when the user is standing in front of a stationary object.
*   **Database Logging:** Automatically records every detection event (Object ID, Name, Accuracy Score, and Timestamp) into a secure local SQLite database for safety auditing and history tracking.
*   **Evidence Snapshot:** A one-click tool to capture and save high-resolution images of the current camera feed.
*   **Accessible Dashboard:** Features a high-contrast, modern dark-themed GUI built with CustomTkinter, allowing guardians or supervisors to easily monitor and configure the system.
*   **Custom Object Mapping:** Includes built-in logic to translate or rename default AI object classes into custom vocabulary for better user context.

---

## 🛠️ Technology Stack

*   **Language:** Python 3.10+
*   **Computer Vision:** OpenCV (`cv2`), Ultralytics YOLO
*   **Graphical Interface:** CustomTkinter (`ctk`), Pillow (`PIL`)
*   **Database:** SQLite3
*   **Audio Engine:** Pyttsx3 (Offline TTS)

---

## 🚀 Getting Started

### Prerequisites
*   A laptop or desktop running Windows, macOS, or Linux.
*   Python 3.10 or higher installed (Ensure "Add Python to PATH" is checked during installation).
*   A built-in webcam or an external USB camera.
