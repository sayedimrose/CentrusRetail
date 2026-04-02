# Centrus Retail ERP - Project Master Plan

Centrus Retail is a high-performance, enterprise-grade ERP system designed for the retail industry, ranging from small shops to large multi-national supermarkets. It provides end-to-end management of POS, supply chain, finances, human resources, and manufacturing.

## 1. Core Architecture
- **Backend**: Django (Python) with Django REST Framework (DRF).
- **Frontend**: Next.js 14+ (React) with TypeScript.
- **UI/UX**: Shadcn UI, Tailwind CSS, Lucide Icons.
- **Database**: MySQL 8.0+ (for high-throughput transaction processing & consistency).
- **Caching/Queue**: Redis & Celery (for background tasks like payroll processing and reports).
- **Localization**: Multi-region setup (KSA, GCC, Turkey, India, Pakistan, Nepal, etc.) using `i18n` and dynamic configuration.

## 2. Module Breakdown

### 🛒 Sales & Operations (360° Retail)
- **Omni-channel Sales**: POS (Offline/Online), E-commerce sync, B2B/B2C invoicing.
- **Promotion & Discount Engine (Advanced)**: 
    - **Quantity-Based**: Buy 1 Get 1, Buy 5 Get 1, Tiered pricing (e.g., 1 for 20 SAR, 5 for 15 SAR/ea).
    - **Combo & Bundles**: Special pricing when Item A + Item B are purchased together.
    - **Invoice Thresholds**: Discount applied if total bill >= X SAR (e.g., specific item price drop).
    - **Loyalty-Linked**: Personalized offers based on Membership Tier (Gold/Silver/Bronze) or Points balance.
    - **Scheduled Promos**: Happy hours, weekend deals, and flash sales.
- **Aggregator Management**: Integration models for delivery apps (Talabat, Hungerstation, etc.) and commission tracking.
- **Compliance**: ZATKA Phase 2 (KSA), GST (India), and VAT (others).

### 📦 Supply Chain & Production (Intelligent)
- **Inventory & Logistics**: Batch/Lot tracking, expiry management, warehouse allocation.
- **Item Classification (Multi-Purpose)**:
    - **Resale**: Standard stock for customers.
    - **Consumables**: Internal usage (cleaning, stationery, etc.).
    - **Production (BOM)**: Raw materials for Bakery/Kitchen manufacturing.
    - **Capital/Repair**: Construction items for branch maintenance.
    - **Gift/Promotion**: Items purchased specifically for giveaways or rewards.
- **Advanced Sourcing (Multi-Vendor Matrix)**:
    - One item linked to multiple vendors with separate costings and lead times.
    - Vendor-specific item codes and sharing rules.
- **Barcode Mask System**: Parsing smart barcodes (e.g., weight-embedded or price-embedded barcodes from scales).
- **Inter-branch Transfers (IBT)**: Moving stock between locations with automated transit tracking.
- **Procurement**: Vendor portals, supplier rebates, purchase orders, and receiver roles.

### 👥 Human Resources & Internal Affairs
- **Lifecycle Management**: From Interviews/Vacancies to Exit interviews.
- **Payroll & Deductions**: Localized GOSI (KSA), National Address, Insurance management (types/expiry).
- **Incentives & KPI**: Department-level targets (Sales, Logistics, HR, etc.).

### 🔍 Audit & Intelligence (Operations Control)
- **Inventory Intelligence**:
    - **Discrepancy Analysis**: "Ordered more, sold less" vs "Ordered less, sold more" reports.
    - **Loss & Adjustment**: Tools to track extra/missing stock, identify loss sources, and document adjustment reasons (What, Why, How).
    - **Back-order Management**: Auditors can flag and send back-orders/stock-alerts directly to branch managers and teams.
- **Universal Audit Logging**:
    - **Change Tracking (Diffs)**: Record "Who, When, Where, Which Field, Old Value -> New Value, Method (API/UI)".
    - **Configurable Logging**: Admins can "Turn On/Off" detailed logging for specific modules to optimize performance.
- **Financial Auditing**: Verification of receiver entries vs supplier invoices, bank reconciliation, and COA integrity.

### 🚀 Automation & Job Management
- **Scheduled Tasks**: Periodic jobs for daily closing, auto-posting vouchers, PO follow-ups, and inventory re-ordering.
- **Manual Triggers**: Users can trigger specific sync or processing jobs (e.g., "Run Payroll Now").
- **System Hooks**: Automated reactions to events (e.g., "If Sales >= X, alert Branch Manager").

