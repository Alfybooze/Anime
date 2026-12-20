# Project Plan: Comic-to-Animation Web App

> Working name: **Anime** (rename later)
> Stack: Next.js (frontend + API), Kling AI (video generation)
> Status: Planning, December 2026

---

## 1. Product summary

Users upload comic pages (manga, manhwa, hand-drawn comics, or other comics), or give a link to them. The app turns the pages into an animated video. They can make it:

- **A movie**: one continuous video with a target runtime.
- **A series**: Season → Episodes, with a target length per episode and a number of episodes, set in the creation settings.

Users sign up with email or Google. The app runs in the browser and can be **installed** on desktop or mobile as a PWA (see §8).

---

## 2. Decisions

### 2.1 Privacy: every video is private to its owner ✅ decided
- A project and everything it produces (pages, clips, final videos) belongs to one account. **Only that user can view or download it.** The app has no sharing, public links or gallery.
- All files sit in a **private storage bucket**. The app streams them through **short-lived signed URLs**, created only after it checks that the signed-in user owns the project. A copied URL stops working after a few minutes.
- The user still confirms, on every project, that they have the right to use the pages (a checkbox in the terms).
- Keep a simple takedown contact and process anyway. Keeping videos private lowers the copyright risk but doesn't remove it, because the app still processes the pages on your servers and sends them to Kling.
- Kling's content policy may refuse some inputs (for example some well-known characters). The app shows the user which shot was refused and lets them edit or skip it.

### 2.2 "Link to the comic" input ✅ decided
- **v1:** direct image URLs, ZIP/CBZ/PDF links, and links to the user's own Google Drive or Dropbox.
- **Later:** official integrations only where a platform allows it.
- No general-purpose scraper for comic sites.

### 2.3 Billing: subscription tiers ✅ decided
Users pay a subscription. Higher tiers allow longer output, up to a full movie.

Kling produces short clips (about 5–10 seconds each), so a 90-minute movie needs roughly **540–1,080 clips** plus voice, lip-sync and retries. Each plan therefore comes with a **fixed allowance of output minutes per billing period**, sized from the price the user pays.

#### Prices (decided)

| Tier | Weekly | Monthly |
|------|--------|---------|
| Creator | $10 | $40 |
| Pro | $20 | $80 |
| Studio | $50 | $200 |
| Blockbuster | — | $500 |

#### Cost per finished minute (estimate, December 2026)

Kling API rates come from third-party price trackers, not Kling's official list, so check them in the Kling developer console. Assumptions: about 50% of the runtime is fully animated by Kling and the rest is motion-comic shots (near zero cost); 20% extra Kling spend for retries and rejected clips; about $0.25 per minute for Groq (vision + TTS at about $22 per 1M characters, which is only about $0.02 per minute of dialogue), lip-sync, storage and workers.

| Quality | Kling rate | Cost per finished minute | 90-min movie |
|---------|-----------|--------------------------|--------------|
| Budget (Kling 2.5 Turbo, 720p) | ~$0.042/s | **~$1.76** | ~$159 |
| Standard (Kling 3.0, 720p) | ~$0.084/s | **~$3.27** | ~$295 |
| Premium (Kling 4.0, 1080p, 60% animated) | ~$0.235/s | **~$10.40** | ~$936 |
| Movie mode (Kling 3.0, only 30% animated) | ~$0.084/s | **~$2.06** | ~$186 |

#### Minutes each plan can afford

Net revenue = price − Stripe fee (2.9% + $0.30). The targets keep generation cost at **about 40% of net revenue (≈60% gross margin)**, which leaves money for servers, support, refunds and profit.

| Plan | Net | Budget quality | Standard quality | Premium quality |
|------|-----|----------------|------------------|-----------------|
| Creator weekly $10 | $9.41 | 2.1 min | 1.1 min | 0.4 min |
| Creator monthly $40 | $38.54 | 8.7 min | 4.7 min | 1.5 min |
| Pro weekly $20 | $19.12 | 4.3 min | 2.3 min | 0.7 min |
| Pro monthly $80 | $77.38 | 17.6 min | 9.5 min | 3.0 min |
| Studio weekly $50 | $48.25 | 11.0 min | 5.9 min | 1.9 min |
| Studio monthly $200 | $193.90 | 44.0 min | 23.7 min | 7.5 min |
| Blockbuster monthly $500 | $485.20 | 110 min | 59 min | 18.7 min |

