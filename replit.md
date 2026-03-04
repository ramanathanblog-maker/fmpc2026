# FMPC 2026 — Conference Registration Portal

## Overview
Medical conference registration form for FMPC 2026 (Family Medicine & Primary Care Conference), Madurai, Tamil Nadu, September 25–27, 2026.

Phase 1 (complete): Full registration form, admin-managed dynamic tariff engine, coupon system, payment handoff page.

## Architecture

- **Frontend**: React (Vite) + TypeScript + TailwindCSS + shadcn/ui
- **Backend**: Node.js / Express
- **Database**: PostgreSQL (Drizzle ORM)

## Features

### Registration Form (6-step wizard)
1. **Basic Info** — Full Name (no prefixes: Dr./Mr./Mrs./Prof. or suffixes: MBBS/MD/PhD), Email, Mobile with country code
2. **Professional Details** — Medical Council Reg No, Parent State (all 37 states/UTs + International), Designation, Institute
3. **Address** — PIN code first (auto-fills City/District + State via Indian Postal API), State/UT dropdown, then Full Address textarea
4. **Accompanying Persons** — Adults (0–3) and Children <12 (0–2), prices pulled from DB per slab
5. **Membership & Category** — Membership status (AFPI/FFPAI shows conditional membership number), Slab (DB-driven, time-bound), Category with live member/non-member pricing, Registration Type (3 options)
6. **Fee Summary** — DB-calculated fee breakdown, coupon code engine, acceptance checkbox → save registration to DB → navigate to /payment

### Registration Types (3)
- Pro (Conference Only)
- Plus (Conference + Workshop)
- Workshop Only

### Name Validation
- Rejects prefixes: Dr., Mr., Mrs., Ms., Prof., Er., Rev., Capt., Col., Gen., Sir, Smt., Shri
- Rejects suffixes: MBBS, MD, MS, PhD, DGO, DCH, FRCS, FRCP, MCh, BDS, MDS, DM, DNB, etc.

### Dynamic Tariff Engine (Admin-configurable, DB-driven)
- **Time-bound slabs**: Each slab has start/end dates; the active slab is auto-selected by today's date
- **Per-category pricing**: Separate member and non-member prices per slab per category
- **Accompanying person pricing**: Adult and child rates per slab
- **Workshop pricing**: Workshop-only and workshop add-on prices per slab
- Member/non-member pricing is slab-based (not a flat discount)

### Coupon System (Admin-created)
- Admin creates coupons with: code, percent or flat discount, max uses, valid from/until dates
- Validation checks: is_active, date range, usage count vs max_uses
- Seeded codes: EARLYBIRD20 (20%), AFPI10 (10%), FLAT500 (₹500 flat)

### Admin Panel (/admin)
- **JWT-protected login gate**: POST /api/admin/login validates env credentials (ADMIN_USERNAME/ADMIN_PASSWORD) for superadmin, or DB-stored bcrypt users for sub-admins → returns 8h JWT; 401 on any API call → auto-logout
- **Tariffs tab**: Create/edit/delete time-bound slabs; set category prices, accompanying rates, workshop prices per slab
- **Coupons tab**: Create coupons with all parameters; toggle active/inactive; view usage progress; delete
- **Registrations tab**: View all submitted registrations; Approve / Reject actions for "Pending Verification" payments; Approval assigns NFMPC##### registration number
- **Users tab** (superadmin only): Create sub-admin accounts (bcrypt hashed passwords, stored in DB); delete sub-admins; sub-admins see all tabs except Users

### Payment Page (/payment)
- Placeholder page shown after registration submit
- Displays registration summary, fee breakdown, and total
- Payment gateway integration placeholder (Phase 2)

## Database Tables
- `users` — Sub-admin accounts (id UUID, username, bcrypt password, role, created_at)
- `tariff_slabs` — Time-bound pricing periods
- `category_tariffs` — Prices per category per slab (member + non-member)
- `accompanying_tariffs` — Adult/child prices per slab
- `workshop_tariffs` — Workshop-only and add-on prices per slab
- `coupon_codes` — Admin-created coupons with time limits and usage tracking
- `registrations` — Submitted registrations with payment status; includes `city` column for district/city from PIN lookup

## API Routes

### Public Routes (no auth required)
- `GET /api/tariffs/config` — Full tariff config for the active slab
- `GET/POST /api/tariffs/categories/:slabId` — Category prices (read only)
- `POST /api/calculate-fee` — Fee calculation
- `POST /api/apply-coupon` — Coupon validation
- `POST /api/registrations` — Submit registration
- `GET /api/registrations/:id` — Fetch single registration
- `POST /api/payment/create-order` — Create Razorpay order
- `POST /api/payment/verify` — Verify payment signature
- `POST /api/admin/login` — Get JWT token

