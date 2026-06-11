# zoneIn
An autonomous, real-time visual telemetry engine for BGMI Esports that uses computer vision (OpenCV) to parse live video streams and leverages IronLabs AI intelligent routing to calculate dynamic points matrices live.
# 🎮 ZoneIn (AIC Delhi x IronLabs AI Hackathon 2026)

ZoneIn is an autonomous visual telemetry dashboard engineered to bridge the gap in live esports analytics. By scrapping and cropping official BGMI tournament broadcasts frame-by-frame, it calculates and adjusts live placement matrices, kill tallies, and conditional rankings mid-match—completely eliminating manual data-entry delays.

## 🚀 Key Architectural Pillars

* **Computer Vision Slicing Engine (Local Python Worker):** Isolates broadcast layout spatial coordinates (`1080p`) using OpenCV to parse raw live stream kill-log feeds via fast local Optical Character Recognition (OCR).
* **Intelligent LLM Router Integration (IronLabs AI):** Bypasses costly, high-latency singular model endpoints. Simple structured data extractions are processed via low-latency sub-cent models, while complex match prediction contexts dynamically scale up to frontier reasoning arrays.
* **Reactive Frontend Canvas (Next.js 14 & Tailwind CSS):** A multi-panel interface mirroring industry standard esports grids, updating team row layouts dynamically via stable asynchronous WebSockets.

## 🛠️ Tech Stack & Dependencies

- **Frontend:** Next.js 14, TailwindCSS, Lucide Icons, WebSockets Client
- **Backend:** Python 3.11, FastAPI, OpenCV (`opencv-python`), EasyOCR
- **AI Infrastructure Layer:** IronLabs Gateway SDK API (Using `iron-route-balanced` & `iron-route-fast`)

## ⚡ Quick Start Implementation

1. **Clone the environment:**
```bash
   git clone [https://github.com/YOUR_USERNAME/zoneIn.git](https://github.com/YOUR_USERNAME/zoneIn.git)
   cd zoneIn
