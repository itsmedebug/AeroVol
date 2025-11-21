# Volume Controller

A futuristic **Volume Control** system that allows you to adjust your Windows system volume using simple hand movements. Built with **OpenCV**, **MediaPipe**, and **Python**.

---

## 🚀 Features

- **Touchless Control:** Control volume without touching the keyboard or mouse.
- **Gesture Recognition:** Uses Index and Middle fingers to detect commands.
- **Real-time Tracking:** High-performance hand tracking using MediaPipe.
- **Visual Feedback:** Live volume bar and percentage indicator on screen.
- **Smooth Scaling:** Interpolates finger distance to smooth volume levels.

---

## 🛠️ Tech Stack

- **Python 3.x**
- **OpenCV** (Computer Vision)
- **MediaPipe** (Hand Tracking)
- **PyCaw** (Windows Audio Control)
- **Numpy** (Math & Interpolation)

---

## ⚙️ Installation

Follow these steps to set up the project locally:

1.  **Clone the Repository**
    ```bash
    git clone [https://github.com/YOUR_USERNAME/REPO_NAME.git](https://github.com/YOUR_USERNAME/REPO_NAME.git)
    cd REPO_NAME
    ```

2.  **Create a Virtual Environment (Optional but Recommended)**
    ```bash
    python -m venv venv
    .\venv\Scripts\Activate
    ```

3.  **Install Dependencies**
    ```bash
    pip install -r requirements.txt
    ```

---

## ▶️ How to Run

1.  Make sure you are in the project directory.
2.  Run the main script:
    ```bash
    python main.py
    ```
3.  Press **'ESC'** to exit the program.

---

## ✌️ How to Use (Gestures)

Once the webcam starts, follow these gestures:

1.  **Activate Mode:** Show your hand with the **Index** and **Middle** fingers up (Victory sign).
2.  **Increase Volume:** Move your fingers **apart** (spread them).
3.  **Decrease Volume:** Bring your fingers **closer** (pinch them).

> **Note:** This project uses `pycaw` for audio control, which is specifically designed for **Windows OS**.



## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.
