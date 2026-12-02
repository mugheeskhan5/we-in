<div align="center">

![DASTAK](https://img.shields.io/badge/DASTAK%20%C2%B7%20%D8%AF%D8%B3%D8%AA%DA%A9-064E3B?style=for-the-badge)

# Your voice. Your facts. Your next step.

### Urdu-first AI assistance for fraud reporting

Turn a spoken explanation into a structured complaint.  
Review every detail. Control sharing. Track what happens next.

[![Live Demo](https://img.shields.io/badge/%E2%96%B6_OPEN_LIVE_DEMO-10B981?style=for-the-badge&logo=render&logoColor=white)](https://dastak-web.onrender.com/login)
[![Deployment Guide](https://img.shields.io/badge/DEPLOYMENT_GUIDE-F59E0B?style=for-the-badge&logo=readthedocs&logoColor=white)](DEPLOYMENT.md)
[![API Contract](https://img.shields.io/badge/EXPLORE_THE_API-2563EB?style=for-the-badge&logo=swagger&logoColor=white)](contracts/openapi.yaml)

[![Backend](https://github.com/mugheeskhan5/we-in/actions/workflows/backend.yml/badge.svg?branch=main)](https://github.com/mugheeskhan5/we-in/actions/workflows/backend.yml)
[![Frontend](https://github.com/mugheeskhan5/we-in/actions/workflows/frontend.yml/badge.svg?branch=main)](https://github.com/mugheeskhan5/we-in/actions/workflows/frontend.yml)

![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![React](https://img.shields.io/badge/React-149ECA?style=flat-square&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-14532D?style=flat-square)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white)
![Render](https://img.shields.io/badge/Render-000000?style=flat-square&logo=render&logoColor=white)

</div>

---

> [!IMPORTANT]
> **A working hackathon prototype with clearly labelled simulated public services.**
> Dastak is not an official government portal. Identity checks, payment lookups,
> reporting destinations and submission receipts are simulated. Use synthetic data only.

## 🟢 The problem we solve

Public digital infrastructure exists—but language, complex forms and uncertainty
can still prevent people from using it confidently.

**Dastak helps Urdu-speaking citizens report suspected online financial fraud,
starting with what they can explain in their own words.**

| A citizen says… | Dastak helps them… |
|---|---|
| “I can explain what happened, but cannot fill this form.” | Turn an Urdu explanation into structured form suggestions. |
| “I do not remember every detail.” | Preserve unknown facts and identify missing information. |
| “I want to check what you understood.” | Correct the prepared complaint and hear an Urdu review. |
| “Who will receive my information?” | Review recipients and explicitly approve sharing. |
| “What happens after submission?” | Follow saved progress, references and human review. |

## 🎙️ One explanation. A complete citizen journey.

> **Speak → Confirm → Review → Approve → Submit → Track**

A synthetic example:

> مجھے واٹس ایپ پر امداد کا ایک جعلی پیغام ملا۔ میں نے پندرہ سو پاکستانی روپے بھیج دیے۔ مجھے واقعے کی درست تاریخ یاد نہیں۔

| Extracted field | Proposed value |
|---|---|
| Incident | Fake aid scam |
| Platform | WhatsApp |
| Amount | **1,500 PKR** |
| Date | **Unknown — not invented** |

The citizen chooses which suggestions to apply, corrects the facts and reviews
the prepared complaint before authorizing submission.

**Speaking into the app does not authorize filing.**

## ✨ What you can try

| | Feature | Working behavior |
|---|---|---|
| 🎙️ | **Urdu voice** | Speech-to-text, transcript review and Urdu spoken summaries. |
| 📝 | **AI-assisted form filling** | Structured suggestions applied only after citizen confirmation. |
| 🧠 | **Classification** | Incident categorization, confidence signals and follow-up questions. |
| 📄 | **Prepared complaint** | Editable review and a downloadable complaint copy. |
| 🔐 | **Citizen control** | Scoped sharing, withdrawal and separate final approval. |
| ⚙️ | **Agent workflow** | Approved mock-service calls, saved checkpoints and receipt verification. |
| 🤝 | **Helper assistance** | Explicit requests, acknowledgment and guidance. |
| 🏛️ | **Officer review** | Assignment, clarification and recorded outcomes. |
| 📎 | **Private evidence** | Validated uploads and SHA-256 integrity verification. |
| 🧭 | **Explainability** | Routing reasons, rule versions and audit traces. |
| 🔑 | **Integration access** | Scoped, expiring and revocable API keys. |
| 💾 | **Saved progress** | Persistent cases, workflow recovery and local draft recovery. |

## 🧩 How the pieces connect

```mermaid
flowchart TD
    A["🎙️ Urdu voice or text"] --> B["🧠 Gemini interpretation"]
    B --> C["📝 Structured form suggestions"]
    C --> D["👤 Citizen confirms and corrects"]
    D --> E{"🔐 Consent and final approval"}

    E -->|Approved| F["⚙️ LangGraph workflow"]
    E -->|Not approved| G["💾 Keep the draft"]

    F --> H["🧪 Mock identity, payment and reporting APIs"]
    H --> I["🧾 Verified simulated receipt"]
    I --> J["🏛️ Assignment and Officer review"]

    classDef citizen fill:#D1FAE5,stroke:#059669,color:#064E3B,stroke-width:2px;
    classDef ai fill:#EDE9FE,stroke:#7C3AED,color:#4C1D95,stroke-width:2px;
    classDef approval fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:2px;
    classDef workflow fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A,stroke-width:2px;
    classDef service fill:#F1F5F9,stroke:#64748B,color:#0F172A,stroke-width:2px;

    class A,D,G citizen;
    class B,C ai;
    class E approval;
    class F,I workflow;
    class H,J service;
```

> [!TIP]
> **AI interprets. Backend rules enforce permissions. Citizens approve filing.
> Officers determine case outcomes.**

LangGraph coordinates a defined workflow with durable backend checkpoints.
The model does not independently grant consent, select unrestricted tools
or resolve a citizen's case.

## 🚀 Try the live application

### [Open Dastak →](https://dastak-web.onrender.com/login)

**A dedicated beta account can be provided upon request.**

<details>
<summary><strong>🔓 Expand demo login details</strong></summary>

| Role | Username |
|---|---|
| Citizen | `demo-citizen-1` |
| Citizen — alternate | `demo-citizen-2` |
| Community Helper | `demo-helper` |
| Financial Officer | `demo-officer-financial` |
| Digital Safety Officer | `demo-officer-digital` |
| Admin | `demo-admin` |

**Hosted demo password:** `DemoPass1234!`

Use synthetic data only. Local installations use the password configured
in `DASTAK_DEMO_PASSWORD`.

</details>

### A three-minute demonstration

1. **Explain:** record a short Urdu complaint.
2. **Confirm:** inspect the transcript and apply selected form suggestions.
3. **Review:** correct a detail, inspect the prepared complaint and play its Urdu summary.
4. **Approve:** review recipients, grant sharing and authorize submission.
5. **Track:** inspect workflow progress and the verified simulated receipt.

For a longer demonstration, show Admin assignment followed by Officer
clarification and case resolution.

> [!NOTE]
> Free hosting may take time to wake up. AI features require available provider quota.

## 👥 Four roles, clear responsibilities

| Role | What they control |
|---|---|
| **Citizen** | Their facts, complaint, sharing permissions and final submission approval. |
| **Community Helper** | Guidance on explicitly shared information after an assistance request. |
| **Admin** | Users, routing rules, API keys, assignment metadata and audit views. |
| **Officer** | Review and outcomes for assigned cases within the permitted workspace. |

A Helper's response does not silently amend the citizen's statement.
Admin privileges do not automatically bypass consent or expose private evidence.

### 🛑 When the workflow pauses

Readiness combines:

| Signal | Weight |
|---|---:|
| Classification confidence | **35%** |
| Required-field completeness | **30%** |
| Consistency | **20%** |
| Matching routing rule | **15%** |

- **Human review:** unresolved contradictions, possible duplicates, unsupported
  or unclear categories, no matching route, or a readiness score below **0.60**.
- **More information:** otherwise, missing required information or a score below **0.85**.
- **Citizen review:** complete required information, no blocking conditions
  and a score of at least **0.85**.

These are prototype policy thresholds, not calibrated accuracy probabilities.
Helper assistance requires an explicit request and permission.
No score removes the need for final citizen approval.

## 🔑 Built for controlled API access

Administrators can issue API keys with selected scopes, an expiry and immediate revocation.

Authorized external applications use the documented request format and
the `X-API-Key` header to call Dastak's backend services.

**Key scopes, associated user permissions, case access and applicable citizen
consent still govern every operation.**

This is a foundation for partner integrations. It does not establish a live
connection to NADRA, Raast or another public platform.

[Read about API keys and audit →](backend/API_KEYS_AND_AUDIT.md)

## 🧪 Tested across the stack

![Backend tests](https://img.shields.io/badge/PostgreSQL_tests-419_passed-059669?style=for-the-badge)
![Browser tests](https://img.shields.io/badge/Browser_workflows-23_passed-2563EB?style=for-the-badge)
![Deployment tests](https://img.shields.io/badge/Frontend_config_tests-11_passed-7C3AED?style=for-the-badge)

**Deployment-audit snapshot:**

| Check | Result |
|---|---|
| SQLite regression | **406 passed**, 13 PostgreSQL-only tests skipped |
| PostgreSQL regression | **419 passed** |
| Browser integration workflows | **23 passed** |
| Frontend deployment configuration | **11 passed** |
| Production frontend build | ✅ Passed |
| Backend lint and formatting | ✅ Passed |
| Docker migration, seed and startup | ✅ Passed |
| Non-root evidence storage and audio decoder | ✅ Passed |

The counts above describe the audited version; the CI badges at the top show
current workflow status. Frontend lint completes with existing warnings.

### AI evaluation

A separate **36-case synthetic evaluation set** covers English, Urdu and Roman Urdu.

It includes missing facts, contradictions, exact references, phishing,
impersonation, out-of-scope requests and hostile instructions inside scam text.

The CLI produces JSON reports for field agreement, unknown preservation,
classification, handling, timing and provider failures.

[Explore the evaluation methodology →](DEMO_AND_EVALUATION.md)

## 🛠️ Technology

| Layer | Technologies |
|---|---|
| **Interface** | React · TypeScript · Vite · Tailwind CSS |
| **Backend** | FastAPI · Pydantic |
| **AI** | Gemini for transcription, extraction and classification |
| **Speech** | gTTS for Urdu spoken review |
| **Workflow** | LangGraph |
| **Database** | PostgreSQL · SQLAlchemy · Alembic |
| **Private evidence** | Supabase Storage |
| **Deployment** | Render · Docker |
| **Verification** | pytest · Playwright · Ruff · GitHub Actions |

## 💻 Run locally

**Requirements:** Docker Desktop with Compose, Node.js 24 and npm.
Python 3.12 is used for backend development outside Docker.

### 1. Configure

From the repository root:

```powershell
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
python -c "import secrets; print(secrets.token_urlsafe(48))"
```

Configure `.env` with:

- The generated JWT secret.
- A URL-safe PostgreSQL password.
- A demo password of at least 12 characters.
- Your Gemini key and an available model.

Preserve existing environment values when updating an established installation.

### 2. Start the backend

```powershell
docker compose up --build -d
docker compose run --rm api python -m app.seed
docker compose exec api python -m app.release_check
```

Compose waits for PostgreSQL and applies migrations.
Seeding preserves existing accounts and passwords.

### 3. Start the frontend

In a second terminal:

```powershell
Set-Location "hackathon frontend"
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
npm ci
npm run dev -- --host 127.0.0.1 --port 5173 --strictPort
```

| Service | URL |
|---|---|
| Application | http://127.0.0.1:5173/login |
| API documentation | http://localhost:8000/docs |
| Readiness | http://localhost:8000/api/v1/health/ready |

<details>
<summary><strong>🧰 Expand verification commands</strong></summary>

From an activated Python 3.12 environment in `backend`:

```powershell
python -m pip install -r requirements-dev.txt
python -m pytest -q
ruff check app migrations tests
ruff format --check app migrations tests
```

From `hackathon frontend`:

```powershell
node --test deployment-tests/config.test.mjs
npm run build
npm run lint
npx playwright install chromium --only-shell
npm run test:e2e
```

Browser tests require the backend development dependencies and a Python interpreter
available to the test runner.

PostgreSQL tests use `TEST_DATABASE_URL` and apply/downgrade migrations.
Use a dedicated disposable test database, never a database containing wanted data.

</details>

## ☁️ Deploy from the repository

[`render.yaml`](render.yaml) defines the static frontend and Docker backend.

The hosted setup uses Supabase PostgreSQL and private evidence storage.
Credentials are configured in hosting dashboards, not committed to the repository.

**[Follow the complete deployment guide →](DEPLOYMENT.md)**

| Repository | Purpose |
|---|---|
| [mugheeskhan5/we-in](https://github.com/mugheeskhan5/we-in) | Primary source repository |
| [Abdullahs18/we-in](https://github.com/Abdullahs18/we-in) | Deployment fork |

## 📍 Prototype scope

| Implemented | Future work |
|---|---|
| Dastak complaint form assistance | Additional public-service and external forms |
| Mock public-service APIs | Authorized live integrations |
| Structured extraction and classification | Official-source RAG |
| Private evidence and integrity checks | OCR, QR and forgery detection |
| Local draft recovery and reconnect syncing | Full offline-first synchronization |
| Contradiction and duplicate-review checks | Trained payment-anomaly detection |
| CLI and JSON evaluation reports | Dedicated evaluation dashboard |

All implemented features work in our tested scenarios.
AI output requires human review; provider-dependent features require connectivity
and available quota.

## 📚 Documentation

| Guide | What it covers |
|---|---|
| [Deployment](DEPLOYMENT.md) | Hosting, persistence, credentials, backups and rollback |
| [Demo & Evaluation](DEMO_AND_EVALUATION.md) | Demonstration and AI evaluation |
| [Integration](INTEGRATION.md) | Frontend/backend integration |
| [Integrated Voice](backend/INTEGRATED_VOICE.md) | Urdu complaint workflow |
| [Evidence](backend/EVIDENCE.md) | Private uploads and integrity |
| [Submission](backend/SUBMISSION.md) | Approval, checkpoints and recovery |
| [Officer Review](backend/OFFICER_REVIEW.md) | Clarification and case outcomes |
| [API Keys & Audit](backend/API_KEYS_AND_AUDIT.md) | Integration access and audit traces |
| [API Contract](contracts/openapi.yaml) | Canonical API specification |
| [Project Plan](plan.md) | Original scope and implementation plan |

---

<div align="center">

### دستک — ہر آواز کو اگلا قدم

**From explaining a problem to taking an informed next step.**

[![Try Dastak](https://img.shields.io/badge/TRY_DASTAK-064E3B?style=for-the-badge)](https://dastak-web.onrender.com/login)

</div>
