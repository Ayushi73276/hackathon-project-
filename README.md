# 🏥 GramSwasthya — Offline-First Rural Primary Healthcare Suite

> **NHM Odisha • Primary Health Screening & Triage System**  
> Built by **Team Code Blooded** for the **KIIT Hackathon** (Track 1: Healthy & Empowered Villages)

---

## 🎯 Problem Statement
In remote rural and tribal blocks of Odisha (such as Koraput, Mayurbhanj, Kalahandi, and Malkangiri), weak mobile internet connectivity and a lack of early screening tools delay the detection of **severe maternal anemia** and **dermal fungal infections**. Frontline ASHA workers need a reliable, lighting-independent screening tool that works even in zero-connectivity zones.

---

## 💡 Our Solution
**GramSwasthya** is a dual-interface, browser-based web suite that connects:
1. **📱 ASHA Field App (ATM-Style Guided Kiosk):** A 4-step workflow designed for low-literacy accessibility in **English, ଓଡ଼ିଆ (Odia), and हिंदी (Hindi)**.
2. **🏥 Block PHC Doctor Dashboard:** A real-time triage queue allowing Medical Officers to monitor risk tiers and dispatch **108 Ambulance** referrals immediately.

### ✨ Key Features
* **🗣️ Multilingual & Voice-Guided Intake:** Supports English, Odia, and Hindi with **Web Speech API** (both Text-to-Speech guidance and Voice Symptom Dictation).
* **🎨 ₹2 Color Strip White-Balance Calibration:** Uses an on-screen calibration strip reference on the HTML5 Canvas to normalize lighting (RGB → CIE Lab & HSV color spaces) before analyzing the **Conjunctiva, Nail Bed, or Skin Lesion ROI**.
* **🧠 On-Device Edge AI (`OpticalNet-FP32`):** Runs a lightweight **TensorFlow.js** sequential neural network entirely in the browser with zero internet required to estimate Hemoglobin (Hb), Pallor Index, and assign **Red / Yellow / Green** triage tiers.
* **📩 140-Char 2G SMS Emergency Fallback:** When offline and a **Red-Tier** emergency is detected, the app compresses patient details, Hb estimate, and GPS coordinates into a 140-character GSM SMS packet (`GSW|RED|...`).
* **💾 Persistent Offline Storage:** Uses `localStorage` and `IndexedDB` so zero patient records are lost in no-signal zones.
* **💳 Sustainable Micro-Billing:** Includes 5 free lifetime trial scans per device, followed by an optional **₹2/scan** pass via **Direct UPI QR** (with NPCI UTR validation) or **Razorpay Checkout**.

---

## 🛠️ Tech Stack
* **Frontend:** HTML5, Tailwind CSS, Vanilla JavaScript (ES6+)
* **Edge AI / ML:** TensorFlow.js (`v4.20.0`)
* **Browser APIs:** WebRTC Camera API, HTML5 Canvas API, Web Speech API (TTS/STT), Geolocation API
* **Storage:** IndexedDB & LocalStorage
* **Payments:** QRCode.js (Direct UPI) & Razorpay Checkout SDK

---

## 🚀 How to Run Locally / Deploy
1. Clone this repository or download `index.html`.
2. Open `index.html` in Chrome/Edge (note: **Live Camera & GPS** require `https://` or `localhost`).
3. **Live Demo:** `[Yahan apna GitHub Pages live link daalein]`

---

## 👥 Team Code Blooded
* **Ayushi Kumari** *(Team Leader)* — `25156019@kiit.ac.in`
* **Aditya Kumar**
* **Ritika Chaira**
* **Devraj Srivastava**

---

> *Disclaimer: GramSwasthya is a frontline screening & triage prototype built for hackathon demonstration. Clinical confirmation at a Block PHC is required for medical diagnosis.*
