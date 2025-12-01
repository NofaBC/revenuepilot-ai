# RevenuePilot AI™

**RevenuePilot AI™ – Smart Revenue Distribution & Cash Foresight for Small Businesses**

RevenuePilot AI™ is a lightweight, single-file SaaS prototype that helps business owners see how their **receivables**, **obligations**, and **offers** interact over the next 60–90 days – and how to allocate incoming cash so they avoid shortfalls and fund growth intelligently.

> Not an accounting system. A cockpit.

---

## What it does (V1)

- **Receivables Radar™**  
  Enter expected invoices and contracts (amount, date, confidence). RevenuePilot estimates how much cash is actually likely to land.

- **Obligations Map**  
  Capture payroll, rent, software, loans, taxes, and one-off costs in the same window.

- **Runway Snapshot**  
  Starting balance + receivables – obligations = a projected end balance, compared against a user-defined safety buffer (Safe / Thin / At Risk).

- **Smart Revenue Distribution Plan**  
  Simple heuristic split of upcoming receivables into:
  - Essentials (must-pay)
  - Debt & cleanup
  - Reserves
  - Growth budget

- **Actionable Narrative**  
  Generates plain-language guidance and top 3 moves for the next 30 days based on status (Safe / Thin / Risk).

---

## Tech stack

- Pure **HTML + CSS + Vanilla JS**  
- Single-file, front-end only (ideal for Vercel static hosting, Single-File SaaS™ style).
- No backend required for V1. Safe to demo with live clients.

---

## How to use

1. **Clone or download** this repo.
2. Open `index.html` in your browser, or host it on Vercel / Netlify.
3. Enter:
   - Starting bank balance
   - Safety buffer (how much cash you want as minimum)
   - Receivables for the next 60–90 days
   - Obligations in that same period
   - Rough notes on your main offers & lead sources
4. Click **“Run RevenuePilot”**.
5. Review:
   - Receivables vs obligations
   - Projected end balance vs safety buffer
   - Suggested allocation and actions

---

## Roadmap

**Phase 1 (This repo)**  
- Single-file front-end prototype  
- Heuristic (rule-based) allocation + guidance

**Phase 2 – AI Backend Integration**  
- Connect to OpenAI / NOFA AI Factory backend  
- Turn heuristics into real AI reasoning:
  - Deeper narrative analysis
  - Offer & pricing recommendations
  - Campaign ideas from your real lead sources

**Phase 3 – Data Integrations**  
- CSV imports (bank, Stripe, PayPal, accounting exports)  
- Optional integrations with tools like QuickBooks, Xero, or Wave  
- Basic auth + Firebase/Firestore for saving scenarios

**Phase 4 – Productization**  
- Multi-tenant SaaS with Stripe billing  
- White-label options for accountants, advisors, and agencies  
- Templated “cockpit” views for different industries (agencies / clinics / trades, etc.)

---

## Disclaimer

RevenuePilot AI™ is a planning and education tool.  
It is **not** accounting, tax, legal, or investment advice.  
Always verify assumptions with a qualified professional before making major financial decisions.
