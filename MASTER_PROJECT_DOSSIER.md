# SunPower Solutions — Complete Project Dossier & Viva Master Guide
**Rooftop Solar Operations, Engineering, BoM Explosion & Financial Settlement ERP**

---

## 1. Executive Summary & Problem Solved

### What is SunPower Solutions?
**SunPower Solutions** is an enterprise-grade rooftop solar Operations & Resource Management (ERP) platform tailored for the Indian clean-energy ecosystem and aligned with the **PM Surya Ghar: Muft Bijli Yojana** national solar initiative. 

### What core problem does it solve?
Historically, rooftop solar adoption has suffered from disconnected, manual workflows:
1. Customers wait weeks for manual feasibility assessments and opaque subsidy estimations.
2. Sales teams manually generate bills of materials (BoM) leading to inaccurate hardware sizing.
3. Advance payment collection relies on fragmented methods with zero real-time inventory reservation.
4. Field survey engineers, installers, and warehouse teams operate on unlinked WhatsApp chats and paper challans.

**Our Solution**: SunPower unifies the entire rooftop solar lifecycle into an automated digital pipeline:
`Customer Lead` ➔ `Site Feasibility & Shade Analysis` ➔ `Automated BoM Hardware Sizing` ➔ `Advance Settlement (Razorpay / UPI)` ➔ `Instant PostgreSQL Stock Reservation` ➔ `Certified Technician Field Dispatch` ➔ `25-Year Digital Warranty Certificate`.

---

## 2. Judge Presentation & Website Demo Script (What to Show to Judges)

Use this **4-Act Demo Script** during your viva or hackathon/project presentation. It takes **3 to 5 minutes** and showcases the most technically impressive parts of the system.

```mermaid
flowchart LR
    Act1["Act 1: Customer Portal & RBAC<br/>(Personal 5 kWp Rooftop)"] --> Act2["Act 2: Advance Mobilization<br/>(Razorpay / UPI Settlement)"]
    Act2 --> Act3["Act 3: Real-Time Automation<br/>(PostgreSQL DB Sync & BoM Explosion)"]
    Act3 --> Act4["Act 4: Technical Deep Dive<br/>(pgAdmin 223 Records & Auth Architecture)"]
```

### Act 1: Role-Based Access Control (RBAC) & Customer Privacy
1. **Open the browser** at `http://localhost:3000`.
2. **Sign in as Customer**:
   - Email: `rsbvijit@gmail.com` | Password: `demo2026` | Role: **Customer**.
3. **What to highlight to judges**:
   - *"Notice how clean and isolated the customer dashboard is. Aditya Pathak sees ONLY his personal rooftop system: 5.0 kWp RCC roof, 22.4 kWh daily generation, and ₹4,850 monthly savings."*
   - *"There is zero data leakage: administrative directories, contractor dispatch rosters, and engineering audit tools are completely hidden from client view."*

### Act 2: Advance Payment & Project Mobilization
1. On the Customer Dashboard, click **"Pay Advance via Razorpay"** (or click **"Invoices & Pay"** in top navbar).
2. **What to highlight to judges**:
   - *"Here is the financial settlement gateway. The UI matches our warm, clean aesthetic without distracting clutter."*
   - *"Look at the customer selector: it has over 200 real pre-loaded customer quotes. Notice how selecting any customer instantly updates the package, net payable, and remaining balance."*
   - *"We provide multiple payment channels: Razorpay Online Gateway, Direct Dynamic NPCI UPI QR code, Debit/Credit Card, and Cash Register counter."*

### Act 3: Live Razorpay & PostgreSQL BoM Automation Trigger
1. Select the **⚡ 20% Booking Advance (₹25,000)** preset.
2. Click **"Pay ₹25,000 via Razorpay"**.
3. **Show the Razorpay Popup**:
   - *"The official Razorpay Checkout modal opens directly using our verified API test keys from `.env`. Notice how UPI and QR are auto-selected."*
