# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm install       # Install dependencies
npm run dev       # Start dev server at http://localhost:5173
npm run build     # Production build
npm run preview   # Preview production build
npm run lint      # Run ESLint
```

## Architecture

This is a React 19 + Vite single-page app with no routing, no state management library, and no backend.

**Component tree:**
```
App               — owns transactions state, passes it down
├── Summary       — computes and displays totalIncome, totalExpenses, balance
├── TransactionForm — owns its own form state; calls onAdd(transaction) prop
└── TransactionList — owns filter state; renders filtered table from transactions prop
```

**State ownership:**
- `transactions` array lives in `App.jsx` and is passed as a prop to all three children.
- `TransactionForm` manages its own controlled-input state and fires `onAdd` with a fully-formed transaction object.
- `TransactionList` manages `filterType` and `filterCategory` locally.
- `categories` array is defined independently in both `TransactionForm` and `TransactionList` (not yet shared).

**Key facts:**
- Transaction `amount` is a number. `TransactionForm` uses `parseFloat` when building the transaction from form input.
- `"Freelance Work"` is seeded with `type: "expense"` but `category: "salary"` — an intentional data inconsistency.
- Styling is split between `src/index.css` (global/reset) and `src/App.css` (component styles).

**Data shape for a transaction:**
```js
{ id: number, description: string, amount: number, type: "income"|"expense", category: string, date: "YYYY-MM-DD" }
```

**Categories:** `food`, `housing`, `utilities`, `transport`, `entertainment`, `salary`, `other`.