(At break-even, with no margin at all, multiply by 2.5. For example Studio monthly breaks even at about 59 standard minutes.)

#### Proposed allowances

Allowances are counted in **standard minutes**. Budget quality uses 0.5× minutes, premium uses 3×, and "movie mode" uses 0.6×.

| Plan | Standard minutes | What that looks like |
|------|------------------|----------------------|
| Free | 0.5 (one-time) | A 30-second preview, watermarked, 720p |
| Creator weekly $10 | 1 | About a 2-minute budget-quality short |
| Creator monthly $40 | 5 | One 10-minute budget episode, or a 5-minute standard one |
| Pro weekly $20 | 2.5 | A 4-minute movie-mode short |
| Pro monthly $80 | 10 | A 16-minute movie-mode episode |
| Studio weekly $50 | 6 | A 10-minute movie-mode episode |
| Studio monthly $200 | 25 | About a 40-minute movie-mode film, or 2–3 episodes |
| Blockbuster monthly $500 | 55 | **One full 90-minute movie** in movie mode (~$186 cost), or ~18 premium 1080p minutes |

**Conclusion:**
- The prices work **only with these minute caps**. Unlimited rendering at any of these prices would lose money.
- **A full movie is possible only on Blockbuster**, and only in movie mode or at budget quality. A full 90-minute movie at premium 1080p costs about $936 to make, nearly twice the Blockbuster price. Offer that as a pay-per-movie add-on.
- Weekly plans are about 8% more expensive per month than monthly plans, and pay the $0.30 Stripe fee four times. That nudges users toward monthly, which is good.
- Minutes don't roll over to the next period.
- Recalculate this whole table with real numbers after Phase 0, and whenever Kling changes its prices.

- Before every render the app shows **how many minutes the project will use** and how many the user has left.
- Optional: users can buy **top-up minutes** when they run out.
- Minutes are deducted per finished shot, so a failed or refused shot costs the user nothing.
- To keep costs down, not every panel is fully animated: some are "motion comic" shots (pan, zoom, parallax), made cheaply on the server with FFmpeg. Kling handles the key moments. Higher tiers can get a larger share of fully animated shots.
- Measure the real cost per finished minute in Phase 0 before setting prices.

### 2.4 Installable app ✅ decided
PWA first (see §8).

### 2.5 Character consistency
AI video tends to change how a character looks from one clip to the next. Plan for it from the start (see §4, step 5), because adding it later is hard.

---

## 3. User flows

1. **Sign up / sign in**: email + password, or Google.
2. **New project**
   - Title, type (manga / manhwa / western comic / my own art), rights confirmation.
   - Reading direction: right-to-left (manga), left-to-right (western), vertical scroll (manhwa/webtoon). Auto-detected, and the user can change it.
   - Upload pages (drag and drop, a folder, phone camera snaps, ZIP/CBZ/PDF) **or** paste a link.
3. **Creation settings**
   - Format: **Movie** (target runtime) or **Series** (number of seasons, episodes per season, minutes per episode).
   - Style: keep the original art / anime look / cinematic, and animation intensity (motion comic ↔ full animation).
   - Audio: voices on/off, voice per character, narration, music, sound effects.
   - Aspect ratio: 16:9, 9:16 (vertical, for manhwa or shorts), 1:1.
   - Output language and subtitles.
4. **Review storyboard**: the app shows the detected panels, reading order, characters, dialogue and shot list. The user can fix the order, rename characters, edit lines, and choose which panels get full animation.
5. **Usage estimate → confirm → render**: shows the minutes the project will use against the user's plan allowance, and offers an upgrade or top-up if it's not enough.
6. **Progress screen**: live status for each scene, with previews as clips finish.
7. **Watch / edit / export**: watch in the app (owner only), re-render a single shot, swap a voice, download MP4 and subtitles (SRT).
8. **Billing page**: current plan, minutes used and left, upgrade or downgrade, invoices (Stripe customer portal).

---

## 4. The generation pipeline (the core of the app)

