<div align="center">

<!-- IMAGE 1: put your landing-page screenshot here (see "Hero image" note) -->
<img src="docs/screenshots/01-landing.jpeg" alt="Speakable landing page" width="860" />

# Speakable

### A voice-first AI language tutor. Speak out loud, get a natural spoken reply, and review what you got wrong afterwards.

[**Live demo**](https://dhruvmridha-speakable.speakable-app.workers.dev/) · [Architecture](#architecture) · [Run locally](#run-it-locally) · [Roadmap](#roadmap)

![TanStack Start](https://img.shields.io/badge/TanStack_Start-React_19-0f172a?logo=react&logoColor=61dafb)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178c6?logo=typescript&logoColor=white)
![Gemini](https://img.shields.io/badge/LLM-Google_Gemini-4285f4?logo=google&logoColor=white)
![Rime](https://img.shields.io/badge/TTS-Rime_Coda-16a37f)
![Cloudflare Workers](https://img.shields.io/badge/Deployed_on-Cloudflare_Workers-f38020?logo=cloudflare&logoColor=white)
![Tests](https://img.shields.io/badge/tests-12_passing-16a37f)

</div>

---

## What it is

Most language apps make you tap and memorise. Speakable makes you **talk**.

You pick a language (English, Spanish, French or Hindi), a level and a topic, then hold a real spoken conversation with **Lingo**, an AI tutor. Lingo listens, replies out loud in your target language at your level, and gently models corrections. When you end the session, an AI review lists what you said, what it should have been, and why, plus useful phrases from the conversation.

Everything runs in the browser and on a Cloudflare Worker. There is no sign-up, and your practice history stays on your device.

## Screenshots

| Onboarding: choose a language | Onboarding: pick goals |
| :---: | :---: |
| <!-- IMAGE 9 --><img src="docs/screenshots/02-onboarding-language.jpeg" alt="Language selection" /> | <!-- IMAGE 10 --><img src="docs/screenshots/03-onboarding-goals.jpeg" alt="Goal selection" /> |

| Home dashboard | Progress, XP and achievements |
| :---: | :---: |
| <!-- IMAGE 1 --><img src="docs/screenshots/04-home.jpeg" alt="Home dashboard" /> | <!-- IMAGE 2 --><img src="docs/screenshots/05-progress.jpeg" alt="Progress and achievements" /> |

| Memory: corrections from real sessions | Session history |
| :---: | :---: |
| <!-- IMAGE 4 --><img src="docs/screenshots/06-memory.jpeg" alt="Corrections and phrases" /> | <!-- IMAGE 5 --><img src="docs/screenshots/07-history.jpeg" alt="Conversation history" /> |

<!-- OPTIONAL, BUT THE MOST IMPORTANT: add a GIF or screenshot of the live practice screen here -->
<!-- <img src="docs/screenshots/00-practice-demo.gif" alt="Speaking with Lingo" width="860" /> -->

## Features

**Voice conversation loop**
- Speech-to-text through the browser's Web Speech Recognition API.
- A custom end-of-turn detector: a 450 ms silence timer once the transcript is final, 750 ms while it is still interim. It submits automatically, so there is no "send" button.
- Gemini generates a short, level-appropriate reply as validated JSON (`speech` plus an optional English `explanation`).
- Rime Coda synthesises the reply with a per-language voice and streams it through a Worker route to the browser.
- An animated mascot with `idle`, `listening`, `thinking` and `speaking` states mirrors the conversation.

**Four languages, each with its own memory**
- English, Spanish, French and Hindi.
- Level, topic and goal are saved per language.
- Voices: `astra` (EN), `lark` (ES), `aurelie` (FR), `nadi` (HI).

**Post-session AI review**
- Corrections show *what you said*, the *suggested version* and a *short English explanation*.
- It also extracts phrases you actually used, with meanings, and a next-practice recommendation.
- The review prompt tells the model to use only evidence from the learner's turns and return empty arrays instead of inventing errors. The result is validated against a Zod schema.

**Gamification (computed from real saved sessions)**
- XP: 10 per completed tutor turn (capped at 150 per session) plus a 20 XP bonus for a completed AI review.
- Levels: 100 XP to reach level 2, then +50 more per level.
- Daily speaking goal, practice streak and six achievements (First Conversation, 3-day and 7-day streak, 10 Sessions, Polyglot, Level 5).
- XP awarding is **idempotent per session ID**, so refreshing the page never double-counts.

**Honest product design**
- The `/demo` page is explicitly labelled as illustrative, and the app never shows scores, streaks or "improvement" that it did not measure.

## Architecture

```mermaid
flowchart LR
    subgraph Browser
      MIC[Microphone] --> STT[Web Speech Recognition]
      STT -->|final transcript + 450/750ms silence timer| UI[Practice screen - React 19]
      UI <--> LS[(localStorage<br/>sessions, XP, prefs)]
      AUDIO[Audio element] --> SPK[Speaker]
    end

    subgraph Cloudflare Worker - TanStack Start + Nitro
      SF1[getTutorResponse<br/>server fn + Zod]
      SF2[getSessionReview<br/>server fn + Zod]
      API["POST /api/tutor-audio<br/>streaming route"]
    end

    UI -->|transcript, level, topic, last turns| SF1
    SF1 -->|prompt| GEM[(Google Gemini<br/>primary + fallback model)]
    GEM -->|JSON reply| SF1 --> UI
    UI -->|end session| SF2 --> GEM
    UI -->|reply text + language| API --> RIME[(Rime Coda TTS)]
    RIME -->|audio/mpeg stream| API --> AUDIO
```

**Request flow for one turn**
1. The learner speaks and the browser transcribes it.
2. After a short silence, the transcript goes to the `getTutorResponse` server function.
3. Zod validates the payload (language, level, length limits, history capped at 20 turns).
4. The server prompts Gemini with the last 6 turns, the level and the topic, and requests structured JSON.
5. The reply text is sent to `/api/tutor-audio`, which proxies Rime and streams audio back.
6. Every stage is logged as structured JSON with a shared `requestId`, so latency can be traced end to end.

## Engineering highlights

- **Secrets never reach the client.** Gemini and Rime keys are read server-side only. A `fetch` entry wrapper copies Cloudflare Worker bindings into `process.env`, and the keys have no `VITE_` prefix.
- **Resilient LLM layer.**
  - A 12-second timeout on the tutor call.
  - Automatic fallback to a lighter Gemini model on transient errors (HTTP 429 and 5xx, or `RESOURCE_EXHAUSTED`).
  - Provider errors are parsed, including quota details nested inside SDK error messages, and mapped to clear, safe messages for the UI.
- **Streaming TTS proxy.** The audio route pipes Rime's response body through a `ReadableStream` instead of buffering it to base64, and cancels the upstream reader when the client aborts.
- **End-to-end validation.** Zod schemas guard every server function, the `/api/tutor-audio` route and the model's JSON output, so malformed input or model drift fails closed.
- **Observability.** Structured, request-correlated timing logs cover browser, Gemini and Rime layers (first chunk, completion, failures).
- **Robust browser handling.**
  - Mapped error messages for microphone permission, no device, network and no-speech cases.
  - Abort controllers, object-URL cleanup and unmount-safe state updates.
  - Failed turns can be retried without duplicating the learner's message.
  - If the AI review fails, the transcript is still saved.
- **Privacy by design.** All learner data lives in `localStorage` (up to 50 sessions). There are no accounts, no database and no tracking.
- **Global error boundary.** The server entry catches the "swallowed" h3 SSR 500s and renders a clean error page.
- **Tested.** 12 passing tests (Node's built-in runner) cover session persistence and ordering, duration maths, XP idempotency, streak and level logic, badge unlocking, the streaming audio path, and Gemini/Rime error classification.

## Tech stack

| Layer | Choice |
| --- | --- |
| Framework | TanStack Start (SSR) and TanStack Router (file-based routing) |
| UI | React 19, TypeScript, Tailwind CSS v4, Radix UI primitives, shadcn/ui, Lucide icons |
| Data | TanStack Query, Zod |
| AI | Google Gemini (`@google/genai`) for tutoring and session review |
| Voice out | Rime Coda text-to-speech |
| Voice in | Web Speech Recognition API |
| Runtime and deploy | Vite 8, Nitro, Cloudflare Workers (Wrangler) |
| Tooling | ESLint, Prettier, `node --test` |

## Project structure

```
src/
├── routes/
│   ├── index.tsx            # Landing page
│   ├── onboarding.tsx       # 4-step setup: language, goals, level, topics
│   └── _app/                # Authenticated-style app shell
│       ├── home.tsx         # Dashboard
│       ├── practice.tsx     # Voice conversation loop
│       ├── feedback.tsx     # Post-session AI review
│       ├── progress.tsx     # XP, goal, streak, achievements
│       ├── memory.tsx       # Corrections and phrases from real sessions
│       ├── history.tsx      # Saved conversations
│       ├── settings.tsx
│       └── demo.tsx         # Illustrative learning-loop walkthrough
├── lib/
│   ├── llm.functions.ts     # Server fns: tutor reply and session review
│   ├── sessions.ts          # Persistence, XP, levels, streaks, badges
│   └── language.tsx         # Per-language config and context
├── server/
│   ├── llm.server.ts        # Gemini client, retry/fallback, error mapping
│   └── rime.server.ts       # Rime TTS request and streaming
├── server.ts                # Worker entry: /api/tutor-audio route, error wrapper
├── components/lingo/        # Mascot, voice orb, design-system kit
└── agent/index.ts           # LiveKit agent worker (experimental, not in the main flow)
tests/sessions.test.mjs
```

## Run it locally

**Requirements:** Node.js 22.6+, npm, a [Gemini API key](https://aistudio.google.com/) and a [Rime API key](https://rime.ai/). Use a Chromium-based browser for speech recognition.

```bash
git clone https://github.com/DhruvMridha/Speakable.git
cd Speakable
npm install
cp .env.example .env     # then add your keys
npm run dev
```

| Variable | Required | Purpose |
| --- | :---: | --- |
| `GEMINI_API_KEY` | Yes | Tutor replies and session reviews |
| `RIME_API_KEY` | Yes | Text-to-speech |
| `LIVEKIT_*`, `DEEPGRAM_API_KEY` | No | Only for the experimental agent in `src/agent` |

```bash
npm run typecheck   # tsc --noEmit
npm run lint
npm test            # 12 tests
npm run build
npm run preview     # run the production Worker locally
```

## Deployment

Built with Nitro's Cloudflare target.

```bash
npm run build
npx wrangler deploy --config .output/server/wrangler.json
```

Set `GEMINI_API_KEY` and `RIME_API_KEY` as Worker secrets.

## Known limitations

These are deliberate scope decisions for an MVP, not oversights:

- **No accounts or database.** History lives in `localStorage` and does not sync across devices.
- **Browser-dependent speech input.** The Web Speech API works best in Chrome and Edge, and support varies elsewhere.
- **TTS is buffered before playback.** The server streams audio, but the client plays it after the full clip arrives. Progressive playback would cut perceived latency.
- **No long-term learner model yet.** Corrections and phrases come from individual session reviews. The `/demo` page shows where this is heading and is clearly marked as illustrative.
- **The LiveKit agent is experimental.** It is English-only and is not used by the browser flow.

## Roadmap

- [ ] Progressive audio playback (MediaSource) for lower time-to-first-sound
- [ ] Auth and a database for cross-device history
- [ ] Persistent learner memory: recurring mistakes feed the next session's prompt
- [ ] Pronunciation feedback
- [ ] Wire up the LiveKit agent for full-duplex, interruptible conversation
- [ ] Component and end-to-end tests (Playwright)

## Author

**Dhruv Mridha**: [GitHub](https://github.com/DhruvMridha)

---

<div align="center">
If you found this useful, a ⭐ on the repo is appreciated.
</div>
