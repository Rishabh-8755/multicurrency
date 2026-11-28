# Multi-Currency Treasury Dashboard

A responsive React + Vite frontend prototype for visualizing simulated foreign-exchange (FX) exposure and testing exchange-rate scenarios.

## 🚀 Live Demo

**[View Live Project – Multi-Currency Treasury Dashboard](https://multi-currency-treasury-dashboard.vercel.app/)**

> This is an educational mini-project, not a real trading or treasury system.

## 🛠️ Tech Stack

- React
- Vite
- JavaScript
- CSS
- Recharts (if used in the project)
- Vercel (Deployment)

## 💻 Run Locally (Windows)

1. Install Node.js LTS (Node 20+ recommended).
2. Extract the project and open the `treasury-dashboard` folder in VS Code.
3. Open the terminal and run:

```powershell
npm.cmd install
npm.cmd run dev
```

4. Open the localhost URL printed by Vite (usually `http://localhost:5173`).
5. To create a production build:

```powershell
npm.cmd run build
```

If PowerShell blocks `npm.ps1`, use `npm.cmd` as shown above.

## 🔐 Demo Access

This is a demo-only sign-in screen.

- Enter any valid email address.
- Enter a password containing at least 6 characters.
- No account is created and no credentials are sent to a server.

## ✨ Implemented Features

- Responsive sign-in screen with email/password validation and show/hide password.
- Sidebar navigation: Dashboard, FX Exposure, Analytics, Risk Monitor and Settings.
- Mobile-friendly navigation.
- KPI cards for total exposure, scenario-adjusted exposure, scenario impact and risk score.
- Simulated seven-day FX history chart.
- Currency-pair selector (USD, EUR, GBP, JPY and AUD against INR).
- Risk gauge with Low, Medium and High indicators.
- Exposure table with per-currency scenario, risk and P&L impact.
- Five scenario sliders (-20% to +20%) with instant recalculation.
- Reset action for scenario values.
- Display-currency conversion (INR, USD, EUR, GBP, JPY and AUD).
- Compact-layout toggle.
- Browser-local persistence for settings.

## 📊 Calculation Assumptions

- Exposure values are stored as INR-equivalent sample notionals.
- The selected display currency changes how notional and P&L values are displayed.
- P&L impact = INR-equivalent exposure × scenario change (%).
- Portfolio impact is the sum of individual currency impacts.
- The demo assumes each position behaves like a foreign-currency asset.
- Positive FX movement produces positive P&L; negative movement produces negative P&L.
- Liabilities would require the opposite sign.
- Risk score is an illustrative weighted-volatility indicator, not a validated financial risk model or VaR calculation.
- Rate-history movements and exchange rates are simulated, not live market data.

## 🧩 Code Notes

- App logic: `src/App.jsx`
- Styles: `src/App.css`
- `DEFAULT_SCENARIO` stores the starting slider values.
- `STORAGE_KEYS` contains the localStorage keys for display currency and compact layout.
- `getRiskLevel(value)` determines Low, Medium and High risk levels.
- `inrPerUnit` and the `rate` field in `currencies` contain sample exchange rates.
- Run `npm run build` before submitting to verify the production build.

## ⚠️ Known Limitations

- No backend or real user authentication.
- No database or role-based permissions.
- No live FX data provider or automatic refresh.
- No real financial data or transaction processing.
- No hedging instruments, transaction fees, VaR or validated stress-testing methodology.
- Currency conversion uses bundled sample rates and is not suitable for financial decisions.

## 🎯 Suggested Demo Flow

1. Sign in using any valid email and a password of at least 6 characters.
2. Demonstrate the KPI cards and simulated FX chart.
3. Move the GBP or USD scenario slider and observe changes in exposure, P&L and risk.
4. Open FX Exposure and explain the table columns.
5. Demonstrate Analytics and Risk Monitor.
6. Open Settings and change display currency.
7. Toggle compact layout and refresh the page to demonstrate persistence.
8. Reset the scenario and sign out.

---

**Project Type:** Educational Frontend Prototype  
**Deployment:** Vercel  
**Live URL:** https://multi-currency-treasury-dashboard.vercel.app/
