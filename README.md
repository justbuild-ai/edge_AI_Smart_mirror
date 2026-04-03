# Edge AI Smart Mirror

A Python-based smart mirror interface built on Raspberry Pi 5 and Hailo-8L AI accelerator. Integrates real-time facial recognition, camera feeds, weather data, and user profile management using on-device AI inference — no cloud dependency.

---

## 💡 Key Features

- Touchscreen or mirrored display UI
- Dynamic greeting system for unidentified and recognized users
- Daily facial snapshots and visual logs
- Weather display based on profile or manual location input
- Face detection using Hailo-8L with YOLOv5s (person/face model)
- Custom user profiles with face training and preferences

---

## 📁 Project Structure

```bash
~/edge_AI_Smart_mirror
├── gui/
│   └── Main_App_Launch.py
├── models/
│   └── hailo/
│       └── yolov5s_personface_h8l.hef  (symlinked to /usr/share/hailo-models/)
├── notebooks/
│   ├── devlog.md
│   ├── overview.md
│   └── setup.ipynb
├── requirements.txt
├── README.md
├── src/
│   ├── camera/
│   │   └── camera_interface.py
│   ├── face_detection/
│   │   ├── hailo_face_detector.py
│   │   ├── test_face_detector.py
│   │   └── test_hailo.py
│   ├── ui/
│   │   ├── default.py
│   │   ├── monitoring_display.py
│   │   ├── recognition.py
│   │   ├── selection.py
│   │   └── training.py
│   ├── user_management/
│   │   ├── user_profiles.json
│   │   └── user_profiles.py
│   └── weather/
│       └── open_meteo.py
└── tests/
    ├── import_hailo_platform.py
    ├── test_basic_camera.py
    └── test_detector.py
```

---

## ⚙️ System Requirements

- **Hardware:** Raspberry Pi 5 (8GB) with Hailo-8L AI HAT
- **OS:** Debian GNU/Linux 12 (Bookworm), 64-bit aarch64
- **Python:** 3.11.2
- **Libraries:** Installed via `requirements.txt` + Hailo SDK v4.20.0

---

## 🚀 Getting Started

1. Clone the repository
2. Create and activate virtual environment:
   ```bash
   python3 -m venv ~/smart_mirror_venv
   source ~/smart_mirror_venv/bin/activate
   pip install -r requirements.txt
   ```
3. Add symlink for model if needed:
   ```bash
   ln -s /usr/share/hailo-models/yolov5s_personface_h8l.hef ~/edge_AI_Smart_mirror/models/hailo/
   ```
4. Run:
   ```bash
   python src/camera/camera_interface.py
   ```

---

## 📌 Notes

- Camera tested using `Picamera2` with color correction (`RGB888`)
- Hailo model loading validated with `import_hailo_platform.py`
- `pyhailort` functionality depends on exact version match with Hailo driver

---

## 🛠️ Built With

- [Hailo-8L AI HAT](https://hailo.ai) — edge NPU inference
- [YOLOv5s](https://github.com/ultralytics/yolov5) — person/face detection model
- Python 3.11 / Raspberry Pi 5 / Picamera2

---

*Part of the [Orbital Edge](https://github.com/justbuild-ai) personal R&D portfolio — exploring edge AI on resource-constrained hardware.*
