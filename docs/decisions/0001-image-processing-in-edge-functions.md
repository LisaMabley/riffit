# 0001: Process images in a Supabase Edge Function

- **Status:** Accepted
- **Date:** 2026-11-06
- **Issues:** #6, #34, #35

## Context

Every photo needs its EXIF and GPS data stripped, conversion to sRGB, and resizing to the feed sizes. Stripping location data is a privacy promise (spec §9), so it has to happen on the server, where it doesn't depend on the app behaving.

Spec §16 puts logic in the database first, then Edge Functions, then a separate service only if needed. Edge Functions have tight limits: 2 seconds of CPU time and 256MB of memory per request, and only WebAssembly image libraries run there. Decoding a 12MP iPhone HEIC takes 1.2–1.8 seconds on its own.

## Options

1. **Process full-size photos in an Edge Function.** The simplest setup, but decoding alone uses most of the CPU budget, so it would fail on large photos.
2. **Resize in the app, then strip and convert in an Edge Function.** The app converts HEIC and shrinks every photo to about 2048px before upload. The server still does the privacy-critical work, and its cost no longer grows with camera resolution.
3. **A small Hono/Node service.** No CPU limit and native image libraries, but another service to deploy, secure, and pay for, which the spec saves for when nothing else fits.

## Decision

Option 2. A local check (#34) suggested it fits, and a hosted measurement (#35) confirmed it. On the hosted project (us-east-2, Free plan), 30 requests with 2048px photos used:

| | Measured | Limit |
|---|---|---|
| CPU time | avg 1,176 ms, max 1,212 ms | 2,000 ms |
| Memory | 57MB | 256MB |
| Bundle size | 10MB | 20MB |

All 30 succeeded, and too-large and non-JPEG uploads were rejected with a 422.

## Consequences

- No Hono service for now.
- The app must resize before upload. `PHOTO_MAX_LONG_SIDE` in `packages/core/src/limits.ts` sets the size, and the Edge Function rejects anything larger.
- Requests pass the 1-second soft CPU limit, so the runtime often retires the worker afterward and the next request starts cold. The measured CPU time already includes that.
- The web app (Phase 2) will need its own way to convert HEIC before upload.
- **Revisit if** CPU time gets close to 2 seconds. The first fallback is splitting the work into two requests, one for the full size and one for the feed sizes, before reaching for option 3.
