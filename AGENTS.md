# Chinese Vocab Learner

Vietnamese-edition, local-first Chinese vocabulary learning web app (HSK decks and custom user vocab) using IndexedDB (Dexie) for instant client-side study logic and Cloudflare Worker + D1 for profile auth and multi-step sync.

## 1. Quick Facts
- **Archetype**: Full-stack local-first Web App (Next.js static export + Cloudflare Worker + D1)
- **Stack**: Next.js `15.2.1`, React `19`, TypeScript `5.8`, Tailwind CSS `4`, Dexie `4` (IndexedDB), `@tanstack/react-table` v8, `lucide-react`, `xlsx`, `jspdf`, Cloudflare Worker (`src/worker.ts`) + D1 (`chinese-vocab-db`)
- **Entrypoint / Launch**: `py start.py` (clears port `3000` if occupied and starts dev server)
- **Local Port**: `3000`
- **Deploy Target**: Cloudflare Worker + Static Assets (`./out`) via `py deploy_cloudflare.py` / `npx wrangler deploy`
- **Git Remote**: `origin` -> `https://github.com/CallMeMrPenguin/chinese-vocab-learner.git` (`main`)
- **Status**: Active

## 2. Architecture Map
- `src/app/` — Next.js App Router entry (`layout.tsx`, `globals.css`, `page.tsx` at 37.1 KB — decompose new UI into `src/components/` rather than enlarging `page.tsx`).
- `src/components/` — `AuthPage.tsx`, `ProfileAuthModal.tsx`, `DataTable.tsx`, `DeckDetail.tsx`, `PracticeArena.tsx`, `TestArena.tsx`, `MistakeNotebook.tsx`, `EditVocabModal.tsx`, `ImportModal.tsx`.
- `src/lib/` — `auth.ts` (PBKDF2 auth, recovery key, forgot password, built-in admin `callmemrpenguin`), `db.ts` (Dexie schema, idempotent `seedInitialDecks` lock), `types.ts`.
- `src/worker.ts` — Canonical Cloudflare Worker serving `/api/*` with `ASSETS` binding and D1 binding `DB`. (`functions/api/sync.ts` is from an earlier Pages setup — confirm before touching or retiring.)
- `public/data/` — Extracted JSON decks (`hsk3.json`, `hsk4.json`, `all_vocab.json`).
- `scripts/` — `extract_vocab.py` (PDF -> JSON), `test_ui_ux.py` (Playwright UI/UX check).
- `deploy_cloudflare.py` — One-command Worker + Assets + D1 deployment wrapper (UTF-8 subprocess handling).
- `wrangler.toml`, `schema.sql`, `PROJECT_SPECIFICATION.md` — Worker bindings, D1 schema, and peer-reviewed cognitive learning spec.

## 3. Skill & Rule Governance
- **Allowed (General)**: `project-architect`, `folder-organizer`, `info-extraction`, `code-review`, `simplify-code`, `perf-opt`, `security-audit`, `diff-review`
- **Allowed (Stack / Domain)**: `ui-standards`, `cf-worker-d1`, `react-patterns`, `react-perf`, `react-transitions`, `web-ui-audit`
- **Disallowed**: `vercel-deploy` (hosted on Cloudflare Workers, not Vercel), `postgres-sql` (uses Dexie + Cloudflare D1 SQLite), `playwright-tool` (no persistent external login automation), `scroll-landing`, `humanize-prose`, `docx-pywin32-only`, `uln-docx-workflow`, `english-exam-pack-builder`, `wayground-quiz-workflow`.
- **Shared Rule Overrides**:
  - **Light minimalist borderless theme** — do **not** apply the legacy dark-indigo palette (`#5c36f5`, `#0c0f1d`), black UI blocks, borders, or glowing KPI cards from legacy global templates or other repos.
  - No raw `|` separators in UI surfaces; rely on whitespace and tonal elevation.
  - Ignore desktop `installer/build_installer.py` release rules.

