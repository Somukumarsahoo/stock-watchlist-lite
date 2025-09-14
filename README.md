# Stock Watchlist Lite

A small React app (Vite) implementing the frontend assignment.

## Run locally

Requirements: Node.js installed

```bash
# install
npm install

# dev server
npm run dev

# run tests (requires jest)
npm run test
```

## What I implemented

- Responsive grid (6 cards per row on wide screens)
- Card fields: symbol, capital/futures price, % change, last-updated (auto-refresh)
- Toggle button per card (View A/B)
- Search and sorting (client-side)
- Right-side drawer with dummy 30-point chart (Recharts)
- Loading skeletons; simulated errors and retry; refresh button
- 3 unit tests (basic smoke tests)

## Clarifying questions I would have asked
1. Should prices include currency symbol? (Assumed INR/₹).
2. Exact breakpoints for "desktop" and number of cards per row? (Used 6 on wide screens).
3. Are percentages based on Capital Market vs Previous Close? (Used capPrice - prevClose).
4. Is using a chart library allowed? (Used `recharts`).
5. Preferred styling approach? (Used simple CSS to keep setup minimal).

## Known tradeoffs / next steps
- Uses static dummy data; real API would require more complex error handling and pagination.
- Tests are basic; would add more tests for toggle and error states.
- Styling is intentionally simple (no Tailwind) to reduce install/config burden.