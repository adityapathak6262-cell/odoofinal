# Teacher Viva & Code Walkthrough Guide: "Ye Chij Kahan Implement Kiya Hai?"

Jab bhi teacher ya examiner puche: *"Ye chij kahan implement kiya hai? Code dikhao! Schema dikhao! OTP kahan store hota hai? Password kahan match hota hai?"* — toh is guide ko refer karke direct exact file aur exact line number open karke explain karein.

---

## Quick Reference Table: Teacher Questions & Exact File Locations

| Teacher ka Sawal | File Path | Line Range | Key Function / Variable |
| :--- | :--- | :--- | :--- |
| **1. Database Schema Kahan Hai?** | `backend/app/models.py`<br/>`backend/app/database.py` | Lines 22–450<br/>Lines 8–27 | `class User`, `class Order`, `class Payment`, `Base = DeclarativeBase()` |
| **2. Password Hashing & Verification Kahan Hai?** | `backend/app/security.py` | Lines 21–32 | `hash_password()`, `verify_password()`, `bcrypt.gensalt()` |
| **3. JWT Token Generation Kahan Hai?** | `backend/app/security.py` | Lines 34–75 | `create_access_token()`, `decode_token()`, `oauth2_scheme` |
| **4. OTP Generation Kahan Ho Raha Hai?** | `backend/app/routers/auth.py` | Lines 142–156<br/>Lines 182–215 | `secrets.randbelow(1_000_000)`, `code = f"{...:06d}"` |
| **5. OTP Store Kahan Ho Raha Hai?** | `backend/app/redis_client.py`<br/>`backend/app/routers/auth.py` | Lines 148, 192<br/>Lines 20–45 | `set_value(key, ..., OTP_EXPIRE_SECONDS)`, `key = f"otp:email:{email}"` |
| **6. OTP Match & Verify Kahan Ho Raha Hai?** | `backend/app/routers/auth.py` | Lines 160–179<br/>Lines 217–230 | `record = get_value(key)`, `if record["code"] != payload.otp`, `delete_value(key)` |
| **7. Gmail SMTP se Real Email Kahan Ja Rahi Hai?** | `backend/app/services/email_service.py` | Lines 14–78 | `send_otp_email()`, `smtplib.SMTP("smtp.gmail.com", 587)`, `starttls()` |
| **8. Razorpay Payment & HMAC Verification Kahan Hai?** | `backend/app/routers/operations.py` | Lines 258–340 | `create_razorpay_order()`, `client.utility.verify_payment_signature()` |
| **9. BoM (Bill of Materials) Calculation Kahan Hai?** | `backend/app/services/bom.py` | Lines 59–93 | `subsidy_for()`, `installation_charge()`, `_template_quantity()` |
| **10. Role-Based Access Control (RBAC) Kahan Enforce Hai?** | `backend/app/security.py`<br/>`frontend/components/AppShell.tsx` | Lines 89–98<br/>Lines 80–130 | `require_roles("ADMIN")`, `navItems.filter(item => item.role === activeRole)` |
| **11. Frontend Payment & 200 Invoices Selector Kahan Hai?** | `frontend/components/screens/BillingPaymentScreen.tsx`<br/>`frontend/lib/solar-users.ts` | Lines 620–660<br/>Lines 313–340 | `select id="invoice-selector"`, `INITIAL_INVOICES = [...SEED_USERS]` |

---

## 1. "Schema Kahan Hai? Schema Dikhao!"

