# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

## Commands

```bash
npm run dev      # Start development server
npm run build    # Build for production
npm run start    # Run production server
npm run lint     # Run ESLint
```

No test framework is configured yet.

## Stack

- **Next.js 16.2.0** with App Router (`app/` directory) — see AGENTS.md warning
- **React 19.2.4**
- **TypeScript 5.x** — strict mode, path alias `@/*` maps to project root
- **Tailwind CSS v4** — configured via PostCSS; theme customized with `@theme inline` CSS variables in `globals.css`
- **ESLint 9.x** — flat config format (`eslint.config.mjs`)

## Architecture

Routing is file-based under `app/`. The root layout (`app/layout.tsx`) defines metadata and injects Geist font variables. Pages export default React components.

API routes would live under `app/api/` as route handlers. No state management library is installed — this is a fresh template.

**Before writing any Next.js code**, read `node_modules/next/dist/docs/` — Next.js 16.2.0 has breaking changes from prior versions.
