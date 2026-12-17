# Micro-Loans Management System

> **Showcase copy.** Sanitized snapshot of an internal project, published as a work sample. It contains no client data: database dumps and uploaded files from the original repository were removed. This is a fresh git history.

A full-stack Next.js application for managing micro-loans, built with PostgreSQL, Drizzle ORM, and shadcn/ui.


## Screenshots — synthetic demo data

All names, amounts and IDs in these screenshots are made-up test data.

**Loan application inbox**

![Loan application inbox](docs/screenshots/solicitudes.png)

**Approval modal — duration, rate, next payment**

![Approval modal](docs/screenshots/approval-modal.png)

**Loan with the generated French amortization schedule**

![Amortization schedule](docs/screenshots/amortization.png)

**Dashboard**

![Dashboard](docs/screenshots/dashboard.png)


## Context

Built for a small micro-lender in Panama making loans of up to USD 1,000. The whole loan lifecycle previously lived in six spreadsheet tabs. This application replaced that workflow:

**Tally form → webhook → loan application inbox → approve/reject → French amortization schedule → payments (fortnights) → projections**

At approval the operator can change duration (1–12 months) and interest, sees the resulting biweekly payment and total interest, records or reverts payments, and exports loans to CSV. A Cotizador lets the operator simulate a loan and export its amortization table to PDF without saving anything.


## How I approached it

1. **Mapped the real process first.** Applications arrived through a Tally form; an operator copied the data into six spreadsheets, checked it, approved or rejected it by hand, and built the payment schedule by hand.
2. **Chose one source of truth.** Instead of another spreadsheet, the application became the place where a request, its review, the loan, its schedule and its payments live together, linked by foreign keys.
3. **Automated the handoff, not the judgement.** Tally posts the application to a webhook, so nobody retypes it. The operator still decides — but now from an approval modal that calculates the biweekly payment, total interest and next payment date before committing.
4. **Built for how the business actually lends.** Payments are fortnightly (15th and last day of the month). Duration can be set from 1–12 months at approval, independent of what the client requested, and interest can be set as a total or as a rate. The Cotizador lets the operator simulate and export an offer before it exists.
5. **Left a clean audit trail.** Payments update balance and schedule state; a reversal is an explicit admin action instead of an overwritten cell.

**Before:** six spreadsheet tabs, manual re-entry from the form, a hand-built schedule.  
**After:** Tally → application inbox → approve/reject → schedule → payments → projections, in one application.

## Features

### Core Functionality
- **Authentication** - Secure login/logout with session management
- **Company Management** - Add and manage companies for loan applicants
- **Loan Applications (Solicitudes)** - Receive applications via Tally webhook, review, approve or reject
- **Loans (Prestamos)** - View active loans with amortization schedules, export to CSV
- **Payments** - Record payments, view history, revert payments if needed

### Key Features
- **Duration Selection** - When approving a loan, operators can select duration from 1-12 months (2-24 quincenas), independent of client's request
- **French Amortization** - Automatically generates amortization schedules with precise interest calculations
- **Bi-weekly Payments (Quincenas)** - Payments are due on the 15th and last day of each month
- **Responsive Design** - Works on desktop and mobile devices

## Tech Stack

| Category | Technology |
|----------|------------|
| Framework | Next.js 14 (App Router) |
| Language | TypeScript |
| Database | PostgreSQL + Drizzle ORM |
| UI | Tailwind CSS + shadcn/ui |
| Tables | TanStack Table |
| Forms | React Hook Form + Zod |
| Icons | Lucide React |

## Quick Start

### 1. Prerequisites
- Node.js 18+
- PostgreSQL database

### 2. Database Setup
```sql
CREATE DATABASE microloans;
```

### 3. Environment Configuration
```bash
cp .env.local.example .env.local
```

Edit `.env.local`:
```
DATABASE_URL="postgresql://username:password@localhost:5432/microloans"
```

