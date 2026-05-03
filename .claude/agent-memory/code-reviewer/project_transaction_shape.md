---
name: Transaction Object Shape
description: Canonical shape of a transaction object and known intentional data issues in seed data
type: project
---

A transaction object has these fields: `{ id, description, amount (number), type ("income"|"expense"), category (string), date (YYYY-MM-DD string) }`.

**Why:** App.jsx constructs the seed data; TransactionForm constructs new ones via Date.now() for id and ISO date string sliced to YYYY-MM-DD.

**Intentional bug:** Transaction #4 ("Freelance Work") has `type: "expense"` but `category: "salary"` — a deliberate teaching inconsistency. Do not suggest fixing it unless user asks.

**Known missing feature:** Delete button CSS (`.delete-btn`) existed before delete logic was implemented. As of the current codebase, `onDelete` prop and `handleDelete` are wired up — delete IS functional.

**How to apply:** When reviewing transaction construction or filtering logic, validate against these fields. The `amount` field is always a number (not a string) after the form parses it via `parseFloat`.
