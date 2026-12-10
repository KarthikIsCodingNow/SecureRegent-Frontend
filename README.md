# Secure-Regent Frontend

Frontend analytics and CRM simulation dashboard for professional service workflows, built with React 18, TypeScript, Tailwind CSS, Zustand, and Apache ECharts. It tracks a simulated service pipeline from initial lead enquiry through quotation, deal booking, fulfillment orders, and cash collection.

Live deployment: https://secure-regent-frontend.vercel.app/

## What It Includes

- **Overview (`/app`)**: Monthly target gauges, sales leaderboard, revenue pacing, and activity feed.
- **Lead Analytics (`/app/leads`)**: Funnel drop-off stages, status trend bars, channel attribution (Google Ads, Website, Referral, Social, Just Dial), searchable table, CSV export, and lead detail dossiers (`/app/leads/:id`).
- **Quotation Analytics (`/app/quotations`)**: Quote-to-deal conversion gauge, proposal outcomes (`Accepted`, `Pending`, `Rejected`, `Expired`), service-line matrix, and grouped lead-wise quote history.
- **Deals & Revenue (`/app/deals`)**: Booked vs. collected revenue curves, regulatory practice breakdown, deal stage tracking (`Filing`, `Review`, `Delivery`, `Closed`), and deal dossiers (`/app/deals/:id`).
- **Orders & Collections (`/app/orders`)**: Overdue order queues, operator workload breakdown, payment method splits (`UPI`, `NEFT/RTGS`, `Card`, `Cheque`, `Cash`), and order dossiers (`/app/orders/:id`).
- **Global Filtering & Drill-Downs**: Date presets (`Today`, `Last 7 Days`, `Last 30 Days`, custom ranges) with prior-period delta comparisons, department/owner/service filters, and modal drill-down drawers.
- **Admin Customizer**: Theme presets, color token pickers, border radius/density controls, ECharts tuning, and deterministic seed controls for regenerating simulated CRM data.

## Tech Stack

- React 18, TypeScript 5.6, Vite 5.4
- Tailwind CSS 3.4, Radix UI primitives, Phosphor Icons
- Apache ECharts 5.5
- Zustand 4.5 (deterministic in-memory CRM state)
- React Router 6, `date-fns`, `@dnd-kit`
- Vitest 2.1

## Project Layout

```text
├── src/
│   ├── App.tsx          # Route definitions and theme provider wiring
│   ├── store/           # Zustand state and deterministic CRM data generator
│   ├── domain/          # Types, metrics aggregation, and period comparison logic
│   ├── components/      # GlobalFilterBar, ECharts wrappers, drill-down modals, layout
│   ├── pages/           # Landing page, 5 analytics modules, detail dossiers, admin
│   ├── context/         # Theme/customizer context
│   └── utils/           # Formatting (INR / Lakhs / Crores), CSV export helpers
├── screenshots/         # Captured views of landing and dashboard pages
├── scripts/             # Build/utility scripts
└── vite.config.ts
```

## Running Locally

```bash
git clone https://github.com/KarthikIsCodingNow/SecureRegent-Frontend.git
cd SecureRegent-Frontend
npm install
npm run dev
```

Build and tests:

```bash
npm run build
npm test
```

## Notes

All CRM records are generated deterministically in the browser via Zustand so charts, drill-downs, and period comparisons work with zero external backend dependencies.