```
Upload / Link
   │
   ▼
1. Ingest ─────────── normalize images, split PDFs/CBZ, deskew phone photos
   │
   ▼
2. Page analysis ──── panel detection → reading order → speech bubble + OCR
   │
   ▼
3. Story understanding (vision LLM)
   │                  characters, who says what, scene breaks, emotion, actions
   ▼
4. Script & shot list
   │                  fit to target duration; split into episodes for series
   ▼
5. Character bible ── reference images per character for consistency
   │
   ▼
6. Panel cleanup ──── remove text/bubbles (inpainting), upscale, outpaint to aspect ratio
   │
   ▼
7. Video generation ─ Kling image-to-video per shot (or local motion-comic shot)
   │
   ▼
8. Audio ──────────── TTS voices → Kling lip-sync → music + SFX
   │
   ▼
9. Assembly ───────── FFmpeg: stitch, transitions, audio mix, subtitles, intro/outro
   │
   ▼
Final MP4 per movie / per episode
```

### Step details

| # | Step | Tools / approach |
|---|------|------------------|
| 1 | Ingest | `sharp` for images, `pdf.js` / `pdftoppm` for PDFs, unzip for CBZ. Fix rotation and perspective on phone photos (OpenCV). Split long vertical manhwa strips into segments. |
| 2 | Page analysis | Panel detection: an open-source manga/comic panel model (for example a YOLO model trained on manga panels) or a vision LLM as a fallback. OCR: a manga-specific OCR for Japanese, a general OCR for other languages. Reading order follows the chosen direction. |
| 3 | Story understanding | A vision LLM on **Groq** reads panels in order, one page (or a few panels) per request because Groq limits the number of images per request, and returns structured JSON: characters, speaker of each bubble, scene boundaries, actions, emotions, camera suggestions. |
| 4 | Script & shot list | A text LLM on **Groq** (JSON mode) turns the analysis into shots: `{panel, duration, motion prompt, camera move, dialogue, animate: full / motion-comic}`. It fits the shots to the target runtime and splits them into episodes, ending each episode on a cliffhanger or chapter break. |
| 5 | Character bible | Collect the clearest crops of each character, so the user can confirm them. Pass them as reference images to Kling (it supports multi-image / element references) on every shot with that character. |
| 6 | Panel cleanup | Inpaint speech bubbles and SFX text away so they don't wobble in the video. Upscale small panels. Outpaint to fill 16:9 or 9:16. |
| 7 | Video generation | Kling API, image-to-video with prompt + camera control. Asynchronous: submit the task → receive a callback or poll → download the result. Cheap shots: Ken Burns pans and parallax, made locally with FFmpeg. |
| 8 | Audio | **Groq TTS**, with one voice from Groq's voice list assigned to each character. Kling lip-sync for talking shots. Royalty-free or AI-generated music and SFX. |
| 9 | Assembly | FFmpeg on a worker: concatenate, crossfades, loudness normalization, burn-in or separate SRT subtitles. |

> Check Kling's current API docs for the exact models, clip lengths, rate limits, concurrency limits and prices: they change often. Wrap Kling behind your own `VideoProvider` interface so you can add or switch providers (Runway, Veo, etc.) later.

### Groq (page understanding + TTS)
- **Why Groq:** very fast and cheap inference, so analysing hundreds of pages and generating all dialogue audio stays quick and low cost.
- **Models:** Groq's model list changes often. Pick the current vision model and TTS model from Groq's docs when you start, and keep the model names in config, not in code.
- **Limits to plan for:**
  - Vision requests take only a few images each, with a maximum image size. Send one page or a few panel crops per request, and pass a short summary of the earlier pages so the model keeps track of the story.
  - Groq's TTS has a fixed list of voices and a small set of languages. A comic with many characters may have to reuse voices, and some output languages may not be supported yet.
  - Rate limits apply per account tier. Pipeline jobs go through the queue with concurrency limits and retries.
- Put Groq behind the `LLMProvider` and `TTSProvider` interfaces. If you later need more voices or languages (for example ElevenLabs), you can add that provider as a premium-tier option without changing the pipeline.
- In Phase 0, test Groq's vision model on real manga and manhwa pages: speaker detection and reading order are the hardest parts.

---

## 5. Architecture

