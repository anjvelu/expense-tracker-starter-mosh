# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev       # Start dev server at http://localhost:5173
npm run build     # Production build
npm run lint      # Run ESLint
npm run preview   # Preview production build locally
```

No test framework is configured.

## Architecture

React 19 + Vite app with no routing and no backend. State is in-memory only; transactions reset on page refresh.

`App.jsx` is the root — it owns the `transactions` array and the `categories` list, and passes them down as props. All other state lives in the child components:

- **`Summary.jsx`** — receives `transactions`, computes `totalIncome`, `totalExpenses`, and `balance` internally.
- **`TransactionForm.jsx`** — owns its own form state (description, amount, type, category). Calls `onAdd(transaction)` prop on submit; `App` appends the new transaction to state.
- **`TransactionList.jsx`** — receives `transactions` and `categories`; owns its own `filterType` and `filterCategory` state.

**Known intentional bug (part of the course exercises):**
- Transaction #4 ("Freelance Work") is typed as `"expense"` but categorized as `"salary"` — a data inconsistency.
- The UI has no delete functionality despite `.delete-btn` CSS existing in `App.css`.

This project is a starter for the [Claude Code course on codewithmosh.com](https://codewithmosh.com/p/claude-code) — bugs and rough edges are intentional teaching material.
