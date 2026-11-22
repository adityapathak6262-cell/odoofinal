# ☀️ SunPower Solutions · Solar Grid Operating System (ERP)

> **Enterprise Rooftop Solar Operations, Engineering Surveying, Government DigiLocker e-KYC Verification, Razorpay Multi-Method Billing, and CRM Platform.**

---

## 🌟 Overview

**SunPower Solar Grid OS** is a full-stack, enterprise-grade ERP designed specifically for residential, commercial, and industrial rooftop solar installation companies. It streamlines the complete solar lifecycle:
1. **Lead Generation & CRM Pipeline**: Customer tracking from initial inquiry through qualification and site allocation.
2. **Technical Site Survey & Feasibility**: Engineering appraisals, shadow analysis, roof azimuth, tilt angle, and load assessment.
3. **Automated Bill of Materials (BOM) & Quotations**: Dynamic calculation of solar modules (Mono PERC / TopCon), inverters (String / Microinverters), balance of system (BOS), and pricing.
4. **Govt of India DigiLocker e-KYC & PM Surya Ghar Subsidy Integration**: Direct Aadhaar e-KYC, DISCOM CA validation, and instant ₹78,000 Central Financial Assistance (CFA) subsidy processing under Section 4(3) of the Aadhaar Act, 2016.
5. **Razorpay Payment Gateway**: Seamless collection of milestone payments (Advance, Delivery, Post-Installation) via UPI (Google Pay, PhonePe, Paytm, BHIM), Net Banking, Cards, and EMI.
6. **Project Management & Field Installation**: Tracker with live progress meters, milestone checklists, and punch-list verification.
7. **Inventory & Warehouse Tracking**: Real-time stock counts across modules, inverters, cabling, and mounting hardware.
8. **Ticketing, AMC & Warranty Hub**: Post-commissioning support, inverter replacement tracking, and automated performance alerts.
9. **Global High-Speed Search**: Instant multi-entity search indexing across 1,170+ database records with zero latency.

---

## 🏗️ Architecture & Technology Stack

### **Frontend**
- **Framework**: Next.js 15 (App Router / TypeScript)
- **Styling**: Tailwind CSS with custom Solar Grid Enterprise theme
- **Icons**: Lucide React
- **Client State**: Reactive context with real-time backend synchronization and local caching
- **Payment SDK**: Razorpay Checkout SDK integration

### **Backend**
- **Framework**: FastAPI (Python 3.12)
- **Database**: PostgreSQL with SQLAlchemy 2.0 ORM & Alembic migrations
- **Authentication**: JWT (JSON Web Tokens), OAuth 2.0, DigiLocker e-KYC, and PBKDF2 password hashing
- **Email Service**: Automated Gmail SMTP OTP notifications with HTML templates
- **Documentation**: Interactive OpenAPI / Swagger UI at `/docs`

---

## 🚀 Quick Start Guide

### 1. Prerequisites
- **Node.js** >= 18.x
- **Python** >= 3.10
- **PostgreSQL** running locally on port 5432 with database `sunpower`

### 2. Backend Setup
```bash
cd backend
python -m venv .venv

# On Windows:
.\.venv\Scripts\activate
# On Linux/macOS:
source .venv/bin/activate

pip install -r requirements.txt
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```
API Documentation will be live at: `http://localhost:8000/docs`

### 3. Frontend Setup
```bash
cd frontend
npm install
npm run dev -- -p 3000
```
Application will be live at: `http://localhost:3000`

---

## 🔑 Demo Access Accounts

| Role | Email | Password | Access Capabilities |
| :--- | :--- | :--- | :--- |
| **Project Admin / Executive** | `rajesh.sharma@sunpower.in` | `demo2026` | Full ERP admin, approvals, financial metrics |
| **Sales & CRM Manager** | `marcus.reed@sunpower.in` | `demo2026` | Lead qualification, pipeline, sales quotes |
| **Customer / Citizen** | `adityapathak6262@gmail.com` | `demo2026` | Customer portal, subsidy tracking, payments |
| **DigiLocker 1-Click KYC** | *Fast-Track Demo Button* | *None (Instant OTP)* | Instant Aadhaar verification & ₹78,000 subsidy |

---

## 📜 Key Regulatory Compliance
- **MNRE (Ministry of New and Renewable Energy)**: PM Surya Ghar Muft Bijli Yojana subsidy disbursement guidelines compliant.
- **Aadhaar Act 2016**: Section 4(3) voluntary statutory consent for DigiLocker XML retrieval.
- **ISO 9001:2015 & IEC 61215**: Engineering survey standards and solar panel tier-1 certification checks.

---

## 👤 Author
**Aditya Pathak**  
*SunPower Solutions Pvt Ltd*
