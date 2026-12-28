
https://www.youtube.com/@CCTVGuruNG
# 🛡️ Aegis-Eye Core (`aegis-eye-core`)
### Open-Source, Offline-First Edge AI & AES-256 Encrypted CCTV Security Engine

[![License: MIT](https://shields.io)](https://opensource.org)
[![Python 3.9+](https://shields.io)](https://python.org)
[![Edge AI: MediaPipe](https://shields.io)](https://google.com)
[![Security: AES-256-GCM](https://shields.io)]()

**Aegis-Eye Core** is the open-source Edge-AI camera defense agent built under **The Aegis Protocol** (Hyper-Agile DevSecOps Lifecycle). It transforms standard USB/RTSP CCTV cameras and low-cost edge hardware (like Raspberry Pi 4/5 or Linux mini-PCs) into **autonomous, hack-resistant security nodes**.

---

## 🚨 Why Aegis-Eye Exists
Traditional CCTV systems fail in two critical ways:
1. **Cyber Vulnerability:** Open router ports (`RTSP`) and unencrypted streams allow hackers to hijack feeds in minutes.
2. **Cloud Dependency:** When local internet cables are cut or cloud servers go offline, cloud-only cameras go completely blind.

**Aegis-Eye Core solves both:**
- 🧠 **100% Local Edge AI:** Runs Google’s pre-trained `EfficientDet-Lite` vision model locally—detecting human perimeter intrusions and camera tampering with **zero internet required**.
- 🔒 **Military-Grade AES-256-GCM Encryption:** Scrambles captured threat snapshots immediately at the camera lens before saving to disk or transmitting to the cloud.
- 🚪 **Zero Open Router Ports:** Designed for outbound-only Zero-Trust tunneling (`WebRTC / mTLS`) to Google Cloud & Firebase.

---

## ⚡ Quick Start (Run in 3 Minutes)

### 1. Clone the Repository
```bash
git clone https://github.com
cd aegis-eye-core
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Download the Pre-Trained Edge Vision Model
```bash
wget -O detector.tflite https://googleapis.com
```

### 4. Generate Your Secret Encryption Key & Run
*(Never hardcode keys inside your scripts—always pass via environment variables!)*
```bash
export AEGIS_SECRET_KEY=\$(python3 -c "import os, base64; print(base64.b64encode(os.urandom(32)).decode())")
python3 aegis_edge_guard.py --source 0
```
*(Use `--source 0` for a USB webcam, or `--source rtsp://user:pass@camera_ip:554/stream` for an IP CCTV camera).*

---

## 🤝 Contributing & Open-Source Rewards
We welcome Python developers, AI scientists, hardware tinkerers, and cybersecurity students!
1. Check our **[Issues](../../issues)** tab and pick any task labeled **`good first issue`**.
2. Fork this repository, create a feature branch, and submit a **Pull Request (PR)**.
3. **Contributor Perks:**
   - Featured in our official **Contributors Hall of Fame** & YouTube demos.
   - Free scholarship access to **The 7-Step AI & CCTV Security Masterclass** for merged PRs.
   - Priority onboarding as a **Certified Engineer/Installer** on the **Aegis-Market** platform.

---

## 🎓 Learn the Full 7-Step Blueprint
Want to learn how to connect this Edge Node to **Firebase, Google Cloud Run, WebRTC, and a global Security Marketplace** using 100% free Google tools?
- 👉 **Enroll in the Masterclass on Selar:** `[https://www.selar.com/h006122u5r]`
- 📺 **Watch Live Demos on YouTube:** `https://www.youtube.com/@CCTVGuruNG]`

---

## 📜 License
The Edge Core engine is released under the **MIT License** so security researchers and builders worldwide can inspect, audit, and verify that there are zero hidden backdoors.

