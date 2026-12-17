# InventoryX — Smart Inventory & Vendor Procurement Platform

> **Tagline:** *Smart Inventory. Smarter Procurement.*  
> **Product Description:** High-performance, production-ready inventory management and smart vendor procurement platform designed for a single retail enterprise with independently managed, isolated vendor partners.

---

## 1. System Architecture & Scope

InventoryX is architected around **strict real-world retail workflows** rather than a generic SaaS mockup or unconstrained marketplace:

- **Single-Shop Ownership:** Designed for ONE shop and ONE primary Shop Owner. Shop name defaults to `"My Shop"` and is fully configurable in database settings via authorized Shop Profile. Software branding (*InventoryX*) is strictly separated from shop branding.
- **Dedicated Isolated Vendors:** Independent vendor accounts with row-level security and strict query/mutation isolation. Vendors only ever see their own products, offers, and purchase orders.
- **No POS / Billing Module:** Sales information is entered via an atomic **Manual Sales** entry form that validates stock availability, calculates gross profit, and logs immutable stock movements.
- **Physical Goods Receiving Invariant:** PO dispatch or acceptance **never** increases shop stock. Stock strictly increments upon verified, inspection-based Goods Receiving (with full support for partial deliveries and discrepancy tracking).
- **Explainable Smart Procurement Engine:** Demand-aware algorithmic ranking with explainable factor scores (speed, unit cost, quality, and vendor reliability).

```
                      +---------------------------------------+
                      |       InventoryX Web Application      |
                      |   React 19 + TypeScript + Vite + CSS   |
                      +-------------------+-------------------+
                                          |
                        HTTPS / REST APIs | (/api/v1/...)
                                          v
                      +-------------------+-------------------+
                      |      Django 5.1 REST Framework        |
                      | Service-Layer Business Operation Architecture |
                      +-------------------+-------------------+
                                          |
                +-------------------------+-------------------------+
                |                                                   |
                v                                                   v
+-------------------------------+                   +-------------------------------+
|     PostgreSQL / SQLite       |                   |         Celery + Redis        |
| Normal Normalization, Rel. FK |                   | Background Jobs, Retry Queues |
| Decimal Money, Audit Logs     |                   | Email Notifications           |
+-------------------------------+                   +-------------------------------+
```

---

## 2. Technology Stack

### Frontend
- **Framework:** React 19 with strict TypeScript checking.
- **Build Tool:** Vite with `@tailwindcss/vite`.
- **Styling:** Modern Tailwind CSS with custom design tokens, dark system admin mode, and clean light dashboard mode.
- **Routing:** React Router v7 with role-based `ProtectedRoute` guards.
- **State & Data Fetching:** TanStack React Query + typed API client (`src/lib/api.ts`).
- **Data Visualization:** Recharts for sales run-rates, gross margin trends, and category distribution.
- **Icons:** Lucide React.
- **Notifications:** Maintained in-app toast notification system.

### Backend
- **Framework:** Python 3.13 + Django 5.1 + Django REST Framework.
- **Authentication:** Custom User model (`apps.accounts.User`) with Token & HttpOnly cookie compatibility, rate limiting, and 24h invitation / 4h password reset token hashing.
- **Database:** PostgreSQL (production) with dynamic `dj-database-url` and portable SQLite dev fallback.
- **Background Tasks:** Celery + Redis message broker.
- **Testing:** Pytest with `pytest-django`.

---

## 3. Principal Roles & Credentials

For verified local testing and demonstration, use the following pre-configured credentials:

| Role | Email | Password | Primary Route | Description |
| :--- | :--- | :--- | :--- | :--- |
| **Shop Owner** | `owner@inventoryx.local` | `OwnerPass2026!` | `/owner/dashboard` | Full control over inventory, manual sales, procurement, and vendors. |
| **System Admin** | `admin@inventoryx.local` | `AdminPass2026!` | `/admin/health` | System diagnostics, database latency, audit trails, and error logs. |
| **Demo Vendor** | `apex@example-supplier.com` | `VendorDemo2026!` | `/vendor/dashboard` | Isolated vendor portal: listings, offers, PO responses, and dispatch. |

*(Note: In addition to Apex, over 50 synthetic vendors are seeded, e.g., `vendor13@example-supplier.com` through `vendor55@example-supplier.com` with `VendorDemo2026!`)*.

---

## 4. Quickstart Guide (Local Development)

### Prerequisites
- Python 3.11+ (Python 3.13 tested)
- Node.js 18+ (Node 24 tested)
- Git

### Step 1: Backend Setup
```bash
# Navigate to backend directory
cd backend

# Create and activate virtual environment
python -m venv venv
# On Windows:
.\venv\Scripts\activate
# On Linux/macOS:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Run migrations
python manage.py migrate

# Bootstrap initial Shop Owner, System Admin, Shop Profile ("My Shop"), and Categories
python manage.py bootstrap_system

# Seed 50+ Synthetic Vendors, 1,700+ Catalogue Listings, and baseline sales
python manage.py seed_demo_vendors

# Verify seeded dataset integrity
python manage.py verify_demo_data

# Start backend development server (http://127.0.0.1:8000)
python manage.py runserver 127.0.0.1:8000
```

