<div align="center">

<img src="assets/banner.svg" alt="AegisGate IDS: 8 Precision Defense Layers, TreeSHAP XAI & Security Copilot" width="100%">

<br>

**Explainable AI Reverse Proxy & Inline API Gateway IDS on Port `8000`**  
`TreeSHAP Attribution` · `23-Feature Normalizer` · `Behavioral Profiling` · `Trilingual Copilot (EN / தமிழ் / Tanglish)` · `Telegram SOC Bot`

[![FastAPI](https://img.shields.io/badge/FastAPI-0.109%2B-140A1E?style=flat-square&logo=fastapi&logoColor=22D3EE)](requirements.txt)
[![Scikit-Learn](https://img.shields.io/badge/ML-RF_%2B_IsoForest-140A1E?style=flat-square&logo=scikit-learn&logoColor=F7931E)](detector.py)
[![SHAP](https://img.shields.io/badge/XAI-TreeExplainer-140A1E?style=flat-square&logoColor=A78BFA)](detector.py)
[![React 19](https://img.shields.io/badge/Console-React_19.3-140A1E?style=flat-square&logo=react&logoColor=61DAFB)](frontend/package.json)
[![Telegram](https://img.shields.io/badge/SOC_Bot-Telegram_RBAC-140A1E?style=flat-square&logo=telegram&logoColor=38BDF8)](services/telegram_service.py)

</div>

---

## Inline Inspection & Copilot Sequence (`app.py`)

```mermaid
sequenceDiagram
    autonumber
    actor C as API Client / Attacker
    participant GW as AegisGate Proxy (:8000)
    participant NORM as features.py (Decode + 23 Features)
    participant ML as detector.py (RF + IsoForest + TreeSHAP)
    participant UP as Upstream API + leak_filter.py (DLP)
    participant SOC as Copilot + Telegram SOC

    C->>GW: Incoming HTTP Request
    GW->>GW: Check Allowlist, Auto-Bans, Honeypots & Rate Limit
    GW->>NORM: Unwrap URL / Hex / Base64 / Unicode Obfuscation
    NORM->>ML: Score ML Risk + Behavioral + Rules
    alt S_final >= 0.70 (Protect Mode)
        ML-->>GW: Block Verdict + Top SHAP Feature Drivers
        GW-->>C: HTTP 403 / 429 (Auto-Ban)
        GW->>SOC: Stream WebSocket /ws/live + Telegram Alert
    else Clean or Warn
        GW->>UP: Forward Request to TARGET_API_URL (/demo)
        UP-->>GW: Upstream Response (PII / Secrets Masked via DLP)
        GW-->>C: Sanitized HTTP Response
    end
```

---

## Risk Fusion Formula & 3-Mode Operations

$$S_{\text{final}} = 0.45 \cdot R_{\text{ML}} + 0.35 \cdot R_{\text{Behavioral}} + 0.20 \cdot R_{\text{Rules}}$$

| Mode | Action Threshold | When to Use |
| :--- | :--- | :--- |
| **`learning`** | Allow all requests (`0` blocks) while learning IP baselines | Initial onboarding on live APIs |
| **`monitor`** | Log & alert when `S >= 0.40` without blocking traffic | Shadow evaluation & threshold tuning |
| **`protect`** | Warn at `S >= 0.40`, block (`HTTP 403`) + auto-ban at `S >= 0.70` | Active production API gateway defense |

---

## Core Modules & 6-Step Trilingual Copilot

<table>
<tr>
<th width="50%" align="left">Gateway Defense Stack (`*.py`, `services/`)</th>
<th width="50%" align="left">6-Step Copilot (`copilot/`) & Telegram Control</th>
</tr>
<tr>
<td valign="top">

- `features.py`: Recursive URL/Hex/Base64/Unicode unwrapper + **23 numeric security features** (entropy, special char ratio, SQL/XSS/path tokens)
- `detector.py`: `RandomForestClassifier` + `IsolationForest` (`models/*.pkl`) + `shap.TreeExplainer`
- `honeypot.py` & `rate_limiter.py`: Decoy traps (`/.env`, `/admin`, `/wp-login.php`, `/.git/config`) & `50 req / 60s` sliding limiter
- `bot_detector.py`, `auth_abuse.py`, `leak_filter.py`: Scanner detection, brute-force guard, and response PII/secret DLP masking

</td>
<td valign="top">

`copilot/router.py` evaluates requests across **EN / தமிழ் / Tanglish**:
1. **Step 0 (`safety.py`):** Prompt-injection & PII redaction shield (`redaction.py`)
2. **Step 1–2 (`data/copilot/`):** 2,000 general + 1,000 AegisGate Q&A intents
3. **Step 3 (`tools.py`):** Live SQLite telemetry queries
4. **Step 4–5 (`gemini_client.py`):** `gemini-2.0-flash` + offline fallback

`services/telegram_service.py`: `/status`, `/score`, `/whois`, `/ban`, `/unban`, `/bans`, `/allow`, `/simulate` with inline buttons.

</td>
</tr>
</table>

---

## CLI (`aegis.py`), Launch & Evaluation

<details open>
<summary><b>1-Click Windows Launch, Manual Setup, CLI & Reports</b></summary>

```powershell
# Windows 1-Click (initializes .env, installs deps, builds frontend/dist, opens :8000/dashboard)
.\START_IDS.bat
```

```bash
# Manual or Docker
pip install -r requirements.txt
npm --prefix frontend install && npm --prefix frontend run build
python app.py                              # Gateway + Dashboard on :8000
# OR: docker-compose up -d --build

# Security CLI & Tests
python aegis.py status                     # Live IDS counts & mode
python aegis.py simulate sqli              # Test SQLi detection pipeline
python aegis.py export pdf                 # Generate ReportLab PDF summary
python -m pytest -v                        # test_security, test_advanced_features, test_telegram_bot, tests/test_copilot
```

*Evaluation Artifacts & Guides:* [`AegisGate_Architecture_TechStack_Guide.pdf`](AegisGate_Architecture_TechStack_Guide.pdf), [`AegisGate_Manual_Testing_Guide.pdf`](AegisGate_Manual_Testing_Guide.pdf), [`data/README.md`](data/README.md), and [`reports/`](reports/).

</details>