## 4. Non-Negotiable Domain & Product Invariants
- **Primary language**: Vietnamese UI; explicitly preserve **Âm Hán Việt** readings alongside Hanzi, Pinyin, and meaning.
- **Science-backed learning rules** (see `PROJECT_SPECIFICATION.md`):
  - Two top-level modes on a deck page: **Practice** (`Ôn tập`) and **Test** (`Kiểm tra`), each with independent progress and per-deck/per-mode reset.
  - Practice supports **Flashcard**, **Matching**, and **Writing** (separate tracks for typing Chinese `writingZhStep` and typing Vietnamese `writingViStep` via **keyboard only** — no drawing canvas, **no stroke mode**, **no TTS/audio feature**).
  - Test excludes Flashcard (never put Flashcard inside Test mode) and adds **Mix mode** combining all modes/words. Keep Test/Mix text styling neutral unless semantic (no arbitrary blue accent text).
  - **Strict 100% mastery rule** in Test mode — no partial passes.
  - User-selectable practice batch size (`10 - 30` words, fixed per run), auto-saving progress after every run with no manual save button, cumulative interleaving against forgetting, and red shake feedback on wrong Matching pairs.
  - Smart input feature remains labeled simply `Nhập` (marked in development) until implemented.
  - Decks support folder hierarchy plus editable name, HSK level (`HSK 1 - 6+`), and custom topic.
- **Flashcard UX**: No stray blank trailing card; 3D flip animation; desktop arrow-key support (Up/Down flip, Left/Right status with responsive ~25 px desktop swipe threshold) plus mobile swipe. Keep only concise key hint when inside the flashcard arena.
- **Auth gating**: Dedicated standalone login page (`AuthPage.tsx`) gating access before entering study views. Restrict admin-only sync/testing diagnostics strictly to the built-in admin account (`callmemrpenguin` in `src/lib/auth.ts`). Never expose credentials in docs or commits.
- **UI strictness**: Soft high-contrast light tonal fills so controls stand out clearly from the canvas (no near-invisible white-on-white, no black blocks), **zero nested card-in-card**, **zero borders**, **zero emojis**, **zero unrequested notes/quotes/metrics** (do not display "độ bền trí nhớ" or numbered "Chế độ 1-4" filler labels). Use `<DataTable />` with anchored column-heading filter popovers (20 rows/page, no page-size dropdown).
- **Cloudflare Workers deployment**: Always deploy via `npx wrangler deploy` or `py deploy_cloudflare.py` (uses `src/worker.ts` + `[assets]` `./out` + `run_worker_first = ["/api/*"]` + D1 binding). Do **not** use the stale `npm run deploy` (`wrangler pages deploy out`) script until updated. Force UTF-8 encoding in Python subprocess calls to Wrangler.
- **Seed integrity**: Keep `seedInitialDecks` in `src/lib/db.ts` idempotent under React 19 StrictMode / concurrent renders.

## 5. Folder Placement & Target Tree
- Full blueprint: [project-trees.md](../.agents/skills/folder-organizer/references/project-trees.md).
- Put new UI modules in `src/components/`, helper logic in `src/lib/`, scripts in `scripts/`, and verification screenshots in the **conversation scratch directory** (do **not** add more files to `test_artifacts/`).
- Avoid adding new raw PDFs at repo root; stage future sources in `data/sources/`.
- Do not modify `wrangler.toml` `database_id` or commit `.wrangler/`, `.next/`, `out/`, or `.dev.vars`.

## 6. Verification Checklist (PowerShell 5.1)
1. Build static export: `npm run build` (0 TypeScript/Next.js errors; updates `./out`).
2. Lint when editing multiple TS/TSX files: `npm run lint`.
3. For Worker/D1 changes: verify `src/worker.ts` types and local D1 sync (`npx wrangler d1 execute chinese-vocab-db --local --file=./schema.sql`).
4. For Python script edits: `py -m py_compile <file>`.
5. Git: after every verified change, update `current_status.md`, stage modified tracked files explicitly (`git add <files>`), commit, and automatically push to `origin main`. Confirm whether Cloudflare auto-deploy or `py deploy_cloudflare.py` is needed.

## 7. Session Handoff (`current_status.md`) & Context Updates
- **Always read [current_status.md](./current_status.md)** at the start of every new conversation before proposing changes.
- **Always update [current_status.md](./current_status.md)** after every code, schema, config, deploy, or doc change (updating file map, completed work, missing items, and changelog).
- When modifying study logic, Worker bindings, or retiring `functions/api/sync.ts` / `test_artifacts/`, follow `project-architect` to update this file, `PROJECT_SPECIFICATION.md` (if cognitive rules change), and `.agents/skills.json`.
