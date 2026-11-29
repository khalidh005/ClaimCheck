# ClaimCheck — Configuration + Real-World Test Guide

For Khalid's machine: **Windows 11, VS Code, Chrome, 8 GB RAM, no GPU, slow Wi-Fi.**
Deadline: **Monday 2026-11-30, 2:00 PM PT**. Aim to submit by midday Monday.

This guide matches the code in this exact package (`claimcheck/`).
Follow the steps **in order**. Each step says where to click/type, what success looks like, and what to send back if it fails.

---

## 0. What is already built and verified (in Rocky's build environment, 2026-11-28)

| Check | Command | Result |
|---|---|---|
| Pure-logic tests | `npm run test:all` | **PASS** — 19 checks, ends with `All pure-logic tests passed.` |
| Production build | `npm run build` | **PASS** — `tsc -b && vite build`, ends with `✓ built in ...`, `dist\` created. One harmless warning: a JS chunk over 500 kB (that is the Firebase SDK; ignore it). |
| TypeScript | part of `npm run build` (`tsc -b`) | **PASS** — no type errors |

**Coded and locally verified** = the code above.
**Not yet proven anywhere** = live on-device inference, live cloud verification with sources, App Check, Firestore writes, deployment. Those need *your* Firebase project and a real Chrome — that is what this guide proves, step by step.

> Honest limit for your PC: 8 GB RAM and no GPU is enough to **build and run** the website and test cloud verification. Chrome's official on-device floor is >4 GB VRAM **or** 16 GB RAM + 4 cores, so on your PC the local model only downloads because of the `BypassPerfRequirement` flag (Step 3). It may run slowly or fall back to cloud. The on-device demo proof may need a teammate's PC or a supported Android phone (Step 9, Test 5).

---

## 1. Unzip and open the project (5 minutes)

1. Unzip `claimcheck-full.zip` to a folder you will remember, e.g. `C:\dev\claimcheck`.
2. Open that folder in VS Code: **File → Open Folder → `C:\dev\claimcheck`**.
3. Open a terminal in VS Code: **Terminal → New Terminal**. It should open in `C:\dev\claimcheck`. Every command below is run from this folder unless it says otherwise.
4. Check your tools:

```powershell
node --version
npm --version
```

Success: `node` prints `v20.x` or higher (e.g. `v22.x`, `v24.x`). If `node` is "not recognized", install Node.js LTS from nodejs.org, restart VS Code, and try again.

**Send back if stuck:** the exact red error text.

---

## 2. Create the Firebase project (20 minutes, do once)

Owner: Dev 1. Do this in Chrome at `https://console.firebase.google.com`.

1. **Add project** → name it e.g. `claimcheck-hybrid` → Continue → you may disable Google Analytics (not needed) → **Create project**.
2. Wait for "Your new project is ready" → **Continue**.
3. Left menu: **AI Services → AI Logic** → **Get started** → choose the **Gemini Developer API** provider → Continue / Enable. This is what lets the app call Gemini models. You do **not** paste a Gemini API key into the code — Firebase manages it.
4. Left menu: **Build → Authentication → Get started → Sign-in method → Anonymous → Enable → Save.** (The app signs users in anonymously; see `boot()` in `src/firebase.ts`.)
5. Left menu: **Build → Firestore Database → Create database → Start in production mode → choose a region near you → Enable.** (Rules are deployed from `firestore.rules` in Step 7.)
6. Left menu: **Build → Remote Config → Get started** (you will add keys in Step 6; the app already has safe defaults in code).

**Send back if stuck:** which numbered step, and the exact message on screen.

---

## 3. Chrome setup for the on-device model (your 8 GB PC)

