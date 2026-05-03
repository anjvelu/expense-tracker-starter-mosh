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

This is a single-component React app (Vite + React 19). All logic lives in `src/App.jsx` — there are no sub-components, no routing, and no backend. State is in-memory only; transactions reset on page refresh.

**Known intentional bugs (part of the course exercises):**
- `amount` is stored as a string in state, causing `reduce()` to concatenate strings instead of summing numbers — totals display incorrectly.
- Transaction #4 ("Freelance Work") is typed as `"expense"` but categorized as `"salary"` — a data inconsistency.
- The UI has styling issues (no delete button wired up despite `.delete-btn` CSS existing).

This project is a starter for the [Claude Code course on codewithmosh.com](https://codewithmosh.com/p/claude-code) — bugs and rough edges are intentional teaching material.
