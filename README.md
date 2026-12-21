<div align="center">

# 🛡️ NetGuard

### Real-Time Network Traffic Monitoring & ML-Powered Threat Detection

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-scikit--learn-F7931E?logo=scikit-learn&logoColor=white)
![API](https://img.shields.io/badge/API-FastAPI%20%2F%20Flask-009688?logo=fastapi&logoColor=white)
![Status](https://img.shields.io/badge/Status-Active%20Development-brightgreen)
![License](https://img.shields.io/badge/License-MIT-blue)
![Version](https://img.shields.io/badge/Version-1.0-informational)

**Capture. Analyze. Detect. Visualize.**

[Features](#-features) • [Architecture](#-architecture) • [Tech Stack](#-tech-stack) • [Installation](#-installation) • [Usage](#-usage) • [API](#-api-reference) • [Roadmap](#-roadmap) • [Contributing](#-contributing)

</div>

---

> **📝 Note to maintainer:** Items marked with `<!-- TODO -->` or written as *(update me)* are assumptions based on the repository layout. Replace them with your actual details before publishing.

## 📖 Table of Contents

1. [Overview](#-overview)
2. [Features](#-features)
3. [Architecture](#-architecture)
4. [Tech Stack](#-tech-stack)
5. [Project Structure](#-project-structure)
6. [Prerequisites](#-prerequisites)
7. [Installation](#-installation)
8. [Usage](#-usage)
9. [Machine Learning Pipeline](#-machine-learning-pipeline)
10. [API Reference](#-api-reference)
11. [Dashboard](#-dashboard)
12. [Configuration](#-configuration)
13. [Testing](#-testing)
14. [Roadmap](#-roadmap)
15. [Contributing](#-contributing)
16. [Security & Ethical Use](#-security--ethical-use)
17. [License](#-license)
18. [Author](#-author)

---

## 🔍 Overview

**NetGuard** is a modular network security monitoring system that captures live network traffic, extracts flow-level features, and uses machine learning to classify traffic as **normal** or **malicious**. Results are exposed through a REST API and visualized on an interactive dashboard, giving security analysts and students a clear, real-time view of what is happening on the network.

### Why NetGuard?

| Problem | NetGuard's Approach |
|---|---|
| Manual packet inspection is slow and error-prone | Automated capture and feature extraction |
| Signature-based tools miss novel attacks | ML models learn patterns of anomalous behavior |
| Raw logs are hard to interpret | Interactive dashboard with live visualizations |
| Tight coupling makes tools hard to extend | Modular design: capture, ML, API, and UI are independent |

---

## ✨ Features

- 📡 **Live Packet Capture**: sniff traffic from a chosen network interface or replay `.pcap` files
- 🧮 **Feature Extraction**: convert raw packets into flow-level features (duration, packet counts, byte rates, protocol flags, etc.)
- 🤖 **ML-Based Detection**: trained classifier flags suspicious or malicious flows
- 🔌 **REST API**: programmatic access to predictions, alerts, and statistics
- 📊 **Interactive Dashboard**: real-time charts, alert feed, and traffic summaries
- 🧩 **Modular Architecture**: each component can be run, tested, and replaced independently
- 📐 **Architecture Diagrams**: design documentation included in `/diagrams`

---

## 🏗️ Architecture

```
┌──────────────┐     ┌────────────────────┐     ┌──────────────────┐
│   Network    │────▶│   capture/         │────▶│   ml/            │
│   Interface  │     │   Packet sniffing  │     │   Feature eng.   │
│   / .pcap    │     │   & flow building  │     │   Model inference│
└──────────────┘     └────────────────────┘     └────────┬─────────┘
                                                         │
                                                         ▼
                     ┌────────────────────┐     ┌──────────────────┐
                     │   dashboard/       │◀────│   api/           │
                     │   Visualization    │     │   REST endpoints │
                     └────────────────────┘     └──────────────────┘
```

**Data flow**

1. **Capture** layer listens on an interface and groups packets into flows.
2. **ML** layer preprocesses flow features and runs them through the trained model.
3. **API** layer serves predictions, alerts, and metrics over HTTP.
4. **Dashboard** consumes the API and renders live visualizations.

> Detailed UML / architecture / sequence diagrams are available in the [`diagrams/`](./diagrams) directory.

---

## 🧰 Tech Stack

> *(Update me to match `requirements.txt`.)*

| Layer | Technologies |
|---|---|
| **Language** | Python 3.9+ |
| **Packet Capture** | Scapy / PyShark / libpcap *(choose yours)* |
| **Data Processing** | Pandas, NumPy |
| **Machine Learning** | scikit-learn, Joblib *(add TensorFlow / PyTorch / XGBoost if used)* |
| **Backend API** | FastAPI + Uvicorn *(or Flask)* |
| **Dashboard** | Streamlit / Plotly / Dash *(choose yours)* |
| **Visualization** | Matplotlib, Seaborn, Plotly |
| **Diagrams** | draw.io / Mermaid / PlantUML *(choose yours)* |
| **Dependency Mgmt** | pip, `requirements.txt`, virtualenv |
| **Version Control** | Git & GitHub |

---

## 📂 Project Structure

```
NetGuard_V1/
├── api/                # REST API: routes, schemas, model serving
├── capture/            # Packet sniffing and flow/feature extraction
├── dashboard/          # Frontend dashboard for visualization
├── diagrams/           # Architecture, UML and flow diagrams
├── ml/                 # Training scripts, models, preprocessing, evaluation
├── .gitignore
├── requirements.txt    # Python dependencies
└── README.md
```

| Directory | Responsibility |
|---|---|
| `api/` | Exposes detection results and system stats via HTTP endpoints |
| `capture/` | Captures live traffic or reads pcap files and builds feature vectors |
| `dashboard/` | Displays live traffic stats, alerts, and model output |
| `diagrams/` | Visual documentation of system design |
| `ml/` | Dataset handling, model training, evaluation, and saved model artifacts |

---

## ✅ Prerequisites

- **Python** 3.9 or newer
- **pip** and **virtualenv** (or conda)
- **Admin / root privileges** for live packet capture
- **Npcap** (Windows) or **libpcap** (Linux / macOS) installed
- Git

---

## ⚙️ Installation

```bash
# 1. Clone the repository
git clone https://github.com/adityasinghrajput0/NetGuard_V1.git
cd NetGuard_V1

# 2. Create and activate a virtual environment
python -m venv venv

# Linux / macOS
source venv/bin/activate
# Windows
venv\Scripts\activate

# 3. Install dependencies
pip install --upgrade pip
pip install -r requirements.txt
```

**Linux packet capture dependencies**

```bash
sudo apt update && sudo apt install -y libpcap-dev
```

---

## 🚀 Usage

> *(Update the commands below to match your actual entry points.)*

### 1. Train the model *(optional if a trained model is included)*

```bash
cd ml
python train.py
```

### 2. Start the capture module

```bash
# Requires elevated privileges
sudo python capture/capture.py --interface eth0
```

### 3. Start the API server

```bash
uvicorn api.main:app --reload --host 0.0.0.0 --port 8000
```

Interactive docs: `http://localhost:8000/docs`

### 4. Launch the dashboard

```bash
streamlit run dashboard/app.py
```

Open `http://localhost:8501` in your browser.

---

## 🤖 Machine Learning Pipeline

```
Raw Packets → Flow Aggregation → Feature Extraction → Scaling/Encoding
          → Model Inference → Label (Normal / Attack) + Confidence Score
```

| Stage | Description |
|---|---|
| **Data** | Labeled network-flow dataset *(e.g., CIC-IDS2017, NSL-KDD, UNSW-NB15: specify yours)* |
| **Preprocessing** | Cleaning, normalization, encoding, handling class imbalance |
| **Model** | *(e.g., Random Forest / XGBoost / Neural Network)* |
| **Evaluation** | Accuracy, Precision, Recall, F1-score, Confusion Matrix, ROC-AUC |
| **Artifacts** | Serialized model and scaler stored in `ml/` |

### Model Performance *(replace with your results)*

| Metric | Score |
|---|---|
| Accuracy | `xx.xx%` |
| Precision | `xx.xx%` |
| Recall | `xx.xx%` |
| F1-Score | `xx.xx%` |

---

## 🔌 API Reference

> *(Adjust to your actual routes.)*

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/health` | Service health check |
| `POST` | `/predict` | Classify a single flow from feature input |
| `GET` | `/alerts` | Retrieve recent detected threats |
| `GET` | `/stats` | Aggregated traffic statistics |

**Example request**

```bash
curl -X POST http://localhost:8000/predict \
  -H "Content-Type: application/json" \
  -d '{"duration": 2.4, "src_bytes": 1024, "dst_bytes": 512, "protocol": "tcp"}'
```

**Example response**

```json
{
  "prediction": "malicious",
  "confidence": 0.94,
  "timestamp": "2026-12-21T10:30:00Z"
}
```

---

## 📊 Dashboard

The dashboard provides:

- Live traffic volume over time
- Protocol distribution
- Normal vs. malicious flow ratio
- Real-time alert feed
- Top source / destination IPs

<!-- TODO: Add screenshots -->
<!-- ![Dashboard Screenshot](./diagrams/dashboard.png) -->

---

## 🔧 Configuration

Create a `.env` file in the project root *(add it to `.gitignore`)*:

```env
NETWORK_INTERFACE=eth0
API_HOST=0.0.0.0
API_PORT=8000
MODEL_PATH=ml/model.pkl
LOG_LEVEL=INFO
```

---

## 🧪 Testing

```bash
pip install pytest
pytest tests/ -v
```

---

## 🗺️ Roadmap

- [x] Packet capture module
- [x] ML-based traffic classification
- [x] REST API
- [x] Dashboard
- [ ] Multi-class attack classification (DoS, Port Scan, Brute Force, etc.)
- [ ] Deep learning models (LSTM / Autoencoder)
- [ ] Docker & Docker Compose support
- [ ] Email / Slack alert notifications
- [ ] Persistent storage (PostgreSQL / InfluxDB)
- [ ] CI/CD with GitHub Actions
- [ ] Authentication & role-based access for the API

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Commit your changes: `git commit -m "Add amazing feature"`
4. Push to the branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

Please follow PEP 8 and include tests where applicable.

---

## ⚠️ Security & Ethical Use

NetGuard is intended for **educational and authorized security monitoring only**. Only capture traffic on networks you own or have explicit written permission to monitor. The author is not responsible for misuse of this software.

---

## 📄 License

Distributed under the **MIT License**. See [`LICENSE`](./LICENSE) for details.
*(Add a LICENSE file to the repo if you choose this.)*

---

## 👤 Author

**Aditya Raj**

- GitHub: [@adityasinghrajput0](https://github.com/adityasinghrajput0)

<div align="center">

⭐ If you find this project useful, please consider giving it a star!

</div>
