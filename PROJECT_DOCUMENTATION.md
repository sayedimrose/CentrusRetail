# Centrus Retail ERP - Project Master Plan

Centrus Retail is a high-performance, enterprise-grade ERP system designed for the retail industry, ranging from small shops to large multi-national supermarkets. It provides end-to-end management of POS, supply chain, finances, human resources, and manufacturing.

## 1. Core Architecture
- **Backend**: Django (Python) with Django REST Framework (DRF).
- **Frontend**: Next.js 14+ (React) with TypeScript.
- **UI/UX**: Shadcn UI, Tailwind CSS, Lucide Icons.
- **Database**: PostgreSQL (for robust relational data and ACID transactions).
- **Caching/Queue**: Redis & Celery (for background tasks like payroll processing and reports).
- **Localization**: Multi-region setup (Saudi Arabia, UAE, India, etc.) using `i18n` and dynamic configuration.

## 2. Module Breakdown

### 🛒 Point of Sale (POS)
- **Sales & Returns**: Real-time sales, barcode scanning, refund handling.
- **Advanced Features**: Suspend/Resume transactions, global search for items.
- **Payments**: Multi-payment methods (Cash, Card, Loyalty Points, Gift Cards).
- **Compliance**: ZATKA QR (Saudi Arabia), local tax invoices (A4/Thermal).

### 📦 Inventory & Warehousing
- **Stock Management**: Real-time tracking, lot tracking, expiry alerts.
- **Logistics**: Internal transfers, warehouse allocation, multi-branch syncing.
- **Manufacturing/BOM**: Bill of Materials for bakeries/cake shops, consumable management.

### 👥 Human Resources & Payroll
- **Employee Lifecycle**: Recruitment, Interviews, Vacancy management.
- **Payroll**: Increments, Deductions, Incentives, GOSI (Saudi), Salary Disbursement.
- **Compliance**: Insurance tracking (types/expiry), National IDs, Document management.
- **Attendance**: Integration with biometric or portal-based entry.

### 💰 Accounting & Finance
- **General Ledger**: Chart of Accounts (COA), Journals, Vouchers (Payment/Receipt/Journal).
- **Receivables/Payables**: Customer/Vendor aging, statements, reconciliation.
- **Taxation**: Region-specific tax configurations (VAT, GST, etc.).
- **Budgeting**: Financial planning and cost center management.

### 🤝 CRM & Loyalty
- **Customer Profiles**: B2B and B2C segments.
- **Loyalty Program**: Points setup, manual allowance, redemption rules.
- **Marketing**: Promotions, coupons, and discounts.

## 3. Localization & Multi-Region
- **Dynamic Config**: Adapting currency, date formats, and tax laws based on user's region.
- **RBAC (Role Based Access Control)**: Granular permissions for IT, HR, Sales, Managers, etc. (C, R, U, D levels).

## 4. Technical Roadmap

### Phase 1: Foundation (Current)
- [ ] Initialize Django Backend structure.
- [ ] Initialize Next.js Frontend with Shadcn UI.
- [ ] Define shared Core Models (Users, Roles, Branches).
- [ ] Setup Authentication (JWT/Session).

### Phase 2: Core Modules
- [ ] Inventory Base (Items, SKU, Categories).
- [ ] Finance Base (COA, Ledger).
- [ ] POS MVP (Single counter).

### Phase 3: Advanced Modules
- [ ] HR & Payroll implementation.
- [ ] Manufacturing (BOM) & Sales Loyalty.
- [ ] Multi-region localization logic.

### Phase 4: Integration & Analytics
- [ ] WhatsApp/SMS/Email notifications.
- [ ] Advanced Reporting & Dashboards.
- [ ] Mobile App integration.
