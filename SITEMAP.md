# Centrus Retail ERP - Enterprise Global Sitemap

This document serves as the authoritative hierarchical architecture for the Centrus Retail ERP. It is designed to provide 360-degree observability and operational control across all enterprise departments, perfectly suited for multi-national retail chains and manufacturing hubs.

---

## 🏗️ 1. CORE INTELLIGENCE & INFRASTRUCTURE
The foundation of the ERP, providing global settings and real-time observability.

### **1.1 Global Dashboard & Executive Insights**
- **Operations Explorer**: Real-time sales vs target monitoring (KPIs).
- **Financial Pulse**: Cash flow, P&L (IFRS/GAAP view).
- **Supply Chain Vitals**: Low stock alerts, Expiry trackers, Multi-branch performance comparisons.
- **Store Switcher**: Seamless multi-tenant store navigation.

### **1.2 Global Configuration & Regional Compliance**
- **Country Configurator**: Dynamic localized settings (KSA, UAE, Kuwait, Bahrain, Qatar, Turkey, India, Pakistan, Nepal, US, Canada, EU).
- **Standards Hub**: Selectable compliance (ZATKA, GST, VAT, KDV, IFRS, GAAP).
- **Language & Cultural Engine**: Arabic (RTL), English (LTR), Turkish, Nepali, Hindi, German, etc.
- **Barcode & Label Masking**: Advanced intelligent barcode parsing for weighing scales/POS.

---

## 🛒 2. RETAIL & SALES ECOSYSTEM (OMNI-CHANNEL)
A high-performance transaction system for POS terminals and global e-commerce.

### **2.1 Point of Sale (POS) High-Speed Hub**
- **Counter Operations**: Scan/Search, Suspend/Resume, Suspend transactions, Item-level or Invoice-level discounts.
- **Advanced Promotions**: 
    - Quantity deals (BOGO, B5G1, Tiered pricing).
    - Combo bundles (Product A + Product B combo).
    - Invoice-level thresholds (Invoice >= 100 SAR special drops).
- **Payments & Returns**: Multi-method (Cash, Card, Loyalty, Gift Cards), partial/full returns.

### **2.2 Sales Fulfillment & Compliance**
- **Transaction History**: Real-time audit of every sale, refund, and ZATKA/VAT logs.
- **E-commerce & Aggregator Bridge**: Native integrations for Talabat, Hungerstation, Deliveroo (Orders & Commissions & Settlements).
- **B2B / Wholesale Sales**: Pro-forma invoices, Bulk credit terms, Customer ledger entries.

---

## 📦 3. SUPPLY CHAIN, WAREHOUSING & PRODUCTION
Complex logistics management from vendor procurement to final shelf-stock.

### **3.1 Inventory Intelligence Center**
- **Unified Product Catalog**: Categorized by purpose (Resale, Consumables, Production raw-mats, Construction/Repairs, Gifts/Promos).
- **Advanced Warehouse Hub**: Multi-bin management, Lot/Serial tracking, Temperature/Expiry alerts.
- **Inter-branch Transfers (IBT)**: Request → Approval → Transit Tracking → Receipt (GRN).

### **3.2 Procurement & Vendor Ecosystem**
- **Multi-Vendor Cost Matrix**: Link one item to multiple vendors with separate costs, lead times, and vendor-item codes.
- **Purchasing Cycles**: LPO Creation → Vendor Approval → Receiving (Scan-to-Receive) → Auto-Voucher posting.
- **Supplier Rebates**: Track and calculate vendor rebates and performance.

### **3.3 Manufacturing & Production (BOM)**
- **Production Hub**: Bakery/Kitchen/Production orders, Auto-deducting raw materials based on BOM.
- **Wastage & Consumption**: Tracking raw material loss vs produced output.

---

## 👥 4. HRMS & INTERNAL AFFAIRS
Comprehensive workforce management with regional legal compliance.

### **4.1 Employee Lifecycle Manager**
- **Personnel Central**: Digital files (Passport, ID, Insurance, National Address).
- **Recruitment Suite**: Vacancy → Interviews → Offer Letter → Onboarding.
- **Internal Affairs**: Insurance expiry alerts, GOSI/Labor Law tracking per region.

### **4.2 Payroll & Compensation**
- **Dynamic Payroll Engine**: Auto-deductions, Increments/Decrements, Incentives/KPI linked payouts.
- **In-country Processing**: WPS (UAE), SIP (KSA/GCC banking), Localization for India/EU tax.

---

## 💰 5. FINANCE, ACCOUNTING & CORPORATE AUDIT
The financial backbone, supporting complex multinational standards.

### **5.1 Financial Control & G/L**
- **Adaptive Ledger**: IFRS and GAAP reporting layers on a single Chart of Accounts (COA).
- **Journal & Vouchers**: Auto-vouchers from Sales/Purchase vs Manual Postings with Full Audit Logs.
- **Banking & Reconciliation**: Bank statement importers, Bank-to-Cash reconciliation, Credit Card clearing.
- **A/R & A/P Management**: Vendor/Customer aging, PDCs (Post Dated Checks), Multi-currency settlements.

### **5.2 Taxation & Auditing**
- **Global Tax Hub**: VAT/GST/TDS auto-calculators and filing summary exports.
- **Petty Cash Control**: Multi-department petty cash flows and expense verification.

---

## 🔍 6. AUDIT, VISIBILITY & AUTOMATION
360-degree observability and background task orchestration.

### **6.1 Intelligence & Discrepancy Audits**
- **Operational Auditing**: "Ordered more/Sold less" analysis, Stock missing/Adjustment tools (Who/What/Why/How).
- **Global Action Logs**: Universal audit search (Detailed field-level Diffs, Old value vs New value).
- **Back-order Automation**: Auto-flagging delays to Branch Managers and Auditors.

### **6.2 Automation & Job Scheduler**
- **Enterprise Task Manager**: Create, schedule, and run periodic jobs for any module (PO, Sales, Postings).
- **System Job Logs**: Monitor every background worker and system-level task.

### **6.3 System Administration (IT Control)**
- **Identity Orchestrator**: Users, Multi-factor auth (MFA), Granular Permission Sets, Custom Role builder.
- **UI & System Preferences**: Barcode masking rules, QR signature setup, Localized Email/SMS templates.

---

## 📊 7. STRATEGIC BI & DATA HUB
Advanced data visualizations for decision-makers.
- **Sales Performance BI**: Comparative store analytics.
- **Financial Consolidation**: Multi-region group reporting.
- **Predictive Inventory**: Seasonal stock requirement AI.
