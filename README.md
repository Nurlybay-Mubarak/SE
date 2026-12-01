# Smart Campus — Room Availability Checker

A small, non-sensitive demo that answers one question: is a campus room free for a
chosen interval? The verdict is produced by a deterministic rule (no AI decides), so
the same input always gives the same answer. All data is fictional.

## Setup
```bash
npm install
```

## Run
```bash
npm run dev        # start the app (Vite)
```

## Test & checks
```bash
npm test           # run the Vitest suite
npm run typecheck  # TypeScript, no emit
npm run lint       # ESLint
```

## Rules (acceptance criteria)
- AC1 — start time must be in the future (strictly after the current time); interval within 00:00–24:00.
- AC2 — duration must be greater than 0 and at most 120 minutes.
- AC3 — a blocked room is never available.
- AC4 — overlapping an existing booking is unavailable; touching an edge is allowed.
- AC5 — the result is clear and existing bookings are never changed.
- AC6 — invalid input produces understandable feedback.

## Core files
- `src/availability.ts` — the rule engine (`validateInterval`, `overlaps`).
- `src/availability.test.ts` — Vitest cases for the rules.
- `src/data.ts` — fictional rooms and bookings.
- `src/App.tsx` — UI and user-facing output.
