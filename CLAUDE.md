# CLAUDE.md

This file provides guidance for AI assistants working with this codebase.

## Project Overview

This is a **React + TypeScript + Vite** frontend starter template. It is a client-side only application with no backend, database, or server-side rendering. The project is Vercel-ready for deployment.

## Tech Stack

| Tool | Version | Purpose |
|------|---------|---------|
| React | ^18.3.1 | UI framework |
| TypeScript | ^5.5.3 | Type-safe JavaScript |
| Vite | ^5.4.1 | Build tool with HMR |
| ESLint | ^9.9.0 | Linting (flat config format) |

## Directory Structure

```
/
├── index.html              # HTML entry point (mounts <div id="root">)
├── vite.config.ts          # Vite configuration
├── eslint.config.js        # ESLint flat config
├── tsconfig.json           # TS config (references app + node configs)
├── tsconfig.app.json       # TS config for src/ code
├── tsconfig.node.json      # TS config for vite.config.ts
├── package.json            # Dependencies and scripts
├── public/                 # Static assets served as-is
└── src/
    ├── main.tsx            # React DOM entry point (createRoot)
    ├── App.tsx             # Root component
    ├── App.css             # App component styles
    ├── index.css           # Global styles
    ├── vite-env.d.ts       # Vite environment type declarations
    └── assets/             # Imported assets (SVGs, images)
```

## Development Workflow

### Install dependencies

```bash
npm install
```

### Start dev server (with HMR)

```bash
npm run dev
```

### Type-check + production build

```bash
npm run build
```

Output goes to `dist/`.

### Lint

```bash
npm run lint
```

### Preview production build locally

```bash
npm run preview
```

## Code Conventions

### File naming
- React components: `PascalCase.tsx` (e.g., `App.tsx`, `UserProfile.tsx`)
- Utilities / non-component modules: `camelCase.ts`
- CSS modules co-located with their component: `ComponentName.css`

### TypeScript
- Strict mode is enabled — all strict checks apply
- `noUnusedLocals` and `noUnusedParameters` are on; remove unused declarations
- `noFallthroughCasesInSwitch` is on
- Prefer type inference over explicit annotations where the type is obvious
- Use non-null assertion (`!`) only when the value is guaranteed non-null by context (e.g., `getElementById`)

### React
- Use functional components exclusively
- Use React hooks for state and side effects
- Wrap the app in `<React.StrictMode>` (already done in `main.tsx`)
- Import SVG assets as ES modules: `import logo from './assets/logo.svg'`

### CSS
- Global styles in `src/index.css`
- Component-scoped styles in co-located `.css` files
- Class names use `kebab-case`

### ESLint
- Configuration uses ESLint 9 flat config format (`eslint.config.js`)
- Targets all `*.ts` and `*.tsx` files
- React Hooks rules are enforced (`eslint-plugin-react-hooks`)
- React Refresh warns on non-component exports from component files
- `dist/` is excluded from linting

## Adding Features

This is a minimal template — common additions when building on it:

- **Routing**: Install `react-router-dom`
- **State management**: `zustand`, `jotai`, or React Context
- **HTTP client**: `fetch` (built-in) or `axios`
- **Testing**: Add `vitest` + `@testing-library/react` (no test setup exists yet)
- **Environment variables**: Create `.env` files; prefix vars with `VITE_` to expose them to client code (e.g., `VITE_API_URL`)

## Build Output

- Production build output: `dist/`
- Both `dist/` and `dist-ssr/` are gitignored

## Deployment

Deploy to Vercel with a single command:

```bash
vercel
```

Or use the Vercel dashboard by importing the repository.

## Testing

No test framework is configured in this template. To add Vitest:

```bash
npm install -D vitest @testing-library/react @testing-library/jest-dom jsdom
```

Then add to `vite.config.ts`:

```ts
test: {
  environment: 'jsdom',
  globals: true,
  setupFiles: './src/test/setup.ts',
}
```

## Key Files to Understand First

1. `src/main.tsx` — application bootstrap
2. `src/App.tsx` — root component (start here for UI changes)
3. `vite.config.ts` — build configuration
4. `tsconfig.app.json` — TypeScript rules that affect src/
