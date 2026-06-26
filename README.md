# Aegis Marine: Geospatial Vessel Analytics & Activity Monitoring

A full-stack software platform designed to track, correlate, and analyze maritime vessel activity in protected ocean sectors. The system fuses Synthetic Aperture Radar (SAR) imagery, transponder signals, and spatial geometry to flag undocumented activity and compile explainable analytical reports.

---

## 🎥 Demo
Website Link: aegis-marine.vercel.app

## 🛠️ System Overview

Aegis Marine processes large-scale satellite and sensor telemetry to assist in maritime observation:
1. **Satellite Processing**: Ingests Sentinel-1 radar data to extract vessel shape signatures.
2. **Telemetry Correlation**: Matches radar detections against Automated Identification System (AIS) sensor feeds to identify vessels with inactive transponders.
3. **Behavioral Classification**: Runs geographic calculations (using the Haversine formula and collinearity checks) to group ship coordinates, identifying rendezvous behaviors or fleet formations.
4. **LLM Synthesis**: Automatically transforms raw telemetry logs and spatial coordinates into clean, structured threat summaries and logs.

---

## ⚙️ Core Technical Pillars

* **Data Fusion Engine**: Combines Sentinel-1 radar files with historical/real-time AIS data feeds.
* **Spatial Geography Checks**: Uses WKT boundary polygons of Marine Protected Areas (MPAs) to evaluate zoning compliance.
* **Vessel Signature Verification**: Employs a PyTorch Convolutional Neural Network (CNN) to validate candidate chips from processed radar imagery.
* **Explainable Analytics**: Converts numerical risk factors (AIS status, spatial legality, and CNN confidence scores) into transparent threat scores.
* **Interactive Visualization**: Provides a clean Next.js dashboard featuring chart metrics and interactive maps.

---

## 📋 System Requirements

Ensure you have the following installed:
* **Python 3.12+**
* **Node.js 18+ & npm**
* **Git**

---

## 🚀 Setup & Launch Instructions

### Option 1: Automated Launch (Recommended)
We provide setup scripts to automate virtual environment configuration, dependency installation, and server startup.

* **On Windows (PowerShell)**:
  ```powershell
  .\setup.ps1
  ```
* **On macOS / Linux (Bash)**:
  ```bash
  chmod +x setup.sh
  ./setup.sh
  ```

---

### Option 2: Manual Setup

#### Step 1: Backend Setup
```bash
# Setup virtual environment
python -m venv venv
source venv/bin/activate  # Windows: .\venv\Scripts\Activate.ps1

# Install requirements & start
pip install -r requirements_backend.txt
python run_aegis_marine.py
```
*API will run on `http://localhost:5000`.*

#### Step 2: Frontend Setup
```bash
cd aegis-marine-frontend
npm install
npm run dev
```
*Dashboard will be available at `http://localhost:3000`.*

---

## 🏗️ Technical Architecture Flow

```
   [Sentinel-1 SAR Data] ──┐
                           ├─► [Data Fusion Engine] ─► [PyTorch CNN] ─► [Behavioral Analytics]
   [AIS Transponder Feeds] ─┘                                                  │
                                                                               ▼
   [Next.js Map Dashboard] ◄────────────────── [Flask API] ◄──────── [Pydantic LLM Reports]
```

---

## 🌐 Note on Hosting & Deployment
The React/Next.js dashboard (`aegis-marine-frontend`) is optimized for static hosting on platforms like **Vercel** to demonstrate UI flows, pre-analyzed maps, and statistics. 

Because loading large radar files (250MB+) and running CNN models locally is highly resource-intensive, the backend processing pipeline is designed for containerized deployment (e.g., Docker) or local server environments.
