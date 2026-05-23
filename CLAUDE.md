# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm install       # install dependencies
npm run dev       # start dev server at http://localhost:5173
npm run build     # production build
npm run preview   # preview production build
npm run lint      # run ESLint
```

There are no tests in this project.

## Architecture

This is a single-page React app (Vite + React 19) with all logic in one file: `src/App.jsx`.

**State** lives entirely in `App` via `useState`:
- `transactions` — array of `{ id, description, amount, type, category, date }`. Note: `amount` is stored as a string (not a number), which causes a known bug in the income/expense totals (string concatenation instead of addition).
- Form fields: `description`, `amount`, `type`, `category`
- Filter state: `filterType`, `filterCategory`

**Data flow**: no persistence — all data resets on page reload. Filtering is computed inline before the return statement. Summary totals (income, expenses, balance) are also computed inline.

**Known issues (intentional, part of the course)**:
- `amount` stored as a string causes totals to concatenate instead of add
- "Freelance Work" is incorrectly typed as `"expense"` in seed data
- UI has minimal styling (`src/App.css`)
