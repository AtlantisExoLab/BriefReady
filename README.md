# BriefReady

**Eliminate scope creep before a single pixel is pushed or a line of code is written.**

BriefReady is a full-stack Next.js client intake and scope verification studio that transforms messy custom emails, uploaded client documents (`.pdf`, `.docx`, `.txt`, `.md`, `.eml`, `.csv`), IMAP inbox threads, and spoken voice notes into **100% quote-grounded requirements**, **contradiction-checked revisions**, **scope-creep diffs & Change Order PDFs**, **tone-matched clarifying messages**, and **client sign-off exports**.

Instead of blindly trusting opaque AI summaries, BriefReady keeps the client's raw transcript on the left and links every extracted date, time, budget, deliverable, rule, and ambiguity back to its verbatim `source_quote` span with interactive color-coded highlights and glowing SVG dotted tethers.

---

## Table of Contents

1. [What's New & Complete Feature Set](#whats-new--complete-feature-set)
2. [Dual Theme System (Olive-Sage Light Mode & Obsidian Dark Mode)](#dual-theme-system)
3. [System Architecture Diagram](#system-architecture-diagram)
4. [Authentication, Profile Studio & Persistence Model](#authentication-profile-studio--persistence-model)
5. [Multi-Source Merging, Coordinate PDF Parsing & Contradictions](#multi-source-merging-coordinate-pdf-parsing--contradictions)
6. [Scope-Creep Baseline Diff & Formal Change-Order Generator](#scope-creep-baseline-diff--formal-change-order-generator)
7. [Direct TLS IMAP Email Importer & Slack Backend APIs](#direct-tls-imap-email-importer--slack-backend-apis)
8. [Complete Backend REST API Reference (`9` Endpoints)](#complete-backend-rest-api-reference)
9. [Custom Email Extraction & Quote Grounding Engine](#custom-email-extraction--quote-grounding-engine)
10. [Voice Assistant Pipeline (Dictation + Read-Aloud)](#voice-assistant-pipeline)
11. [Data Schema & Cloud Firestore Security Rules](#data-schema--cloud-firestore-security-rules)
12. [Exports, Clarity Scoring & Printable PDF Manuals](#exports-clarity-scoring--printable-pdf-manuals)
13. [Repository File Structure](#repository-file-structure)
14. [Getting Started, Scripts & Environment Setup](#getting-started-scripts--environment-setup)

---

## What's New & Complete Feature Set

- **Multi-Source Brief Merging & Contradiction Detector (`RawInputPanel.tsx`, `StructuredBriefPanel.tsx`, `/api/merge-analyze`, `sourceFormatting.ts`):**
  - Upload `.pdf`, `.docx`, `.txt`, `.md`, `.eml`, or `.csv` files up to `12 MB` (`POST /api/parse-document`), or append follow-up client messages without overwriting `rawInput`.
  - Appended blocks preserve clean timestamped source boundaries (`--- Source: [Label] (YYYY-MM-DD HH:MM UTC) ---`) so `quoteMatcher.ts` and `QuoteTetherOverlay.tsx` keep tracing quotes accurately.
  - Cross-checks incoming sources against existing verified requirements (`BriefContradiction[]`) and renders an interactive resolution card inside **2. Verified Brief** (**Keep Original**, **Accept New Value** with automatic snapshot logging, or **Send to Clarifier**).
- **Coordinate-Reconstructed PDF Extraction (`src/lib/documentParser.ts`, `unpdf`):**
  - Uses `unpdf` (`extractTextItems`, configured via `serverExternalPackages: ["unpdf"]` in `next.config.ts`) plus `reconstructPageTextFromItems()` to sort glyphs by visual baseline (`y`) and horizontal spacing (`x`), preventing single-character-per-line PDF extraction artifacts while falling back to a pure-Node deflate/flate extractor and optional Gemini Multimodal extraction for scanned files.
- **Scope-Creep Baseline Diff & Auto Change-Order Generator (`/api/scope-diff`, `StructuredBriefPanel.tsx`, `exportBrief.ts`):**
  - Compare any edited draft against a `Client Approved` baseline snapshot in **Team & History** (`Compare Against Approved Baseline`), classifying expansions into **`+ Added Scope`** (`added_features`), **`Deadline Tightened`** (`tighter_deadlines`), and **`Unbudgeted`** (`unbudgeted_requests`).
  - One-click **Generate Change Order** creates a voice-matched `ChangeOrderRecord` (`warm`, `executive`, `friendly`, `custom`) with timeline impact, budget adjustment placeholder, and sign-off block — downloadable directly as `*-change-order.pdf` via `downloadChangeOrderPdf`.
- **Direct TLS IMAP Email Importer (`ThreadImporterModal.tsx`, `src/lib/imapClient.ts`, `/api/integrations/gmail/import`):**
  - Clean 3-step workflow: enter Email & Password (with Google 16-letter App Password normalization, custom IMAP server override for corporate/university domains, and offline `.eml` quick upload), confirm read-only session permission, search/preview inbox messages (`EXAMINE INBOX` + `[Gmail]/All Mail` fallback), create or append-merge into briefs, and terminate access anytime via **End Email Session / Exit Email**.
- **Strict Real Login Gate & Profile / Avatar Studio (`LoginGate.tsx`, `ProfileModal.tsx`, `briefRepository.ts`):**
  - Strict Email & Apple ID authentication (`Sign In` rejects unregistered emails and wrong passwords; `Create Account` enforces email regex, Full Name `>= 2` chars, password `>= 8` chars with letter & number, Confirm Password match, and iterated salted SHA-256 hashes — zero plaintext passwords stored).
  - **Continue as Guest** generates a unique per-session `GUEST-XXXX-XXXX` identifier inside volatile React state erased automatically on exit.
  - Centered opaque **ProfileModal** with 6 built-in vector SVG avatars, custom image upload, session/account naming + **Save**, Guest ID copy button, and **Log Out**.
- **Custom Email Extraction & Stage 7b Clause Engine (`fallbackAnalyzer.ts`, `quoteMatcher.ts`):**
  - Extracts multiple dates, clock times, timezones, numeric dates, weekdays, relative deadlines, multi-currency budgets, deliverables, bullets, callouts (`Important:`, `Deadline:`, `Venue:`), obligations, ambiguities, and Stage 7b prose clauses with shortest-span overlap resolution (`N/N quotes verified`).
- **Voice Assistant Input & Read-Aloud (`RawInputPanel.tsx`, `StructuredBriefPanel.tsx`, `/api/transcribe`):**
  - Sequential mic acquisition (`getUserMedia`), real-time Web Audio `AnalyserNode` level meter, pause auto-restart continuous `SpeechRecognition`, Gemini audio refinement, `<audio>` playback fallback, instant `Demo Voice`, and Web `SpeechSynthesis` **Listen / Stop** read-aloud buttons.
- **Olive-Sage Light Mode & Preserved Obsidian Dark Mode (`globals.css`, `HeaderBar.tsx`):**
  - Clean header chrome (Project Switcher, `New Brief`, `Import Email`, `Clarity` ring, Status selector, Theme toggle, conditional `Change Order PDF`, `Export PDF`, Account Profile trigger) with zero floating mid-pane overlays.

---

## Dual Theme System

Theme tokens live in `src/app/globals.css` via `:root` (Light Mode) and `html.dark` (Dark Mode), toggled from `HeaderBar.tsx`:

| Visual Element | Light Mode (`:root` — Olive-Sage Alabaster) | Dark Mode (`html.dark` — Preserved Obsidian) |
|---|---|---|
| **Canvas Background (`--br-bg`)** | `#eeefe7` with `rgba(79,123,51,0.14)` dot grid | `#060914` with `rgba(99,102,241,0.16)` dot grid |
| **Panels & Subpanels** | `#fcfcf9` (`92%` alpha) / `#f0f1e9` opaque stone | `rgba(15,23,42,0.74)` / `rgba(30,41,59,0.56)` |
| **Primary Accent & Brand Badge** | Forest Olive gradient `#4d7c2f` -> `#629241` | Indigo-Cyan `#6366F1` -> `#8B5CF6` -> `#06B6D4` |
| **Primary Buttons (`Export PDF`, `Generate Brief`)** | Olive gradient `#4c7a2d` -> `#5d8d3c` (`white` text) | Indigo-Cyan gradient (`white` text) |
| **Clarification Cards (`Ask Client`)** | Warm cream `#fbf5ea` / blush `#faf0ee` high-contrast cards | Translucent amber/rose dark cards |
| **Highlights Toggle & SVG Tethers** | `#6366F1` active pill + category-colored SVG bezier curves | `#6366F1` active pill + glowing category SVG curves |

---

## System Architecture Diagram

```mermaid
flowchart LR
    subgraph Client ["Next.js 16 App Router (React 19 + TypeScript 5.9 + Tailwind v4)"]
        Intro["OpeningIntro -> LoginGate\n(Verified Email / Apple ID / Guest + ProfileModal)"]
        Left["RawInputPanel (Left)\n(Highlights · PDF/DOCX · Follow-up · Email Importer · Voice)"]
        Matcher["quoteMatcher.ts + sourceFormatting.ts\n(Exact/Normalized Offsets · Timestamped Source Blocks)"]
        Right["StructuredBriefPanel (Right)\n(Verified Brief + Contradictions · Clarify · Scope Diff + Change Orders)"]
        Export["exportBrief.ts\n(Sign-Off PDF · Change Order PDF · Notion/Jira/Trello MD)"]
    end

    subgraph API ["Next.js Route Handlers (9 Server Endpoints)"]
        Analyze["POST /api/analyze · /api/clarify\n(gemini-4-hydrogen OR deterministic fallback)"]
        MergeDiff["POST /api/merge-analyze · /api/scope-diff\n(Contradictions & Baseline Creep Auditor)"]
        Docs["POST /api/parse-document · /api/transcribe\n(unpdf + DOCX + Gemini 3.5 Transcribe)"]
        Integrations["/api/integrations/*\n(Gmail IMAP/OAuth · Slack Import & Webhook)"]
    end

    subgraph Storage ["Auth & Persistence"]
        Cloud["Firebase Auth + Cloud Firestore\n(users/{uid}, briefs/{briefId}, onSnapshot)"]
        Local["Salted SHA-256 Account DB\n(localStorage + BroadcastChannel per UID)"]
        Guest["Volatile Guest Session\n(GUEST-XXXX-XXXX Memory Only)"]
    end

    Intro --> Left
    Left --> Analyze
    Left --> MergeDiff
    Left --> Docs
    Left <--> Integrations
    Analyze --> Matcher --> Left
    MergeDiff --> Matcher --> Right
    Right <--> Cloud
    Right <--> Local
    Right <--> Guest
    Right --> Export
```

---

## Authentication, Profile Studio & Persistence Model

Implemented across `src/components/LoginGate.tsx`, `src/components/ProfileModal.tsx`, `src/lib/briefRepository.ts`, `src/lib/firebase.ts`, and `src/app/page.tsx`:

1. **Firebase Cloud Mode (when valid `NEXT_PUBLIC_FIREBASE_*` keys exist in `.env.local`):**
   - **Email:** `createUserWithEmailAndPassword` / `signInWithEmailAndPassword`
   - **Apple ID:** `OAuthProvider("apple.com")` via `signInWithPopup`
   - **Real-Time Sync:** Subscribes with Firestore `onSnapshot` across `memberIds` and `collaboratorEmails`, seeding sample briefs for brand-new accounts (`seedCloudSamplesForUser`) and persisting mutations via `saveCloudBrief`, `updateCloudBriefFields`, and `deleteCloudBrief`.
2. **Strict Local Verified Account Database (when Firebase keys are omitted):**
   - **Sign In (`signInLocalEmail` / `signInLocalApple`):** Never auto-creates accounts for unknown emails; strictly requires an existing registered account with matching salted hash (`derivePasswordHash` using 600-round FIPS 180-4 SHA-256 + 16-byte salt + constant-time compare). Invalidates pre-hardening passwordless records in `getStoredLocalSession()`.
   - **Create Account:** Validates RFC-style email regex (`STRICT_EMAIL_REGEX`), requires Full Name (`>= 2` chars), enforces strong password (`>= 8` chars, `>= 1` letter, `>= 1` digit) + Confirm Password match, and persists per-UID briefs in `briefready.db.briefs.<uid>` synced across browser tabs via `BroadcastChannel("briefready-account-sync")`.
3. **Ephemeral Guest Mode (`onContinueAsGuest`):**
   - Generates a random session identifier `GUEST-XXXX-XXXX` (`generateGuestId()`). Briefs, edits, and notes reside strictly in volatile React memory (`getFreshGuestBriefs()`) and erase permanently upon **Log Out** or tab closure.
4. **Centered Opaque Profile & Avatar Modal (`ProfileModal.tsx`):**
   - Triggered from the top-right circular avatar icon (`HeaderBar.tsx`). Includes 6 inline geometric SVG avatar presets (*Sage Creator*, *Obsidian Strategist*, *Emerald Analyst*, *Amber Director*, *Rose Producer*, *Sky Architect*), custom photo upload (`FileReader`), session/display name editor + **Save**, copyable `GUEST-XXXX-XXXX` badge, Login Method & Email details, and **Log Out**.

---

## Multi-Source Merging, Coordinate PDF Parsing & Contradictions

1. **Client Document Parsing (`POST /api/parse-document`, `src/lib/documentParser.ts`):**
   - Accepts multipart `FormData` (`file`) or JSON `{ fileName, mimeType, base64 }` for `.pdf`, `.docx`, `.txt`, `.md`, `.eml`, and `.csv` files up to `12 MB`.
   - **PDF Reconstruction (`parsePdfBufferAsync`):** Uses `unpdf` (`extractTextItems`) + `reconstructPageTextFromItems()`, grouping glyph items by font-scaled vertical baseline tolerance (`y`) and synthesizing spaces cleanly from glyph gaps (`x`) so spaced PDFs never break into single-character lines. Falls back to `parsePdfBuffer` (binary stream/zlib FlateDecode scanner) or Gemini Multimodal document extraction when local text is < 40 characters and `GEMINI_API_KEY` is configured.
   - **DOCX Parser (`parseDocxBuffer`):** Native ZIP central-directory & local-header reader + `zlib.inflateRawSync` + WordprocessingML `<w:p>`, `<w:t>`, `<w:tab>`, `<w:br>` text extractor with zero external bloated ZIP libraries.
2. **Timestamped Multi-Source Append (`src/lib/sourceFormatting.ts`):**
   - `appendSourceToRawInput` wraps follow-up notes, uploaded documents, and imported emails cleanly under `--- Source: <Label> (YYYY-MM-DD HH:MM UTC) ---` so `quoteMatcher.ts` highlights and SVG tethers remain 100% anchored across multi-message histories.
3. **Contradiction Detection & Resolution (`POST /api/merge-analyze`, `StructuredBriefPanel.tsx`):**
   - Cross-checks incoming updates against existing `requirements[]` for conflicting `Timeline`, `Budget`, `Deliverables`, `Constraint`, or `Visual Style` changes (`BriefContradiction` with `severity: "high" | "medium"`).
   - Offers 3 resolution actions per conflict: **Keep Original** (marks resolved), **Accept New Value** (updates requirement value/quote & logs a new version snapshot), or **Send to Clarifier** (appends a targeted question to `ambiguities[]` & regenerates `clarifyingMessage`).

---

## Scope-Creep Baseline Diff & Formal Change-Order Generator

1. **Compare Against Approved Baseline (`POST /api/scope-diff`, `StructuredBriefPanel.tsx`):**
   - Uses saved `versions[]` snapshots (especially snapshots created while `status === "Client Approved"`, or explicit **Lock Current as Approved Baseline** snapshots).
   - Classifies every delta between the baseline snapshot and current draft/follow-ups into three structured lists:
     - `added_features` (**`+ Added Scope`** badge)
     - `tighter_deadlines` (**`Deadline Tightened`** badge)
     - `unbudgeted_requests` (**`Unbudgeted`** badge)
2. **Formal Change-Order Generator (`exportBrief.ts` -> `generateChangeOrderRecord` & `downloadChangeOrderPdf`):**
   - Generates a formatted `ChangeOrderRecord` aligned to the brief's `voiceProfile` (`warm`, `executive`, `friendly`, `custom`) listing Approved Baseline Scope vs. Requested Additions, Timeline Impact, Estimated Budget Adjustment placeholder, and Client Approval Sign-Off lines.
   - Copyable in Markdown or exportable directly to A4 PDF (`*-change-order.pdf`) from both **Team & History**, **3. Clarify Client**, and the header bar (`Change Order PDF`).

---

## Direct TLS IMAP Email Importer & Slack Backend APIs

1. **Direct TLS IMAP Importer (`src/lib/imapClient.ts`, `ThreadImporterModal.tsx`, `POST /api/integrations/gmail/import`):**
   - `SimpleImapConnection` establishes strict TLSv1.3 connections on port `993` (`servername` SNI set, `rejectUnauthorized: true` for public hosts), negotiates `CAPABILITY`, authenticates via `LOGIN` (or `AUTHENTICATE PLAIN` with `SASL-IR` for non-ASCII passwords), normalizes space-separated 16-letter Google App Passwords, and falls back from `EXAMINE INBOX` to `EXAMINE "[Gmail]/All Mail"` when Gmail INBOX is empty.
   - **Important Google Account Policy Note:** Google permanently blocks regular Gmail login passwords on external IMAP clients globally. Connecting live Gmail over IMAP requires a **16-letter Google App Password** (`myaccount.google.com/apppasswords` with 2-Step Verification turned on) or exporting the email as `.eml` (`Or Import Downloaded .eml Email`) — or configuring optional `NEXT_PUBLIC_GOOGLE_CLIENT_ID` for Google OAuth API mode (`/oauth/gmail/callback`).
   - Clicking **End Email Session / Exit Email** clears all volatile credentials and fetched message headers/bodies immediately.
2. **Slack Backend Integration APIs (`/api/integrations/slack/import`, `/api/integrations/slack/webhook`, `src/lib/integrationsDemo.ts`):**
   - Note: The Slack import button was removed from the `RawInputPanel` intake toolbar to keep the frontend focused on documents & email, while the backend Slack thread import (`conversations.replies` + zero-config demo threads) and HMAC-verified Events API webhook (`url_verification` + `event_callback`) routes remain available under `/api/integrations/slack/*`.

---

## Complete Backend REST API Reference

All routes validate incoming payloads with `zod`, keep server secrets strictly in `process.env`, and provide zero-key deterministic fallbacks cleanly.

| Method & Endpoint | Request Payload | Behavior & AI / Local Engine | Response / Status |
|---|---|---|---|
| **`POST /api/analyze`** | `{ rawInput: string (>= 3 chars) }` | Calls `gemini-4-hydrogen` with `EXTRACTION_JSON_SCHEMA`; falls back cleanly to `analyzeBriefFallback(rawInput)` Stages 1–8 + Stage 7b. | `200`: `StructuredAnalysisResponse` (`engine: "gemini-4-hydrogen" \| "demo-fallback"`) · `400` on invalid input |
| **`POST /api/clarify`** | `{ clientName, title, summary?, ambiguities[], missingDetails[], voiceProfile, customToneSample? }` | Rewrites open questions & missing fields in `warm`, `executive`, `friendly`, or `custom` voice via `gemini-4-hydrogen` or `rewriteClarifyingMessageFallback`. | `200`: `{ clarifyingMessage, engine }` · `400` on invalid payload |
| **`POST /api/transcribe`** | `multipart/form-data` (`audio: Blob`) | Tries `gemini-3.5-transcribe` (`v1beta`), falls back to `gemini-4-hydrogen` multimodal audio, or `{ transcript: "", mode: "browser-only" }`. | `200`: `{ transcript, mode }` · `400` missing `audio` blob |
| **`POST /api/parse-document`** | `FormData` (`file`) OR JSON `{ fileName, mimeType?, base64 }` (`.pdf`, `.docx`, `.txt`, `.md`, `.eml`, `.csv`, `<= 12 MB`) | Coordinate-reconstructed `unpdf` (`parsePdfBufferAsync`) / native ZIP+XML DOCX (`parseDocxBuffer`) / plaintext + Gemini multimodal fallback if sparse `< 40` chars. | `200`: `{ ok, fileName, fileType, extractedText, formattedBlock, pageOrSectionCount, method }` · `400` / `422` on invalid/empty |
| **`POST /api/merge-analyze`** | `{ existingTitle, existingClientName, existingRawInput, existingRequirements[], incomingText, sourceLabel?, combinedRawInput? }` | Appends formatted timestamped source block, re-extracts unified requirements, and audits `incomingText` vs. `existingRequirements` via `gemini-4-hydrogen` (`MERGE_JSON_SCHEMA`) or `analyzeMergedBriefFallback`. | `200`: merged brief + `contradictions[]` + `combinedRawInput` + `formattedBlock` |
| **`POST /api/scope-diff`** | `{ baselineVersionId, baselineLabel, baselineRawInput, baselineRequirements[], currentRawInput, currentRequirements[], ... }` | Compares current revision against baseline snapshot via `gemini-4-hydrogen` (`SCOPE_DIFF_JSON_SCHEMA`) or `computeScopeDiffFallback` into `added_features`, `tighter_deadlines`, `unbudgeted_requests`. | `200`: `ScopeDiffResult` (`hasScopeCreep`, `summary`, categorized items) |
| **`GET / POST /api/integrations/gmail/import`** | `GET`: config check · `POST`: discriminated `action` (`oauth_list`, `oauth_import`, `imap_list`, `imap_import`) | Live Gmail API (`oauth_*` bearer) OR direct TLSv1.3 IMAP (`imapClient.ts` supporting `email`, `password`, optional `host`, `port`, `query`, `uid`). Returns friendly provider diagnostics on `401`. | `200`: thread/message summaries or normalized source payload · `400` / `401` on invalid input/auth |
| **`GET / POST /api/integrations/slack/import`** | `GET`: capability & demo threads · `POST`: `{ action: "list" \| "import", threadId?, channelId?, threadTs?, permalink?, botToken? }` | Live Slack `conversations.replies` when `SLACK_BOT_TOKEN` & thread refs are supplied, or zero-config `DEMO_SLACK_THREADS` connector. | `200`: `{ provider: "slack", mode, normalizedText, formattedBlock, sourceMeta }` |
| **`GET / POST /api/integrations/slack/webhook`** | `GET`: buffered events · `POST`: Slack `url_verification` or `event_callback` (`x-slack-signature`, `x-slack-request-timestamp`) | Verifies HMAC-SHA256 `v0` Slack signature when `SLACK_SIGNING_SECRET` is configured (300s replay guard); stores recent 25 message events in memory. | `200`: `{ challenge }` / buffered event · `401` invalid signature |

---

## Custom Email Extraction & Quote Grounding Engine

- **Multi-Stage Deterministic Analyzer (`src/lib/fallbackAnalyzer.ts`):**
  - **Stages 1–2 (`Brand / Project` & `Industry`):** Extracts client names (including lowercase mentions) and industry domains.
  - **Stage 3 (`Timeline` — Emerald `#10B981`):** Scans dates, clock times, timezones (`EST`, `PST`, `UTC`, `IST`), numeric dates, weekday windows, and relative deadlines (`EOD`, `Q4`, `within 48 hours`).
  - **Stage 4 (`Budget` — Rose `#F43F5E`):** Matches currencies (`$`, `€`, `£`, `₹`, `USD`, `EUR`, `k` notation), ranges, and rates cleanly.
  - **Stages 5–7 (`Deliverables`, Bullets, Callouts, Obligations — Cyan `#06B6D4` / Purple `#A855F7`):** Parses bullets, callout prefixes (`Important:`, `Venue:`, `Deadline:`), action directives, contacts, and links, splitting cleanly around inline dates/budgets.
  - **Stage 8 (`Ambiguities` — Amber `#F59E0B`):** Flags subjective buzzwords (`pops`, `clean`, `asap`, `flexible`, `still finalizing`).
  - **Stage 7b (`Clause-Level Extractor`):** Extracts residual substantive clauses while stripping conversational greetings (`Hi team,`) and tracking monotonic `reqSeq++` IDs.
- **Deterministic Span Grounder (`src/lib/quoteMatcher.ts`) & `QuoteTetherOverlay.tsx`:**
  - `findQuoteSpan(rawText, quote)` locates offsets via exact, case-insensitive, or normalized whitespace/smart-quote search.
  - `buildAnchoredSegments` resolves overlaps **shortest-span-first** so dates, prices, and vague phrases highlight distinctly inside longer sentences while hovered requirement cards trace curved SVG dotted connectors directly to their highlighted spans.

---

## Voice Assistant Pipeline

1. **Voice Capture (`RawInputPanel.tsx`):** Acquires `getUserMedia({ audio: true })` first, drives a real-time `AudioContext` `AnalyserNode` mic level bar, runs `MediaRecorder` + continuous `SpeechRecognition` with pause auto-restart and `450ms` `rec.onend` tail flushing, refines via `POST /api/transcribe`, and retains an inline `<audio controls>` fallback clip when offline speech fails. **Demo Voice** loads a sample spoken intake immediately.
2. **Voice Read-Aloud (`StructuredBriefPanel.tsx`):** **Listen / Stop** controls inside **2. Verified Brief** and **3. Clarify Client** read summaries, requirements, or outgoing client drafts aloud via browser `window.speechSynthesis`.

---

## Data Schema & Cloud Firestore Security Rules

- **Domain Schema (`src/types/brief.ts`):** `ProjectBrief` tracks `id`, `title`, `clientName`, `industry`, `status` (`Draft | Needs Clarification | Client Approved`), `rawInput`, `summary`, `requirements[]`, `ambiguities[]`, `missingDetails[]`, `clarifyingMessage`, `voiceProfile`, `customToneSample`, `notes[]`, `versions[]`, `ownerId`, `memberIds[]`, `collaboratorEmails[]`, `analysisEngine`, `contradictions[]` (`BriefContradiction`), `changeOrders[]` (`ChangeOrderRecord`), `importedSources[]` (`ImportedSourceMeta`), `latestScopeDiff` (`ScopeDiffResult | null`), `createdAt`, and `updatedAt`.
- **Cloud Firestore Rules (`firestore.rules`):**
  - `users/{uid}`: Owner-only CRUD validating `uid`, email regex, ISO dates, and `voiceProfile`.
  - `briefs/{briefId}`: Collaborator read/update (`ownerId`, `memberIds`, lowercase `collaboratorEmails`), owner-only delete and ACL editing, immutable `id`/`ownerId`/`createdAt`, strict `hasOnlyAllowedFields` whitelist including `contradictions` (`<= 50`), `changeOrders` (`<= 50`), `importedSources` (`<= 50`), bounded `latestScopeDiff`, `rawInput` (`<= 50000`), and `notes` (`<= 100`).

---

## Exports, Clarity Scoring & Printable PDF Manuals

- **`computeScopeClarity(brief)` (`src/lib/exportBrief.ts`):** Calculates verification/resolution completion percentage for the `HeaderBar` ring.
- **`generateBriefMarkdown(brief, target)`:** Formats quote-verified checklists for **Notion**, **Jira** (`h1.`, `{quote}`), and **Trello**.
- **`downloadPdfBrief(brief)` & `downloadChangeOrderPdf(brief, order, diff)`:** Uses `jsPDF` (`helvetica`, `pdfSafeText` WinAnsi normalization) to export formal **Client Sign-Off Brief PDFs** (`*-brief.pdf`) and **Formal Change Order PDFs** (`*-change-order.pdf`).
- **Included Illustrated Guides:** `BriefReady-README.pdf` (complete engineering/API spec with diagrams & live UI captures) and `BriefReady-User-Manual.pdf` (visual non-technical walkthrough across every workflow).

---

## Repository File Structure

```text
BriefReady/
├── src/
│   ├── app/
│   │   ├── api/analyze/route.ts                     # Gemini / deterministic brief extractor
│   │   ├── api/clarify/route.ts                     # Tone-matched clarifying message rewriter
│   │   ├── api/merge-analyze/route.ts               # Multi-source merge & contradiction audit
│   │   ├── api/parse-document/route.ts              # PDF (unpdf), DOCX, TXT, EML, CSV parser
│   │   ├── api/scope-diff/route.ts                  # Baseline snapshot scope-creep diff engine
│   │   ├── api/transcribe/route.ts                  # Gemini 3.5 Transcribe / 4 Hydrogen proxy
│   │   ├── api/integrations/gmail/import/route.ts   # Live TLS IMAP & OAuth email importer
│   │   ├── api/integrations/slack/import/route.ts   # Slack conversations.replies & demo API
│   │   ├── api/integrations/slack/webhook/route.ts  # Signed Slack Events API webhook listener
│   │   ├── oauth/gmail/callback/page.tsx            # OAuth token relay route
│   │   ├── globals.css                              # Olive-Sage Light (:root) & Obsidian Dark tokens
│   │   ├── layout.tsx                               # Root layout & Google Fonts
│   │   └── page.tsx                                 # Split workspace, auth/DB sync, toast & state
│   ├── components/
│   │   ├── OpeningIntro.tsx                         # Animated launch splash screen
│   │   ├── LoginGate.tsx                            # Strict Sign In / Create Account / Apple ID / Guest
│   │   ├── HeaderBar.tsx                            # Project selector, Clarity, Theme, PDFs, Profile
│   │   ├── ProfileModal.tsx                         # 6 SVG avatars, custom upload, Guest ID, Log Out
│   │   ├── RawInputPanel.tsx                        # Highlighter, PDF/DOCX, Follow-up, Email, Voice
│   │   ├── ThreadImporterModal.tsx                  # Direct IMAP email & .eml importer modal
│   │   ├── StructuredBriefPanel.tsx                 # Contradictions, Clarify, Scope Diff, Change Orders
│   │   └── QuoteTetherOverlay.tsx                   # Live SVG curved dotted quote-to-card connectors
│   ├── lib/
│   │   ├── briefRepository.ts                       # Salted SHA-256 auth + Firestore/Local/Guest DB
│   │   ├── documentParser.ts                        # unpdf coordinate PDF reconstructor + DOCX parser
│   │   ├── exportBrief.ts                           # jsPDF Brief/Change-Order PDF & MD generators
│   │   ├── fallbackAnalyzer.ts                      # Stages 1-8 + 7b, merge & scope-diff fallbacks
│   │   ├── firebase.ts                              # Conditional Firebase Auth & Firestore init
│   │   ├── imapClient.ts                            # Strict TLSv1.3 IMAP + SASL-IR + All Mail fallback
│   │   ├── integrationsDemo.ts                      # Demo Slack threads & chronological formatter
│   │   ├── quoteMatcher.ts                          # Exact/normalized span matcher & overlap resolver
│   │   ├── samples.ts                               # Pre-seeded interactive sample briefs
│   │   ├── sourceFormatting.ts                      # Timestamped --- Source: --- append formatter
│   │   └── clipboard.ts                             # Clipboard copy helper
│   └── types/brief.ts                               # Complete TypeScript domain models
├── firestore.rules                                  # Validated Cloud Firestore access & schema rules
├── firebase.json                                    # Firestore config
├── next.config.ts                                   # Next config (`serverExternalPackages: ["unpdf"]`)
├── .env.local.example                               # Optional Gemini, Firebase & Gmail env keys
├── README.md / USER_MANUAL.md                       # Complete Markdown docs
├── BriefReady-README.pdf                            # Illustrated Technical & API README PDF
└── BriefReady-User-Manual.pdf                       # Illustrated Step-by-Step User Manual PDF
```

---

## Getting Started, Scripts & Environment Setup

### 1. Local Installation & Verification
```bash
npm install
npm run typecheck
npm run lint
npm run dev       # Development server at http://localhost:3000
```

For optimized production builds:
```bash
npm run build
npm run start     # Serves production bundle at http://localhost:3000
```

### 2. Optional Environment Variables (`.env.local`)
Copy `.env.local.example` to `.env.local` to enable live Gemini AI models and Firebase Cloud Firestore persistence (leaving `.env.local` unset activates zero-key Demo Engine + strict local salted-hash database + ephemeral Guest mode):
```env
GEMINI_API_KEY=your_gemini_api_key_here
NEXT_PUBLIC_FIREBASE_API_KEY=your_firebase_api_key
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your_project_id.firebaseapp.com
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your_project_id
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your_project_id.appspot.com
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your_messaging_sender_id
NEXT_PUBLIC_FIREBASE_APP_ID=your_firebase_app_id
```

---

## AI & Tooling Disclosure

- **Development & Verification Assistance:** Built with **Google Antigravity** for UI architecture, `unpdf` coordinate text reconstruction, multi-source contradiction & scope-diff engines, salted local auth validation, Firestore security rules, and live headless browser verification.
- **Runtime AI & Speech APIs:** **Google Gemini API** (`@google/genai` SDK on `gemini-4-hydrogen` and `gemini-3.5-transcribe`) paired with browser Web Speech API (`SpeechRecognition`, `SpeechSynthesis`) and `MediaRecorder` / Web Audio `AnalyserNode`.
