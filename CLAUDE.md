# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm install     # install dependencies
npm run dev     # start Vite dev server at http://localhost:3000 (auto-opens browser)
npm run build   # production build to ./build
```

There is no test suite, linter, or type-check script configured in this project. There are no test files present.

## Architecture

This is a small single-page React + Vite + TypeScript app: an interactive "Treasure Hunt" game where the player clicks one of three chests, one of which contains treasure.

- **Entry point**: `src/main.tsx` mounts `src/App.tsx` into `#root` (defined in `index.html`).
- **All game logic and UI lives in `src/App.tsx`**. There is no routing, no state management library, and no backend — game state (`boxes`, `score`, `gameEnded`) is local React `useState`, reset via `initializeGame()`.
- **Animation** is done with `motion/react` (Motion, the successor to Framer Motion) for chest flip/hover/tap transitions and result reveals.
- **Assets**: chest images (`src/assets/*.png`) and sound effects (`src/audios/*.mp3`) are imported directly into `App.tsx` and swapped based on game state (closed / treasure / skeleton).
- **UI components** (`src/components/ui/`): a full shadcn/ui-style component library (accordion, dialog, sidebar, chart, etc.) built on Radix UI primitives, generated via a Figma-to-code tool. Only a small subset (currently `Button`) is actually used by the game — treat the rest as a prebuilt library to pull from, not something to hand-edit for game logic.
- **`src/components/figma/ImageWithFallback.tsx`**: a Figma-make-generated helper for images with fallback handling; not currently wired into `App.tsx`.

## Styling

- Tailwind CSS v4, configured via `@theme`/CSS custom properties rather than a `tailwind.config.js`.
- `src/styles/globals.css` defines the actual design tokens (colors, radius, sidebar/chart palette, dark mode via `.dark` class) consumed by the `ui/` components — edit tokens here, not in `src/index.css`.
- `src/index.css` is Tailwind's compiled/generated output (~4700 lines); do not hand-edit it.

## Path aliases / import quirks

`vite.config.ts` defines `@` → `./src`, plus explicit aliases that strip version suffixes from package specifiers (e.g. `'lucide-react@0.487.0': 'lucide-react'`). This matches how the Figma-generated `components/ui/*` files sometimes import packages with a pinned version suffix in the specifier — if you see an import like `from "lucide-react@0.487.0"` in generated code, it resolves correctly through this alias table rather than being a typo. When adding new dependencies, prefer plain unversioned imports; only add a versioned alias if generated code requires it.
