# Gemini Context File — LingoCinema

## Project Overview

LingoCinema is a full-stack web application that turns subtitle files (`.srt` / `.vtt`) into vocabulary and connected-speech listening study sessions. The Express server hosts both the REST API and the React SPA (via Vite dev middleware in development, static files in production).

**All AI calls go through the Express server.** Supported providers:
- **Text LLM:** Gemini, OpenAI (or OpenAI-compatible endpoints), Ollama (local), llama.cpp (local)
- **TTS:** Gemini, OpenAI, Piper (local binary)

Providers are configured via `.env.local` and can also be switched at runtime through the Settings UI without restarting the server.

---

## Development Commands

```bash
npm run dev            # Start dev server at http://localhost:3000 (HMR enabled)
npx vitest run         # Run all Vitest unit & supertest route suites (offline)
npm run lint           # TypeScript strict check (tsc --noEmit) && eslint .
npm run format         # Auto-format codebase with Prettier
npm run build          # Compile React frontend into dist/
npm run preview        # Preview production build locally
npm run clean          # Delete dist/

# Production server
NODE_ENV=production npx tsx server.ts
```

> **Runtime Note:** Use **Node.js v22 LTS**. Node v23 has known `tsx` loader conflicts and `better-sqlite3` ABI issues (`tsconfig.json` keeps `allowJs: false`).

---

## File Layout & Code Placement

```text
lingocinema/
├── AGENTS.md                     # Autonomous agent execution protocol & invariants
├── GEMINI.md                     # This file — architecture & coding rules
├── eslint.config.js              # ESLint 9 flat config (already configured)
├── .prettierrc                   # Prettier config (already configured)
├── db/
│   ├── interface.ts              # IDatabase contract (define queries here first)
│   ├── sqlite.ts                 # better-sqlite3 implementation
│   ├── sqlite.test.ts
│   └── index.ts                  # Factory: reads DB_PROVIDER
├── providers/
│   ├── text/
│   │   ├── interface.ts          # TextProvider interface
│   │   ├── listeningPrompt.ts    # Prompts & response schemas for listening traps
│   │   ├── gemini.ts / .test.ts
│   │   ├── openai.ts / .test.ts  # Handles OpenAI, Ollama, llama.cpp
│   │   └── index.ts              # Factory: reads TEXT_PROVIDER
│   └── tts/
│       ├── interface.ts          # TTSProvider interface
│       ├── gemini.ts / openai.ts / piper.ts
│       ├── cache.ts / .test.ts   # WAV disk/memory caching
│       ├── preprocessor.ts       # Text cleaning & prompt preparation
│       ├── registry.ts / .test.ts# Accent & voice profile resolution
│       ├── tts.test.ts
│       └── index.ts              # Factory: reads TTS_PROVIDER
├── server.ts                     # Express server & Vite middleware
└── src/
    ├── api/                      # Frontend fetch wrappers (e.g. listening.ts)
    ├── components/               # React components (e.g. listening/*)
    ├── hooks/                    # Custom hooks (useAudioPlayer, useListeningDifficulties)
    ├── lib/                      # Pure domain logic, parsers & validators (listeningValidator.ts)
    ├── routes/                   # Extracted Express route modules (listening.ts)
    ├── test/                     # FakeTextProvider, FakeTTSProvider, fixtures
    ├── types/                    # Shared TypeScript interfaces
    ├── App.tsx                   # Root layout & top-level state
    ├── main.tsx                  # React DOM entry point
    └── index.css                 # Global resets & CSS custom properties
```

**Placement rules:**
- New UI component → `src/components/<Feature>/<ComponentName>.tsx`
- Data-fetching / stateful logic → `src/hooks/use<FeatureName>.ts`
- Frontend `/api/*` wrapper → `src/api/<resource>.ts`
- Pure parsers, validators, highlighters → `src/lib/<module>.ts` (with colocated `.test.ts`)
- New REST route group → `src/routes/<resource>.ts` (keep `server.ts` slim)
- New DB query or table → define contract in `db/interface.ts` first, then implement in `db/sqlite.ts`
- New AI provider → implement under `providers/text/` or `providers/tts/` and register in its `index.ts` factory

---

## TypeScript, Linting & Formatting

ESLint 9 (`eslint.config.js` with flat-config ignores for `dist/`, `build/`, `coverage/`) and Prettier (`.prettierrc`) are already configured.

- **Zero `any` & `strict: true`:** `@typescript-eslint/no-explicit-any` is set to `error`. Use explicit interfaces or `unknown` with type guards. Never relax `tsconfig.json` strictness.
- Run `npm run lint` before committing — both `tsc --noEmit` and `eslint .` must pass with 0 errors and 0 warnings.
- Run `npm run format` instead of manual formatting. Do not add `// eslint-disable` without an inline justification.

---

## Frontend Rules (React 19 + Tailwind CSS 4 + Motion)

- Functional components with hooks only. Keep state as local as possible.
- **No raw `fetch` inside components:** Route all API calls through `src/api/` and consume via hooks in `src/hooks/`. Always unpack the `{ data: <payload> }` response envelope safely.
- **ESLint React Hooks v5+ compliance:**
  - Never self-reference a `useCallback` variable inside its own closure (`react-hooks/immutability`) — store it in a `useRef` synchronized via `useEffect`.
  - Avoid synchronous `setState` calls directly inside `useEffect` bodies (`react-hooks/set-state-in-effect`).
