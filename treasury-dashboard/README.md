# Multi-Currency Treasury Dashboard

A frontend-only React + Vite prototype based on the project synopsis. It uses bundled sample FX values and performs scenario calculations in the browser; no backend or live exchange-rate API is required.

## Features

- Demo sign-in screen (any valid email and password with at least 6 characters; not real authentication).
- Dashboard summary cards for total exposure, adjusted scenario exposure, scenario impact, and overall risk.
- Simulated FX-rate history chart with a currency-pair selector for USD, EUR, GBP, JPY, and AUD against INR.
- Risk gauge and currency exposure table.
- Interactive scenario sliders from -20% to +20%, with immediate impact, exposure, risk, and insight updates.
- Dashboard, FX Exposure, Analytics, Risk Monitor, and Settings views.
- Responsive styling and compact-layout preference.

## Run on Windows

1. Install Node.js LTS.
2. Extract the ZIP and open the `treasury-dashboard` folder in VS Code.
3. Open Terminal > New Terminal and run:

   ```bash
   npm install
   npm run dev
   ```

4. Open the local URL Vite prints, usually `http://localhost:5173/`.

## Production build

```bash
npm run build
npm run preview
```

The production build is created in the `dist` folder.

## Important notes

- All data is simulated and bundled in the frontend. It is not live financial data and should not be used for real financial decisions.
- The sign-in is a UI demonstration only. No password is sent to a server and no user account is created.
- The synopsis proposes Recharts; this version keeps the existing lightweight SVG chart implementation, so it does not require a charting package.
