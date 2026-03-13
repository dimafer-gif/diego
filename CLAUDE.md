# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

React + TypeScript single-page application bootstrapped with Vite.

## Commands

- `npm run dev` — Start dev server with HMR
- `npm run build` — Type-check with `tsc -b` then bundle with Vite
- `npm run lint` — ESLint across all .ts/.tsx files
- `npm run preview` — Preview production build locally

No test framework is currently configured.

## Architecture

- **Entry point:** `index.html` loads `src/main.tsx`, which renders `<App />` into `#root` via React 18 `createRoot`
- **Build:** Vite with `@vitejs/plugin-react`
- **TypeScript:** Strict mode, ES2020 target, bundler module resolution (`tsconfig.app.json`)
- **Linting:** ESLint 9 flat config with typescript-eslint recommended rules and react-hooks/react-refresh plugins (`eslint.config.js`)
