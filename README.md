# Zenjong

A 3D mahjong solitaire game for the browser. Match free pairs to clear the board, played on rendered 3D tiles in a 3D room instead of a flat tile grid.

## What is in the repo

- `frontend/`: a Next.js app. Tiles and rooms render in 3D with React Three Fiber, drei, and post-processing effects. The game code lives in `frontend/lib/`: mahjong engine and rules, layouts (including the classic turtle), game modes, challenges, progression, inventory, combo scoring, and a procedural sound engine. The shop runs through the API routes in `frontend/app/api/shop/`.
- `backend/`: a Colyseus server (Express and WebSocket) with a MahjongRoom that holds game state for connected clients.
- `supabase/`: the database schema. The frontend also talks to Supabase directly for realtime state.

Built into the game: multiple layouts and modes, challenges, a progression panel, an inventory and shop, a settings panel, and a tutorial overlay.

## Running it

Frontend and backend run as separate services. `DEPLOY.md` covers the production setup (Vercel for the frontend, Render for the backend, Supabase for data, all on free tiers) and which environment variables each side needs; `frontend/.env.example` lists the frontend ones.

## Tests

Node test scripts sit in `scripts/` and `frontend/tests/`: stability, table presentation, and solitaire inventory checks.
