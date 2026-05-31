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

This is a single-page React app (Vite + React 19) split into four components:

- **`App`** (`src/App.jsx`) — root component; owns the `transactions` array in state and passes it down. No other state lives here. Initializes with 8 seed transactions.
- **`Summary`** (`src/Summary.jsx`) — receives `transactions`, computes `totalIncome`, `totalExpenses`, and `balance` internally, renders the three summary cards.
- **`TransactionForm`** (`src/TransactionForm.jsx`) — owns its own form field state (`description`, `amount`, `type`, `category`); calls `onAdd(transaction)` prop when submitted. `categories` is a module-level constant here.
- **`TransactionList`** (`src/TransactionList.jsx`) — receives `transactions`, owns its own filter state (`filterType`, `filterCategory`), renders the filtered table with type and category dropdowns. `categories` is also a module-level constant here.

**Transaction shape**: `{ id: number, description: string, amount: number, type: "income" | "expense", category: string, date: string (YYYY-MM-DD) }`. `id` is `Date.now()` for user-added transactions; `amount` is always stored as a `float` (via `parseFloat`).

**Categories** (shared constant in both `TransactionForm` and `TransactionList`): `["food", "housing", "utilities", "transport", "entertainment", "salary", "other"]`.

**Data flow**: `App` holds the single source of truth for `transactions`. `TransactionForm` calls `onAdd` → `App` appends to state → both `Summary` and `TransactionList` re-render with the updated list. No persistence — data resets on page reload.

**Known issues (intentional, part of the course)**:
- "Freelance Work" is incorrectly typed as `"expense"` in seed data
- UI has minimal styling (`src/App.css`)