### 4. Install & Run
```bash
npm install
npx drizzle-kit push:pg
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

## Application Routes

| Route | Description |
|-------|-------------|
| `/dashboard` | Overview metrics, active loans, recent activity |
| `/solicitudes` | Pending loan applications - approve to create loans |
| `/prestamos` | All loans with details, filtering, and CSV export |
| `/payments` | Record payments and view payment history |
| `/companies` | Manage company records |
| `/login` | User authentication |

## Database Schema

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  companies  │◄────┤   persons   │────►│ solicitudes │
└─────────────┘     └─────────────┘     └──────┬──────┘
                                               │
                                               ▼
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│    pagos    │◄────┤  prestamos  │◄────├ amortizacion│
└─────────────┘     └─────────────┘     └─────────────┘
```

### Tables

| Table | Description |
|-------|-------------|
| `companies` | Company records for employers |
| `persons` | Applicant personal information |
| `solicitudes` | Loan applications (pending, approved, rejected) |
| `prestamos` | Approved loans with balance and status |
| `amortizacion` | Payment schedule for each loan |
| `pagos` | Payment records |

## Tally Webhook Integration

Receive loan applications from Tally.so at `/api/webhook/tally`:

```bash
curl -X POST http://localhost:3000/api/webhook/tally \
  -H "Content-Type: application/json" \
  -d '{
    "cedula": "12345678-9",
    "nombre": "John",
    "apellido": "Doe",
    "email": "john@example.com",
    "telefono": "698-1234",
    "direccion": "Panama City",
    "empresa": "Test Co",
    "salario_mensual": 1500.00,
    "meses_en_empresa": 24,
    "inicio_contrato": "2024-01-01",
    "monto_solicitado": 5000.00,
    "duracion_meses": 6,
    "tipo_cuenta_bancaria": "ahorros",
    "numero_cuenta": "123456789",
    "banco": "Banistmo"
  }'
```

## Project Structure

```
src/
├── app/                    # Next.js App Router
│   ├── api/                # API endpoints
│   │   ├── companies/      # Company CRUD
│   │   ├── login/          # Authentication
│   │   ├── payments/       # Payment operations
│   │   ├── prestamos/      # Loan data endpoints
│   │   ├── solicitudes/    # Application data
│   │   └── webhook/tally/  # Tally webhook receiver
│   ├── companies/          # Companies page
│   ├── dashboard/          # Dashboard page
│   ├── login/              # Login page
│   ├── payments/           # Payments page
│   ├── prestamos/          # Loans page
│   └── solicitudes/        # Applications page
├── components/             # React components
│   ├── ui/                 # shadcn/ui components
│   ├── ApprovalModal.tsx   # Loan approval modal
│   ├── PaymentForm.tsx     # Payment recording
│   ├── PrestamosTable.tsx  # Loans data table
│   └── ...                 # Other components
├── hooks/                  # Custom React hooks
├── lib/                    # Utilities
│   ├── actions.ts          # Server actions
│   ├── amortization.ts     # Amortization calculator
│   ├── auth.ts             # Authentication logic
│   ├── db.ts               # Database connection
│   └── schema.ts           # Drizzle schema
└── types/                  # TypeScript types
```

## Loan Approval Process

1. Application arrives via Tally webhook → appears in `/solicitudes`
2. Operator clicks "Aprobar" to open approval modal
3. Operator can:
   - Select duration (1-12 months) - may differ from client's request
   - Set interest rate (total or percentage)
   - Select start date
   - Assign company
4. System generates French amortization schedule
5. Loan becomes active and appears in `/prestamos`

## Payment System

- **Quincena Schedule**: Payments due on 15th and last day of each month
- **Recording Payments**: Select loan → choose quincena → enter amount
- **Reverting Payments**: Admin can undo payments if needed
- **Auto-calculations**: Balance updates automatically after each payment

## Deployment

1. Push to Git repository
2. Deploy to Vercel, Railway, or any Node.js platform
3. Set `DATABASE_URL` environment variable
4. Run `npx drizzle-kit push:pg` to create tables

## License

MIT License