### A. Code me kahan dikhana hai:
📂 File: [models.py](file:///C:/Users/Aditya/Documents/Default Project/frontend/backend/app/models.py#L22-L260)
- **Line 22–43**: `User` table schema (email, hashed_password, role, is_active, last_login_at)
- **Line 44–71**: `Lead` table schema (customer_name, phone, capacity_kw, system_type, pipeline_stage)
- **Line 72–95**: `Survey` table schema (lead_id FK, tilt_angle_deg, shadow_free_area_sqft, photos JSON)
- **Line 122–140**: `InventoryItem` table schema (sku, name, category, stock_qty, reorder_level)
- **Line 183–211**: `Order` table schema (order_number, total_amount, paid_amount, balance_amount, status, payment_status, bom_deducted)
- **Line 212–226**: `Payment` table schema (order_id FK, amount, method, reference, status, paid_at)
- **Line 249–282**: `Installation` table schema (order_id FK, technician_id FK, scheduled_date, status)

### B. Database Engine Connection kahan hai:
📂 File: [database.py](file:///C:/Users/Aditya/Documents/Default Project/frontend/backend/app/database.py#L8-L27)
```python
engine = create_engine(
    settings.DATABASE_URL, # postgresql+psycopg://sunpower:sunpower@localhost:5432/sunpower
    pool_pre_ping=True, pool_size=10, max_overflow=20
)
SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)
class Base(DeclarativeBase):
    pass
```

### C. pgAdmin 4 me teacher ko kaise dikhana hai:
1. pgAdmin 4 kholein.
2. Left side sidebar me tree expand karein:
   `Servers` ➔ `PostgreSQL 18` ➔ `Databases` ➔ `sunpower` ➔ `Schemas` ➔ `public` ➔ `Tables`.
3. Teacher ko dikhayein ki yahan **21 tables** bani hui hain (`orders`, `users`, `payments`, `installations`, `inventory_items`, `leads`, `surveys`, etc.).
4. `orders` table par Right-Click karke **View/Edit Data ➔ First 100 Rows** karein ya Query Tool me run karein:
   ```sql
   SELECT count(*) FROM orders; -- Dikhayein: 223 orders present hain!
   ```

---

## 2. "Password Hashing Kaise Kaam Kar Rahi Hai? Plaintext Password Save Hota Hai Kya?"

### Kahan dikhana hai:
📂 File: [security.py](file:///C:/Users/Aditya/Documents/Default Project/frontend/backend/app/security.py#L21-L32)

```python
def hash_password(password: str) -> str:
    # bcrypt silently truncates past 72 bytes; cap explicitly for predictability.
    raw = password.encode("utf-8")[:72]
    return bcrypt.hashpw(raw, bcrypt.gensalt()).decode("utf-8")


def verify_password(plain: str, hashed: str) -> bool:
    try:
        return bcrypt.checkpw(plain.encode("utf-8")[:72], hashed.encode("utf-8"))
    except (ValueError, TypeError):
        return False
```

### Teacher ko kya bolna hai (Viva Script):
> *"Sir, hum plaintext password database me bilkul store nahi karte. Hum industry standard **bcrypt** algorithm use kar rahe hain. Jab user register ya reset karta hai, toh `bcrypt.gensalt()` ek cryptographically secure 128-bit random salt generate karta hai aur password ko 12 rounds tak hash karta hai. Database ke `users.hashed_password` column me sirf hash `$2b$12$...` store hota hai. Login ke waqt `bcrypt.checkpw` user ke entered password ko usi salt ke saath re-hash karke **constant-time byte comparison** karta hai, jisse **timing attack** prevent hota hai."*

---

## 3. "OTP Kaise Generate Hota Hai? Kahan Store Hota Hai? Expiration Kaise Kaam Karta Hai?"

### A. OTP Generation:
📂 File: [auth.py](file:///C:/Users/Aditya/Documents/Default Project/frontend/backend/app/routers/auth.py#L147) and [Line 191](file:///C:/Users/Aditya/Documents/Default Project/frontend/backend/app/routers/auth.py#L191)

```python
code = f"{secrets.randbelow(1_000_000):06d}"
```

**Teacher ko kya bolna hai**:
> *"Sir, hum Python ka standard `random` module use nahi karte kyunki wo pseudo-random Mersenne Twister hota hai jo predictable hota hai. Hum Python ka standard `secrets` library use karte hain (`secrets.randbelow`), jo operating system ke cryptographic entropy pool se true secure random 6-digit number generate karta hai (`000000` to `999999`)."*

---

### B. OTP Kahan Store Hota Hai? (Database me ya Cache me?)
📂 File: [auth.py](file:///C:/Users/Aditya/Documents/Default Project/frontend/backend/app/routers/auth.py#L192-L203)

```python
set_value(
    f"otp:email:{recipient_email.lower()}",
    {"code": code, "attempts": 0},
    settings.OTP_EXPIRE_SECONDS,  # 300 seconds (5 minutes)
)
```

**Teacher ko kya bolna hai**:
> *"Sir, OTP ko hum PostgreSQL database me store nahi karte. Agar temporary OTP ko SQL database me daalein toh har request par disk I/O hoga aur table me dead tuples ka bloat create hoga. Isliye hum **Redis (In-Memory Key-Value Store)** use karte hain. Key format hai `otp:email:{user_email}` aur isme strict **TTL (Time-To-Live) 300 seconds (5 minute)** set kiya gaya hai. 5 minute poore hote hi Redis memory se ye key automatically destroy ho jati hai."*

---

### C. Rate Limiting (Brute-Force Attack Prevention):
📂 File: [auth.py](file:///C:/Users/Aditya/Documents/Default Project/frontend/backend/app/routers/auth.py#L145)

```python
if increment(f"ratelimit:otp:{payload.phone}", 300) > 5:
    raise HTTPException(429, "Too many OTP requests")
```

**Teacher ko kya bolna hai**:
> *"Sir, brute-force attacks rokne ke liye humne atomic rate-limiter lagaya hai. Agar koi bot ya user 5 minute ke andar 5 se zyada OTP requests bhejta hai, toh backend use `HTTP 429 Too Many Requests` throw kar deta hai."*

---

### D. OTP Match Kaise Hota Hai aur Replay Attack Kaise Rokte Hain?
📂 File: [auth.py](file:///C:/Users/Aditya/Documents/Default Project/frontend/backend/app/routers/auth.py#L217-L230)

```python
@router.post("/api/auth/reset-password")
def reset_password(payload: ResetPasswordIn, db: Session = Depends(get_db)):
    key = f"otp:email:{payload.email.lower()}"
    record = get_value(key)
    
    # Step 1: Check existence & expiration
    if not record or record.get("code") != payload.otp:
        raise HTTPException(400, "Invalid or expired OTP")
        
    # Step 2: User lookup
    user = db.query(models.User).filter(models.User.email == payload.email.lower()).first()
    if not user:
        raise HTTPException(404, "No account found for this email")
        
    # Step 3: Hash new password
    user.hashed_password = hash_password(payload.new_password)
    db.commit()
    
    # Step 4: IMMEDIATE INVALIDATION (Prevents Replay Attack)
    delete_value(key)
    return ok({"message": "Password updated successfully"})
```

**Teacher ko kya bolna hai**:
> *"Sir, jab user OTP submit karta hai:
> 1. Backend Redis se value fetch karta hai. Agar key expire ho chuki hai ya code match nahi karta, toh error throw hota hai.
> 2. Agar OTP match ho jata hai, toh hum turant `delete_value(key)` execute karte hain. Isse OTP single-use ban jata hai — agar attacker ne network traffic intercept bhi kar li, toh wo wahi OTP dubara reuse (Replay Attack) nahi kar sakta."*

---

## 4. "Email par Real OTP Kaise Jata Hai? Kaunsa Service Use Kiya Hai?"

### Kahan dikhana hai:
📂 File: [email_service.py](file:///C:/Users/Aditya/Documents/Default Project/frontend/backend/app/services/email_service.py#L14-L78)

```python
SMTP_HOST = "smtp.gmail.com"
SMTP_PORT = 587
SMTP_USER = "rsbvijit@gmail.com"
SMTP_PASSWORD = "sqnkxovwhnvffndf"  # Google App Password

def send_otp_email(to_email: str, otp_code: str, user_name: str = "Aditya Pathak") -> bool:
    msg = MIMEMultipart("alternative")
    msg["Subject"] = f"🔐 SunPower Portal OTP: {otp_code} for {user_name}"
    msg["From"] = f"SunPower Solar <{SMTP_USER}>"
    msg["To"] = to_email
    
    # Formatted responsive HTML email template
    msg.attach(MIMEText(html_content, "html"))

    server = smtplib.SMTP(SMTP_HOST, SMTP_PORT, timeout=15)
    server.ehlo()
    server.starttls()  # Upgrade connection to TLS 256-bit encryption
    server.ehlo()
    server.login(SMTP_USER, SMTP_PASSWORD)
    server.sendmail(SMTP_USER, [to_email], msg.as_string())
    server.quit()
    return True
```

**Teacher ko kya bolna hai**:
> *"Sir, humne Python ke built-in `smtplib` ke sath Gmail SMTP Gateway integrate kiya hai. Port 587 par `STARTTLS` handshake ke through 256-bit SSL/TLS encrypted tunnel banta hai. Humne Google 2FA App Password authenticate kiya hai jo bina browser login ke direct user ke email inbox par professional branded HTML OTP email deliver karta hai."*

---

## 5. "Razorpay Payment & Verification Kahan Implement Hai? Payment ke Baad Kya Automate Hota Hai?"

### A. Razorpay Order Creation:
📂 File: [operations.py](file:///C:/Users/Aditya/Documents/Default Project/frontend/backend/app/routers/operations.py#L258-L298)

```python
@router.post("/api/v1/orders/{order_id}/razorpay/create-order")
def create_razorpay_order(order_id: int, payload: RazorpayOrderCreateIn, db: Session = Depends(get_db)):
    client = razorpay.Client(auth=(settings.RAZORPAY_KEY_ID, settings.RAZORPAY_KEY_SECRET))
    amount_in_paise = int(amount * 100)
    rzp_order = client.order.create({
        "amount": amount_in_paise,
        "currency": "INR",
        "receipt": receipt_id,
        "notes": {"order_id": str(order.id), "customer_name": str(order.customer_name)}
    })
    return ok({"key_id": settings.RAZORPAY_KEY_ID, "razorpay_order_id": rzp_order["id"], ...})
```

---

### B. Cryptographic Signature Verification & Automated Database Actions:
📂 File: [operations.py](file:///C:/Users/Aditya/Documents/Default Project/frontend/backend/app/routers/operations.py#L301-L380)

```python
@router.post("/api/v1/orders/{order_id}/razorpay/verify")
def verify_razorpay_payment(order_id: int, payload: RazorpayVerifyIn, db: Session = Depends(get_db)):
    client = razorpay.Client(auth=(settings.RAZORPAY_KEY_ID, settings.RAZORPAY_KEY_SECRET))
    
    # Step 1: Verify HMAC SHA256 Signature
    client.utility.verify_payment_signature({
        "razorpay_order_id": payload.razorpay_order_id,
        "razorpay_payment_id": payload.razorpay_payment_id,
        "razorpay_signature": payload.razorpay_signature
    })

    # Step 2: Record Payment in PostgreSQL
    payment = models.Payment(order_id=order.id, amount=amount, method="RAZORPAY", reference=payload.razorpay_payment_id, status="PAID")
    order.paid_amount += amount
    order.balance_amount = max(0, order.total_amount - order.paid_amount)
    order.status = "CONFIRMED"
    db.add(payment)

    # Step 3: Automatic BoM Inventory Explosion & Deduction
    if not order.bom_deducted:
        breakdown = calculate(order.capacity_kw, order.system_type, db)
        for component in breakdown["items"]:
            inv_item = db.query(models.InventoryItem).filter(...).first()
            inv_item.stock_qty = max(0, inv_item.stock_qty - int(component["quantity"]))
        
        # Step 4: Schedule Installation Job & Assign Field Technician
        technician = db.query(models.Employee).filter(models.Employee.role == "TECHNICIAN").first()
        job = models.Installation(
            order_id=order.id, technician_id=technician.id, scheduled_date=date.today() + timedelta(days=3), status="SCHEDULED"
        )
        db.add(job)
        order.bom_deducted = True
        
    db.commit()
```

**Teacher ko kya bolna hai**:
> *"Sir, payment complete hote hi client frontend signature bhejta hai. Backend `RAZORPAY_KEY_SECRET` se HMAC-SHA256 hash verify karta hai. Signature verify hone par ek hi database transaction me 3 cheezein automate hoti hain:
> 1. `orders` table me status `CONFIRMED` hota hai aur `payments` table me transaction record hota hai.
> 2. `app/services/bom.py` call hota hai jo required Solar Panels, Inverter aur DC Cables ko warehouse inventory (`inventory_items`) se deduct karta hai.
> 3. `installations` table me 3 din baad ka field installation job create hokar certified technician assign ho jata hai."*

---

## 6. "BoM (Bill of Materials) Formulas Kahan Likhe Hain? PM Surya Ghar Subsidy Kaise Calculate Hoti Hai?"

### Kahan dikhana hai:
📂 File: [bom.py](file:///C:/Users/Aditya/Documents/Default Project/frontend/backend/app/services/bom.py#L63-L93)

```python
def subsidy_for(kw: Decimal, system_type: str) -> Decimal:
    """PM Surya Ghar residential DBT slabs matching national portal."""
    if system_type.upper().replace("-", "_") != "ON_GRID":
        return Decimal("0")
    if kw <= 1:
        return Decimal("30000")  # ₹30,000 for 1 kW
    if kw <= 2:
        return Decimal("60000")  # ₹60,000 for 2 kW
    return Decimal("78000")      # Flat ₹78,000 for 3 kW and above


def _template_quantity(template: models.BomTemplate, kw: Decimal) -> int:
    value = Decimal(template.quantity_per_kw or 0) * kw
    if value > 0:
        return math.ceil(float(value))
    return int(template.fixed_quantity or 0)
```

**Teacher ko kya bolna hai**:
> *"Sir, humne Government of India ki official **PM Surya Ghar: Muft Bijli Yojana** subsidy slabs code me embed ki hain: 1 kW par ₹30,000, 2 kW par ₹60,000 aur 3 kW ya usse upar flat ₹78,000 Direct Benefit Transfer (DBT) subsidy milti hai. BoM calculation me hardware formula per-kW basis par chalta hai, jaise 550W Tier-1 Mono PERC panels ke liye `ceil(capacity * 1.82)` modules calculate hote hain."*

---

## 7. "Frontend ka Routing aur Navigation Kahan Hai? Screen Kaise Switch Hoti Hai?"

### Kahan dikhana hai:
📂 File: [SunPowerApp.tsx](file:///C:/Users/Aditya/Desktop/odoofinal/frontend/components/SunPowerApp.tsx)
- **Lines 30–80**: Screen routing state:
  ```typescript
  type ActiveScreen = 
    | 'portal-dashboard' 
    | 'billing-payments' 
    | 'quotation-engine' 
    | 'site-survey-engineering' 
    | 'installation-dispatch' 
    | 'operations-analytics' 
    | 'warranty-desk' 
    | 'auth-portal';
  ```
- **Conditional Screen Rendering**:
  - `activeScreen === 'portal-dashboard'` ➔ Renders `<PortalDashboardScreen />`
  - `activeScreen === 'billing-payments'` ➔ Renders `<BillingPaymentScreen />`
  - `activeScreen === 'quotation-engine'` ➔ Renders `<QuotationEngineScreen />`
  - `activeScreen === 'site-survey-engineering'` ➔ Renders `<SiteSurveyScreen />`
  - `activeScreen === 'installation-dispatch'` ➔ Renders `<InstallationDispatchScreen />`

---

## 8. "Role-Based Access Control (RBAC) Kahan Hai? Customer ko Admin ka Data Kyun Nahi Dikh Raha?"

### A. Backend Route Protection (FastAPI Dependency):
📂 File: [security.py](file:///C:/Users/Aditya/Documents/Default Project/frontend/backend/app/security.py#L89-L98)

```python
def require_roles(*allowed: str):
    def dependency(user = Depends(get_current_user)):
        if user.role not in allowed:
            raise HTTPException(
                status_code=403,
                detail=f"Access denied. Requires one of roles: {', '.join(allowed)}",
            )
        return user
    return dependency

# Example usage in routers:
@router.get("/api/analytics/summary", dependencies=[Depends(require_roles("ADMIN"))])
```

---

### B. Frontend Role-Based Navigation & View Isolation:
📂 File: [AppShell.tsx](file:///C:/Users/Aditya/Desktop/odoofinal/frontend/components/AppShell.tsx#L80-L130)
- Customer role (`activeRole === 'Customer'`) ke liye navbar me sirf:
  - `My Solar`
  - `My Proposal`
  - `Invoices & Pay`
  - `Warranty & Help`
- Admin role ke liye: `Fleet Overview`, `CRM Leads`, `Operations`, `Dispatches`.
- Engineer role ke liye: `Site Feasibility & Roof Surveys`.
- Installer role ke liye: `Field Installations & Hardware Serials`.

---

## Summary Checklist (Before Entering Viva Room):

1. **Backend Server Running**:
   `http://localhost:8000/docs` (Swagger UI open karke teacher ko saare 40+ REST API endpoints dikha sakte hain).
2. **Frontend Dev Server Running**:
   `http://localhost:3000` (Customer login: `rsbvijit@gmail.com` / `demo2026`).
3. **pgAdmin 4 Ready**:
   `PostgreSQL 18` ➔ `Databases` ➔ `sunpower` (Table count: 21, Orders count: 223).
4. **Code Editor / IDE Tab Ready**:
   - `backend/app/models.py` (Schema)
   - `backend/app/security.py` (Password bcrypt & JWT)
   - `backend/app/routers/auth.py` (OTP & Login)
   - `backend/app/routers/operations.py` (Razorpay & BoM)
