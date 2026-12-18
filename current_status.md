# Current Status - Chinese Vocab Learner

- **Last Updated**: 2026-12-18
- **Status**: Active
- **Primary Stack**: Next.js `15.2.1` (static export `./out`), React `19`, TypeScript `5.8`, Tailwind CSS `4`, Dexie `4` (IndexedDB), `@tanstack/react-table` v8, `xlsx`, `jspdf`, Cloudflare Worker (`src/worker.ts`) + D1 SQLite (`chinese-vocab-db`)
- **Launch / Port**: `py start.py` -> `http://localhost:3000`
- **Deploy Target**: Cloudflare Worker with `[assets]` (`./out`) + D1 binding via `py deploy_cloudflare.py` or `npx wrangler deploy`
- **Git**: Branch `main` | Remote `origin` (`https://github.com/CallMeMrPenguin/chinese-vocab-learner.git`) | Latest commit `b23887f8` (2026-11-14) | Uncommitted: `AGENTS.md`, `.agents/`, `current_status.md`

## 1. Purpose & Core Capabilities
Vietnamese-edition, local-first Chinese vocabulary learning web app built for HSK 3/4 and custom user vocabulary decks. All interactive study logic runs client-side in IndexedDB (Dexie) to stay comfortably within Cloudflare's free tier, backed by Cloudflare Worker + D1 for user profiles and 3-step cloud snapshot sync.
- **Learning model**: Cognitive-science-backed mastery (`PROJECT_SPECIFICATION.md`) with Âm Hán Việt readings, strict 100% pass requirement in Test mode, selectable `10-30` word practice sessions, Practice modes (Flashcard, Matching, dual-direction keyboard Writing Zh/Vi), Test modes (Matching, Writing Zh/Vi, Mix — no Flashcard), Mistake Notebook, folder/deck hierarchy, HSK level and custom topic tagging, and per-deck/per-mode progress reset.
- **Auth & UI**: Dedicated login page (`AuthPage.tsx`), PBKDF2 password hashing, recovery keys, forgot-password flow, built-in admin account (`callmemrpenguin`) gating admin-only sync diagnostics, and borderless flat light UI with zero emojis and zero unsolicited UI notes.

## 2. Complete File & Module Map

### Root Configs, Launchers & Docs
- `start.py` (`109L`) — Checks Node/npm/`node_modules`, frees port `3000`, launches Next.js dev server, opens browser.
- `deploy_cloudflare.py` (`110L`) — One-command Cloudflare Worker + Assets + D1 deployment script with UTF-8 subprocess handling and `wrangler.toml` D1 verification.
- `wrangler.toml` (`16L`) — Cloudflare Worker `chinese-vocab-learner`, `main = "src/worker.ts"`, `[build] npm run build`, `[assets] directory = "./out"`, `run_worker_first = ["/api/*"]`, D1 binding `DB` (`chinese-vocab-db`).
- `schema.sql` (`6L`) — D1 SQLite schema defining `user_sync_snapshot`.
- `next.config.mjs` (`10L`), `tsconfig.json` (`28L`), `postcss.config.mjs` (`6L`), `package.json` (`40L`) — Next.js static export and TypeScript/Tailwind config.
- `PROJECT_SPECIFICATION.md` (`315L`) — Full architectural and cognitive-science specification.
- `AGENTS.md` / `.agents/skills.json` / `current_status.md` — Agent rules, skill allowlist (13 shared skills), and this living status file.
- `tu_vung_hsk_3_prep_ade7435e3d.pdf` (`2342.1 KB`) & `tu_vung_hsk_4_prep_3c740feed1.pdf` (`1204.2 KB`) — Raw source PDFs at root (cleanup candidate -> `data/sources/`).

### `src/` (Application & Worker Source)
- `src/worker.ts` (`217L`) — Canonical Cloudflare Worker serving `/api/*` auth + 3-step D1 auto-sync endpoints alongside `ASSETS` static export.
- `src/app/layout.tsx` (`21L`) — Root HTML layout and metadata.
- `src/app/globals.css` (`69L`) — Global Tailwind v4 styles and light minimalist theme tokens.
- `src/app/page.tsx` (`919L`) — Main SPA shell coordinating auth gate, folder/deck navigation, stats, modals, and study view switching.
- `src/components/AuthPage.tsx` (`490L`) — Dedicated standalone login/register/forgot-password page gating app entry.
- `src/components/ProfileAuthModal.tsx` (`351L`) — Account profile, recovery key, password management, and admin-only sync status modal.
- `src/components/DataTable.tsx` (`676L`) — Shared TanStack Table wrapper (20 rows/page, anchored column-heading filter popovers, search, sort, export).
- `src/components/DeckDetail.tsx` (`634L`) — Deck overview with 2 top-level modes (Practice / Test), vocab table, editing, and per-mode progress reset.
- `src/components/PracticeArena.tsx` (`750L`) — Practice runner: 3D-flip Flashcards (arrow keys + 25px desktop swipe + mobile swipe), Matching (red shake on error), and dual-track keyboard Writing.
- `src/components/TestArena.tsx` (`525L`) — Test runner enforcing 100% mastery across Matching, Writing Zh/Vi, and Mix modes (Flashcard excluded).
- `src/components/MistakeNotebook.tsx` (`130L`) — Quarantined missed vocabulary review list.
- `src/components/EditVocabModal.tsx` (`265L`) — Edit individual vocabulary entry fields (Hanzi, Pinyin, Âm Hán Việt, Vietnamese meaning).
- `src/components/ImportModal.tsx` (`271L`) — Deck creation/import modal (includes `Nhập` smart-input placeholder).
- `src/lib/auth.ts` (`473L`) — Client PBKDF2 hashing, password validation, lockout checks, recovery keys, session storage, built-in admin account (`callmemrpenguin`).
- `src/lib/db.ts` (`550L`) — Dexie `VocabDatabase`, retention calculation, idempotent `seedInitialDecks` lock, deck stats, progress reset, and 3-step cloud sync queue/flush helpers.
- `src/lib/types.ts` (`70L`) — TypeScript interfaces (`Folder`, `Deck`, `VocabItem`, `TestRecord`, `StudyMode`, `TestModeType`).