### Step 2: Frontend Setup
```bash
# In a new terminal, navigate to frontend directory
cd frontend

# Install dependencies
npm install --legacy-peer-deps

# Run type check and production bundle verification
npm run build

# Start frontend development server (http://127.0.0.1:5173)
npm run dev -- --host 127.0.0.1
```

---

## 5. Smart Procurement: The Three Menus

Under `/owner/smart-procurement`, the Shop Owner has access to three dedicated procurement interfaces:

1. **AI Vendor Comparison:**
   - Select any product variant needing restock.
   - Computes 7-day and 30-day sales velocity, stockout risk, and days of stock remaining.
   - Demand-aware scoring weights:
     - *High Demand:* Delivery speed (45%), Total cost (25%), Quality (20%), Reliability (10%).
     - *Low Demand:* Total cost (50%), Quality (25%), Delivery speed (15%), Reliability (10%).
   - Generates human-readable, data-backed rationale explanations.
2. **New & Trending Products:**
   - Discover products offered by vendors that are not currently stocked in the shop or flagged with verified trend demand.
3. **All Vendors Catalogue:**
   - Search across all 55 active vendors and 1,700+ products with price, lead time, and brand filters.

---

## 6. Purchase Order & Receiving Lifecycle

1. **Owner issues PO** with specified variant, quantity, and unit price. PO status transitions to `SUBMITTED`.
2. **Vendor logs into Vendor Portal (`/vendor/orders`)**:
   - Accepts order (`ACCEPTED`).
   - Rejects order (`REJECTED`).
   - Proposes revised price or delivery schedule (`REVISION_PROPOSED`).
3. **Owner reviews proposed revision** (if applicable) and accepts or cancels.
4. **Vendor records dispatch** (`DISPATCHED` or `PARTIALLY_DISPATCHED`) with carrier and tracking reference.  
   *(Notice: Shop inventory does NOT increase at this step).*
5. **Owner physically receives and verifies goods (`/owner/purchase-orders`)**:
   - Enters verified received quantities.
   - Physical shop stock atomically increments.
   - An immutable Goods Receipt record (`GR-XXXXXX`) and Stock Movement audit entry are generated.

---

## 7. Automated Testing Suite

All tests can be executed via pytest:

```bash
cd backend
.\venv\Scripts\pytest -v
```

### Verified Test Suites:
- `apps/accounts/tests.py`:
  - `test_owner_login_success`: Validates token issuance and role detection.
  - `test_invalid_credentials_rejected`: Validates brute-force security logging.
  - `test_vendor_invitation_lifecycle`: Validates SHA-256 token hashing, 24h expiration, and single-use consumption.
  - `test_expired_invitation_rejected`: Validates rejection of expired tokens.
  - `test_role_permission_enforcement`: Proves vendors and admins cannot cross-access unauthorized resources.
- `apps/inventory/tests.py`:
  - `test_manual_sale_reduces_stock_atomically`: Verifies row locking, atomic stock decrement, and gross margin tracking.
  - `test_insufficient_stock_sale_rejected`: Proves negative stock is impossible.
  - `test_stock_adjustment_creates_audit_log`: Verifies mandatory adjustment reasons and user attribution.
  - `test_low_stock_notification_triggered`: Verifies automated stock alert generation.
- `apps/procurement/tests.py`:
  - `test_po_dispatch_does_not_increase_stock`: Critical invariant proving dispatch never alters stock.
  - `test_verified_receiving_increases_stock`: Proves stock increments exclusively on verified inspection.
  - `test_vendor_data_isolation`: Proves Vendor A cannot read, respond to, or dispatch Vendor B's orders.

---

## 8. Production Docker Deployment

A full multi-container Docker Compose configuration is provided:

```bash
# Build and launch PostgreSQL, Redis, Django Backend, Celery Worker, and Nginx Frontend
docker compose up --build -d

# Verify health status of all containers
docker compose ps
```

### Services Deployed:
- `db`: PostgreSQL 16 Alpine with container healthcheck.
- `redis`: Redis 7 Alpine with ping healthcheck.
- `backend`: Gunicorn production WSGI server (port 8000).
- `celery_worker`: Asynchronous background task consumer.
- `frontend`: Multi-stage build served through Nginx (port 80) reverse-proxying `/api/` to backend.

---

## 9. Security & Observability Runbook

- **Database Backup:**
  ```bash
  pg_dump -h $DB_HOST -U $DB_USER -d $DB_NAME -F c -b -v -f /backups/inventoryx_$(date +%F).dump
  ```
- **Database Restore:**
  ```bash
  pg_restore -h $DB_HOST -U $DB_USER -d $DB_STAGING_NAME -v /backups/inventoryx_latest.dump
  ```
- **System Admin Diagnostics:**  
  Live health status, database ping latency, and failed email tracking are exposed to authorized System Admins at `/admin/health`.
- **Audit Trails:**  
  Every sensitive mutation (manual sale, stock adjustment, goods receipt, invitation) is logged to the immutable `AuditLog` table and viewable at `/admin/audit-logs`.

---

© 2026 InventoryX. Smart Inventory. Smarter Procurement.
