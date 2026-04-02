# Centrus Retail ERP - Global Enterprise Sitemap

This document defines the high-level functional architecture for the Centrus Retail ERP, incorporating professional-grade operational modules for Retail, CRM, Procurement, Manufacturing, Finance, and Advanced System Security.

## 1. CRM & Retail Engagement (Customer Hub)
*Strategic customer relationship management and front-of-house sales.*

*   **POS Terminal Hub** (Touch-optimized store experience, multiple payment modes, and integrated cashier security)
*   **Customer Master Cards** (Deep profile management: contact details, credit limits, and loyalty tracking)
*   **Customer Segmentation** (Categorizing customers by behavior: High-Value, Frequent, Inactive for targeted marketing)
*   **Loyalty & Reward Engine** (Management of points, redemption tiers, gift vouchers, and digital wallets)
*   **Omni-channel Support Hub** (Integrated WhatsApp/SMS notifications for receipts, orders, and promotions)
*   **Customer Ticketing (Service Desk)** (Managing customer complaints, returns, and service requests with SLA tracking)
*   **Sales Quotes & Proformas** (Drafting commercial offers and temporary quotes before order conversion)
*   **Sales Orders & Deliveries** (Managing back-orders, delivery bookings, and fulfillment statuses)
*   **Sales Return & Credit Memos** (Processing returns, quality control, and financial refunds)
*   **CRM Analytics** (RFM analysis: Recency, Frequency, Monetary tracking to predict customer churn)

## 2. Strategic Procurement & Sourcing (Inbound Hub)
*Advanced purchasing lifecycle and vendor performance management.*

*   **Vendor Master Cards** (Supplier data: tax IDs, lead times, and preferred currencies)
*   **Purchase Requisitions (PR)** (Internal requests for stock/services before a formal PO is created)
*   **Requests for Quote (RFQ)** (Inviting bids from multiple suppliers to select the best price/quality ratio)
*   **Vendor Price Catalogs** (Importing and tracking supplier price lists to ensure billing accuracy)
*   **Purchase Orders (PO)** (Committing to inbound goods, tracking arrival dates, and partial shipments)
*   **PO Approval Workflow** (Hierarchical approval system based on PO value or department budget)
*   **Purchase Invoices** (Final recognition of vendor liability and landing cost calculations)
*   **Vendor Ledger & AR Reconciliation** (Managing payables, settlements, and debit memo adjustments)
*   **Vendor Performance Scoring** (Automatic rating of suppliers based on lead-time accuracy and price consistency)

## 3. Inventory & Logistics (SCM Hub)
*High-precision stock control across multiple warehouses and shelf locations.*

*   **Item Master Hub** (Universal SKU data: barcodes, multiple dimensions, VAT groups, and cost matrices)
*   **Item Ledger Entries** (The central audit log for every single stock intake, sale, and movement)
*   **Bin & Shelf Management** (Defining aisle/shelf locations for precise stock positioning in warehouses)
*   **Replenishment Worksheets** (Automated stock ordering based on safety stock, lead times, and max/min levels)
*   **Transfer Orders** (Controlled movement of stock between stores, branches, and central warehouses)
*   **Physical Inventory / Stocktaking** (Cyclic counts, physical verification, and discrepancy reconciliation)
*   **Damage & Expiry Tracking** (Managing shelf-life alarms, quarantining damaged stock, and write-off logs)
*   **Stockkeeping Units (SKUs)** (Tracking the same item's performance and levels per specific location)
*   **Inbound & Outbound Gates** (Logging vehicle arrivals, departures, and physical goods verification)

## 4. Manufacturing & Assembly (Production Hub)
*Processing materials into finished retail goods (e.g., bakeries or packaging sections).*

*   **Bills of Materials (BOM)** (Recipes and formulas for assembled or processed products)
*   **Production Orders** (Scheduling and executing the manufacturing of items from raw materials)
*   **Consumption & Output Journals** (Recording raw material use and finished goods production output)
*   **Manufacturing Costing Rolls** (Automatic calculation of standard costs based on material/labor inputs)

## 5. Financial Management (Finance Hub)
*Structural accounting compliant with local and international standards (VAT, IFRS).*

*   **Chart of Accounts (COA)** (The structural ledger hierarchy of the entire business)
*   **General Ledger (GL) Hub** (The central source of truth for all postable financial transactions)
*   **Journal Entries** (Manual ledger postings, period closing entries, and reconciliation adjustments)
*   **Tax Control Hub (VAT/GST)** (Setting regional tax rates and generating government-ready tax files)
*   **Banking & Reconciliation** (Managing multiple bank accounts, petty cash, and statement matching)
*   **Fixed Asset Register** (Tracking company property, vehicles, and furniture along with depreciation)
*   **Cash Flow & Budgeting** (Liquidity projections and department-wise budget tracking)
*   **Inter-Company Postings** (Managing financial transactions between different legal entities or branches)

## 6. HR, Payroll & Workforce
*Operational management of staff and payroll processing.*

*   **Employee Master** (Contracts, legal documents, contact info, and emergency details)
*   **Attendance & Rota** (Shift management, biometric logs, overtime, and time-sheets)
*   **Payroll Engine** (Salary calculation, deductions, allowance management, and bank transfer files)
*   **Employee Self-Service (ESS)** (Gateway for staff to request leaves and view payslips online)
*   **Asset Assignment** (Tracking company tools/vehicles assigned to specific staff members)

## 7. BI, Analytics & Report Builder
*Universal data extraction and strategic reporting.*

*   **Standard Report Library** (Pre-built Sales, Purchase, Inventory, and Finance reports)
*   **Dynamic Report Builder** (Ad-hoc query tool for creating custom data views and export schemas)
*   **Executive KPI Dashboards** (Real-time revenue, stock turnover, and net margin visualization)
*   **Discrepancy Reporting** (Highlighting abnormal activities like negative stock or price overrides)

## 8. Security & System Governance (Technical Hub)
*Critical infrastructure, forensic auditing, and security controls.*

*   **User & Session Management** (Control of active logins, remote terminal sessions, and multi-factor auth)
*   **RBAC Security Groups** (Defining fine-grained permissions for each module and action)
*   **Forensic Audit Trail** (Extremely deep logging: 'Who modified which specific field, from which IP, and at what millisecond?')
*   **Investigation Dashboard** (Specialized tool for investigating suspicious transaction patterns or inventory shrinkages)
*   **Terminal Health Diagnostics** (Real-time monitoring of POS hardware health, RAM/CPU load, and printer connectivity)
*   **Database Admin & Indexing** (Monitoring database performance, indexing health, and query optimization)
*   **Backup & Disaster Recovery** (Automated scheduled backups, off-site storage sync, and restore verification tests)
*   **Security Incident Logs** (Tracking failed login attempts, unauthorized access trials, and security breaches)
*   **System Maintenance Scheduler** (Defining windows for automated data purging, log cleaning, and system updates)
*   **Localization (L10n) Settings** (Global currencies hub, regional date formats, and multi-language translation strings)
*   **API & Web Service Gateway** (Monitoring external integrations with e-commerce, aggregators, and governmental portals)
