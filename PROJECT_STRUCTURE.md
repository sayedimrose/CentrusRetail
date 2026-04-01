# Centrus Retail ERP - Project Structure & Technical Stack

## 1. Project Organization (Monorepo)
```text
/CentrusRetail
├── backend/                # Django REST Framework (Python)
│   ├── manage.py
│   ├── core/               # Main settings, URL routing, WSGI/ASGI
│   ├── apps/               # Business Logic Modules
│   │   ├── users/          # RBAC (Permissions), User Profiles, IT/Admin
│   │   ├── sales/          # POS, Online Sales, B2B, B2C, Invoicing, QR
│   │   ├── finance/        # Ledger, COA, Vouchers, Taxation, Auditing
│   │   ├── inventory/      # Products, Warehousing, Distribution, Logistics
│   │   ├── procurement/    # Vendor management, Purchasing, PO, Receivers
│   │   ├── manufacturing/  # BOM, Production (Bakery/Cake shop), Consumables
│   │   ├── hr/             # Payroll, GOSI, Attendance, Documents, Interviews
│   │   ├── marketing/      # Loyalty, CRM, Aggregators, Coupons
│   │   └── common/         # Base models, logging, localization utils
│   ├── requirements.txt
│   └── tests/
│
├── frontend/               # Next.js 14+ (TypeScript)
│   ├── src/
│   │   ├── app/           # App Router (Pages, Layouts)
│   │   ├── components/    # Shadcn UI, Module-specific components
│   │   ├── hooks/         # Custom React hooks for data fetching
│   │   ├── lib/           # API Client (Axios/Fetch), Utils
│   │   ├── store/         # State Management (Zustand)
│   │   └── types/         # TypeScript Interfaces
│   ├── public/            # Static assets
│   ├── tailwind.config.ts
│   └── package.json
│
├── docs/                   # API Documentation, Database Diagrams
├── .github/                # CI/CD Workflows
└── docker-compose.yml      # Containerization (Backend, Frontend, Postgres, Redis)
```

## 2. Key Technology Choices
| Component | Technology | Rationale |
| :--- | :--- | :--- |
| **Backend** | Django + DRF | Best for complex business logic, ORM, and rapid security implementation. |
| **Frontend** | Next.js (App Router) | SEO friendly, fast rendering, and great developer experience. |
| **UI Library** | Shadcn UI | Highly customizable, consistent, and premium feel. |
| **State Management**| Zustand | Lightweight and robust for POS state handling. |
| **API Protocol** | REST (OpenAPI 3.0) | Standard for high-interoperability and client integrations. |
| **Auth** | JWT (SimpleJWT) | Stateless authentication across domains. |
| **Database** | PostgreSQL | Relational integrity for financial balancing. |
| **Task Queue** | Celery + Redis | Background payroll and report generation. |

## 3. Localization Strategy
- **Currency/Numbering**: Adaptable based on regional settings (SAR, INR, USD, etc.).
- **Timezones**: UTC storage, Local display.
- **Taxation Engine**: Modular calculators for VAT (Saudi/GCC), GST (India), and others.
- **Language**: Next-intl for i18n support in the frontend.

## 4. Permission System (RBAC)
- **Role-based**: Admin, IT Support, Cashier, HR Manager, Finance Auditor, etc.
- **Action-based**: Each module will have granular `view`, `add`, `change`, `delete` permissions.
- **Custom Sets**: Admins can group permissions into sets and assign them to users.
