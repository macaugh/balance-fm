# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev          # Start Electron app in dev mode (HMR for renderer)
npm run build        # Typecheck + build all (main, preload, renderer)
npm run build:mac    # Build distributable for macOS
npm test             # Run all tests (vitest, single run)
npm run test:watch   # Run tests in watch mode
npm run lint         # ESLint (cached)
npm run typecheck    # Both node and web TypeScript checks
npm run format       # Prettier format all files
```

Run a single test file:
```bash
npx vitest run src/renderer/src/store/index.test.ts
```

## Architecture

Electron app with three process boundaries:

- **Main process** (`src/main/`): Window management, IPC handlers, AWS Bedrock AI calls. Credentials never leave this process.
- **Preload** (`src/preload/`): Bridges main↔renderer via `contextBridge`. Exposes `window.electron.ipcRenderer.invoke()`.
- **Renderer** (`src/renderer/src/`): React SPA with Zustand state, Tone.js audio engine, Tailwind CSS.

### Data flow for AI task estimation

1. Renderer sends task description via `window.electron.ipcRenderer.invoke('get-task-suggestion', text)`
2. Main process calls Bedrock (Claude Sonnet) with structured system prompt
3. Response (JSON: timer structure, mood, overlays, focus tips) returns through IPC
4. Renderer's Zustand store applies the suggestion to timer, sound, and task state

### Audio engine (`src/renderer/src/audio/`)

Two layers mixed together:
- **Base mood tracks** (`audio/tracks/`): Mutually exclusive. Built with Tone.js synths (no external samples yet). Registered via `registerTrack()` factory pattern.
- **Overlays** (`audio/overlays/`): Stackable with independent volume. Binaural beats use raw Web Audio oscillators (stereo separation). Noise uses Tone.js Noise generator.

### State management (`src/renderer/src/store/`)

Single Zustand store with three slices: `timer`, `sound`, `task`. Actions are top-level on the store (not nested). Timer transitions (work→break→work) happen in `tick()`.

## Key Conventions

- Path alias: `@renderer` → `src/renderer/src` (configured in both vite and vitest)
- Tests live next to source: `*.test.ts` / `*.test.tsx`
- Test environment: jsdom with `@testing-library/jest-dom/vitest` globals
- Tailwind v4 (no config file — uses `@import "tailwindcss"` in CSS + Vite plugin)
- Dark UI: background `#0a0a0a`, accent teal (`teal-500`/`teal-600`)
- AWS auth: standard credential chain (`~/.aws/credentials` or env vars `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION`)

## Implementation Plan

The full step-by-step plan is in `docs/plans/2026-03-10-balance-fm-implementation.md`. Task 1 (scaffolding) is complete. Tasks 2–13 remain to be implemented in order.
