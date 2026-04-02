# Centrus Retail ERP - System Design Document

This document outlines the technical architecture, data flow, and infrastructure design for the Centrus Retail ERP system.

## 1. System Overview
Centrus Retail is designed as a **Decoupled Monolith** (Django Backend + Next.js Frontend) to balance rapid development with scalability.

- **High Availability**: Stateless application layers for horizontal scaling.
- **Data Integrity**: ACID-compliant transactions using MySQL.
- **Asynchronous Processing**: Background jobs via Celery & Redis.

## 2. Infrastructure Architecture
```mermaid
graph TD
    Client[Web Browser / POS Terminal] --> CF[Cloudflare / DNS]
    CF --> LB[Nginx Load Balancer]
    LB --> FE[Next.js Frontend Nodes]
    LB --> BE[Django API Nodes]
    BE --> DB[(MySQL 8.0+ Primary)]
    BE --> Redis[(Redis Cache/Queue)]
    Redis --> Worker[Celery Background Workers]
    Worker --> BE
```

## 3. Backend Architecture (Django)
The backend is organized into domain-driven "Apps" under the `apps/` directory to ensure modularity.

### 🛡️ Core Services
- **Auth Service**: JWT-based stateless authentication with Refresh Token rotation.
- **Permission Middleware**: Intercepts every request to verify RBAC against the "Universal Audit Log" configuration.
- **Localization Middleware**: Extracts `Accept-Language` or `X-Region` headers to set the execution context (Supports KSA, GCC, Turkey, India, Nepal, US, Canada, EU). It dynamically loads Tax (ZATKA/KDV/GST), Currency, and Accounting standards (IFRS/GAAP) based on this context.

### 📊 Data Logic
- **Signal-Based Auditing**: Django Signals (`post_save`, `post_delete`) are used to capture diff-level logs automatically for every model.
- **Service Layer**: Business logic (e.g., complex B1G1 calculations) is abstracted into service classes rather than being tucked in serializers or views.

## 4. Frontend Architecture (Next.js)
- **Framework**: Next.js 14+ with App Router.
- **State Management**: 
    - `Zustand`: For lightweight global state (e.g., Cart, User Session).
    - `React Query (TanStack)`: For server-state caching and synchronization.
- **I18n & RTL**: 
    - `next-intl`: For localized routing and JSON-based translations.
    - Dynamic `dir="rtl"` injection at the root HTML level.
- **Component Library**: Customized Shadcn UI based on a "Centrus Design System".

## 5. Database Schema Design (Key Modules)
- **Multi-Tenancy**: Shared database with `tenant_id` (Store/Branch) scoping on all global models.
- **Inventory Matrix**: 
    - `Product` ↔ `ProductVendor` (Costs) ↔ `Vendor`.
- **Promotion Engine**:
    - `PromotionRule`: JSON-based criteria (Condition, Action, Threshold).
- **Financial Ledger**:
    - `JournalEntry` (Header) ↔ `GLAccount` (Chart of Accounts) ↔ `Transaction` (Debits/Credits).

## 6. Integration & External APIs
- **Aggregator Hub**: Specialized adapters for Talabat/Hungerstation Webhooks.
- **ZATKA Phase 2**: Dedicated serializing layer for XML/UBL-based invoice generation and signing.
- **ERP-to-ERP**: RESTful API endpoints for B2B cross-company transactions.

## 7. Automated Jobs & Scaling
- **Celery Beat**: For periodic tasks (Daily closing, nightly backups, report generation).
- **Redis Streams**: For real-time updates to POS terminals (Price changes, stock alerts).
- **Dockerized Deployment**: Multistage Dockerfiles for local dev and production builds.

## 8. Security & Compliance
- **SOC/Audit Ready**: Immutable audit logs stored in a dedicated partition.
- **Encryption**: TLS 1.3 in transit, AES-256 for sensitive document storage.
- **GDPR/Regional Compliance**: Selective data wiping and PII redaction based on region-specific rules.