```
┌──────────────────────────┐        ┌──────────────────────────┐
│ Next.js app (Vercel)     │        │ Worker service           │
│ - UI (App Router, React) │  jobs  │ (Railway / Fly / Render) │
│ - API routes / actions   ├───────►│ - pipeline steps 1–9     │
│ - Auth.js                │  queue │ - FFmpeg, OpenCV, Python │
│ - Kling webhooks         │◄───────┤ - calls Kling, LLM, TTS  │
└──────────┬───────────────┘ status └──────────┬───────────────┘
           │                                   │
     ┌─────▼──────┐   ┌──────────────┐   ┌─────▼────────────┐
     │ Postgres   │   │ Redis        │   │ Object storage   │
     │ (Neon /    │   │ (queue +     │   │ (Cloudflare R2   │
     │ Supabase)  │   │  pub/sub)    │   │  or S3) + CDN    │
     └────────────┘   └──────────────┘   └──────────────────┘
```

**Why a separate worker:** the pipeline runs for minutes or hours and needs FFmpeg and large files. Serverless functions on Vercel have time and size limits, so don't run the pipeline inside them. Next.js handles UI, auth, uploads and status. The worker does the heavy work.

### Recommended stack

| Area | Choice |
|------|--------|
| Framework | Next.js (App Router) + TypeScript |
| UI | Tailwind CSS + shadcn/ui |
| Auth | Auth.js (NextAuth v5): Google provider + email (magic link or password) |
| Database | PostgreSQL (Neon or Supabase) + Prisma or Drizzle ORM |
| File uploads | Direct-to-storage presigned URLs (R2/S3), with resumable uploads for large batches |
| Job queue | BullMQ + Redis, **or** a managed option such as Inngest / Trigger.dev (easier retries and step functions) |
| Worker | Node.js (TypeScript), plus a small Python service for panel detection, OCR and OpenCV |
| Video | Kling API; FFmpeg for assembly |
| LLM (vision + text) | **Groq** (`groq-sdk`): a vision model for page understanding, a text model for script writing and episode splitting |
| TTS | **Groq** text-to-speech |
| Payments | Stripe Billing (subscription tiers + optional top-up minutes, customer portal) |
| Realtime progress | Server-Sent Events or Pusher/Ably |
| Video playback | Private bucket + short-lived signed URLs, checked against the owner (Mux / Cloudflare Stream signed playback if you want a managed service) |
| Monitoring | Sentry + logs; track cost per job |
| Email | Resend |

---

## 6. Data model (first draft)

```
User           id, name, email, image, stripeCustomerId, createdAt
Account        (Auth.js: OAuth accounts, e.g. Google)
Subscription   id, userId, tier(free|creator|pro|studio), status, stripeSubscriptionId,
               periodStart, periodEnd, minutesIncluded, minutesUsed
Project        id, userId (owner, the only one who can view it), title,
               sourceType(manga|manhwa|western|original), readingDirection,
               format(movie|series), settings(JSON), rightsConfirmedAt, status
Page           id, projectId, order, imageUrl, width, height, source(upload|link)
Panel          id, pageId, order, bbox, cleanedImageUrl, ocrText(JSON)
Character      id, projectId, name, referenceImageUrls[], voiceId
Season         id, projectId, number, title
Episode        id, seasonId (null for movie), number, title, targetDuration, status
Shot           id, episodeId, panelId, order, duration, prompt, cameraMove,
               mode(full|motion_comic), dialogue(JSON), status,
               providerTaskId, videoUrl, cost, attempts
RenderJob      id, projectId, step, status, progress, error, startedAt, finishedAt
UsageLedger    id, userId, seconds(+ top-up / − render), reason, shotId, createdAt
```

Every API route and server action that reads a project checks `project.userId === session.user.id`, and returns "not found" otherwise.

A movie is stored as one `Episode` with no season, so the pipeline has one code path for both formats.

---

## 7. Development phases

Times assume one or two developers working full time. Adjust to your situation.

### Phase 0: Prove it works (1–2 weeks)
- Use scripts, no UI. Take 5 manga pages → detect panels → LLM shot list → Kling clips → FFmpeg stitch.
- **Measure:** quality, character consistency, time per clip, **cost per finished minute**.
- Decide which pipeline steps the MVP needs and which can wait.

### Phase 1: Foundation (2 weeks)
- Next.js project, Tailwind, shadcn/ui, ESLint/Prettier, CI.
- Auth.js with Google + email. Postgres + ORM + migrations.
- Upload flow: presigned uploads, page reordering, ZIP/PDF/CBZ support.
- Project dashboard (list, create, delete).