### JWT-Protected Admin Routes (Bearer token required)
- `GET/POST/PUT/DELETE /api/tariffs/slabs` — Slab CRUD
- `GET/POST /api/tariffs/categories/:slabId` — Category prices (admin write)
- `GET/POST /api/tariffs/accompanying/:slabId` — Accompanying tariffs
- `GET/POST /api/tariffs/workshop/:slabId` — Workshop tariffs
- `GET/POST/PUT/DELETE /api/coupons` — Coupon CRUD
- `GET /api/admin/registrations` — All registrations list
- `PUT /api/admin/approve/:id` — Approve registration (assigns NFMPC##### reg number, sets paymentStatus=Verified, status=confirmed)
- `PUT /api/admin/reject/:id` — Reject registration (sets paymentStatus=Rejected, status=rejected)
- `GET /api/admin/users` — List all sub-admin users (superadmin only)
- `POST /api/admin/users` — Create sub-admin user with bcrypt password (superadmin only)
- `DELETE /api/admin/users/:id` — Delete sub-admin user (superadmin only)

## Key Files
- `client/src/pages/registration.tsx` — 6-step registration form
- `client/src/pages/admin.tsx` — Admin panel (tariffs + coupons + registrations)
- `client/src/pages/payment.tsx` — Payment handoff page
- `server/routes.ts` — All API routes with DB-driven tariff engine
- `server/storage.ts` — Drizzle ORM storage layer (DbStorage)
- `shared/schema.ts` — Drizzle schema + Zod form validation + constants

## Phase 2: Payment Integration (Complete)

### Payment Flow
1. Registration form submits → saves to DB → navigates to `/payment` (data in sessionStorage)
2. Payment page computes full fee: base tariff → coupon discount → pre-tax → 18% GST → convenience fee → total
3. **Convenience Fee Logic**:
   - `communicationState === "International"` OR `categoryOfMembership === "International Delegate"` → 5% of (pre-tax + GST)
   - All other Indian registrants → flat ₹190
4. "Pay Now" button → calls `POST /api/payment/create-order` → opens Razorpay checkout modal
5. On payment success → calls `POST /api/payment/verify` (HMAC SHA256 signature check) → updates DB → sends email → shows success screen

### Razorpay Integration
- Backend: `POST /api/payment/create-order` — creates Razorpay order in paise, stores orderId + fee components in DB
- Backend: `POST /api/payment/verify` — verifies HMAC SHA256 signature using crypto, updates payment status to "Pending Verification"
- Frontend: Razorpay checkout script loaded dynamically; modal opens without page redirect
- Failure: stays on /payment page with error toast
- Success: shows "Payment Successful" confirmation UI with reg number

### Email Automation (Nodemailer + Gmail)
- Triggered on successful payment verification (non-fatal if email fails)
- Subject: "Payment Received - FMPC 2026 Registration"
- HTML email: registration details table, payment reference, pending verification notice
- Uses `GMAIL_USER` and `GMAIL_APP_PASSWORD` env secrets

### New DB Columns (registrations table)
- `razorpay_order_id` — Razorpay order ID stored at order creation
- `gst_amount` — GST amount (18%)
- `convenience_fee` — Convenience fee (flat ₹190 or 5% international)
- `final_amount` — Total amount charged including all fees
- `payment_status` — Extended to 50 chars to hold "Pending Verification"

### New API Routes
- `GET /api/registrations/:id` — Fetch single registration
- `POST /api/payment/create-order` — Create Razorpay order
- `POST /api/payment/verify` — Verify payment signature, update DB, send email

### New Files
- `server/email.ts` — Nodemailer email service for payment confirmation

## Phase 3: JWT Admin Authentication (Complete)

### JWT Auth Architecture
- `POST /api/admin/login` validates credentials from `ADMIN_USERNAME` / `ADMIN_PASSWORD` env secrets
- Returns signed JWT (8h expiry, secret from `JWT_SECRET` env or hardcoded fallback)
- `verifyAdminToken` middleware checks `Authorization: Bearer <token>` header on all admin routes
- Returns 401 for missing, expired, or invalid tokens

### Frontend Token Handling
- `AdminContext` provides `{ token, onUnauthorized }` to all sub-components
- `useAdminApi()` hook returns `authedFetch(url)` and `authedRequest(method, url, data)` that inject `Authorization: Bearer <token>` automatically
- 401 response from any admin API call → calls `onUnauthorized()` → clears token → shows login form
- Logout: clears token from React state + clears TanStack Query cache

### Approve / Reject Registrations
- `PUT /api/admin/approve/:id` → sets `paymentStatus = "Verified"`, `status = "confirmed"`
- `PUT /api/admin/reject/:id` → sets `paymentStatus = "Rejected"`, `status = "rejected"`
- Approve/Reject buttons only shown for registrations with `paymentStatus = "Pending Verification"`
- Action buttons are color-coded: green for Approve, red for Reject
- `storage.updateRegistrationStatus(id, paymentStatus, status)` added to DbStorage

## Phase 4: Improvements (Complete)

### Address Step Reorder & City Autofill
- Step 3 field order changed to: PIN code → City/District → State → Full Address
- PIN code lookup now also autofills `city` field from `District` field in Indian Postal API response
- `city` column added to `registrations` table and passed in registration payload
- Toast message updated: "City: [District], State: [State]"

### Deferred Registration Number
- `NFMPC#####` registration number is NOT assigned at form submit time
- Assigned only when admin approves the registration (`PUT /api/admin/approve/:id`)
- Payment success screen no longer shows reg number; shows "Pending Verification" with note that ID will be assigned after admin approval

### Admin User Management
- New `users` DB table stores sub-admin accounts (id UUID, username, bcrypt password, role)
- Superadmin (env credentials) can create, list, and delete sub-admin users via the Users tab
- Sub-admin users stored with bcrypt-hashed passwords (10 rounds)
- Login endpoint checks env credentials first (superadmin), then DB users with bcrypt compare
- JWT payload now includes `username` and `role` fields
- `AdminContext` updated to include `username` for frontend role-checking
- Users tab only visible when `loggedInUsername === SUPERADMIN_USERNAME` (env-based check)
- Sub-admins see all other tabs (Tariffs, Coupons, Registrations) but not Users tab

## Next Phases (Planned)
- Phase 5: Analytics dashboard, delegate export (CSV/PDF), QR code badges
- Phase 6: Accommodation booking integration, bulk email notifications
