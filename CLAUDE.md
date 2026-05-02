# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm install       # install dependencies
npm run dev       # start Vite dev server on port 3000 (auto-opens browser)
npm run build     # production build → build/
```

## Architecture

This is a single-page React 18 + TypeScript game built with Vite 6. All game logic lives in `src/App.tsx` — no external state management, only `useState`.

**Game flow:** On mount, one of three treasure boxes is randomly assigned the treasure. The player clicks boxes to open them; finding the treasure ends the game. Score: +$100 for treasure, -$50 for skeleton. The game also ends when all boxes are opened.

**Key source locations:**
- `src/App.tsx` — all game state, scoring, and render logic
- `src/assets/` — chest images (closed, opened, skeleton variant, key icon)
- `src/audios/` — sound effect files (`chest_open.mp3`, `chest_open_with_evil_laugh.mp3`) — **loaded but not yet wired into App.tsx**
- `src/components/ui/` — 50+ pre-built Radix UI primitives (button, dialog, accordion, etc.)
- `src/components/figma/ImageWithFallback.tsx` — image component with error-state fallback

**Path alias:** `@/` maps to `./src/` (configured in `vite.config.ts`).

**Styling:** Tailwind CSS via `src/index.css`. Animations use the `motion` package (Framer Motion).

## Planned features (from README)

- Integrate audio assets into game interactions
- Show win/tie/loss result screen based on final score
- Change cursor to `key.png` when hovering over closed boxes
- Optional: SQLite-backed user auth and score storage
