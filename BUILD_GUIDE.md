# ClaimCheck — Step-by-Step Build Guide

Deadline: **Mon 2026-11-30 14:00 PT**. Aim to submit by midday Mon.

Team split (3 developers):
- **Dev 1 — AI/Firebase:** hybrid inference, prompts, JSON validation, inference-source tracking, App Check, Remote Config.
- **Dev 2 — Pipeline/UI logic:** chunker, regex pre-pass, merge/dedupe, offsets, SendPreview data flow.
- **Dev 3 — Frontend/accessibility/eval:** React UI, keyboard/screen-reader support, eval set + `/eval` run, video.

Shared: TypeScript contract (`src/types.ts`), reviews, testing. Verify each phase gate before moving on.

---

## Phase 0 — Day 1 verification (do this FIRST, ~1 hour)

Owner: Dev 1. If step 1–2 fails on your PC, stop and decide: another machine, or ship cloud-fallback and demo the local step on a capable machine.

1. Confirm Chrome Desktop **139+** at `chrome://version`.
2. Open `chrome://flags/#prompt-api-for-gemini-nano-multimodal-input` → **Enabled** → restart Chrome.
3. DevTools console:
   ```js
   await LanguageModel.availability()
   ```
   Expected: `"available"`, `"downloading"`, or `"downloadable"`. If `"downloadable"`, run `await LanguageModel.create()` and wait for the download (several minutes).
4. Create the Firebase project → AI Services → AI Logic → Get started → **Gemini Developer API** provider.
5. On the Firebase **Models** page, confirm `gemini-3.8-flash` (or your chosen verify model) supports **Search grounding**; note quota/pricing.
6. Enable **Anonymous** sign-in (Authentication → Sign-in method).
7. Enable App Check for AI Logic; register a reCAPTCHA v3 web provider for production.

**Gate:** `LanguageModel.availability()` returns available/downloading AND a test prompt through the extractor returns valid JSON (Phase 2).

## Phase 1 — Scaffold + Firebase (~1 hour)

Owner: Dev 1 + Dev 2. (This scaffold already exists — verify it.)

```powershell
cd claimcheck
npm install
copy .env.example .env.local   # fill in Firebase values + reCAPTCHA site key
npm run dev
```

Expected: `Local: http://localhost:5173` and the app loads. In the browser console, copy the App Check debug token → Firebase console → App Check → Apps → Manage debug tokens → add it. **Never commit the token.**

```powershell
npm run test:all
npm run build
```

Expected: `All pure-logic tests passed.` and `✓ built in ...` with `dist\` created.

**Gate:** app loads, no red "Firebase is not configured" banner, anonymous sign-in succeeds (check Firebase console → Authentication → Users).

## Phase 2 — Extraction (Sat afternoon)

Owner: Dev 1 (models) + Dev 2 (pipeline).

- `src/pipeline/chunk.ts`: sentence split + chunks ≤ `max_chunk_chars` (1200).
- `src/pipeline/regexPass.ts`: deterministic safety net (numbers, %, studies, quotes, years, absolutes).
- `src/pipeline/extract.ts`: one chunk at a time through `extractorModel` (`PREFER_ON_DEVICE`), `safeJson` parse, offsets via `draft.indexOf(text)`, merge + dedupe with rule hits.
- `initializeDeviceModel(onProgress)` must run inside a click handler (the "Download local model" button).

Test: paste the sample draft → **Find claims** → claim cards appear with routing badges.

**Gate:** badges show **On-device** on a supported Chrome; with the flag disabled they show **Cloud** and the consent banner appears (Phase 3).

## Phase 3 — UI (Sat evening)

Owner: Dev 3 + Dev 2.

- Draft panel (textarea, char counter, Try a sample), highlighted draft (risk underlines + text labels, never color-only).
- Claim cards: type chip, risk badge, one-line reason, routing badge + latency, checkbox (high/medium pre-ticked).
- "What leaves your device" preview: exact sentences + `N of M characters will be sent`.
- Local-model status pill with download progress; fallback banner requiring **Continue with cloud**.
- Accessibility: labels on all controls, visible focus, contrast ≥ 4.5:1, `prefers-reduced-motion` respected.

**Gate:** full keyboard-only run works; every state (empty, downloading, unavailable, error, no claims) is reachable and readable.

## Phase 4 — Verification (Sun morning)

Owner: Dev 1.

- `src/pipeline/verify.ts`: cloud-only verifier with `{ googleSearch: {} }` grounding; JSON asked for in prompt (grounding + response schema may not combine), parsed defensively.
- Sources from `candidates[0].groundingMetadata.groundingChunks[].web.{uri,title}`; display `searchEntryPoint.renderedContent` when present (required by Google).
- Max 6 claims per verify (`max_claims_per_verify`). Verdicts: Supported / Contradicted / Mixed / No support found + explanation + sources + disclaimer under every verdict.

**Gate:** sample draft verifies with at least one contradicted and one supported verdict, each with source links; only ticked sentences appear in the network request.

## Phase 5 — Firestore + Remote Config (Sun midday)

Owner: Dev 1 + Dev 2.

- Firestore: `reports/{id}` (uid, createdAt, claims — **never the full draft**), `routing_stats/{id}` (uid, step, source, latencyMs, chars). Deploy `firestore.rules`.
- Remote Config keys: `max_chunk_chars=1200`, `verify_model_name=gemini-3.8-flash`, `max_claims_per_verify=6`, `kill_switch_cloud=false`, prompt overrides.

```powershell
firebase deploy --only firestore:rules
```

**Gate:** a verify run writes one `reports` doc and routing docs; flipping `kill_switch_cloud=true` blocks verification with a clear message.

## Phase 6 — Eval, deploy, video, submit (Sun afternoon → Mon midday)

Owner: Dev 3 (eval/video) + all (submit).

1. Expand `eval/cases.csv` toward ~40 claims (20 true you checked yourself, 20 fabricated by changing a number/date/attribution). **Manually verify every label.**
2. Open `/eval`, run it, download JSON. Compute: flag recall/precision, verdict accuracy, on-device share, median latency (on-device vs cloud). Put honest numbers — including misses — in the README.
3. Three 10-minute user tests with university students; one number + one short quote each (with permission) for README/video.
4. Deploy with production App Check:
   ```powershell
   npm run build
   firebase deploy
   ```
5. Record the 3-minute demo video (script in spec §12): problem → on-device badges → "What leaves your device" + network tab → verdicts with sources → cloud fallback → eval numbers.
6. Public GitHub repo (MIT license visible, no secrets/debug tokens), Devpost text (what it does, hybrid routing, Firebase products, challenges, eval results, what's next). **Submit by midday Mon Nov 30.**

**Gate:** deployed URL works for a fresh visitor; repo has no `.env.local` or debug token (`git status` clean of secrets); video < 3 minutes, English.

---

## Cut line (if behind)

Cut in this order: saved report history → extra Remote Config keys → fancy `/eval` UI → visual polish.
**Never cut:** routing badge, verification with sources, fallback handling, App Check, README setup steps.
