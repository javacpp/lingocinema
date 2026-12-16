<div align="center">
  <h1>🎬 LingoCinema</h1>
  <p><b>Learn natural spoken English from movies and TV shows — powered by cloud or local AI.</b></p>
</div>

## Overview

LingoCinema is a full-stack TypeScript application that transforms movie and TV subtitle files (`.srt` / `.vtt`) into structured English study sessions. It combines two learning workflows behind a provider-agnostic AI backend:

1. **Vocabulary & Idiom Extraction:** Extracts CEFR-graded (A1–C2) words, idioms, slang, and grammar points with bilingual definitions (EN/ZH), phonetics, word forms, and contextual examples.
2. **Listening Difficulties (Connected Speech Traps):** Identifies authentic spoken English reductions across 7 phonetic categories (*catenation, assimilation, elision, weak forms, h-dropping, contractions, and subtitle mishearing traps*), generates CEFR B1 practice sentences, and synthesizes multi-accent audio with verification metadata.

---

## Architecture & AI Harness Highlights

Rather than treating LLMs as reliable black boxes, LingoCinema is built around a **defensive local AI harness** designed to keep non-deterministic cloud and local models predictable:

* **Provider-Agnostic Decoupling:** Database (`IDatabase`), Text LLM (`TextProvider`), and TTS (`TTSProvider`) are strictly isolated behind TypeScript interfaces and runtime factories—allowing hot-swapping between cloud APIs (Gemini, OpenAI) and offline local engines (Ollama, llama.cpp, Piper TTS).
* **Deterministic Output Guardrails & Self-Repair Loop:** `src/lib/listeningValidator.ts` implements a multi-stage JSON truncation repair engine (stripping `<think>` reasoning blocks, closing truncated arrays, and falling back to a brace-depth object scanner) paired with a 3-layer domain validator (substring integrity, phonological pattern checks, and CEFR B1 lexical complexity guards). Validation failures feed structured error diagnostics back into the generation prompt for automated retry.
* **Multimodal Audio Verification:** Synthesized TTS clips start in an explicit `instructed_unverified` state (`providers/tts/gemini.ts`) and can be independently audited via `AUDIO_VERIFY_PROMPT` against a strict response schema to verify whether connected-speech reductions actually occurred.
* **Test Simulation Harness & Agent Protocols:** Repo-level `AGENTS.md` and `GEMINI.md` enforce strict TypeScript (`strict: true`, zero `any`), ESLint 9 flat config, and fast offline verification—13 Vitest suites backed by `FakeTextProvider`, `FakeTTSProvider` (`src/test/fakes.ts`), and in-memory SQLite (`:memory:`) so zero live API calls occur in tests.

---

## Selected Engineering Lessons (LLM & Systems Reliability)

During development, significant bugs and LLM failure modes were logged locally to refine prompts, parsers, and guardrails. Highlights include:

* **Structured Output Single-Item Collapse & Token Budgeting:** Adding nested multi-sentence `examples` and open-ended grammatical metadata inflated per-item token usage ~10x, causing Flash models to hit output ceilings or trigger false array unnesting (extracting inner `examples` instead of top-level items). *Fix:* Raised `maxOutputTokens` to `65536`, enforced strict per-field word budgets in prompts, and added structural unnesting guards (`key !== 'examples' && 'term' in val[0]`).
* **Parser Infinite Loop on Unclosed String at EOF:** When a truncated local LLM response ended inside an unclosed JSON string (e.g. `{"broken": "unclosed`), the `inString` fast-path skipped the loop advancement guard in the brace-depth scanner, causing an infinite loop. *Fix:* Tracked `closedAt` explicitly and unconditionally advanced the outer cursor to `text.length` when an object fails to close.
* **Resilient JSON Recovery for Long Batches:** Exhaustive subtitle analysis (60–100+ items) frequently produced markdown fences, reasoning preambles, or token-boundary truncations that broke naive `JSON.parse`. *Fix:* Unified a multi-stage repair and object-level fallback pipeline across both Gemini and OpenAI-compatible providers.

---

## Tech Stack

* **Frontend:** React 19, TypeScript (strict), Tailwind CSS 4, Framer Motion, Vite
* **Backend:** Node.js, Express 4, `better-sqlite3`
* **Text LLM Providers:** Google Gemini, OpenAI, Ollama (local), llama.cpp (local)
* **TTS Providers:** Google Gemini TTS, OpenAI TTS, Piper TTS (local binary with WAV caching)
* **Quality & Testing:** Vitest, Supertest, ESLint 9 (flat config), Prettier

---

## Project Structure

```text
lingocinema/
├── AGENTS.md                 # Autonomous agent execution protocol & invariants
├── GEMINI.md                 # Repository architecture, rules, and conventions
├── db/                       # IDatabase contract, SQLite impl, and tests
├── providers/
│   ├── text/                 # TextProvider interface, Gemini/OpenAI/local impls, prompts
│   └── tts/                  # TTSProvider interface, Gemini/OpenAI/Piper, cache & registry
├── server.ts                 # Express API entrypoint & Vite middleware
└── src/
    ├── api/                  # Frontend typed API clients
    ├── components/listening/ # Listening traps UI components
    ├── hooks/                # Audio player & data-fetching hooks
    ├── lib/                  # Deterministic validators, subtitle/phonetic parsers
    ├── routes/               # Modular Express route handlers
    ├── test/                 # FakeTextProvider, FakeTTSProvider, fixtures
    └── types/                # Shared TypeScript contracts
```

---

## Quick Start

### Prerequisites
* **Node.js v22 LTS** *(Node v23 has known compatibility issues with `tsx` and native `better-sqlite3` builds)*
* A **Cloud API Key** (Google Gemini or OpenAI) **or** a local engine (`Ollama` / `llama.cpp` / `Piper`)

### Setup & Run

1. **Install dependencies**
   ```bash
   npm install
   ```

2. **Configure environment variables**
   ```bash
   cp .env.example .env.local
   ```
   Edit `.env.local` for your preferred provider:
   ```env
   # Option A: Cloud APIs
   GEMINI_API_KEY=your_gemini_api_key_here
   GEMINI_MAX_OUTPUT_TOKENS=65536

   # Option B: Local LLMs (Ollama / llama.cpp)
   TEXT_PROVIDER=ollama
   OLLAMA_BASE_URL=http://localhost:11434
   OLLAMA_TEXT_MODEL=qwen2.5:7b

   # Option C: Local TTS (Piper)
   TTS_PROVIDER=piper
   PIPER_BINARY_PATH=/absolute/path/to/piper
   PIPER_MODEL_PATH=/absolute/path/to/en_GB-alan-medium.onnx
   ```

3. **Start the development server**
   ```bash
   npm run dev
   ```
   Open [http://localhost:3000](http://localhost:3000).

4. **Run verification checks (Tests, Lint, Build)**
   ```bash
   npx vitest run    # Run all unit & route tests (offline via fakes + in-memory SQLite)
   npm run lint      # TypeScript strict check (tsc --noEmit) + ESLint
   npm run build     # Production Vite build
   ```

### Local Notes & Logs (`docs/`)
The `docs/` directory is intentionally gitignored to keep personal design drafts, progress trackers, and local mistake logs private. Contributors or local coding agents may optionally create `docs/MISTAKES.md` and `docs/CHANGELOG.md` locally.
