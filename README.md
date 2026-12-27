<div align="center">

<img src="assets/banner.svg" alt="AegisGate IDS: Explainable AI Reverse Proxy and SOC Operations Console" width="100%">

<br>

**An AI-powered inline API Gateway Intrusion Detection System (IDS) with TreeSHAP explainability, behavioral profiling, and a Trilingual Security Copilot.**

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.109%2B-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-19.3-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-RF_%2B_IsoForest-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![SHAP](https://img.shields.io/badge/SHAP-TreeExplainer-7C3AED?style=for-the-badge)
![Telegram](https://img.shields.io/badge/Telegram-Bot_SOC-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)

[**🚀 Quick Start**](#-quick-start) &nbsp;•&nbsp; [**✨ Features**](#-features) &nbsp;•&nbsp; [**⚙️ Modes & Scoring**](#-operational-modes--risk-fusion) &nbsp;•&nbsp; [**🧩 Architecture**](#-architecture) &nbsp;•&nbsp; [**🧪 Testing & CLI**](#-testing--cli)

</div>

---

## 💡 Overview

API gateways sit directly in front of business logic and databases, making them prime targets for SQL injection, XSS, command injection, path traversal, credential stuffing, and obfuscated payloads (recursive URL encoding, hex literals, Base64, and Unicode normalization bypasses).

**AegisGate IDS** operates as an inline FastAPI reverse proxy on port `8000` (`app.py`). Every request passes through allowlist/quarantine checks, decoy honeypots, bot filtering, sliding-window rate limiting, obfuscation unwrapping, 23-feature extraction, a hybrid **Random Forest + Isolation Forest** classifier with **TreeSHAP** feature attribution, and stateful IP behavioral profiling before forwarding clean traffic through a response Data Leak Prevention (DLP) filter.

> [!TIP]
> You can explore every detection layer directly in the UI via the **Playground** and **Attack Simulator** views, or test via CLI using `python aegis.py simulate sqli`.

---

## 🧭 Inline Request Inspection Flow

```mermaid
flowchart LR
    A(["🌐 HTTP Request<br/>Port 8000"]) --> B(["🛡️ Allowlist, Bans<br/>& Honeypot Traps"])
    B --> C(["⏱️ Bot Filter &<br/>Sliding Rate Limit"])
    C --> D(["🔓 Multi-Layer Decode<br/>+ 23 Features"])
    D --> E(["🧠 RF + IsoForest<br/>+ TreeSHAP XAI"])
    E --> F(["⚖️ Risk Fusion<br/>ML + Beh + Rules"])
    F -->|"Score >= 0.70"| G(["🚫 HTTP 403 / 429<br/>+ Auto-Ban + Alert"])
    F -->|"Clean / Warn"| H(["🔄 Upstream Proxy<br/>+ DLP Leak Filter"])
    classDef blue fill:#2563eb,stroke:#93c5fd,color:#fff
    classDef amber fill:#d97706,stroke:#fcd34d,color:#fff
    classDef violet fill:#7c3aed,stroke:#c4b5fd,color:#fff
    classDef red fill:#dc2626,stroke:#fca5a5,color:#fff
    classDef teal fill:#0f766e,stroke:#5eead4,color:#fff
    class A,B blue
    class C,D amber
    class E,F violet
    class G red
    class H teal
```

---

## ✨ Features

<table>
<tr>
<td width="50%" valign="top">

#### 🔓 23-Feature Extraction & Normalization
`features.py` recursively unwraps URL, Hex, Base64, and Unicode obfuscation, then extracts 23 numeric features including Shannon entropy, special character density, encoded indicators, SQL/XSS/traversal tokens, and client behavioral counters.

</td>
<td width="50%" valign="top">

#### 🧠 Hybrid ML + TreeSHAP XAI
`detector.py` combines a supervised `RandomForestClassifier` (`models/model.pkl`) with an unsupervised `IsolationForest` (`models/iso_model.pkl`) and explains individual block verdicts via `shap.TreeExplainer`.

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🪤 Honeypots, Rate Limiter & DLP
`honeypot.py` sets decoy traps (`/.env`, `/admin`, `/wp-login.php`, `/.git/config`), `rate_limiter.py` enforces sliding-window caps (`50 req / 60s`), `bot_detector.py` catches scanners, and `leak_filter.py` masks sensitive data in upstream responses.

</td>
<td width="50%" valign="top">

#### 🤖 6-Step Trilingual Security Copilot
`copilot/router.py` evaluates: **Step 0** safety & prompt-injection shield → **Step 1** 2,000 general intents → **Step 2** 1,000 project Q&A intents → **Step 3** live SQLite telemetry tools → **Step 4** Gemini fallback (`gemini-2.0-flash`) → **Step 5** offline fallback across English, Tamil (`தமிழ்`), and Tanglish.

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 📱 Telegram SOC Control Center
`services/telegram_service.py` dispatches live incident alerts and handles RBAC-protected commands (`/start`, `/help`, `/status`, `/score`, `/whois`, `/ban`, `/unban`, `/bans`, `/allow`, `/simulate`) with inline confirmation keyboards.

</td>
<td width="50%" valign="top">

#### 📊 SOC Console, CLI & PDF Reports
React 19 + TypeScript + Tailwind UI (`frontend/`) with WebSocket `/ws/live` stream, 360° Threat Radar, Incident Kill-Chain, Audit Ledger, plus `aegis.py` CLI and ReportLab PDF guides (`reports/`).

</td>
</tr>
</table>

---

## ⚙️ Operational Modes & Risk Fusion

AegisGate dynamically blends three risk signals:

$$S_{\text{final}} = 0.45 \cdot R_{\text{ML}} + 0.35 \cdot R_{\text{Behavioral}} + 0.20 \cdot R_{\text{Rules}}$$

| Mode | Threshold Action | Purpose |
| :---: | --- | --- |
| **`learning`** | Allow all traffic while building baselines | Initial onboarding and traffic profiling |
| **`monitor`** | Warn & log alerts (`S >= 0.40`) without blocking | Shadow auditing and tuning |
| **`protect`** | Warn at `S >= 0.40`, Block (`HTTP 403`) at `S >= 0.70` | Active production reverse-proxy defense |

---

## 🚀 Quick Start

### 1️⃣ Prerequisites
- **Python 3.10 / 3.11+**
- **Node.js 18+ & npm** (optional — `SETUP_AND_RUN.bat` compiles `frontend/dist/` if Node.js is installed, or `app.py` falls back to `templates/index.html`)

### 2️⃣ Launch

**🪟 Windows, one click:** double-click **`START_IDS.bat`** (or **`SETUP_AND_RUN.bat`**). It initializes `.env` from `.env.example`, verifies/installs Python dependencies via `tools/check_and_install_deps.py`, builds the React frontend if available, starts `python app.py`, and opens `http://localhost:8000/dashboard`.

<details>
<summary><b>🐧 🍎 Manual & Docker setup</b></summary>

<br>

**Manual setup:**
```bash
git clone https://github.com/mxcro-exe/IDS.git
cd IDS
pip install -r requirements.txt

# Optional: build React 19 SOC console bundle into frontend/dist/
npm --prefix frontend install
npm --prefix frontend run build

# Start Gateway & Dashboard (:8000)
python app.py
```

**Docker Compose:**
```bash
docker-compose up -d --build
```

</details>

---

## 🧩 Architecture

```mermaid
flowchart LR
    UI["🖥️ React 19 Console /<br/>Fallback Templates :8000"] <-->|"REST + WebSocket /ws/live"| GW["⚡ FastAPI Gateway<br/>app.py & advanced_api.py"]
    GW <--> PIPE["🧠 Detector + Features<br/>Behavioral + Rate Limiter"]
    GW <--> SVC["⚙️ Services Layer<br/>Incidents, Bans, Rules, Audit"]
    GW <--> COP["💬 Trilingual Copilot<br/>Offline Intents + Gemini"]
    SVC --> DB["💾 SQLite<br/>data/gateway_ids.db"]
    SVC --> TG["📱 Telegram SOC Bot<br/>& PDF Reports"]
    GW -->|"DLP Filtered"| DEMO["🎯 Upstream Target<br/>TARGET_API_URL /demo"]
    classDef ui fill:#2563eb,stroke:#93c5fd,color:#fff
    classDef core fill:#7c3aed,stroke:#c4b5fd,color:#fff
    classDef svc fill:#d97706,stroke:#fcd34d,color:#fff
    classDef ext fill:#0f766e,stroke:#5eead4,color:#fff
    class UI,GW ui
    class PIPE,COP core
    class SVC svc
    class DB,TG,DEMO ext
```

<details>
<summary><b>📁 Project Structure</b></summary>

<br>

```text
IDS/
├── app.py                     # FastAPI reverse proxy, WebSocket /ws/live, and inspection pipeline
├── aegis.py                   # Security CLI (status, score, ban, unban, mode, simulate, retrain, export)
├── advanced_api.py            # /api REST router (health, explainer, incidents, attackers, rules, audit)
├── demo_api.py                # Built-in /demo upstream API target
├── config.py                  # Env-backed thresholds, weights, honeypot paths, notification config
├── features.py                # Multi-layer obfuscation normalizer & 23 security feature extractors
├── detector.py                # Random Forest + Isolation Forest + TreeSHAP explainer
├── behavioral.py              # Stateful client frequency, dispersion & 4xx error profiling
├── rate_limiter.py            # Thread-safe sliding-window IP rate limiter
├── honeypot.py                # Decoy endpoint traps & auto-quarantine triggers
├── bot_detector.py            # Automated scanner & bot User-Agent/header detection
├── auth_abuse.py              # Authentication brute-force & credential abuse detector
├── leak_filter.py             # Upstream response PII/secret leak masking (DLP)
├── database.py                # SQLite persistence layer (data/gateway_ids.db)
├── reports.py                 # CSV & ReportLab PDF incident/academic report generator
├── copilot/                   # 6-step trilingual Copilot router, intent engine, safety shield, Gemini client
├── services/                  # attacker, audit, auth, ban, baseline, endpoint, explainer, health, incident, telegram
├── frontend/                  # React 19 + TypeScript + Vite + Tailwind CSS SOC console
├── templates/ & static/       # Built-in fallback HTML/CSS/JS dashboard
├── data/                      # gateway_ids.db, train/val/test CSVs, 3,000 Copilot JSON intents
├── models/                    # Serialized model.pkl & iso_model.pkl
├── reports/                   # Evaluation PDFs, metrics.json, confusion_matrix.png, feature_importance.png
├── tools/                     # check_and_install_deps.py, dataset & PDF generators
└── tests/ & test_*.py         # Pytest suites (security, advanced features, telegram bot, copilot)
```

</details>

---

## 🧪 Testing & CLI

```bash
python -m pytest -v                    # runs test_security.py, test_advanced_features.py, test_telegram_bot.py, tests/test_copilot.py
python aegis.py status                 # print live IDS posture, counts & mode
python aegis.py simulate sqli          # run local SQL injection simulation
python aegis.py export pdf             # generate PDF security report
```
