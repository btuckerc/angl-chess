# Pedagogy-first Chess Trainer (Web)

## Mission

Improve practical chess strength with research-driven feedback: immediate/delayed guidance, human-style opponents, and SRS over your own mistakes.

## Stack

- Next.js + React (TypeScript)
- chessground (board), chess.js (rules)
- Stockfish WASM (browser), Stockfish server for deep eval
- Maia/Lc0 service for human-style play (optional GPU)
- Postgres, Redis; IndexedDB for offline session cache
- Syzygy tablebases API for endgames

## Dev Quickstart (Mac/M2)

- Node LTS, pnpm
- `pnpm i && pnpm dev`
- Local services via Docker Compose: Postgres, Redis
- Optional: install Stockfish locally `brew install stockfish` for server analysis

## Docs

- See CLAUDE.md for agent rules and DoD
- /docs contains architecture notes, decisions, and APIs
