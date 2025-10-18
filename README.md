# Customers List (1,000,000) — Vite + React

This small app demonstrates a customers table that can render 1,000,000 rows using a generator and simple windowed rendering (virtualization). It includes search (debounced), column sorting, and a static filters dropdown.

Requirements:
- Node 22+ (recommended)

Run locally (PowerShell):

```powershell
npm install
npm run dev
```

Notes:
- Data is generated on-the-fly; we avoid allocating a full 1M array to keep memory reasonable.
- The UI renders only a small window of rows near the viewport to stay smooth.
- Search is performed within the current window for responsiveness. Global indexed search would be required for instant search across all 1M rows.
