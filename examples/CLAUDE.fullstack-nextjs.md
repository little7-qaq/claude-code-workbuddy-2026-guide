<!--
  [开源入门版 vs 完整 8 页全彩排障 PDF + 全套工程模板合集（24h 自动秒发）]
  本文件为 Next.js 单栈精简示例。获取完整 8 页全彩《Claude Code 2026 实战避坑手册》+ 企业级多模块 CLAUDE.md + 上线前严苛审校 review.md + 标准 mcp.json：
  - Claude Code 完整版 (¥4.9 自动秒发): https://mbd.pub/o/bread/YZaXkp5vaw==
  - Claude Code + WorkBuddy 双册 9 套模板全家桶 (¥7.9): https://mbd.pub/o/bread/YZaXk5ZvbQ==
  - 跨境 Shopify 独立站 243 款 SKU 真样表 + 一键导出 Excel 脚本包 (¥9.9): https://mbd.pub/o/bread/YZaXkp9ybQ==
-->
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
