# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev      # Start development server
npm run build    # Production build
npm run start    # Start production server
npm run lint     # Run ESLint
```

## Architecture

Next.js 16 app using the **App Router** pattern with React 19, TypeScript, and Tailwind CSS 4.

- `src/app/layout.tsx` — Root layout with Geist fonts and global metadata
- `src/app/page.tsx` — Home page
- `src/app/globals.css` — Global styles; uses `@import "tailwindcss"` (Tailwind v4 syntax)

Path alias `@/*` maps to `./src/*`.