- **Tailwind CSS 4:** Use utility classes and `cn()` (`clsx` + `tailwind-merge`). No inline `style` props except dynamic computed values.
- **Motion:** Use `motion` and `AnimatePresence` for mount/unmount transitions; define animation variants outside the component body.
- **Icons:** Use `lucide-react` only. Do not add external UI component libraries without explicit approval.

---

## Backend & Database Rules (Express 4 + `better-sqlite3`)

- All routes are prefixed with `/api`. Return `{ data: <payload> }` on success and `{ error: "<message>" }` on failure with accurate HTTP status codes (`200`, `201`, `400`, `404`, `500`).
- Validate all inputs before querying the DB. File uploads use `multer` `memoryStorage` and accept `.srt` / `.vtt` only.
- Express 4 does not auto-catch `async` route errors: wrap every `async` handler in `try/catch`, log internally with `console.error`, and never leak raw internal errors to the client.
- **Database abstraction:** Always import `getDatabase()` from `db/index.ts` — never import `db/sqlite.ts` directly in routes.
- `better-sqlite3` is synchronous (do not `await` DB calls). Always use **prepared statements** — never interpolate values into SQL strings. Wrap SQLite `ALTER TABLE` migrations in `try/catch`.

---

## AI Provider Layer & Output Guardrails

All AI calls run server-side through `providers/`. Never expose API keys or call provider SDKs from the browser (`VITE_*`).

### Defensive Parsing & Token Budgeting
- **Never rely on naive `JSON.parse`** for long or local LLM outputs. Route structured responses through the multi-stage repair pipeline (`parseAndRepairJsonArray` / `extractIndividualObjects` in `src/lib/listeningValidator.ts` and provider helpers): strip `<think>` blocks and markdown fences → direct parse → truncation repair at last `}` → brace-depth object extraction.
- **Loop safety in scanners:** Never place outer cursor advancement after a `continue` inside nested string-scanning loops; always advance unconditionally after the inner scan ends.
- **Batch prompt token budgets:** When adding nested metadata to batch extraction prompts, bound every free-form string field with explicit word limits, verify against `GEMINI_MAX_OUTPUT_TOKENS` (default `65536`), and guard array-unnesting helpers so child arrays (e.g. `examples`) are never mistaken for top-level item arrays.
- **TTS & Verification:** `GeminiTTSProvider` wraps raw 24kHz PCM bytes with a 44-byte WAV header and returns `verificationStatus: 'instructed_unverified'` until verified. Piper TTS runs via `child_process.spawn` (stdin → stdout WAV) and validates `PIPER_BINARY_PATH` / `PIPER_MODEL_PATH` at startup.

---

## Environment Variables (`.env.local`)

Never commit `.env.local`. Validate required vars for active `TEXT_PROVIDER` / `TTS_PROVIDER` at startup.

| Variable | Default | Description |
|---|---|---|
| `TEXT_PROVIDER` | `gemini` | `gemini` / `openai` / `ollama` / `llamacpp` |
| `GEMINI_API_KEY` | — | Google Gemini API key |
| `GEMINI_TEXT_MODEL` | `gemini-3.8-flash` | Gemini text model |
| `GEMINI_MAX_OUTPUT_TOKENS` | `65536` | Max output tokens for batch extraction |
| `OPENAI_API_KEY` / `OPENAI_BASE_URL` | `https://api.openai.com` | OpenAI or compatible endpoint |
| `OLLAMA_BASE_URL` / `OLLAMA_TEXT_MODEL` | `http://localhost:11434` / `llama3` | Local Ollama config |
| `LLAMACPP_BASE_URL` / `LLAMACPP_TEXT_MODEL` | `http://localhost:8080` / `default` | Local llama.cpp config |
| `TTS_PROVIDER` | `gemini` | `gemini` / `openai` / `piper` |
| `GEMINI_TTS_MODEL` | `gemini-3.1-flash-tts-preview` | Gemini TTS model |
| `OPENAI_TTS_MODEL` / `OPENAI_TTS_VOICE` | `tts-1` / `alloy` | OpenAI TTS config |
| `PIPER_BINARY_PATH` / `PIPER_MODEL_PATH` | `piper` / — | Local Piper executable & `.onnx` model |
| `DB_PROVIDER` | `sqlite` | Active database backend |

---

## Testing Rules (TDD with Vitest)

- Follow TDD and colocate tests next to source files (`*.test.ts`). Cover at least one happy path and one primary error/edge case per feature.
- **No real AI API calls in tests:** Inject `FakeTextProvider` and `FakeTTSProvider` (`src/test/fakes.ts`) for route and integration tests.
- **No DB mocks in route tests:** Use real in-memory SQLite (`new SQLiteDatabase(':memory:')`) via `IDatabase`.

---

## Local Documentation (`docs/` — Gitignored)

`docs/` is gitignored so local planning notes and environment-specific logs stay private. If `docs/` does not exist locally, create it on demand when logging:
- `docs/MISTAKES.md` — Record significant bugs, wrong assumptions, and fixes (`What went wrong` / `Fix` / `How to avoid next time`).
- `docs/CHANGELOG.md` — Record breaking changes, new providers, endpoints, env vars, or schema migrations.
