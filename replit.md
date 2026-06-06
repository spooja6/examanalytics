# EduAnalytics — School Exam Result Analysis System

A full-stack web app for analyzing school exam results across Class 10 and 12. Teachers can configure class strength, upload Excel mark sheets, view subject-wise analysis with pass/fail breakdowns, browse paginated marks ledgers, and export consolidated Excel reports.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 8080, proxied at `/api`)
- `pnpm --filter @workspace/result-analysis run dev` — run the frontend (port 22177, proxied at `/`)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL` — Postgres connection string

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- API: Express 5 (`artifacts/api-server`)
- Frontend: React + Vite + Tailwind CSS + shadcn/ui (`artifacts/result-analysis`)
- DB: PostgreSQL + Drizzle ORM (`lib/db`)
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec in `lib/api-spec/openapi.yaml`)
- Build: esbuild (CJS bundle for server)

## Where things live

- `lib/api-spec/openapi.yaml` — source-of-truth for all API contracts
- `lib/db/src/schema/` — Drizzle ORM table definitions (classConfigs, examMarkConfigs, uploadSessions, studentMarks)
- `artifacts/api-server/src/routes/` — Express route handlers (config, marks, analysis, exportRoutes)
- `artifacts/result-analysis/src/pages/` — all 7 page components
- `artifacts/result-analysis/src/lib/constants.ts` — CLASS_LEVELS, EXAMS, SUBJECTS_CLASS_10/12

## Architecture decisions

- Contract-first API: OpenAPI spec drives Orval codegen for React Query hooks and Zod schemas — no manual typing of API shapes.
- File uploads use multer (memory storage) + xlsx library; image files return HTTP 422 with guidance to use Excel.
- Pass threshold is 33% of max marks; range buckets are computed server-side per the analysis route.
- Export route streams a binary xlsx buffer with `Content-Disposition: attachment`; frontend uses native `fetch` + Blob URL for download (not a React Query hook).
- `lib/api-zod/tsconfig.json` has `"lib": ["dom", "es2022"]` added to support File/Blob types in upload schema.
- After any DB schema change, run `pnpm run typecheck:libs` to rebuild the `@workspace/db` composite lib before typechecking artifact packages.

## Product

- **Dashboard** — class/exam summary stats, subject-wise pass rate table, quick-action cards, recent upload history
- **Class Setup** — configure total strength + per-subject strength for Class 10 and 12
- **Exam Marks Setup** — set max marks per subject per exam type (MONTHLY, PT1, PT2, HALF YEARLY, PREBOARD1, PREBOARD2)
- **Upload Marks** — upload Excel mark sheets per class/subject/exam with format guidance
- **Result Analysis** — subject-wise table with 6 percentage-range buckets (0–32% FAIL, 33–44%, 45–59%, 60–74%, 75–89%, 90–100%), pass/fail counts, toppers list
- **Marks Ledger** — paginated, filterable full student marks table (50 per page)
- **Export** — download consolidated Excel of all marks for a class (optional exam filter)

## User preferences

_Populate as you build — explicit user instructions worth remembering across sessions._

## Gotchas

- Always run `pnpm run typecheck:libs` after editing any `lib/*` package before running API server typecheck.
- The API server bundles to CJS via esbuild; workflow must provide `PORT` and `NODE_ENV`.
- Upload sessions track `classLevel` on the session record. Marks also carry `classLevel` directly for easy querying without joins.

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
