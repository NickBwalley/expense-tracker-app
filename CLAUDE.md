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

This is a React 19 + Vite single-page app with no routing, no state management library, and no backend — all state lives in `src/App.jsx`.

**Key facts about the current code:**
- All application logic is in a single component: `src/App.jsx`. There are no subcomponents yet.
- Transaction `amount` is stored as a string (not a number), causing incorrect totals in the summary cards — this is an intentional bug introduced for the course.
- `"Freelance Work"` is seeded with `type: "expense"` but `category: "salary"` — another intentional inconsistency.
- Styling is split between `src/index.css` (global/reset) and `src/App.css` (component styles).

**Data shape for a transaction:**
```js
{ id: number, description: string, amount: string, type: "income"|"expense", category: string, date: "YYYY-MM-DD" }
```

**Categories** (defined inline in App.jsx): `food`, `housing`, `utilities`, `transport`, `entertainment`, `salary`, `other`.
