# Centrus Retail ERP - Project Structure & Technical Stack

## 1. Project Organization (Monorepo)
```text
/CentrusRetail
├── backend/                # Django REST Framework (Python)
│   ├── manage.py
│   ├── core/               # Main settings, URL routing, WSGI/ASGI
│   ├── apps/               # Business Logic Modules
│   │   ├── users/          # Permission Sets, Hierarchy, MFA
│   │   ├── sales/          # POS, Pricing/Discount Engines, Barcode Masking
│   │   ├── inventory/      # Stock Intelligence, Multi-purpose items, IBT
│   │   ├── procurement/    # Vendor Cost Matrix, Purchasing, PO/LPO
│   │   ├── finance/        # COA, Vouchers, Banking, Tax, G/L (IFRS/GAAP)
│   │   ├── hr/             # GOSI, Payroll, Interviews, International workers
│   │   ├── manufacturing/  # Production Control, BOM, Wastage
│   │   ├── audit/          # Discrepancy reports, Auto-alerts to Branch Mgrs
│   │   ├── automation/     # Periodic Jobs (Celery/Redis)
│   │   ├── assets/         # IT hardware, Vehicles, Machinery
│   │   └── common/         # Global Region Configurator (Tax/Standard/i18n)
│   ├── requirements.txt
│   └── tests/
│
├── frontend/               # Next.js 14+ (TypeScript)
│   ├── src/
│   │   ├── app/           # i18n-routed pages ( [locale] structure )
│   │   ├── components/    # RTL-aware layouts, Shadcn components
│   │   ├── i18n/          # Locales (en.json, ar.json)
│   │   ├── hooks/         # UseRTL, UseLocalization, UsePosState
│   │   ├── lib/           # Axios interceptors for locale-headers
│   │   ├── store/         # State Management (Zustand)
│   │   └── types/         # Localized data types
│   ├── public/            # Localized assets (logos, images)
│   ├── tailwind.config.ts # RTL plugin and custom logical properties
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
| **Database** | MySQL 8.0+ | High-performance relational data for financial balancing. |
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
