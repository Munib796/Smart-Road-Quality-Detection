# 🛣️ Smart City Road Damage AI Co-Pilot

A Streamlit-based web application that uses AI-powered computer vision to detect and assess road damage, integrating human-in-the-loop review workflows and automated risk scoring for municipal infrastructure management.

## Overview

**Smart City Road Damage AI Co-Pilot** is a hackathon project designed to streamline road damage inspection workflows for municipal authorities and infrastructure managers. The application combines:

- **AI Detection**: CNN-based segmentation model (via Roboflow) to identify potholes, cracks, and other road damage
- **Human Review**: Interactive interface for inspectors to approve, reject, or modify AI predictions
- **Risk Scoring**: Automated prioritization based on damage severity, traffic levels, and repair history
- **PDF Reports**: Professional inspection reports for municipal use and audit trails

## ✨ Key Features

### 1. **AI-Powered Detection**
   - Upload road photos or use demo placeholder images
   - Real-time bounding box and pixel-level segmentation visualization
   - Confidence scores for each detected damage area
   - Support for multiple damage classes: potholes, cracks, alligator cracks, patches

### 2. **Human-in-the-Loop Review**
   - Inspect each AI detection with detailed metrics
   - Approve, reject, or reclassify individual detections
   - Add custom inspector notes for each detection
   - Visual risk breakdown charts per detection

### 3. **Intelligent Risk Scoring**
   - Weighted formula combining:
     - Damage **severity** (50% weight)
     - Local **traffic level** (30% weight)
     - Time since **last repair** (20% weight)
   - Location-aware metadata (traffic, repair history)
   - Color-coded risk levels: Low, Medium, High, Critical

### 4. **Interactive Dashboard**
   - Location selector with live traffic and repair metrics
   - Session inspection history tracking
   - Summary statistics (total detections, high-risk count, average confidence)
   - Folium-based road network map with color-coded location pins

### 5. **Professional PDF Reports**
   - Approved detections only included in reports
   - Annotated road image with AI detections
   - Risk breakdown and confidence scores per damage area
   - Business model/pricing summary footer

### 6. **Demo-Friendly Mode**
   - Works without Roboflow API key (uses mock detections)
   - One-click example loader for quick testing
   - Landing page with 3D Spline visualization

## 🏗️ Project Structure

```
saylani_coding_night/
├── app.py                          # Main Streamlit application
├── requirements.txt                # Python dependencies
├── README.md                       # This file
├── .streamlit/
│   └── config.toml                 # Streamlit theme configuration
│
├── data/
│   └── road_metadata.csv           # Location metadata (traffic, repair dates)
│
├── utils/
│   ├── __init__.py
│   ├── inference.py                # Detection logic (real & mock)
│   ├── roboflow_client.py          # Roboflow API client & workflow runner
│   ├── risk_score.py               # Risk scoring formula & location metadata
│   └── report_generator.py         # PDF report generation
│
├── scripts/
│   └── probe_workflow.py           # Utility to test Roboflow workflow
│
├── tests/
│   └── test_inference_smoke.py     # Smoke tests for inference pipeline
│
└── sample_images/
    └── .gitkeep
```

## 🚀 Getting Started

### Prerequisites
- Python 3.9+
- pip (Python package manager)

### Installation

1. **Clone or navigate to the project directory:**
   ```bash
   cd saylani_coding_night
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **(Optional) Set up Roboflow API for live inference:**
   ```bash
   export ROBOFLOW_API_KEY="your-api-key-here"
   export ROBOFLOW_WORKSPACE="your-workspace"
   export ROBOFLOW_WORKFLOW_ID="your-workflow-id"
   ```
   Without these, the app runs in **Demo Mode** with mock detections.

### Running the App

```bash
streamlit run app.py
```

The app will open at `http://localhost:8501` in your browser.

## 📊 How It Works

### Workflow

```
1. LANDING PAGE
   ↓
2. INSPECTION TAB
   ├─ Select road location from dropdown
   ├─ Upload road image or load example
   ├─ AI detects damage automatically
   ├─ View bounding boxes + segmentation overlay
   ├─ Review each detection (approve/reject/modify)
   ├─ Adjust damage class or add notes
   └─ Generate PDF report (approved detections only)
   ↓
3. MAP TAB
   └─ View all inspected locations on interactive map
   ↓
4. BUSINESS MODEL TAB
   └─ View pricing and commercialization strategy
```

### Risk Scoring Formula

```
Total Risk = (Severity × 0.5) + (Traffic Level × 0.3) + (Days Since Repair / 730 × 0.2)
```

**Risk Levels:**
- **Low** (0–3.0): Minor damage, low traffic
- **Medium** (3.0–5.0): Moderate damage or aging infrastructure
- **High** (5.0–7.5): Significant damage or high-traffic area
- **Critical** (7.5+): Urgent repair needed

## 💡 Features Breakdown

### Sidebar
- **Location Snapshot**: Real-time traffic level and days since last repair (metric cards)
- **System Status**: Live API or Demo Mode badge
- **Developer Settings** (collapsed): Roboflow workflow config, API key instructions
- **Reset Session**: Clear all detections and start fresh