### Legacy / Supporting Files & Data
- `functions/api/sync.ts` (`82L`) — Legacy Cloudflare Pages Function `/api/sync` (`onRequestGet`, `onRequestPost`), superseded by `src/worker.ts`.
- `public/data/` — Pre-extracted vocabulary datasets: `hsk3.json` (`261.7 KB`), `hsk4.json` (`525.0 KB`), `all_vocab.json` (`786.8 KB`).
- `scripts/extract_vocab.py` (`303L`) — Extracts HSK PDFs into structured JSON with Âm Hán Việt mapping and Pinyin cleaning.
- `scripts/test_ui_ux.py` (`57L`) — Automated Playwright UI/UX smoke test script.
- `test_artifacts/` (`0.7 MB`) — 17 historical verification screenshots from Nov 2026 (should not grow further; archive/delete candidate).

## 3. Current State & Recently Completed Work
- Local-first app with HSK 3 & 4 decks, folder hierarchy, Practice/Test modes, 3D flashcard flip/swipe, anchored DataTable filters, PBKDF2 auth, dedicated login page, admin-only sync diagnostics, and Cloudflare Worker + D1 deployment is built and pushed through commit `b23887f8`.
- `wrangler.toml` is bound to D1 `chinese-vocab-db` with `run_worker_first = ["/api/*"]`, and `deploy_cloudflare.py` enforces UTF-8 subprocess decoding on Windows.
- `AGENTS.md` and `.agents/skills.json` are configured locally (not yet committed to `origin`).

## 4. Known Issues, Gaps & What Is Missing
- **Smart Input (`Nhập`) not implemented**: Intentionally left as an in-development placeholder inside `ImportModal.tsx`.
- **Stale `npm run deploy` script in `package.json`**: Line 10 still executes legacy `wrangler pages deploy out` instead of `npx wrangler deploy` (which matches `wrangler.toml` and `deploy_cloudflare.py`).
- **Unused legacy `functions/api/sync.ts`**: Left over from the earlier Cloudflare Pages setup before migrating to `src/worker.ts`; should be verified unused and retired.
- **Cloudflare Git auto-deploy status**: User noted in Nov 2026 that Cloudflare dashboard auto-deploy from Git was not triggering visibly; currently manual `py deploy_cloudflare.py` is the verified path (confirm Cloudflare Workers Git integration settings).
- **Large `src/app/page.tsx` (`919L`)**: Could be split into smaller view components on future refactors.
- **No automated unit/API tests**: Only `scripts/test_ui_ux.py` Playwright smoke script exists; no unit test suite for `db.ts`, `auth.ts`, or `worker.ts`.
- **Root clutter**: Two raw HSK PDFs (`3.5 MB`) sit at root and `test_artifacts/` (`0.7 MB`) sits in the repo.

## 5. Active Runtime, Data & Integration Dependencies
- Local port `3000` (`py start.py`).
- Browser IndexedDB (Dexie) for primary offline state.
- Cloudflare Worker `chinese-vocab-learner` + D1 `chinese-vocab-db` (`wrangler.toml`, requires authenticated `npx wrangler` CLI for manual deploy).
- Untracked/runtime artifacts to never commit: `.next/`, `out/`, `.wrangler/`, `.dev.vars`, `node_modules/`.

## 6. Immediate Next Steps / Open Decisions
- Fix `package.json` `"deploy"` script to match `npx wrangler deploy` and retire unused `functions/api/sync.ts` once confirmed dead.
- Confirm whether Cloudflare dashboard Git auto-deploy is active for the Worker or if `py deploy_cloudflare.py` remains the manual deploy workflow.
- Decide when to implement Smart Input (`Nhập`) and whether to relocate root PDFs into `data/sources/` and delete `test_artifacts/`.
- Explicitly commit and push `AGENTS.md`, `.agents/skills.json`, and `current_status.md` when ready.

## 7. Recent Change Log
- 2026-12-18: Enabled shared `info-extraction` skill in `.agents/skills.json` and `AGENTS.md` (paired with universal `.agents/rules/file-size-limits.md`).
- 2026-12-13: Aligned `AGENTS.md` with universal `git-auto-push.md` rule and prepared explicit commit/push of `AGENTS.md`, `.agents/skills.json`, and `current_status.md` to `origin main`.
- 2026-12-12: Created initial `current_status.md` baseline from full codebase and git audit.
- 2026-12-10: Added `AGENTS.md` and `.agents/skills.json` (13 allowed shared skills).
- 2026-11-14 (`b23887f8`): Dedicated login page, built-in admin account (`callmemrpenguin`), admin-only sync diagnostics, and removed UI notes.
