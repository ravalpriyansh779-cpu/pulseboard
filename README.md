# PulseBoard — Real-Time Collaborative Kanban Board

A Trello-style board where multiple people see card moves, edits, and new
cards sync live across sessions via Socket.io.

## Stack
- **Frontend:** React + TypeScript + Vite, native HTML5 drag-and-drop (no external DnD library)
- **Backend:** Node.js + Express + Socket.io, TypeScript
- **Database:** PostgreSQL (works with a free Neon instance)
- **Auth:** JWT, bcrypt password hashing (direct `bcrypt` package, not `passlib`-style wrappers)

## How real-time sync actually works
1. Every card move/edit is sent over a Socket.io event (`card:move`, `card:edit`), not a REST call — REST is only used for initial page load and creating brand-new boards/lists/cards.
2. The server applies the change directly to Postgres (bumping `version` and `updated_at` on the card) and then broadcasts the resulting row to every client currently in that board's Socket.io room — including the client that triggered it.
3. Every client just overwrites its local copy of that card with whatever the server broadcasts. Because Postgres serializes the underlying `UPDATE` statements, whichever change reaches the database last is what every client ends up displaying — that's the actual last-write-wins mechanism, enforced by the database, not guessed at on the frontend.
4. The frontend also applies an **optimistic update** the instant you drag a card, before the server responds — so it feels instant. If the server's broadcast disagrees (e.g. someone else moved the same card a second earlier), the broadcast simply overwrites the optimistic guess.

## Setup

### 1. Database
Create a free Postgres instance (e.g. [neon.tech](https://neon.tech)) and copy its connection string.

### 2. Backend
```
cd backend
cp .env.example .env
# fill in DATABASE_URL and a random JWT_SECRET in .env
npm install
npm run dev
```
Should print `PulseBoard backend running on http://localhost:4000`. The schema (tables) is created automatically on first run — no manual migration step needed.

### 3. Frontend
```
cd frontend
cp .env.example .env
npm install
npm run dev
```
Open `http://localhost:5174`.

### 4. Test real-time sync for real
Sign up, create a board, add a couple of lists and cards. Then open the **same board URL in a second browser tab** (or a private/incognito window, to simulate a second user). Drag a card in one tab — it should move in the other tab within well under a second, with no page refresh.

## Known limitations (worth being upfront about in an interview)
- Card reordering within the same list currently only supports dropping at the end of a list, not inserting at an arbitrary position — a real product would compute a fractional position based on drop location.
- No board-level permissions yet (any authenticated user who has the board's URL can join and edit) — fine for a demo, not for production multi-tenant use.
- No presence indicators (who else is currently viewing the board) — a natural next feature given the Socket.io room infrastructure is already in place.