1. Check Chrome version: `chrome://version` — must be **139 or newer**. Update at `chrome://settings/help` if needed.
2. Open `chrome://flags/#optimization-guide-on-device-model` → set to **Enabled BypassPerfRequirement** → do **not** relaunch yet.
   *(This bypass is needed on your PC because 8 GB RAM / no GPU is below Chrome's official floor.)*
3. Open `chrome://flags/#prompt-api-for-gemini-nano` → **Enabled**.
4. Open `chrome://flags/#prompt-api-for-gemini-nano-multimodal-input` → **Enabled**.
5. Click **Relaunch** (or go to `chrome://restart`).
6. Go to `https://example.com`, press **F12 → Console**, and run:

```js
'LanguageModel' in globalThis
```

Success: `true`. If `false`, stop and send back your Chrome version from `chrome://version`.

7. Then run (note the language options — without them Chrome prints a harmless "No output language was specified" warning):

```js
await LanguageModel.availability({
  expectedInputs: [{ type: "text", languages: ["en"] }],
  expectedOutputs: [{ type: "text", languages: ["en"] }]
})
```

Read the answer:
- `'available'` → model ready. Go to Step 8 of this section.
- `'downloading'` → model is downloading (2–4 GB; on slow Wi-Fi this can take **hours** — see progress checks below). Keep Chrome open, PC plugged in. Continue with Steps 4–7 of this guide while it downloads.
- `'downloadable'` → run the click code below to start the download.
- `'unavailable'` → send back this exact result + your Chrome version + RAM/GPU. Do not keep retrying blindly.

8. Only if `'downloadable'`, paste this, press Enter, then **click the white page once**:

```js
document.body.addEventListener('click', async () => {
  const s = await LanguageModel.create({
    expectedInputs: [{ type: "text", languages: ["en"] }],
    expectedOutputs: [{ type: "text", languages: ["en"] }],
    monitor(m) {
      m.addEventListener('downloadprogress', e => console.log(`Downloaded ${Math.round(e.loaded * 100)}%`));
    }
  });
  console.log('Ready:', await s.prompt('Say hello in exactly one word'));
}, { once: true });
console.log('Now click the page');
```

9. Only if `'available'`, run the final proof:

```js
const s = await LanguageModel.create({
  expectedInputs: [{ type: "text", languages: ["en"] }],
  expectedOutputs: [{ type: "text", languages: ["en"] }]
});
await s.prompt('Say hello in exactly one word')
```

Success: a reply like `"Hello"`. **Send back that exact reply** — that is your on-device proof on this PC.

### How to see download progress (pick any)

- **Folder size:** press **Win+R**, paste `%LOCALAPPDATA%\Google\Chrome\User Data\OptGuideOnDeviceModel`, Enter → right-click the folder → **Properties**. Full model ≈ **4 GB**. 1 GB ≈ 25%, 2 GB ≈ 50%, 3 GB ≈ 75%. Check again in 10 minutes.
- **Component version:** `chrome://components` → **Optimization Guide On Device Model** → version `0.0.0.0` = not ready; a real version number = downloaded.
- **Is data moving:** **Ctrl+Shift+Esc** → **Performance** → **Wi-Fi** → steady "Receive" activity = downloading now.
- Ignore any "Content Security Policy / inline event handler blocked" errors on google.com pages — that is Google Search's own page rule, not your code. Use `example.com` for console tests.

---

## 4. The configuration file: `.env.local` (10 minutes) — THIS IS THE FILE YOU ASKED FOR

The app reads all Firebase values from one file: **`.env.local`** in the project root (`C:\dev\claimcheck\.env.local`). It is **not** in the zip (secrets never ship in a zip). You create it from the template that **is** in the zip: `.env.example`.

1. In the VS Code terminal (in `C:\dev\claimcheck`):

```powershell
copy .env.example .env.local
```

2. Get your web app values: Firebase console → **Project settings (gear icon) → Your apps → Web (`</>`)** → register app (nickname `claimcheck-web`, no Hosting checkbox needed yet) → **Register app**. Firebase shows a `firebaseConfig` block like:

```js
const firebaseConfig = {
  apiKey: "AIza...",
  authDomain: "claimcheck-hybrid.firebaseapp.com",
  projectId: "claimcheck-hybrid",
  storageBucket: "claimcheck-hybrid.firebasestorage.app",
  messagingSenderId: "123456789012",
  appId: "1:123456789012:web:abcdef..."
};
```

3. Open `.env.local` in VS Code and fill it in. Exact mapping:

| Line in `.env.local` | Copy from `firebaseConfig` |
|---|---|
| `VITE_FIREBASE_API_KEY=` | `apiKey` |
| `VITE_FIREBASE_AUTH_DOMAIN=` | `authDomain` |
| `VITE_FIREBASE_PROJECT_ID=` | `projectId` |
| `VITE_FIREBASE_STORAGE_BUCKET=` | `storageBucket` |
| `VITE_FIREBASE_MESSAGING_SENDER_ID=` | `messagingSenderId` |
| `VITE_FIREBASE_APP_ID=` | `appId` |
| `VITE_RECAPTCHA_SITE_KEY=` | leave **blank** for localhost (Step 5 uses a debug token). Fill it only for production deploy (Step 10). |

Filled example (shape only — use **your** values):

```
VITE_FIREBASE_API_KEY=AIzaSyExampleOnlyReplaceWithYours
VITE_FIREBASE_AUTH_DOMAIN=claimcheck-hybrid.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=claimcheck-hybrid
VITE_FIREBASE_STORAGE_BUCKET=claimcheck-hybrid.firebasestorage.app
VITE_FIREBASE_MESSAGING_SENDER_ID=123456789012
VITE_FIREBASE_APP_ID=1:123456789012:web:abcdef0123456789
VITE_RECAPTCHA_SITE_KEY=
```

Rules:
- No quotes, no spaces around `=`, one value per line.
- **Never commit or send `.env.local` to anyone.** `.gitignore` in the project already excludes it. Never paste its values into chat — not even to Rocky.
- If you change `.env.local`, restart `npm run dev` (Vite only reads it at startup).

**Success check:** in Step 6 the red "Firebase is not configured yet" banner must be **gone**. If it is still there, `VITE_FIREBASE_API_KEY` or `VITE_FIREBASE_PROJECT_ID` is empty/misspelled — re-check those two lines first (the code checks exactly those two: `isFirebaseConfigured` in `src/firebase.ts`).

---

## 5. App Check debug token for localhost (5 minutes)

The app code (`src/firebase.ts`) sets `FIREBASE_APPCHECK_DEBUG_TOKEN = true` in DEV only, so Chrome's console will print a debug token. That token is a secret — register it, never commit it, never paste it in chat.

1. Start the app (Step 6), open it in Chrome, press **F12 → Console**.
2. Find the App Check debug token printed in the console (a long UUID-like string).
3. Firebase console → **Build → App Check → Apps** → your web app → **Manage debug tokens → Add debug token** → paste it → Save.
4. Refresh the app page.

**Success:** no App Check / 403 errors in the console after refresh, and Firebase console → **Authentication → Users** shows an anonymous user after you load the app.
**Send back if stuck:** the exact console error text (without the token itself).

---

## 6. Install, test, and run locally (on your 8 GB PC)

All commands from `C:\dev\claimcheck` in the VS Code terminal. Close extra Chrome tabs first (8 GB RAM).

```powershell
npm install
```

Success: finishes without red `ERR!` lines; a `node_modules\` folder appears. On slow Wi-Fi this can take several minutes — let it finish.

```powershell
npm run test:all
```

Success (exact last line): `All pure-logic tests passed.` — 19 checks (chunker, regex pass, dedupe, safe JSON). These tests need no Firebase and no model.

```powershell
npm run build
```

Success: ends with `✓ built in ...` and a `dist\` folder exists. The "chunks larger than 500 kB" warning is harmless.

```powershell
npm run dev
```

Success: terminal prints `Local: http://localhost:5173/`. Open that address in Chrome.

**Gate — all must be true before real-world tests:**
- [ ] No red "Firebase is not configured yet" banner
- [ ] Status pill at the top shows a local-model state (ready / downloading / downloadable / cloud / unavailable — any of these is fine; note which one)
- [ ] Firebase console → Authentication → Users shows an anonymous user

**Send back:** which status the pill shows, and any red console error text.

---

## 7. Remote Config keys + Firestore rules (10 minutes)

The app already has safe defaults in code (`src/firebase.ts`), so this step is optional for local testing but required for the final submission demo (kill switch + model name control).

1. Firebase console → **Build → Remote Config → Add parameter** — add each key, then **Publish changes**:

| Key | Type | Value |
|---|---|---|
| `max_chunk_chars` | Number | `1200` |
| `verify_model_name` | String | `gemini-3.8-flash` |
| `max_claims_per_verify` | Number | `6` |
| `kill_switch_cloud` | Boolean | `false` |
| `extract_system_prompt` | String | *(leave empty)* |
| `verify_system_prompt` | String | *(leave empty)* |

2. Before deploying rules, confirm the verify model: Firebase console → **AI Logic → Models** → confirm `gemini-3.8-flash` supports **Google Search grounding**. If the model name differs there, put the exact name in `verify_model_name` above. Also note the extractor cloud fallback in code is `gemini-3.5-flash-lite` (`src/models.ts`) — confirm that model exists on the same page.

3. Deploy Firestore rules (needs Firebase CLI once):

```powershell
npm i -g firebase-tools
firebase login
firebase use --add
firebase deploy --only firestore:rules
```

`firebase use --add`: pick your project, alias `default`. Success: `Deploy complete!`

Privacy rules already in code — do not change them:
- `reports/{id}` stores claims + verdicts + sources only, **never the full draft**.
- `routing_stats/{id}` stores counts/latency only, no text.
- Passwords, payment details, and authentication tokens are **never** uploaded. Only ticked claim sentences go to cloud verification.

---

## 8. How the app works (so your tests make sense)

| Step in app | Runs where | Proof you should see |
|---|---|---|
| **Find claims** | On-device Gemini Nano when available (`PREFER_ON_DEVICE`), else cloud fallback `gemini-3.5-flash-lite` | Each claim card shows a **routing badge**: `On-device · Xs` or `Cloud · Xs`, read from `result.response.inferenceSource` — never assumed |
| **What leaves your device** | Local preview only | Exact ticked sentences + `N of M characters will be sent` |
| **Verify** | Cloud only, Gemini + Google Search grounding, max 6 claims | Verdict per claim: Supported / Contradicted / Mixed / No support found, with source links + disclaimer "Evidence-based, not a guarantee. Always read the sources." |

If the local model is unavailable, a banner appears and **Find claims** stays disabled until you click **Continue with cloud**. That consent step is intentional — never remove it.

---

## 9. Real-world tests — do them in this order, fill the log in Section 11

### Test 1 — Sample draft, cloud path (works on your PC today, model still downloading is fine)

1. `npm run dev` → open `http://localhost:5173`.
2. Click **Try a sample** → **Find claims**.
3. If the cloud-consent banner appears, click **Continue with cloud**, then **Find claims** again.

**Pass:** claim cards appear, each with type chip, risk badge, one-line reason, and a routing badge. On your PC the badge will probably say **Cloud** — that is honest and expected until the local model is ready.
**Send back:** a screenshot description or the badge text + latency of the first card, and any error text.

### Test 2 — True vs fabricated claims (the core value test)

Paste this draft (it mixes true and invented claims — verify the labels yourself before trusting them):

```
The Eiffel Tower was completed in 1889. A 2023 study by Harvard found that drinking coffee increases IQ by 47%. The Amazon rainforest covers about 5.5 million square kilometres. In 1969, Apollo 11 landed on the Moon. Experts say 98% of students always cheat on exams.
```

1. **Find claims** → tick the high/medium claims → check **What leaves your device** → **Verify**.

**Pass:** verdicts appear with source links; the invented "47% IQ" and "98% always cheat" claims should come back Contradicted or No support found, the Eiffel Tower / Apollo claims Supported. Every verdict shows the disclaimer.
**Send back:** each claim + its verdict (copy the text). Wrong verdicts are useful data — report them, do not hide them.

### Test 3 — Privacy: only ticked sentences leave the device

1. Press **F12 → Network** tab in Chrome.
2. Paste a long draft (500+ characters), **Find claims**, tick **only 1** claim, **Verify**.
3. In the Network tab, open the verification request and inspect what was sent.

**Pass:** the request contains the 1 ticked sentence, not your whole draft. The "What leaves your device" panel showed the same sentence + character count *before* you pressed Verify.
**Send back:** `N of M characters` from the panel, and yes/no: did the network request contain only the ticked sentence?

### Test 4 — Cloud fallback consent (honesty test)

1. In a Chrome profile **without** the Prompt API flag (or after setting the flag to Disabled + relaunch), open the app.

**Pass:** banner says the browser can't run the on-device model, **Find claims** is disabled until **Continue with cloud** is clicked, and badges say **Cloud** afterwards. The app must never claim on-device when it used cloud.
**Send back:** yes/no for each of the three behaviours.

### Test 5 — On-device proof (the demo gate — may need another machine)

On a machine where Step 3 returned `'available'` and the test prompt replied:

1. Open the app → status pill should show the local model ready.
2. If it shows **downloadable**, click **Download local model** in the app and watch the progress %.
3. **Try a sample → Find claims.**

**Pass:** badges say **On-device** with a latency. That screenshot/clip is your demo proof.
**On your 8 GB PC:** try it once the download finishes (close all other apps first). If it is very slow, crashes, or badges stay Cloud, record that honestly and do this test on a teammate's PC (16 GB RAM or GPU) or university lab PC instead. **Send back:** badge text + latency + machine specs (RAM/GPU) of the machine that passed.

### Test 6 — Evaluation page (numbers for README/video)

1. Open `eval/cases.csv` — 20 starter claims (10 true, 10 fabricated). **Manually verify every label yourself** before trusting results.
2. Open `http://localhost:5173/eval` → run it → download the JSON results.
3. Compute and write down: flag recall, flag precision, verdict accuracy, on-device share, median latency (on-device vs cloud). Include misses.

**Pass:** you have real numbers from *your* run (not copied from anyone). **Send back:** the JSON file or the five numbers.

### Test 7 — Keyboard-only + accessibility sanity

1. Unplug/ignore the mouse. Tab through the whole flow: paste → Find claims → tick claims → Verify.
2. Check: every control has a visible label/focus, risk is shown with text (not colour only), verdicts are readable.

**Pass:** full flow completable by keyboard. **Send back:** anything you could not reach or read.

### Test 8 — Deploy + fresh visitor (final gate)

1. Production App Check: Firebase console → **App Check → Apps** → register **reCAPTCHA v3** provider → copy the **site key** → put it in `.env.local` as `VITE_RECAPTCHA_SITE_KEY=` → restart dev once to confirm no errors.
2. Deploy:

```powershell
npm run build
firebase deploy
```

Success: `Deploy complete!` + a Hosting URL like `https://claimcheck-hybrid.web.app`.

3. Open the URL in a **fresh Chrome profile / Incognito** (no debug token, no flags).

**Pass:** app loads, sample flow works (cloud fallback with consent is fine here), no secrets in the public repo: run `git status` and confirm `.env.local` is **not** listed.
**Send back:** the Hosting URL + pass/fail for the fresh-visitor run.

### Test 9 — Three student user tests (evidence for judges)

Three university students, 10 minutes each: give them an AI-written paragraph, let them use ClaimCheck, ask "would you trust this draft more or less now, and why?" Record **one number** (e.g. time to find a fake claim) + **one short quote** each, with permission.

**Pass:** 3 numbers + 3 quotes written down. **Send back:** the quotes (first names only).

---

## 10. Troubleshooting — exact error → fix

| What you see | Likely cause | Fix |
|---|---|---|
| Red banner "Firebase is not configured yet" | `.env.local` missing or `VITE_FIREBASE_API_KEY` / `VITE_FIREBASE_PROJECT_ID` empty | Redo Step 4; restart `npm run dev` |
| `node` / `npm` "not recognized" | Node.js not installed or VS Code not restarted | Install Node LTS, restart VS Code |
| `npm install` hangs / very slow | Slow Wi-Fi | Let it run; close other downloads; do not run it twice in parallel |
| Console: App Check 403 / `app-check` errors | Debug token not registered (localhost) or reCAPTCHA key missing (production) | Step 5 (localhost) or Step 8.1 (production) |
| `LanguageModel` is `undefined` / `'LanguageModel' in globalThis` = `false` | Chrome < 139 or flags not set / not relaunched | Step 3 steps 1–5, then re-check |
| `availability()` = `'unavailable'` | Below hardware floor without bypass, disk < 22 GB free, or Incognito/Guest profile | Use normal profile, free disk space, confirm `BypassPerfRequirement`; send back exact result + specs |
| `availability()` stuck on `'downloading'` for hours | Slow Wi-Fi (expected) or paused download | Folder-size + Task Manager checks (Step 3); keep Chrome open overnight; ethernet cable if possible |
| "No output language was specified" warning | Ran `availability()` without language options | Harmless. Use the version with `expectedOutputs: [{type:"text", languages:["en"]}]` |
| CSP "inline event handler blocked" errors | You are testing in the console on google.com | Ignore; use `https://example.com` for console tests |
| "Couldn't read the model output for some chunks, so rule-based matches were used" | Model returned invalid JSON for a chunk | Not fatal — regex safety net filled in. Note which draft caused it and send it back |
| "Verification failed: ..." | AI Logic not enabled, model name wrong, quota, or kill switch on | Step 2.3 (AI Logic), Step 7.2 (model name), Remote Config `kill_switch_cloud=false` |
| "Verification is temporarily disabled (kill switch)" | `kill_switch_cloud=true` in Remote Config | Set it to `false` and Publish (Step 7) |
| Badges always say Cloud on an eligible machine | Local model not downloaded yet, or flag off | Step 3 + Test 5; click **Download local model** in the app |
| App very slow / Chrome freezes on your PC | 8 GB RAM with model + many tabs | Close all other apps/tabs; test on-device on a stronger machine (Test 5) |

**Rule for every failure:** send Rocky the **exact error text**, the step number, and what you clicked — before trying random fixes.

---

## 11. Fill-in test log — copy, fill, send back to Rocky

```
CLAIMCHECK TEST LOG — Khalid — date: ______

Machine: Windows 11, RAM ___ GB, GPU ___, Chrome version ___
Wi-Fi speed (approx): ___ Mbps

Step 3: 'LanguageModel' in globalThis = ___
Step 3: availability() = ___   (available / downloading / downloadable / unavailable)
Step 3: test prompt reply = ___
Step 4: .env.local filled, banner gone? Y/N ___
Step 5: App Check debug token registered, anonymous user in console? Y/N ___
Step 6: npm run test:all = ___  (expected: All pure-logic tests passed.)
Step 6: npm run build = ___     (expected: ✓ built in ...)
Step 6: status pill shows = ___

Test 1 (sample): cards appeared? Y/N ___  first badge = ___  latency = ___
Test 2 (true vs fake): verdicts = ___
Test 3 (privacy): panel said ___ of ___ characters; network contained only ticked sentence? Y/N ___
Test 4 (fallback consent): banner + disabled until Continue + Cloud badges? Y/N ___
Test 5 (on-device proof): badge = ___  latency = ___  machine specs = ___
Test 6 (eval): recall ___ precision ___ verdict accuracy ___ on-device share ___ median latency ___
Test 7 (keyboard): completable? Y/N ___  problems = ___
Test 8 (deploy): URL = ___  fresh visitor pass? Y/N ___  .env.local not in git? Y/N ___
Test 9 (students): numbers + quotes = ___

Exact errors (paste full text):
___
```

---

## 12. Team split for this guide (3 developers)

- **Dev 1 — AI/Firebase:** Steps 2, 4, 5, 7 + Test 5. Owns the on-device proof.
- **Dev 2 — Pipeline:** Step 6 + Tests 1–3. Owns claim quality.
- **Dev 3 — Frontend/accessibility/eval:** Tests 6, 7, 9 + video. Owns honest numbers.
- **All:** Test 8 (deploy) + Devpost submission by **midday Mon 2026-11-30**.

Cut in this order if behind: saved report history → extra Remote Config keys → fancy `/eval` UI → visual polish.
**Never cut:** routing badge, verification with sources, fallback consent, App Check, README setup steps.

---

## 13. Coded vs proven — final handoff

**Coded + verified in Rocky's environment (2026-11-28):** full web app (extraction pipeline, claim cards, routing badge from `inferenceSource`, "What leaves your device", grounded verification, `/eval`, Firestore/Remote Config wiring), 19 pure-logic tests pass, production build passes.

**Proven on your machine:** *nothing yet — that is what Steps 3–9 do.*

**The one blocking proof:** Test 5 — a claim card badge that says **On-device** on a real machine, with the Step 3 test-prompt reply. Success looks like: `availability()` = `'available'`, test prompt returns a word, sample draft → badges say `On-device · Xs`. If it fails, send back the exact `availability()` result, the exact error text, Chrome version, and machine RAM/GPU — and do the proof on a teammate/lab machine instead of retrying blindly on the 8 GB PC.

Existing setup note: this package supersedes the earlier `claimcheck-full.zip` (same app code, plus a small fix so the availability check specifies English output and no longer triggers Chrome's language warning, plus this guide). If you already created `.env.local` or a Firebase project from the earlier package, **they remain valid** — just copy your `.env.local` into the new folder.
