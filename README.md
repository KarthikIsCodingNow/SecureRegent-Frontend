# Secure-Regent Frontend

Interactive CRM simulation and revenue telemetry dashboard built with React 18, TypeScript, Tailwind CSS, Zustand, and Apache ECharts. Designed around professional service workflows, it tracks a deterministic pipeline from initial enquiry through quotation, contract booking, fulfillment orders, and final cash collection.

Live deployment: https://secure-regent-frontend.vercel.app/

## Strengths & Core Capabilities

- **Five Linked Analytics Modules**:
  - **Executive Overview (`/app`)**: Monthly target achievement gauges, team leaderboards, revenue pacing, and recent audit activity.
  - **Lead Analytics (`/app/leads`)**: 4-stage funnel drop-off view, status trend bars, channel attribution (Google Ads, Website, Just Dial, Referral, Social), searchable directory, and CSV export.
  - **Quotation Analytics (`/app/quotations`)**: Quote-to-deal conversion ring gauge, proposal outcome breakdown (`Accepted`, `Pending`, `Rejected`, `Expired`), service-line matrix, and lead-wise quote accordions.
  - **Deals & Revenue (`/app/deals`)**: Dual-axis contract vs. revenue charts, regulatory practice distribution, daily booked vs. collected curves, and stage gates (`Filing`, `Review`, `Delivery`, `Closed`).
  - **Orders & Collections (`/app/orders`)**: Overdue fulfillment queues, operator workload tables, payment method splits (`UPI`, `NEFT/RTGS`, `Card`, `Cheque`, `Cash`), and searchable invoice ledgers.
- **Reactive Multi-Dimensional Filtering (`GlobalFilterBar`)**:
  - Supports preset windows (`Today`, `Last 7 Days`, `Last 30 Days`, custom ranges) with automatic prior-period delta comparisons, plus department, owner, and service-line slicing that re-aggregates every chart in memory.
- **Relational Drill-Downs & Detail Dossiers**:
  - Models 1-to-many links (`Lead -> Quotations & Deals -> Fulfillment Orders & Payments`) with dedicated dossier routes (`/app/leads/:id`, `/app/deals/:id`, `/app/orders/:id`) and modal inspection drawers.
- **Deterministic Seeded Simulator & Theme Customizer**:
  - Uses a seeded Zustand store (`src/store/`) so datasets, period deltas, and charts behave deterministically with zero external backend dependencies.
  - Built-in admin customizer (`src/context/`) supports theme presets (including `Graphite` and `minima-beige`), token color pickers, border-radius/density sliders, ECharts toggles, drag-and-drop card ordering (`@dnd-kit`), and custom seed regeneration.

## Tech Stack

- React 18, TypeScript 5.6, Vite 5.4
- Tailwind CSS 3.4, Radix UI primitives, Phosphor Icons
- Apache ECharts 5.5
- Zustand 4.5, React Router 6, `date-fns`, `@dnd-kit`
- Vitest 2.1

## Project Layout

```text
├── src/
│   ├── App.tsx          # Route definitions and theme provider setup
│   ├── store/           # Zustand store and deterministic CRM data generator
│   ├── domain/          # Domain types, aggregation, and period comparison math
│   ├── components/      # GlobalFilterBar, ECharts wrappers, drill-down modals, layout
│   ├── pages/           # Landing page, 5 analytics modules, detail dossiers, admin
│   ├── context/         # Theme/customizer state
│   └── utils/           # INR/Lakhs/Crores formatting and CSV export helpers
├── screenshots/         # Captured views of landing and analytics modules
├── scripts/             # Utility and capture scripts
└── vite.config.ts
```

## Running Locally

```bash
git clone https://github.com/KarthikIsCodingNow/SecureRegent-Frontend.git
cd SecureRegent-Frontend
npm install
npm run dev
```

Production build and unit tests:

```bash
npm run build
npm test
```