### 💰 Finance & Corporate Control
- **Ledgers & COA**: Multi-currency, multi-store financial consolidation.
- **Petty Cash & Expense Control**: Management of daily utility bills (rent, loss, other income).
- **Asset Management**: Tracking company assets (IT equipment, vehicles, kitchen machinery).
- **Audit Logs & Security**: Comprehensive tracking of every action in every module (Postings, edits, deletes).

### 🤝 CRM & Loyalty
- **Customer Profiles**: B2B and B2C segments.
- **Loyalty Program**: Points setup, manual allowance, redemption rules.
- **Marketing**: Promotions, coupons, and discounts.

## 3. Global Compliance & Localization (Regional Ready)
- **Automatic Configurator**: Dynamic loading of tax rules, accounting standards (IFRS/GAAP), and languages based on the "Deployment Region".
- **Regional Standards Matrix**:
    - **Saudi Arabia (KSA)**: ZATKA Phase 2 (E-invoicing), VAT (15%), GOSI (HR), IFRS. Language: Arabic/English.
    - **United Arab Emirates (UAE) / GCC (Kuwait, Bahrain, Qatar)**: VAT (5%), IFRS, Labor Law compliance. Language: Arabic/English/Urdu/Hindi/Tagalog.
    - **Turkey**: KDV (VAT), IFRS, localized Tax compliance. Language: Turkish/English.
    - **India**: GST (Goods & Services Tax) with auto-GSTR reporting, TDS/TCS, Ind AS (IFRS-aligned). Language: English/Hindi/Bangla.
    - **Nepal**: VAT (13%), IFRS-aligned reporting. Language: Nepali/English/Hindi.
    - **USA / Canada**: US GAAP, State/Provincial Sales Tax, Payroll tax compliance. Language: English/French/Spanish.
    - **Germany / EU**: IFRS & Local HGB, VAT (USt), GDPR Data Privacy compliance. Language: German/English/French.
    - **Pakistan / Bangladesh**: Local Sales Tax (FBR/NBR), IFRS, localized Labor laws. Language: Urdu/Bangla/English.
- **Multi-Language Engine**: Full system-wide translation (RTL/LTR) for Arabic, English, Hindi, Bangla, Turkish, Nepali, German, French, Urdu, and more.
- **Dynamic Accounting Layers**: Ability to switch between **IFRS** and **GAAP** reporting structures at the General Ledger level.
- **Timezone/Currency**: UTC storage with regional display (SAR, INR, USD, EUR, etc.) and localized date/calendar (Gregorian/Hijri).

## 4. Permission System (Advanced RBAC)
- **Roles**: Admin, IT Support, Branch Manager, Cashier, HR, Accountant, Logistics.
- **Promotion Control**: Dedicated permissions for creating, approving, and enabling active discounts to prevent fraud.
- **Grant-Level Permissions**: C, R, U, D on each action and individual field access if required.
- **Permission Sets**: Reusable permission templates for fast onboarding.
- **Audit Logs**: Comprehensive tracking of every modification (who, what, when).

## 5. Technical Roadmap (Refined)

### Phase 1: Foundation (In-Progress)
- [x] Create project documents (Master Plan, Structure, Design, Site Map).
- [x] Initialize Django Backend & MySQL (`centrus_retail_db`).
- [x] Initialize Next.js Frontend (Shadcn + RTL + Offline Ready).
- [ ] Define shared Core Models & RBAC logic.
- [ ] Set up Authentication (JWT).

### Phase 2: Core Modules
- [ ] Inventory Management (Multilingual Items, BOM, Warehouse).
- [ ] Finance Foundation (Multi-currency COA, Ledger entries).
- [ ] POS MVP (Thermal printing support for Arabic/English, Scanning).

### Phase 3: Advanced Modules
- [ ] HR & Payroll (GOSI, Insurance, localized salary deductions).
- [ ] Customer Loyalty & Points (Redemption workflows).
- [ ] Manufacturing (Consumables tracking, Cake shop BOM).

### Phase 4: Integration & Analytics
- [ ] WhatsApp/SMS/Email notifications (Localized templates).
- [ ] BI Dashboards for Management.
- [ ] Mobile App integration.
