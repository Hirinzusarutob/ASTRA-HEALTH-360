# ASTRA HEALTH 360

<p align="center">
  <strong>AI-Assisted Astronaut Health Monitoring & Mission Support</strong><br/>
  An educational space-medicine and mission-operations prototype built with Flask, Python, machine learning and NASA-related research datasets.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?logo=python" alt="Python"/>
  <img src="https://img.shields.io/badge/Flask-Web%20Framework-black?logo=flask" alt="Flask"/>
  <img src="https://img.shields.io/badge/Machine%20Learning-Isolation%20Forest-orange" alt="Machine Learning"/>
  <img src="https://img.shields.io/badge/Database-SQLite-lightgrey?logo=sqlite" alt="SQLite"/>
  <img src="https://img.shields.io/badge/Status-Prototype-informational" alt="Prototype"/>
</p>

## Live Demo

**[Open ASTRA HEALTH 360](https://astra-health-360.onrender.com)** — explore the deployed application.

---

## Overview

**ASTRA HEALTH 360** is a unified astronaut health-monitoring and mission-support dashboard designed to explore how health data, crew wellness information, anomaly-detection techniques and mission context can be brought together in a spaceflight environment.

The application provides a central interface for reviewing crew records, recording health measurements, monitoring alerts, exploring wellness and fitness information, managing supplies, viewing research datasets and interacting with an AI-assisted mission-support assistant.

The project is an **educational prototype**. It is not a certified medical device, does not provide clinical diagnoses, and is not connected to NASA operational systems or a real spacecraft.

## Key capabilities

- **Mission dashboard:** Orbital Command interface with an overview of crew, health records, alerts, datasets and mission-system status.
- **Crew management:** Add, review and update crew profiles and mission status.
- **Health monitoring:** Store and review heart rate, oxygen saturation (SpO₂) and body-temperature readings.
- **Anomaly detection:** Experimental Isolation Forest analysis flags readings that differ from a synthetic demonstration baseline.
- **ASTRA AI assistant:** Context-aware question answering through the OpenRouter API, using a bounded snapshot of saved prototype data.
- **Emergency alerts:** Create, review, acknowledge/update and delete mission alerts.
- **Wellness and fitness:** Record crew wellness check-ins and fitness-session information.
- **Medication and inventory:** Track medication and general supply quantities and minimum-stock levels.
- **Environment monitoring:** Store and review cabin environment measurements.
- **Research datasets:** Browse summaries and sample records from the included cardiovascular, immune and metabolic CSV datasets.
- **ISS tracking:** Retrieve the International Space Station's current position from a public tracking API when that service is reachable.
- **Mission communications demo:** Explore simulated spacecraft-to-control and control-to-spacecraft message exchanges.
- **Sensor-network demo:** Generate clearly labelled simulated health readings and simulated sensor status.

## Technology stack

| Area | Technologies |
|---|---|
| Backend | Python, Flask |
| Frontend | HTML5, CSS3, JavaScript |
| Data storage | SQLite |
| Data analysis | Pandas, NumPy |
| Machine learning | Scikit-learn, Isolation Forest |
| AI assistant | OpenRouter Chat Completions API |
| External tracking | Where the ISS at? public API |
| Deployment support | Gunicorn |

## Application modules

| Module | Purpose |
|---|---|
| Orbital Command | Mission overview and dashboard |
| Crew | Crew profile and mission-status management |
| Health | Health measurement records |
| Emergency | Alert creation and management |
| ASTRA AI | AI-assisted health and mission-support Q&A |
| Wellness | Crew mood check-ins |
| Fitness | Fitness-session records |
| Medication | Medication stock management |
| Environment | Cabin environment records |
| Inventory | General supply management |
| Communications | Simulated mission message exchange |
| Records | Saved health and mission records |
| Analytics & Reports | Dataset summaries, charts and reporting views |
| Care | Additional crew-care interface |

## Repository structure

```text
ASTRA-HEALTH-360/
├── app.py
├── config.py
├── requirements.txt
├── check_datasets.py
├── data/
│   ├── cardiovascular.csv
│   ├── immune_alamar.csv
│   ├── immune_eve.csv
│   └── metabolic.csv
├── services/
│   ├── ai_service.py
│   ├── alert_service.py
│   ├── dataset_service.py
│   ├── health_service.py
│   ├── iot_service.py
│   ├── mission_copilot.py
│   ├── mission_intelligence.py
│   ├── satellite_service.py
│   ├── simulation_service.py
│   └── space_tracking_service.py
├── static/
│   ├── css/
│   └── js/
└── templates/
    ├── base.html
    ├── dashboard.html
    ├── crew.html
    ├── health.html
    ├── emergency.html
    ├── assistant.html
    ├── wellness.html
    ├── fitness.html
    ├── medication.html
    ├── environment.html
    ├── inventory.html
    ├── communications.html
    ├── records.html
    ├── analytics.html
    ├── reports.html
    └── care.html
```

## Getting started

### 1. Clone the repository

```bash
git clone https://github.com/Hirinzusarutob/ASTRA-HEALTH-360.git
cd ASTRA-HEALTH-360
```

### 2. Create and activate a virtual environment

**Windows PowerShell**
```powershell
python -m venv .venv
.\\.venv\\Scripts\\Activate.ps1
```

**macOS / Linux**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file in the project root. For local development, the application can use its configured defaults for the database and local settings.

To enable the hosted AI assistant, provide an OpenRouter API key in the environment:

```env
OPENROUTER_API_KEY=your_openrouter_api_key
OPENROUTER_MODEL=openrouter/free
```

Keep API keys private. Do not commit your `.env` file or paste credentials into source code.

The configuration also supports `SECRET_KEY`, `FLASK_DEBUG`, `OLLAMA_URL` and `OLLAMA_MODEL`. The current AI service implementation uses OpenRouter; the Ollama settings in the configuration are not evidence of an active Ollama integration.

### 5. Run the application

```bash
python app.py
```

Open the local address shown by Flask in your browser (typically):

```text
http://127.0.0.1:5000
```

The application initializes its SQLite tables when the Flask module is loaded. The database is created under the project's `database/` directory.

### 6. Optional: run with Gunicorn

For a compatible deployment environment:

```bash
gunicorn app:app
```

## Data, AI and simulation notes

ASTRA intentionally distinguishes saved prototype records, generated demonstration values and external public data:

- **Saved records:** Crew, health, alerts, wellness, fitness, inventory, medication and environment information are stored in the local SQLite database.
- **Machine-learning baseline:** The Isolation Forest service trains on generated synthetic sample measurements. Its output is an experimental anomaly flag, not a medically validated threshold or diagnosis.
- **Simulated sensors:** The IoT service explicitly reports that physical hardware is not connected. Sensor readings and device statuses generated by this module are simulated.
- **Simulated communications:** The satellite communication service simulates latency, signal strength, delivery and acknowledgements. It does not transmit over a real satellite or radio link.
- **ISS position:** The tracking service requests public ISS position data. This is public spacecraft tracking, not a connection to a private mission vehicle.
- **AI assistant:** ASTRA AI requires `OPENROUTER_API_KEY` and sends the user's question, selected conversation history and a limited database snapshot to the configured OpenRouter model.

## Important safety notice

ASTRA HEALTH 360 is intended for learning, demonstration and research exploration only.

- It is **not** a medical device and must not be used to diagnose, treat or make clinical decisions.
- The anomaly-detection baseline is synthetic and is not a clinical reference range.
- Simulated readings must not be represented as measurements from real astronauts or connected sensors.
- The communication simulator must not be represented as a live satellite connection.
- The project is not affiliated with, endorsed by, or integrated into NASA operational systems.
- Any concerning health information requires review by qualified medical personnel and the applicable mission procedures.

## Roadmap

Potential areas for continued development include:

- Integration with validated wearable or biomedical sensor hardware.
- Secure authentication, authorization and role-based access.
- Stronger data validation, audit logging and privacy controls.
- Model evaluation using appropriately governed and validated datasets.
- Improved explainability and review workflows for anomaly flags.
- Automated testing, API documentation and deployment hardening.
- More complete mission telemetry and communications integrations, subject to suitable real-world interfaces.

These are future development directions, not claims of currently implemented functionality.

## Contributing

Contributions and suggestions are welcome.

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/your-feature`.
3. Make focused changes and test them locally.
4. Commit your work with a clear message.
5. Open a pull request describing the change and any testing performed.

## License

No license file is currently included in this repository. Unless a license is added, the project remains subject to the default copyright rules; please contact the repository owner before reusing or redistributing it.

---

<p align="center">
  <strong>ASTRA HEALTH 360</strong><br/>
  Exploring intelligent health support for the next frontier.
</p>
