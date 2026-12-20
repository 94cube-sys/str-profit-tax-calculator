# STR Profit, Schedule E & Depreciation Estimator — RentalLens

**What does your Airbnb / VRBO actually earn — after fees, costs, mortgage and depreciation?** A free estimator for US short-term rental hosts: net cash flow, NOI & cap rate, Schedule E taxable income, 27.5-year building depreciation, 5-year FF&E (or 100% bonus), and the 14-day / 10% personal-use home test — live as you type.

**▶ Live tool: https://94cube-sys.github.io/str-profit-tax-calculator/**

A free, single-file, zero-dependency web tool. No signup, no cookies, no tracking, no server — it runs entirely in your browser and works offline.

## What it does

Enter one property and the tool calculates, live:

| Metric | Formula |
|---|---|
| **Gross booking revenue** | ADR × occupied nights + cleaning fee × stays (stays = nights ÷ average stay) |
| **Platform fees** | gross booking revenue × platform fee % |
| **Turnover cleaning & supplies** | (cleaning cost + supplies per stay) × stays |
| **NOI** | gross − platform fees − turnover − property tax − insurance − utilities − repairs − software |
| **Cap rate** | NOI ÷ (purchase price + closing costs & improvements) |
| **Net cash flow (pre-tax)** | NOI − mortgage interest − mortgage principal paid |
| **Building basis** | purchase price − land + closing costs & improvements |
| **27.5-yr depreciation** | basis ÷ 27.5 (full year) or basis ÷ 27.5 × (12 − month + 0.5) ÷ 12 (mid-month, placed in service this year) |
| **5-yr FF&E depreciation** | FF&E × 20% / 32% / 19.2% / 11.52% / 5.76% (half-year MACRS) or 100% bonus (OBBBA, placed after Jan 19, 2025) |
| **14-day / 10% home test** | limit = max(14 days, 10% of rental nights); personal use above it → treated as a home |
| **Day allocation** | rental days ÷ (rental days + personal-use days) |
| **Schedule E line 21** | rents − operating expenses (incl. interest & taxes) − depreciation; if used as a home, expenses are allocated and capped at rent in IRS order (taxes & interest → operating → depreciation); rented < 15 days with home use → §280A(g) excludes the rent |

Inputs:

- **Booking & revenue** — nightly rate (ADR), occupied nights per year, average stay length, cleaning fee charged per stay
- **Fees & operating costs** — platform fee %, turnover cleaning cost & supplies per stay, mortgage interest, property taxes, insurance, utilities & internet, repairs & maintenance, software/marketing/misc
- **Purchase & depreciation** — purchase price, land value, closing costs & improvements, placed-in-service month (or prior year), furniture & equipment, FF&E write-off method, mortgage principal paid
- **Personal use** — personal-use days, with the live limit, day-allocation ratio and home-test status

Outputs:

- KPI cards: net cash flow, cap rate, estimated taxable income, depreciation this year
- Status banner: not a home / used as a home (allocation + carryforward) / §280A(g) excluded
- Profit & cash flow ledger + "where the money goes" flow bar (fees, turnover, opex, interest, NOI)
- Schedule E (2025-revised) summary and depreciation & day-allocation ledger
- Shareable link encoding your inputs in the URL (`#s=…`), reset, light/dark/auto theme, print-friendly, mobile layout at 390px with no horizontal scroll, zero external requests

## Pro workbook

Running the whole portfolio? The **US Short-Term Rental (Airbnb/VRBO) 2027 Tax & Profit Workbook** ($24, Excel + Google Sheets) has 9 formula-driven tabs for up to 5 listings: Dashboard, Listings, Bookings (122-row stay ledger), Monthly P&L, Operating Expenses, Schedule E (2025-revised lines 5–19), Depreciation, Sale & Recapture (Form 4797 §1250 / §1245 simulator), and 1099-K & Mileage (60-row log at 72.5¢ → 76¢).

→ **https://cube941.gumroad.com/l/2027-short-term-rental-tax-profit-workbook/STR2027** — discount link (code `STR2027` applied automatically, 25% off → $18).

## Files

| File | Purpose |
|---|---|
| `index.html` | The entire tool (HTML + CSS + JS, no dependencies) |
| `robots.txt` | Crawler rules + sitemap pointer |
| `sitemap.xml` | Single-URL sitemap |
| `preview.png` | 1440×900 social/preview image |
| `.nojekyll` | Serve files as-is on GitHub Pages |
| `README.md` | This file |

## Notes

Estimates only — not tax, financial or legal advice. Assumes US federal rules for tax year 2026: 27.5-year residential rental straight-line depreciation (mid-month), 5-year FF&E (half-year or 100% bonus for property placed after 2025-01-19), 14-day / 10% home test (§280A) and §280A(g) for fewer than 15 rental nights. State taxes, cost segregation, passive-activity loss limits and NIIT are not modelled. The 2025-revised Schedule E (15 expense lines, 5–19) is fully broken out in the Pro workbook.

© 2027 RentalLens
