# Handoff — mine-yours / xmincing

Prepared 2026-11-26 (Asia/Hong_Kong).

## Current project state

- Repository: `/Users/nosensetxt/mvp/mine-yours`
- Active app checkout: `/Users/nosensetxt/mvp/mine-yours/xmincing`
- The active deployed product direction is a one-time group-song maker. The root `APP.md` and `README.md` still describe the older “Our Trailer, Our Rules” video prompt concept and are stale relative to the current app.
- Latest relevant commit: `6a95b73 Attribute Lyria lyrics to player responses`, pushed to `origin/main`.
- Production Worker: `xmincing` at https://xmincing.pendia-community.workers.dev
- Production D1: `xmincing-db`. Migrations through `0006_final_lyrics.sql` were applied.
- Latest confirmed deployment during this conversation: Worker version `c25ee9d2-3755-44e4-be65-8572cada2621`. The live `/create` endpoint returned HTTP 200 after deploy.
- User found and deleted an unnecessary `xmincing-preview` Worker that had been created during earlier work. Do not recreate it.

## Product flow the user established

The host selects occasion, mood, recipient, player count (host included), and number of distinct occasion variations. Variations are assigned to players, with duplicates allowed when there are fewer variations than players. The host shares each guest’s prompt through WhatsApp or in person, collects replies, and pays once. Stripe confirmation opens the host-only form for 30 minutes. Draft entries persist on refresh, and an eight-digit recovery code allows recovery in another browser. After the host submits, generation produces a 30-second song and cover. The host downloads an MP3 with cover art and a PDF with cover, Lyria’s final lyrics, and line highlights/credits. Downloads expire five minutes after both files are ready.

Guests should not need accounts, install an app, open a separate submission link, or pay. This is an installable PWA, but online connectivity is needed for payment, generation, and downloads.

## Lyrics pipeline — preserve the user’s explicit requirement

1. Every player’s text and assigned variation go to Ling.
2. Ling generates draft lyric text, music direction, image prompt, and player inspiration metadata.
3. Ling’s lyric draft and music direction are sent to Google Lyria through OpenRouter.
4. Lyria returns audio and text. The exact text returned by Lyria is the final lyric text shown in the PDF. Ling’s draft must never replace it or be used for text matching.
5. For player-credit highlights, Ling receives Lyria’s exact returned lines plus the original player responses to assign inspiration per returned line. This is an attribution call, not lyric matching or rewriting.
6. The Lyria audio is packaged as MP3 with generated image embedded as cover. The PDF uses Lyria’s lyric text and displays those player credits/highlights.

The current implementation that establishes this behavior is in:
- `xmincing/src/routes/api/songs/[token]/generate/+server.js`
- `xmincing/src/lib/server/host-song.js`
- `xmincing/src/lib/server/lyric-pdf.js`
- `xmincing/migrations/0006_final_lyrics.sql`

Important follow-up for a future code review: verify OpenRouter’s current Lyria streaming response shape and whether this route actually receives `delta.audio.transcript` for this model. Do not claim a real paid generation succeeded based only on local fixture tests. If Lyria omits returned lyric text, the current code intentionally fails rather than substituting Ling’s draft.

## Work and checks already completed

- Added the host-only checkout, saved answers, 30-minute deadline, eight-digit recovery, PDF export, private five-minute file access, and PWA manifest/icons/offline page.
- Added production migration `0005_host_songs.sql`, then `0006_final_lyrics.sql` for the final Lyria text field. Migration 0006 was applied to production.
- Corrected the Lyria lyrics attribution path and deployed version `c25ee9d2-3755-44e4-be65-8572cada2621`.
- Local build completed successfully. Browser checks used local fixtures and covered mobile create/prompt copy, delayed webhook payment confirmation, refresh draft recovery, second-browser recovery, MP3/PDF access, five-minute expiry, PWA installability, and offline fallback.
- Production HTTP checks for create page and PWA manifest returned 200. No live Stripe charge or live OpenRouter song generation was run.
- The code uses `pdf-lib` for the PDF. It includes cover art, Lyria text, highlights, and player attribution.
- The PWA service worker caches only the offline page, not private host forms or song files.

## Recent video-generation detour

User asked whether a video could be generated here and asked for a free-tier 15–30 second UGC platform. Higgsfield generation was rejected because the connected account was on its free plan and the model required Plus or higher. A prior answer incorrectly claimed Kling offered free credits. User reports Kling currently shows no free-tier credits. Do not repeat that recommendation without rechecking current official account/product terms. No video was generated.

## Suggested skills for next session

- `cloudflare-deploy` for Cloudflare migration/deployment work.
- `cloudflare-basic-system-design` when extending the Cloudflare-hosted product flow.
- `security-best-practices` for payment-gated access, recovery codes, secret handling, and private file delivery.
- `playwright` or `webapp-testing` for browser verification of the host flow and PWA.
- `research` for current, source-backed comparisons of free video-generation plans.

## Secret handling

Never print or expose `.env` contents or secret values. The checkout contains a local `.env`. Inspect secret presence by name only when needed. No credentials or personal email addresses are reproduced in this handoff.
