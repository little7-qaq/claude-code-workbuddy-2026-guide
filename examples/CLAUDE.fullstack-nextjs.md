# Project Memory & Guardrails — Next.js + TypeScript + PostgreSQL (`CLAUDE.md`)

## Tech Stack & Architecture
- **Framework**: Next.js 15 (App Router), React 19, TypeScript (strict mode)
- **Database & ORM**: PostgreSQL + Prisma (`prisma/schema.prisma`)
- **Styling**: Tailwind CSS + shadcn/ui (`src/components/ui`)

## Fast Verification Commands (Prefer Single-File Runs)
- Typecheck only: `npx tsc --noEmit`
- Run a single unit test: `npx vitest run <path/to/file.test.ts>`
- Lint changed file: `npx eslint <path/to/file.tsx>`
- Prisma validate: `npx prisma validate`

## Mandatory Coding Rules
1. **Plan Before Multi-File Edits**: If a task touches >2 files or alters DB schema/API contracts, list affected files and edge cases in 5 bullets before editing.
2. **Minimal Diff Discipline**: Never reformat unrelated lines, reorder imports across untouched files, or refactor working legacy modules unless asked.
3. **Server/Client Boundary**: Default to React Server Components; add `'use client'` only at leaf interactive components.
4. **Never Scan Heavy Folders**: Ignore `.next/`, `dist/`, `coverage/`, `node_modules/`, and large SQL dumps.
5. **Secrets Redline**: Never print, hardcode, or commit `.env*` secrets or production connection strings.
