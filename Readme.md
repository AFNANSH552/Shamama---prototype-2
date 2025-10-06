# Real-time User Intent Detection — Audio + FaceMesh + Avatar

This project is a **real-time multimodal intent detection system** that combines  **audio processing (voice activity detection)** ,  **facial landmark analysis (lip movement via MediaPipe FaceMesh)** , and an **interactive avatar** to determine a user’s speaking state.

It detects whether the user is:

* **Done Speaking**
* **About to Speak**
* **Cutting In**

The avatar reacts live with color cues and mouth animations based on detected states.

---

## 🚀 Features

* **FaceMesh (MediaPipe)** to detect lip movement and mouth opening.
* **Web Audio API** for real-time audio RMS calculation to detect speech activity.
* **Multimodal Fusion** of lip movement + audio + silence duration to classify user state.
* **Interactive Avatar** that reacts visually (green, yellow, red, purple).
* **Real-time Logs & Metrics** for debugging and monitoring.
* **Configurable Thresholds** for audio sensitivity, lip distance, and pause duration.

---

## Project Structure

```
project/
│── index.html      # Main project file (HTML, CSS, JS all-in-one)
│── README.md       # Project documentation
```

---

## Requirements

* Modern Browser (Google Chrome recommended).
* Localhost or HTTPS environment (due to MediaPipe and getUserMedia requirements).

---

## How to Run

1. Clone or download this repository:
   ```bash
   git clone https://github.com/yourusername/real-time-intent-detection.git
   cd real-time-intent-detection
   ```
2. Open `index.html` in **Chrome** (use HTTPS or `localhost`).
3. Allow microphone and camera access when prompted.
4. Click **Start Detection** to begin.
5. Speak naturally — the avatar and signals will react live.

---

## Configurable Parameters

Inside the script, you can tweak:

* `AUDIO_RMS_THRESHOLD` → Adjust for microphone sensitivity.
* `LIP_OPEN_THRESHOLD` → Lip distance threshold to consider mouth as "open".
* `PAUSE_DONE` → Silence duration to mark a user as "done speaking".

---

## Demo UI

* **Left Panel** → Live camera feed with face mesh overlay, signals, and logs.
* **Right Panel** → Avatar canvas + configuration details.

---

## Signals Explained

* **User_Done** → Long pause, lips not moving, silence detected.
* **User_About_To_Speak** → Short pause, lips moving, or audio detected.
* **User_Cutting_In** → User starts speaking while avatar is speaking.

---

## Future Improvements

* Adaptive noise calibration for audio threshold.
* 3D avatar (WebGL/Three.js) with lip sync.
* Backend logging (Node.js / Flask) for analytics.
* Integration with virtual assistants or chatbots.

---

## License

This project is made for assessment purpose

---

## Author

Developed by Syeda Shamma Afeef

If you like this project, ⭐ it on GitHub and feel free to contribute!
