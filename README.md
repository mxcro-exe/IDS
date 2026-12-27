<div align="center">

<img src="assets/banner.svg" alt="AegisGate IDS: 8 Precision Defense Layers, TreeSHAP XAI & Security Copilot" width="100%">

<br><br>

**Explainable AI Reverse Proxy & Inline API Gateway IDS on Port `8000`**  
`TreeSHAP Attribution` · `23-Feature Normalizer` · `Behavioral Profiling` · `6-Step Trilingual Copilot (EN / தமிழ் / Tanglish)` · `Telegram SOC Bot`

[![FastAPI](https://img.shields.io/badge/FastAPI-0.109%2B-140A1E?style=for-the-badge&logo=fastapi&logoColor=22D3EE)](requirements.txt)
[![Scikit-Learn](https://img.shields.io/badge/ML-RF_%2B_IsoForest-140A1E?style=for-the-badge&logo=scikit-learn&logoColor=F7931E)](detector.py)
[![SHAP](https://img.shields.io/badge/XAI-TreeExplainer-140A1E?style=for-the-badge&logoColor=A78BFA)](detector.py)
[![React 19](https://img.shields.io/badge/Console-React_19.3-140A1E?style=for-the-badge&logo=react&logoColor=61DAFB)](frontend/package.json)
[![Telegram](https://img.shields.io/badge/SOC_Bot-Telegram_RBAC-140A1E?style=for-the-badge&logo=telegram&logoColor=38BDF8)](services/telegram_service.py)
[![Docker](https://img.shields.io/badge/Docker-Ready-140A1E?style=for-the-badge&logo=docker&logoColor=2496ED)](docker-compose.yml)

[**🧬 Inspection Flow**](#-inline-inspection--copilot-sequence-apppy) &nbsp;•&nbsp; [**⚖️ Risk Fusion**](#️-risk-fusion-formula--3-mode-operations) &nbsp;•&nbsp; [**🧰 Tools & Copilot**](#-tools-core-modules--6-step-trilingual-copilot) &nbsp;•&nbsp; [**🔌 API & CLI**](#-api-endpoints-cli--launch)

</div>

> [!TIP]
> **Built-In Playground & WAF Faceoff:** No external target needed — start `python app.py` and test payloads live via `POST /api/playground/inspect`, `POST /api/simulator/waf-faceoff`, or `python aegis.py simulate sqli`.

---

## 🧬 Inline Inspection & Copilot Sequence (`app.py`)

```mermaid
sequenceDiagram
    autonumber
    actor C as 👤 API Client / Attacker
    participant GW as ⚡ AegisGate Proxy (:8000)
    participant NORM as 🔓 features.py (Decode + 23 Features)
    participant ML as 🧠 detector.py (RF + IsoForest + TreeSHAP)
    participant UP as 🎯 Upstream API + leak_filter.py (DLP)
    participant SOC as 📱 Copilot + Telegram SOC

    C->>GW: Incoming HTTP Request
    GW->>GW: Check Allowlist, Auto-Bans, Honeypots & Sliding Rate Limit
    GW->>NORM: Unwrap URL / Hex / Base64 / Unicode Obfuscation
    NORM->>ML: Compute ML Risk + Behavioral + Rules Fusion
    alt S_final >= 0.70 (Protect Mode)
        ML-->>GW: Block Verdict + Top TreeSHAP Feature Drivers
        GW-->>C: HTTP 403 / 429 (Auto-Ban IP)
        GW->>SOC: Push WebSocket /ws/live + Telegram Alert
    else Clean or Warn
        GW->>UP: Forward Request to TARGET_API_URL (/demo)
        UP-->>GW: Upstream Response (PII / Secrets Masked via DLP)
        GW-->>C: Sanitized HTTP Response
    end
```

---

## ⚖️ Risk Fusion Formula & 3-Mode Operations

$$S_{\text{final}} = 0.45 \cdot R_{\text{ML}} + 0.35 \cdot R_{\text{Behavioral}} + 0.20 \cdot R_{\text{Rules}}$$

| Mode (`OPERATION_MODE`) | Threshold & Action (`.env.example`) | Best Use Case |
| :--- | :--- | :--- |
| **`learning`** | Allow `100%` of requests while collecting baseline stats | Initial onboarding on unfamiliar APIs |
| **`monitor`** | Warn & record alerts when `S >= 0.40` without blocking | Shadow auditing & weight tuning |
| **`protect`** | Warn at `S >= 0.40`, Block (`HTTP 403`) + Auto-Ban (`10m`) at `S >= 0.70` | Active production reverse-proxy defense |

---

## 🧰 Tools, Core Modules & 6-Step Trilingual Copilot

<table>
<tr>
<th width="50%" align="left">🛡️ Gateway Stack (`*.py` & `services/`)</th>
<th width="50%" align="left">🤖 6-Step Copilot (`copilot/`) & Telegram Control</th>
</tr>
<tr>
<td valign="top">

- 🔓 **`features.py`:** Multi-layer URL/Hex/Base64/Unicode decoder + **23 security features** (entropy, symbol density, SQL/XSS/path tokens)
- 🧠 **`detector.py`:** `Scikit-Learn` (`RandomForestClassifier` + `IsolationForest`) + `shap.TreeExplainer` attribution
- 🪤 **`honeypot.py` & `rate_limiter.py`:** Traps `/.env`, `/admin`, `/wp-login.php`, `/.git/config` + `50 req / 60s` sliding limiter
- 🔍 **`bot_detector.py`, `auth_abuse.py`, `leak_filter.py`:** Scanner detection, brute-force catch, upstream PII/secret DLP masking
- 🎨 **Stack:** `FastAPI`, `httpx`, `Pandas`, `NumPy`, `RapidFuzz 3.6`, `ReportLab`, `Matplotlib`, `React 19.3`, `Tailwind`, `Oxlint`

</td>
<td valign="top">

**6-Step Trilingual Router (`copilot/router.py` — EN / தமிழ் / Tanglish):**
1. 🛡️ **Step 0 (`safety.py` & `redaction.py`):** Prompt-injection & PII scrubbing
2. 📖 **Step 1 (`data/copilot/general_commands/`):** `2,000` general intents (`rapidfuzz`)
3. 📚 **Step 2 (`intent_engine.py`):** `1,000` AegisGate Q&A intents
4. 📊 **Step 3 (`tools.py`):** Live SQLite telemetry lookups
5. ✨ **Step 4 (`gemini_client.py`):** `gemini-2.0-flash` cloud fallback
6. 🔄 **Step 5:** Deterministic offline fallback

**Telegram RBAC Commands (`services/telegram_service.py`):** `/status`, `/score`, `/whois`, `/ban`, `/unban`, `/bans`, `/allow`, `/simulate` with inline buttons.

</td>
</tr>
</table>

---

## 🔌 API Endpoints, CLI & Launch

| Interface | Endpoints & Commands |
| --- | --- |
| **⚡ Gateway & SOC API (`app.py`)** | `GET /dashboard`, `WEBSOCKET /ws/live`, `GET /metrics/prometheus`, `GET /api/metrics`, `GET /api/alerts`, `GET /api/requests`, `POST /api/bans/unban`, `POST /api/retrain`, `POST /api/playground/inspect`, `POST /api/simulator/waf-faceoff`, `GET /api/export/pdf` |
| **⌨️ Security CLI (`aegis.py`)** | `python aegis.py status` · `python aegis.py simulate sqli` · `python aegis.py export pdf` |

<details open>
<summary><b>🪟 Windows 1-Click, Manual & Docker Launch + Pytest Suite</b></summary>

```powershell
# 🪟 Windows 1-Click (initializes .env, installs deps, builds frontend/dist, opens :8000/dashboard)
.\START_IDS.bat
```

```bash
# 💻 Manual or Docker
pip install -r requirements.txt
npm --prefix frontend install && npm --prefix frontend run build
python app.py                              # ⚡ Gateway + Dashboard on :8000
# OR: docker-compose up -d --build

# 🧪 Automated Tests
python -m pytest -v                        # test_security, test_advanced_features, test_telegram_bot, tests/test_copilot
```

</details>

📚 **Guides & Artifacts:** [`AegisGate_Architecture_TechStack_Guide.pdf`](AegisGate_Architecture_TechStack_Guide.pdf) · [`AegisGate_Manual_Testing_Guide.pdf`](AegisGate_Manual_Testing_Guide.pdf) · [`data/README.md`](data/README.md) · [`reports/`](reports/)