### Phase 2: Pipeline MVP (3–4 weeks)
- Worker service + queue + retries + status updates.
- Ingest → panel detection → LLM analysis → shot list → Kling → FFmpeg.
- **Movie format only**, no voices yet (subtitles + music).
- Progress page with realtime updates.

### Phase 3: Storyboard editor + Series (2–3 weeks)
- Storyboard review: reorder panels, edit prompts and dialogue, choose full vs. motion-comic shots.
- Character bible screen.
- Series format: seasons, episodes, target durations, automatic episode splitting.
- Re-render a single shot.

### Phase 4: Audio (2 weeks)
- TTS voices per character, narration, lip-sync, music and SFX mixing.

### Phase 5: Subscriptions + safety (2 weeks)
- Stripe subscription tiers, monthly minute allowances, top-ups, Stripe webhooks, billing page.
- Usage estimate before rendering, usage ledger, limits per tier (max project length, resolution, queue priority).
- Owner-only access checks everywhere, signed URLs, rights checkbox, takedown contact, terms of service, privacy policy.
- Rate limits, abuse protection, moderation of uploads.

### Phase 6: Link import + PWA + polish (2 weeks)
- Import from direct URLs, Google Drive and Dropbox.
- PWA: installable, phone camera upload, push notification when a render finishes.
- Private watch page and downloads.

### Phase 7: Beta → launch
- Closed beta with 20–50 users, mostly creators of original comics.
- Watch cost per job, failure rate and render times. Tune prompts.
- Public launch.

**Total to public launch: about 4–5 months.**

---

## 8. "Downloadable" app

Next.js does not build desktop apps on its own. The options:

| Option | What users get | Effort |
|--------|----------------|--------|
| **PWA** (recommended first) | "Install app" button in Chrome/Edge/Safari. Opens in its own window with an icon on the desktop or home screen. Supports push notifications. | Low: a web manifest, a service worker (e.g. Serwist), icons. |
| **Tauri** or **Electron** wrapper | A real `.exe` / `.dmg` installer | Medium. Only worth it if you need local file access or offline features. |
| **Capacitor** | Play Store / App Store apps | Medium–high. Store review, payment rules. |

Start with a PWA. All the heavy rendering happens on your servers anyway, so a native app adds little.

---

## 9. Project folder structure

```
/
├─ apps/
│  ├─ web/              # Next.js app (UI + API + webhooks)
│  └─ worker/           # Node pipeline worker (queue consumers, FFmpeg)
├─ services/
│  └─ vision/           # Python: panel detection, OCR, OpenCV cleanup
├─ packages/
│  ├─ db/               # Prisma/Drizzle schema + client
│  ├─ pipeline/         # shared types: ShotList, Character, job payloads
│  ├─ providers/        # VideoProvider (Kling), LLMProvider + TTSProvider (Groq)
│  └─ ui/               # shared components
├─ docs/
└─ turbo.json           # Turborepo monorepo
```

---

## 10. Risks and how to handle them

| Risk | How to handle it |
|------|------------------|
| Copyright claims | All videos private to their owner, rights checkbox, takedown contact, legal review |
| Private videos leaking | Private bucket, short-lived signed URLs, owner check on every request |
| Generation cost higher than subscription price | Monthly minute allowance per tier, estimate before rendering, motion-comic shots, previews before the full render |
| Characters look different in each clip | Character bible + reference images, consistent prompts, re-render a single shot |
| Kling outages, rate limits, policy refusals | Queue with retries and backoff, concurrency limits, provider interface for a fallback |
| Long render times | Render shots in parallel, show progress and previews, notify by email or push when done |
| Bad panel detection on unusual layouts | Storyboard editor so users can fix it, LLM fallback |
| Groq vision misreads speakers or order | Panel-by-panel requests with story context, storyboard editor for corrections |
| Not enough Groq voices or languages | Voice picker per character, provider interface to add a premium TTS later |
| Phone photos (glare, angles) | Perspective correction + upload tips in the UI |
| Large uploads | Direct-to-storage resumable uploads, limits on page count |

---

## 11. Next steps

1. Create a Kling API account and check current pricing and limits.
2. Run the Phase 0 test on 5–10 pages and record cost and quality.
3. Use the cost per finished minute to set the tier prices and allowances (§2.3).
4. Set up the monorepo and start Phase 1.