4. Complete or simulate payment:
   - On payment verification, show the **"PROJECT MOBILIZED & SCHEDULED!"** confirmation modal.
   - Point out the 3 automated steps:
     1. `PostgreSQL DB Synced`: Order #4 marked `CONFIRMED (ADVANCE_PAID)`.
     2. `BoM Inventory Exploded`: Solar modules, grid inverter, and cables deducted from warehouse stock.
     3. `Field Work Scheduled`: Certified field technician (**Rajesh Kumar #IN-SOL-994**) assigned with scheduled site date.
     4. `GST Receipt PDF`: Click to download the instant vector PDF receipt with QR proof.

### Act 4: Switching Roles & PostgreSQL DB Proof
1. Sign out and sign in as **Admin** (`admin@sunpower.in` / `demo2026`):
   - Show the **Operations & Fleet Analytics** dashboard showing active pipeline metrics, inventory reorder thresholds, and warehouse dispatches.
2. Open **pgAdmin 4** (or run our test script):
   - Run `SELECT count(*) FROM orders;` ➔ Show **223 orders** in PostgreSQL.
   - Run `SELECT * FROM payments ORDER BY id DESC LIMIT 5;` ➔ Show the live payment row inserted with reference and timestamp.

---

## 3. Technology Stack & Architecture

| Layer | Technology | Purpose & Justification |
| :--- | :--- | :--- |
| **Frontend Framework** | **Next.js 15.4 (App Router)** | Server & Client Components, hybrid rendering, high performance. |
| **UI Library** | **React 19** | Modern concurrent rendering, responsive state management. |
| **Styling Engine** | **Tailwind CSS v4** | Rapid utility-first styling with custom corporate solar color palette. |
| **Icons** | **Lucide React** | Lightweight, accessible, vector iconography. |
| **Client PDF & QR** | **jsPDF + qrcode** | Dynamic client-side receipt generation and NPCI UPI QR vector rendering. |
| **Backend Framework**| **FastAPI (Python 3.12+)** | Asynchronous, type-safe REST API with automatic OpenAPI documentation. |
| **ORM & Database Engine** | **SQLAlchemy 2.0 + psycopg 3** | Type-annotated relational mapping connecting to PostgreSQL 18. |
| **Primary Database** | **PostgreSQL 18** | ACID-compliant relational storage for orders, inventory, BoM, and users. |
| **Cache & State Store** | **Redis (with memory fallback)**| High-speed OTP storage, rate limiting, and session tokens. |
| **Payment Gateway** | **Razorpay Python SDK + Client JS** | NPCI UPI 2.0, Card, and Netbanking processing with HMAC SHA256 verification. |
| **Email Service** | **Python smtplib + Gmail TLS** | Secure dispatch of 6-digit verification OTPs using Gmail App Passwords. |

---

## 4. Codebase Tour: File-by-File Breakdown

```
odoofinal/
├── frontend/
│   ├── app/
│   │   ├── layout.tsx              # Root HTML wrapper, Google Fonts & Razorpay SDK script injection
│   │   ├── page.tsx                # Entry point mounting the main SunPowerApp router
│   │   └── globals.css             # Tailwind v4 directives and typography variables
│   ├── components/
│   │   ├── AppShell.tsx            # Header, role-based navigation bar, user profile menu & sign-out
│   │   ├── SunPowerApp.tsx         # Top-level screen coordinator & route switcher
│   │   ├── QrCodeDisplay.tsx       # Dynamic SVG/Canvas renderer for NPCI UPI QR payment strings
│   │   ├── screens/
│   │   │   ├── AuthPortalScreen.tsx           # Multi-role authentication (Password, OTP SMS/Email, OAuth)
│   │   │   ├── PortalDashboardScreen.tsx      # Main role-specific portal (Customer "My Solar" vs Admin Fleet)
│   │   │   ├── BillingPaymentScreen.tsx       # Razorpay checkout, UPI QR, card desk, and receipt ledger
│   │   │   ├── QuotationEngineScreen.tsx      # PM Surya Ghar subsidy calculator and dynamic BoM estimator
│   │   │   ├── SiteSurveyScreen.tsx           # Rooftop engineering survey, tilt angle, and shadow audit
│   │   │   ├── InstallationDispatchScreen.tsx # Field technician installation progress and hardware staging
│   │   │   ├── OperationsAnalyticsScreen.tsx  # Admin financial analytics, user management, and inventory stock
│   │   │   └── ServiceWarrantyScreen.tsx      # Customer service tickets and 25-year warranty cards
│   └── lib/
│       ├── api.ts                  # Axios/fetch wrapper with JWT interceptor and backend endpoints
│       ├── solar-users.ts          # 280-seed user generator, credential lookup, and initial invoices
│       ├── solar-logic.ts          # Subsidy equations, solar yield formulas, and currency formatters
│       └── pdf-qr-comms.ts         # Vector PDF generation for tax invoices and payment receipts
└── backend/
    ├── app/
    │   ├── main.py                 # FastAPI application factory, CORS policies, and router registry
    │   ├── config.py               # Pydantic BaseSettings loading environment variables from .env
    │   ├── database.py             # SQLAlchemy engine pool and get_db session dependency
    │   ├── models.py               # 21 PostgreSQL ORM database tables (Orders, Users, BoM, Payments)
    │   ├── schemas.py              # Pydantic request/response validation contracts
    │   ├── security.py             # Bcrypt password hashing, JWT access/refresh token generation
    │   ├── redis_client.py         # Redis connection client with in-memory TTL dictionary fallback
    │   ├── services/
    │   │   ├── bom.py              # BoM explosion logic: converts kW capacity into exact physical hardware
    │   │   └── email_service.py    # Gmail SMTP TLS client delivering HTML OTP emails
    │   └── routers/
    │       ├── auth.py             # Login, register, request-otp, verify-otp, forgot/reset-password
    │       ├── operations.py       # Order payments, Razorpay create/verify, BoM deduction, dispatches
    │       ├── crm.py              # Lead capture, pipeline updates, survey approvals, quotations
    │       └── analytics.py        # Fleet performance, revenue charts, and operational KPIs
```

---

## 5. Database Schema & What to Show Your Teacher

### Where is the Schema Located?
1. **Python Code Definition**:
   📂 [models.py](file:///C:/Users/Aditya/Documents/Default Project/frontend/backend/app/models.py) (All 21 SQLAlchemy ORM classes)
2. **Pydantic Validation Schema**:
   📂 [schemas.py](file:///C:/Users/Aditya/Documents/Default Project/frontend/backend/app/schemas.py)
3. **Live Database in pgAdmin 4**:
   Open **pgAdmin 4** ➔ Expand `Servers` ➔ `PostgreSQL 18` ➔ `Databases` ➔ `sunpower` ➔ `Schemas` ➔ `public` ➔ `Tables`.

### Entity-Relationship Diagram (ERD):
```mermaid
erDiagram
    USERS ||--o{ LEADS : "manages"
    LEADS ||--|| SURVEYS : "inspects"
    LEADS ||--o{ QUOTATIONS : "quotes"
    QUOTATIONS ||--|| ORDERS : "converts to"
    ORDERS ||--o{ PAYMENTS : "records"
    ORDERS ||--|| INSTALLATIONS : "schedules"
    ORDERS ||--o{ DISPATCHES : "delivers"
    ORDERS ||--o{ WARRANTIES : "issues"
    INVENTORY_ITEMS ||--o{ BOM_TEMPLATES : "defines"
    USERS ||--o{ TICKETS : "files"
    EMPLOYEES ||--o{ INSTALLATIONS : "assigned to"

    USERS {
        int id PK
        string email UK
        string hashed_password
        string full_name
        string role
        boolean is_active
    }
    ORDERS {
        int id PK
        string order_number UK
        int lead_id FK
        string customer_name
        decimal capacity_kw
        decimal total_amount
        decimal paid_amount
        decimal balance_amount
        string status
        string payment_status
        boolean bom_deducted
    }
    PAYMENTS {
        int id PK
        int order_id FK
        decimal amount
        string method
        string reference
        string status
        timestamp paid_at
    }
    INSTALLATIONS {
        int id PK
        int order_id FK
        int technician_id FK
        string customer_name
        decimal system_kw
        date scheduled_date
        string status
    }
    INVENTORY_ITEMS {
        int id PK
        string sku UK
        string name
        int stock_qty
        int reorder_level
        decimal unit_cost
    }
```

---

## 6. Deep Dive: Security, Passwords & OTP Architecture

If your examiner or teacher asks about **Authentication & Security**, explain these five stages:

### Stage 1: How Password Hashing Works
- Located in: `app/security.py` line 21 (`hash_password`) and line 27 (`verify_password`).
- **Algorithm**: **bcrypt** (OpenBSD Blowfish).
- **Salt Generation**: `bcrypt.gensalt()` automatically generates a cryptographically random 128-bit salt and prepends it to the hash.
- **Why it is secure**:
  - It is computationally expensive (work factor = 12 rounds), protecting against GPU brute-force attacks.
  - Plaintext passwords are NEVER stored in PostgreSQL. If you look at `users.hashed_password` in the database, you will see a string like:
    `$2b$12$e8x...` (2b indicates bcrypt, 12 is log-rounds, followed by salt and digest).
- **Password Matching**: When logging in, `bcrypt.checkpw(plain, hashed)` re-hashes the input password using the embedded salt and performs a **constant-time byte comparison** to prevent timing attacks.

---

### Stage 2: How OTP is Generated
- Located in: `app/routers/auth.py` line 147 and line 191.
- **Function**:
  ```python
  code = f"{secrets.randbelow(1_000_000):06d}"
  ```
- **Why `secrets` instead of `random`?**
  Python's standard `random` module uses the Mersenne Twister PRNG, which is predictable. We use `secrets` (which interfaces with the OS cryptographic randomness pool: `/dev/urandom` on Unix or `CryptGenRandom` on Windows), guaranteeing non-predictable 6-digit codes (`000000` to `999999`).

---

### Stage 3: Where is OTP Stored?
> [!IMPORTANT]
> **OTP is NEVER stored in PostgreSQL!** Storing temporary OTPs in relational databases causes table bloat, disk I/O overhead, and security exposure if database backups are taken.

- **Storage Engine**: **Redis** (or fast in-memory key-value cache with TTL).
- **Storage Key**:
  - Phone OTP: `otp:phone:{phone_number}`
  - Email OTP: `otp:email:{recipient_email}`
- **Payload Stored**:
  ```json
  {
    "code": "481092",
    "attempts": 0
  }
  ```
- **Time-to-Live (TTL)**: `settings.OTP_EXPIRE_SECONDS = 300` (Strictly 5 Minutes). After 300 seconds, Redis automatically evicts and purges the key from memory.

---

### Stage 4: How OTP Gets Matched & Verified
- Located in: `app/routers/auth.py` lines 159-179 (`verify_otp`) and lines 217-230 (`reset-password`).
- **Matching Flow**:
  1. The client sends `{ email: "rsbvijit@gmail.com", otp: "481092" }`.
  2. The server queries Redis: `record = get_value(f"otp:email:{email}")`.
  3. **Validation Check**:
     - If `record is None` ➔ Throws `HTTP 400 "Invalid or expired OTP"`.
     - If `record["code"] != payload.otp` ➔ Throws `HTTP 400 "Invalid or expired OTP"`.
  4. **Immediate Invalidation (Replay Attack Prevention)**:
     ```python
     delete_value(key)
     ```
     Once verified, the OTP is **immediately deleted**. Even if an attacker intercepts the code over the wire, it cannot be reused.
  5. **Session Generation**: The user is authenticated and issued a signed JWT Access Token (`HS256`) containing `sub: user_id`, `role`, and expiration timestamp.

---

### Stage 5: How OTP is Delivered to Gmail
- Located in: `app/services/email_service.py`.
- **Protocol**: **SMTP with STARTTLS** on port **587** targeting `smtp.gmail.com`.
- **Authentication**: Authenticated via Google App Password (`sqnk xovw hnvf fndf`) for `rsbvijit@gmail.com`.
- **Payload**: Dispatches a styled, responsive corporate HTML email with 256-bit SSL branding, 5-minute expiration warning, and the 6-digit verification code.

---

## 7. Viva Q&A Cheat Sheet (Quick Answers for Teachers)

| Question | Your Answer |
| :--- | :--- |
| **Q1: Which architecture pattern is used?** | *Decoupled Client-Server Micro-Monolith: Next.js 15 on the presentation tier, FastAPI on the application logic tier, PostgreSQL 18 for ACID persistence, and Redis for ephemeral OTP sessions.* |
| **Q2: How does BoM calculation work?** | *In `app/services/bom.py`, the `calculate(capacity_kw)` engine uses standard MNRE formulas: `(kW * 1000) / module_wattage` gives the module count, sizes the inverter to 1.1x DC capacity, and dimensions DC copper cabling, lightning arrestors, and mounting rails based on roof architecture.* |
| **Q3: What happens upon payment?** | *When `/orders/{id}/pay` or `/razorpay/verify` executes, a database transaction updates `orders.status` to `CONFIRMED`, deducts component quantities from `inventory_items`, creates an `installations` job for T+3 days, and assigns an MNRE-certified field technician.* |
| **Q4: How do you prevent OTP brute forcing?** | *We apply an atomic rate-limiter in Redis: `increment("ratelimit:otp:{phone}", 300)`. If more than 5 requests are triggered within 5 minutes, the API responds with `HTTP 429 Too Many Requests`.* |
| **Q5: Is client payment secure?** | *Yes. In our Razorpay integration, the backend initializes the order with a server secret, and upon completion, verifies the cryptographic HMAC SHA256 signature (`razorpay_signature`) before persisting any state to PostgreSQL.* |
