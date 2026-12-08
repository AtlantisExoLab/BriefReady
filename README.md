# BriefReady

**Eliminate scope creep before a single pixel is pushed or a line of code is written.**

BriefReady is a full-stack Next.js client intake and scope verification studio that transforms messy custom emails, Slack/WhatsApp dumps, and spoken voice notes into **100% quote-grounded requirements**, **color-coded source highlights**, **tone-matched clarifying messages**, and **client sign-off exports**.

Instead of trusting opaque AI summaries, BriefReady keeps the client's raw request on the left and links every extracted date, time, budget, deliverable, rule, key clause, and ambiguity back to its verbatim `source_quote` span with glowing SVG dotted tethers.

---

## Table of Contents

1. [What's New & Shipped Features](#whats-new--shipped-features)
2. [Dual Theme System (Olive-Sage Light Mode & Obsidian Dark Mode)](#dual-theme-system)
3. [System Architecture Diagram](#system-architecture-diagram)
4. [Authentication & Dual-Persistence Model](#authentication--dual-persistence-model)
5. [Backend REST API Reference (`/api/*`)](#backend-rest-api-reference)
6. [Custom Email Extraction & Quote Grounding Engine](#custom-email-extraction--quote-grounding-engine)
7. [Voice Assistant Pipeline (Dictation + Read-Aloud)](#voice-assistant-pipeline)
8. [Data Schema & Cloud Firestore Security Rules](#data-schema--cloud-firestore-security-rules)
9. [Exports, Clarity Scoring & Keyboard-Friendly Actions](#exports--clarity-scoring)
10. [Repository File Structure](#repository-file-structure)
11. [Getting Started, Scripts & GitHub Packaging](#getting-started-scripts--github-packaging)

---

## What's New & Shipped Features

- **3-Way Post-Intro Authentication (`OpeningIntro.tsx`, `LoginGate.tsx`, `briefRepository.ts`):**
  - Animated studio intro launches into a 3-way login gate (`Login with Email`, `Continue with Apple ID`, `Continue as Guest`).
  - Email and Apple ID accounts persist briefs, notes, and snapshots in **Cloud Firestore** (or UID-scoped local database offline); **Continue as Guest** requires zero credentials and stores data strictly in volatile memory so everything erases cleanly on exit.
- **Custom Email & General Clause Extraction (`fallbackAnalyzer.ts`, `quoteMatcher.ts`, `/api/analyze`):**
  - Extracts multiple dates, times, timezones, numeric dates (`MM/DD/YYYY`, `YYYY-MM-DD`), weekdays, relative deadlines (`within 48 hours`, `EOD`, `Q4`), multi-currency budgets (`$`, `€`, `£`, `₹`, `USD`, `k`), deliverables, bullets, labeled callouts (`Important:`, `Venue:`, `Deadline:`), obligations, venues/contacts, AND **Stage 7b** general prose clauses without cutting words in half.
  - Uses shortest-span overlap resolution in `quoteMatcher.ts` and monotonic `reqSeq++` IDs for deterministic `100%` (`N/N quotes verified`) grounding.
- **Voice Assistant Input & Playback (`RawInputPanel.tsx`, `StructuredBriefPanel.tsx`, `/api/transcribe`):**
  - Sequential microphone acquisition (`getUserMedia` first), real-time Web Audio `AnalyserNode` level meter, seamless pause auto-restart on continuous `SpeechRecognition`, graceful `rec.onend` flush on stop, Gemini multimodal audio refinement, in-panel `<audio>` playback fallback, instant `Demo Voice`, and Web `SpeechSynthesis` **Listen / Stop** buttons on both **2. Verified Brief** and **3. Clarify Client**.
- **Video-Matched Olive-Sage Light Mode & Preserved Dark Mode (`globals.css`):**
  - Updated `:root` Light Mode to warm alabaster & forest-olive (`#eeefe7` canvas, `#fcfcfa` panels, `#4d7c2f` / `#629241` olive accents, warm blush/amber clarification cards, and subtle login background cards) while preserving `html.dark` (`#060914`, `#6366F1` indigo, `#06B6D4` cyan) pixel-for-pixel.
- **Focused Unobstructed Chrome (`HeaderBar.tsx`, `page.tsx`):**
  - Removed header `User Manual` / `Demo Sync` clutter and removed the floating `Links: All` overlay pill between panels.

---

## Dual Theme System

Theme switching is controlled cleanly in `src/app/globals.css` via `:root` (Light Mode) and `html.dark` (Dark Mode), toggled dynamically from `HeaderBar.tsx`:

| Visual Element | Light Mode (`:root` — Olive-Sage Alabaster) | Dark Mode (`html.dark` — Preserved Obsidian) |
|---|---|---|
| **Canvas Background (`--br-bg`)** | `#eeefe7` with `rgba(79,123,51,0.14)` dot grid | `#060914` with `rgba(99,102,241,0.16)` dot grid |
| **Panels & Subpanels** | `#fcfcf9` (`92%` alpha) / `#f0f1e9` stone cards | `rgba(15,23,42,0.74)` / `rgba(30,41,59,0.56)` |
| **Primary Accent & Brand Badge** | Forest Olive gradient `#4d7c2f` -> `#629241` | Indigo-Cyan `#6366F1` -> `#8B5CF6` -> `#06B6D4` |
| **Primary Buttons (`Export PDF`, `Generate Brief`, Active Tab)** | Olive gradient `#4c7a2d` -> `#5d8d3c` (`white` text) | Indigo-Cyan gradient (`white` text) |
| **Clarification Cards (`Ask Client`)** | Warm cream `#fbf5ea` / blush `#faf0ee` with high-contrast amber/rose ink | Translucent amber/rose dark cards |
| **Highlights Mode Toggle** | `#6366F1` active indigo pill + active tether beam | `#6366F1` active indigo pill + active tether beam |

---

## System Architecture Diagram

```mermaid
flowchart LR
    subgraph Client ["Next.js 16 App Router (React 19 + TypeScript + Tailwind v4)"]
        Intro["OpeningIntro -> LoginGate\n(Email / Apple ID / Ephemeral Guest + Light/Dark Tokens)"]
        Left["RawInputPanel (Left)\n(Email / Presets / Highlights Toggle / Voice Capture + Demo)"]
        Matcher["quoteMatcher.ts\n(Exact + Normalized Offsets & Shortest-Span Grouping)"]
        Right["StructuredBriefPanel (Right)\n(Verified Brief + Listen / Clarify Client + Team & History)"]
        Export["exportBrief.ts\n(jspdf Sign-Off PDF + Notion/Jira/Trello Markdown)"]
    end

    subgraph API ["Next.js Route Handlers (Server-Side)"]
        Analyze["POST /api/analyze\n(gemini-4-hydrogen JSON Schema OR analyzeBriefFallback)"]
        Clarify["POST /api/clarify\n(gemini-4-hydrogen Tone Rewrite OR rewriteClarifyingMessageFallback)"]
        Transcribe["POST /api/transcribe\n(gemini-3.5-transcribe -> gemini-4-hydrogen -> browser-only)"]
    end

    subgraph Storage ["Auth & Persistence"]
        Cloud["Firebase Auth + Cloud Firestore\n(users/{uid}, briefs/{briefId}, onSnapshot)"]
        Local["Persistent Local DB Adapter\n(localStorage + BroadcastChannel per UID)"]
        Guest["Volatile In-Memory State\n(getFreshGuestBriefs — Clears on Exit)"]
    end

    Intro --> Left
    Left -->|"JSON { rawInput }"| Analyze
    Left -->|"FormData (audio Blob)"| Transcribe
    Analyze --> Matcher --> Left
    Matcher --> Right
    Right --> Clarify
    Right <--> Cloud
    Right <--> Local
    Right <--> Guest
    Right --> Export
```

---

## Authentication & Dual-Persistence Model

Handled across `src/components/LoginGate.tsx`, `src/lib/briefRepository.ts`, `src/lib/firebase.ts`, and `src/app/page.tsx`:

1. **Cloud Mode (when valid `NEXT_PUBLIC_FIREBASE_*` variables are present in `.env.local`):**
   - **Email:** `createUserWithEmailAndPassword` / `signInWithEmailAndPassword`
   - **Apple ID:** `OAuthProvider("apple.com")` via `signInWithPopup`
   - **Persistence:** Subscribes live with `onSnapshot` across `where("memberIds", "array-contains", user.uid)` and `where("collaboratorEmails", "array-contains", email)`. Empty accounts seed with sample presets via `seedCloudSamplesForUser(user)`. Writes use `saveCloudBrief`, `updateCloudBriefFields`, and `deleteCloudBrief`.
2. **Local Persistent Database Mode (when Firebase env vars are omitted):**
   - **Email (`signInLocalEmail`) & Apple ID (`signInLocalApple`):** Stores account credentials (`uid`, `email`, `provider`) in `briefready.db.accounts.v1`, active session in `briefready.db.session.v1`, and per-UID briefs in `briefready.db.briefs.<uid>` synced across tabs with `BroadcastChannel("briefready-account-sync")`.
3. **Ephemeral Guest Mode (`onContinueAsGuest`):**
   - Bypasses sign-in completely (`getFreshGuestBriefs()`), storing edits solely in React component memory. Signing out or closing the browser/tab discards all session edits permanently.

---

## Backend REST API Reference

All endpoints live under `src/app/api/*`, keep `GEMINI_API_KEY` strictly on the server, validate inputs with `zod`, and degrade cleanly into zero-key deterministic fallbacks if `GEMINI_API_KEY` is unset or a request fails.

### 1. `POST /api/analyze` (`src/app/api/analyze/route.ts`)
Extracts a quote-grounded structured brief from raw client copy or voice transcripts.

- **Request Body (`AnalyzeRequestSchema`):**
  ```json
  { "rawInput": "Hi Team, launch SaaS dashboard on Dec 14 at 2:30 PM EST..." }
  ```
  *(Requires string length `>= 3`)*
- **AI Execution:** When `GEMINI_API_KEY` is present, calls `client.interactions.create` on `model: "gemini-4-hydrogen"` with strict `EXTRACTION_JSON_SCHEMA` (`application/json`) enforcing concise verbatim `source_quote` substrings, separated `ambiguities`, and unstated essentials placed inside `missingDetails`.
- **Fallback Execution:** When `GEMINI_API_KEY` is missing or errors, automatically invokes `analyzeBriefFallback(rawInput)` (`engine: "demo-fallback"`).
- **Response Body (`StructuredAnalysisResponse`):**
  ```json
  {
    "title": "Horizon Labs Project Brief",
    "clientName": "Horizon Labs",
    "industry": "SaaS & Software",
    "summary": "Verified brief summary...",
    "requirements": [
      {
        "id": "req-...",
        "category": "Timeline | Budget | Deliverables | Visual Style | Constraint | Brand / Project | Industry",
        "label": "Date & Time",
        "value": "Dec 14 at 2:30 PM EST",
        "source_quote": "Dec 14 at 2:30 PM EST",
        "verified": false,
        "confidence": 96
      }
    ],
    "ambiguities": [{ "id": "amb-...", "phrase": "...", "reason": "...", "suggested_question": "...", "source_quote": "...", "resolved": false }],
    "missingDetails": [{ "id": "miss-...", "item": "...", "impact": "...", "suggested_question": "...", "resolved": false }],
    "clarifyingMessage": "...",
    "engine": "gemini-4-hydrogen | demo-fallback"
  }
  ```
- **Error Status:** `400` `{ "error": "Unable to analyze brief input." }` if request JSON fails validation and fallback cannot run.

### 2. `POST /api/clarify` (`src/app/api/clarify/route.ts`)
Rewrites open ambiguities and missing critical details into a client-ready outreach message in the selected Voice Profile.

- **Request Body (`ClarifyRequestSchema`):**
  ```json
  {
    "clientName": "Horizon Labs",
    "title": "Horizon Labs Project Brief",
    "summary": "Optional summary",
    "ambiguities": [...],
    "missingDetails": [...],
    "voiceProfile": "warm | executive | friendly | custom",
    "customToneSample": "Optional user writing sample when voiceProfile === 'custom'"
  }
  ```
- **Voice Profiles:**
  - `warm`: Warm & Collaborative agency partner tone
  - `executive`: Direct & Executive bulleted summary focused on timelines & sign-off dates
  - `friendly`: Friendly Freelancer upbeat tone
  - `custom`: Replicates cadence & style of `customToneSample`
- **Response (`200 OK`):**
  ```json
  { "clarifyingMessage": "...", "engine": "gemini-4-hydrogen | demo-fallback" }
  ```
- **Error Status:** `400` if `ClarifyRequestSchema` rejects invalid payload.

### 3. `POST /api/transcribe` (`src/app/api/transcribe/route.ts`)
Refines recorded browser voice blobs into punctuated text.

- **Request Body:** `multipart/form-data` containing field `audio` (`Blob`, e.g., `audio/webm` or `audio/mp4`).
- **Model Pipeline:**
  1. Checks `GEMINI_API_KEY`; if absent/placeholder, returns `{ "transcript": "", "mode": "browser-only" }`.
  2. First tries `GoogleGenAI({ apiKey, apiVersion: "v1beta" }).interactions.create` with `model: "gemini-3.5-transcribe"`.
  3. Falls back to `gemini-4-hydrogen` multimodal audio + text prompt (`client.interactions.create`).
- **Response (`200 OK`):**
  ```json
  { "transcript": "Cleaned transcript text", "mode": "gemini-3.5-transcribe | gemini-4-hydrogen | browser-only" }
  ```
- **Error Status:** `400` `{ "error": "Missing audio blob." }` if `audio` is not a `Blob`; otherwise returns graceful `{ "transcript": "", "mode": "browser-only" }`.

---

## Custom Email Extraction & Quote Grounding Engine

### Multi-Stage Fallback Analyzer (`src/lib/fallbackAnalyzer.ts`)
Designed so custom client emails with or without bullet points highlight cleanly even without an AI API key:
- **Stage 1–2 (`Brand / Project` & `Industry`):** Extracts partner/company names (including lowercase mentions like `reaching out from youtube`) and maps industry keywords (`SaaS`, `Creator Partnerships`, `E-Commerce`, `FinTech`, etc.).
- **Stage 3 (`Timeline` — Emerald `#10B981`):** `DATE_AND_TIME_PATTERNS` scans up to 8 non-overlapping dates, times, timezones (`EST`, `PST`, `UTC`, `IST`), numeric dates (`MM/DD/YYYY`, `YYYY-MM-DD`), weekday windows (`Friday at 3:30 PM`, case-safe abbreviated days), and relative deadlines (`within 48 hours`, `EOD`, `Q4`).
- **Stage 4 (`Budget` — Rose `#F43F5E`):** Matches currency expressions (`$`, `€`, `£`, `₹`, `USD`, `EUR`, `k` notation), ranges (`$18,000 - $22,000`), hourly/project rates, and media-kit/rate asks without capturing trailing punctuation.
- **Stage 5–7 (`Deliverables`, Bullets, Callouts & Obligations — Cyan `#06B6D4` / Purple `#A855F7`):** Extracts bullet lists, labeled callouts (`Important:`, `Note:`, `Deadline:`, `Venue:`, `Priority:`), imperative obligations (`Please make sure...`, `Do not...`, `supports...`), venues (`Conference Room B`, `Google Meet`), URLs, emails, and phones. Splits cleanly around inline dates/budgets (`addImportantPoint`) and re-anchors overlapping single-word `Industry` tags so full requirements stay highlighted.
- **Stage 8 (`Ambiguities` — Amber `#F59E0B`):** Flags vague buzzwords, open deliverables, flexible budgets, and unpinned timelines (`asap`, `soon`, `still finalizing`). Runs before Stage 7b so ambiguous phrases remain amber.
- **Stage 7b (`General Clause-Level Important Point Extractor`):** Splits prose sentences into clean clauses, strips leading greeting/conversational fluff (`Hi Team,`, `If you're interested,`, `[Voice Note]:`), splits around already-extracted spans, and extracts informative clauses containing `>= 2` non-filler content words while skipping greetings/flattery (`GREETING_OR_FLATTERY_RX`). Uses monotonic `reqSeq++` IDs so `groundedMap` keys never collide.

### Deterministic Quote Grounder (`src/lib/quoteMatcher.ts`)
- `findQuoteSpan(rawText, quote)` locates `[start, end)` via exact match, case-insensitive match, or whitespace/smart-quote-normalized character index mapping.
- `buildAnchoredSegments` sorts resolved anchors **shortest-span-first** so inner dates, budgets, or ambiguities highlight cleanly inside longer text while `allAnchorIds` lets hovered requirement cards trace back via `QuoteTetherOverlay.tsx`.

---

## Voice Assistant Pipeline

1. **Voice Input (`RawInputPanel.tsx`):**
   - Requests `navigator.mediaDevices.getUserMedia({ audio: true })` **before** launching `SpeechRecognition` to eliminate permission/mic-lock errors.
   - Attaches a Web Audio `AudioContext` + `AnalyserNode` meter (`micLevel` 0–100%) alongside `MediaRecorder` (`audio/webm` / `audio/mp4`) and continuous `SpeechRecognition`.
   - `rec.onend` commits finalized speech into `accumulatedFinalRef` and auto-restarts on silence timeouts while active; clicking **Stop & Parse** waits up to `450ms` via `recFlushPromiseRef` so final syllables flush cleanly before calling `/api/transcribe` (falling back to local Speech transcript, or rendering an `<audio controls>` player if offline browser speech engines fail).
   - **Demo Voice** injects a sample founder voice note and triggers immediate analysis.
2. **Voice Output (`StructuredBriefPanel.tsx`):**
   - **Listen / Stop** buttons inside `2. Verified Brief` and `3. Clarify Client` use browser `window.speechSynthesis` (`SpeechSynthesisUtterance`) with unmount cleanup so you can audition briefs and clarifying emails aloud.

---

## Data Schema & Cloud Firestore Security Rules

- **Core Types (`src/types/brief.ts`):** `ProjectBrief` tracks `id`, `title`, `clientName`, `industry`, `status` (`Draft | Needs Clarification | Client Approved`), `rawInput`, `summary`, `requirements[]`, `ambiguities[]`, `missingDetails[]`, `clarifyingMessage`, `voiceProfile`, `customToneSample`, `notes[]`, `versions[]`, `ownerId`, `memberIds[]`, `collaboratorEmails[]`, `analysisEngine`, `createdAt`, and `updatedAt`.
- **Firestore Security Rules (`firestore.rules`):**
  - `users/{uid}`: Owner-only CRUD (`request.auth.uid == userId`), immutable `uid` & `createdAt`, validated email/ISO date/voiceProfile.
  - `briefs/{briefId}`: Readable by owner, `memberIds`, or lowercase token email in `collaboratorEmails`; creatable when setting self as `ownerId` and inside `memberIds`; updatable by collaborators while locking immutable `id`/`ownerId`/`createdAt` and restricting `memberIds`/`collaboratorEmails` changes strictly to `ownerId`; deletable exclusively by `ownerId`. Enforces field whitelists (`hasOnlyAllowedFields`) and string/list bounds (`rawInput <= 50000`, `requirements/ambiguities/missingDetails <= 50`, `notes <= 100`).

---

## Exports & Clarity Scoring

Handled in `src/lib/exportBrief.ts`:
- **`computeScopeClarity(brief)`:** Computes percentage of verified requirements + resolved ambiguities + resolved missing details displayed in `HeaderBar.tsx`.
- **`generateBriefMarkdown(brief, target)`:** Formats checklists + quote proofs cleanly for **Notion**, **Jira** (`h1.`, `*`, `{quote}`), or **Trello**, with clipboard copy and `.md` download.
- **`downloadPdfBrief(brief)`:** Uses `jspdf` (`helvetica`, WinAnsi-safe punctuation normalization via `pdfSafeText`) to output an A4 Client Sign-Off Brief PDF listing requirements, `[Grounded]`/`[Inferred]` badges, open questions, and client signature lines.

---

## Repository File Structure

```text
BriefReady/
├── src/
│   ├── app/
│   │   ├── api/analyze/route.ts         # Structured brief extractor (Gemini / fallback)
│   │   ├── api/clarify/route.ts         # Voice-profile message rewriter
│   │   ├── api/transcribe/route.ts      # Audio transcription proxy
│   │   ├── globals.css                  # :root (Olive-Sage Light) & html.dark (Obsidian)
│   │   ├── layout.tsx                   # Root HTML shell & fonts
│   │   └── page.tsx                     # Split workspace, auth/DB routing, toast & state
│   ├── components/
│   │   ├── OpeningIntro.tsx             # Animated studio splash
│   │   ├── LoginGate.tsx                # 3-way Email / Apple ID / Guest gate + ambient cards
│   │   ├── HeaderBar.tsx                # Brief selector, Clarity ring, Theme toggle, MD/PDF
│   │   ├── RawInputPanel.tsx            # Left highlighter/editor, mic meter & voice capture
│   │   ├── StructuredBriefPanel.tsx     # Right tabs (Brief, Clarify, Team), Listen read-aloud
│   │   └── QuoteTetherOverlay.tsx       # Flowing SVG dotted quote-to-card connectors
│   ├── lib/
│   │   ├── fallbackAnalyzer.ts          # Stages 1-8 + Stage 7b clause extractor & clarifier
│   │   ├── quoteMatcher.ts              # Deterministic span matcher & overlap resolver
│   │   ├── briefRepository.ts           # Firestore + LocalStorage + Guest memory adapters
│   │   ├── firebase.ts                  # Conditional Firebase app/auth/db init
│   │   ├── exportBrief.ts               # jsPDF sign-off PDF, MD formatters & Clarity score
│   │   ├── clipboard.ts                 # Safe clipboard write helper
│   │   └── samples.ts                   # Pre-seeded interactive sample presets
│   └── types/brief.ts                   # TypeScript interfaces & categories
├── firestore.rules                      # Strict schema-validated Cloud Firestore rules
├── firebase.json                        # Firestore rules reference
├── next.config.ts / tsconfig.json / postcss.config.mjs / eslint.config.mjs
├── .env.local.example / .gitignore / package.json / package-lock.json
├── BriefReady-README.pdf                # Printable PDF technical documentation
└── BriefReady-User-Manual.pdf           # Printable visual step-by-step user manual
```

---

## Getting Started, Scripts & GitHub Packaging

### 1. Local Setup
```bash
npm install
npm run typecheck
npm run lint
npm run dev       # Development server at http://localhost:3000
```
For production:
```bash
npm run build
npm run start     # Serves optimized production build on http://localhost:3000
```

### 2. Optional Environment Variables (`.env.local`)
Copy `.env.local.example` to `.env.local`:
```env
GEMINI_API_KEY=your_gemini_api_key_here
NEXT_PUBLIC_FIREBASE_API_KEY=your_firebase_api_key
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your_project_id.firebaseapp.com
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your_project_id
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your_project_id.appspot.com
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your_messaging_sender_id
NEXT_PUBLIC_FIREBASE_APP_ID=your_firebase_app_id
```
Leaving `.env.local` empty activates **Interactive Demo Mode** (deterministic Stage 1–8 + 7b analyzer, UID-scoped persistent local accounts, and ephemeral Guest sessions).

### 3. Lightweight GitHub Source Package (`< 25 MB`)
Stripped standalone copy in `github-ready-source/` and compressed in `BriefReady-GitHub-Source.zip` (`~0.5 MB`), excluding `node_modules` and `.next` so it uploads directly to GitHub and runs identically on any device after `npm install`.

---

## AI & Tooling Disclosure

- **Development & Architecture Assistance:** Built with **Google Antigravity** for UI prototyping, architecture planning, fallback extraction enhancements, Firestore rules authoring, and live verification.
- **Runtime AI & Speech APIs:** **Google Gemini API** (`@google/genai` SDK using `gemini-4-hydrogen` and `gemini-3.5-transcribe`) combined with browser-native Web Speech API (`SpeechRecognition`, `SpeechSynthesis`) and `MediaRecorder` / Web Audio `AnalyserNode`.
