# 🏗️ BuildCost Pro

> **AI-powered construction BOM extraction, live material price scraping, and cost comparison platform using IFC parsing, Selenium, and Gemini AI.**

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-Web%20App-000000?logo=flask&logoColor=white)
![IfcOpenShell](https://img.shields.io/badge/IfcOpenShell-BIM%20%2F%20IFC-2E7D32)
![Gemini](https://img.shields.io/badge/Google%20Gemini-AI%20Assistant-4285F4?logo=google&logoColor=white)

---

## 📋 Project Description

**BuildCost Pro** streamlines construction cost estimation by extracting material quantities directly from **BIM / IFC** building models, scraping live market prices across supplier listings, comparing alternatives, and providing an AI-powered assistant for cost breakdowns and recommendations.

## 💡 Innovation

- **Automated BIM-to-Budget Pipeline:** Bridges 3D IFC architectural models (`ifcopenshell`) directly to structured material inventories in SQLite.
- **Live Market Price Aggregation:** Uses headless **Selenium + BeautifulSoup** to pull real-time pricing instead of relying on stale static spreadsheets.
- **Contextual AI Construction Advisor:** Integrates **Google Gemini** via `/chat` to answer material substitution and cost-optimization queries.

## ✨ Key Features

- **IFC Upload & Material Analysis** (`/MaterialAnalysis`) — Upload `.ifc` files and inspect parsed structural materials and quantities.
- **Live Price Fetching** (`/fetch-prices` & `/fetch-prices-api`) — Trigger automated supplier price scraping and view structured JSON/HTML outputs.
- **Material Cost Comparison** (`/comparision`) — Compare material options side by side to identify cost-effective alternatives.
- **AI Chat Assistant** (`/chat`) — Interactive construction cost and material guidance powered by Gemini.
- **Persistent Material Catalog** (`materials.db`) — Local SQLite storage for extracted specs and price data.

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Python, Flask, Flask-CORS, SQLite |
| **BIM Parsing** | IfcOpenShell (`.ifc`) |
| **Scraping** | Selenium, webdriver-manager, BeautifulSoup4, Requests |
| **AI / LLM** | Google Generative AI (`google-generativeai`) |
| **Frontend** | HTML5, CSS3, Jinja2 Templates |

## 🚀 Getting Started

```bash
# 1. Set your Gemini API key (never hardcode keys in source)
set GEMINI_API_KEY=your_key_here

# 2. Install dependencies
pip install flask flask-cors requests ifcopenshell google-generativeai beautifulsoup4 selenium webdriver-manager

# 3. Run the server
python server.py
```

## 📁 Project Structure

```text
BuildCost Pro/
├── server.py             # Main Flask server & routes
├── materials.db          # SQLite material catalog
├── templates/            # Jinja2 HTML views
├── test/                 # Prototype / chat test app
└── uploads/              # Uploaded IFC files (gitignored)
```

> **Note:** Large demo videos (`*.mp4`), zip archives (`*.zip`), and uploaded files are excluded from Git tracking. Configure `GEMINI_API_KEY` via environment variable before running.