### Inspection Tab
- **Quick Start**: One-click Load Example Road Image button
- **Detection Summary**: Total detections, high-risk count, average confidence
- **Session History**: Collapsible log of all inspections in this session
- **Review Expanders**: Per-detection cards with metrics, risk charts, and action buttons

### Map Tab
- **Folium Interactive Map**: Centered on road locations with red/blue pins
- **Location Table**: Sortable metadata (traffic level, last repair date)

### Business Model Tab
- **Pricing Tiers**: District SaaS, Per-Report, Enterprise options
- **Value Proposition**: Speed, risk prioritization, audit trail, scalability
- **Target Customers**: Municipalities, highway authorities, asset managers, insurers

## 🔧 Architecture

### Tech Stack
- **Frontend**: Streamlit (Python web framework)
- **Computer Vision**: Roboflow General Segmentation API (CNN-based)
- **Data Processing**: pandas, PIL, matplotlib, OpenCV
- **Mapping**: Folium, streamlit-folium
- **PDF Generation**: fpdf2
- **3D Visualization**: Spline (embedded iframe)

### Key Modules

| Module | Purpose |
|--------|---------|
| `app.py` | UI orchestration, session state, tabs, sidebar |
| `utils/inference.py` | Detection pipeline (real Roboflow + mock fallback) |
| `utils/roboflow_client.py` | Roboflow API client, workflow execution, result parsing |
| `utils/risk_score.py` | Risk formula, location metadata loading |
| `utils/report_generator.py` | PDF report building with FPDF |

## 🔍 Debug Mode

The app includes debug prints to help diagnose whether the app is using real API or mock fallback:

- **Mock Fallback Active**: `DEBUG: USING MOCK FALLBACK — not real API`
- **Real API Call**: `DEBUG: calling real Roboflow API now`

These prints appear in the terminal when running `streamlit run app.py`.

## 🌟 Demo Flow (No API Key Required)

1. Open the app → **Start** button on landing page
2. Sidebar shows **Demo Mode** badge
3. Click **Load Example Road Image** in Inspection tab
4. Click **Run AI Detection** → see 3 mock detections appear
5. Click **Approve** on 1–2 detections
6. Click **Generate PDF Report** → download inspection PDF

## 📝 Sample Data

**Road Locations** (`data/road_metadata.csv`):
- Main Street & 5th Ave (traffic: 8, last repair: 2024-06-15)
- Airport Road Block 3 (traffic: 9, last repair: 2023-11-20)
- Gulshan Avenue (traffic: 6, last repair: 2025-01-10)
- University Road (traffic: 7, last repair: 2024-03-05)
- Industrial Zone Link (traffic: 5, last repair: 2022-08-30)

## 🎯 Rubric Compliance (Hackathon)

✅ **Multimodal Integration**: Images + tabular data + PDF reports  
✅ **Deep Learning**: CNN segmentation model via Roboflow  
✅ **Human-in-the-Loop**: Approve/reject/modify workflow  
✅ **Explainable AI**: Confidence scores, risk breakdown, visual overlays  
✅ **Web Application**: Streamlit dashboard  
✅ **PDF Reports**: Auto-generated inspection reports  
✅ **Business Model**: Pricing tiers and commercialization strategy presented  

## 📦 Dependencies

- `streamlit>=1.32.0` — Web framework
- `pandas>=2.0.0` — Data manipulation
- `fpdf2>=2.7.0` — PDF generation
- `Pillow>=10.0.0` — Image processing
- `matplotlib>=3.8.0` — Risk breakdown charts
- `folium>=0.15.0` — Interactive maps
- `streamlit-folium>=0.18.0` — Streamlit Folium integration
- `inference-sdk>=0.9.0` — Roboflow API client

Install all at once:
```bash
pip install -r requirements.txt
```

## 🧪 Testing

Run the smoke tests to verify the inference pipeline:

```bash
python -m pytest tests/test_inference_smoke.py -v
```

**Note**: Live tests require `ROBOFLOW_API_KEY` set in your environment.

## 🎨 UI/UX Highlights

- **Dark Theme**: Modern, low-contrast color scheme with cyan accents
- **Responsive Layout**: Wide layout adapts to different screen sizes
- **Risk Badges**: Color-coded (red/yellow/green) risk level indicators
- **Metric Cards**: Professional-looking metric displays for numeric values
- **Collapsible Sections**: Advanced/developer settings hidden by default
- **3D Landing Page**: Spline 3D earth visualization for engagement

## 🚦 Status Indicators

- 🟢 **Live AI**: Roboflow API key configured and ready
- 🟡 **Demo Mode**: Running with mock detections (no API key)

## 💼 Business Model

| Tier | Price | Target | Includes |
|------|-------|--------|----------|
| **District SaaS** | $500/mo | Municipal public works | Unlimited AI inspections, dashboard, reports |
| **Per-Report** | $2/report | Occasional users | On-demand audit for specific inspections |
| **Enterprise** | Custom | Large-scale deployment | Multi-city API access, custom models, SLA |

## 🤝 Contributing

This is a hackathon submission. For improvements or bug reports, please check the inline code comments and documentation.

## 📄 License

Hackathon project — available for demonstration and educational purposes.

## 👨‍💻 Authors

Built for **Saylani Coding Night Hackathon** 2026.

---

**Questions?** Review the inline documentation in `app.py`, `utils/`, and test files for implementation details.
