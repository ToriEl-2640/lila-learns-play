# Lila Learns Play

A privacy-first early-learning web app for children (ages 0–12 "worlds"), built with TanStack Start and React, and packaged as an Android app with Capacitor.

> **Status:** personal/portfolio project, pre-release. It has not been published to Google Play, has no iOS build, and has no user base. The Android build is a debug/installable APK produced by GitHub Actions.

## What it does

- **Onboarding:** pick an age band (Baby, Toddler, Preschool, Explorer, Big Thinkers), sound and caption preferences.
- **Show & Tell:** 6 curated objects (apple, cat, ball, bus, sun, toothbrush) with facts, a caregiver tip, and an age-tailored multiple-choice question.
- **Little Stories:** 1 illustrated, paged story with a comprehension quiz.
- **Play & Learn:** "Color Explorer", a 5-round colour-matching game with no timers or scores.
- **Read-aloud:** uses the browser/WebView `speechSynthesis` API; respects the sound toggle.
- **Grown-ups' Area:** behind a parent gate (type a number word as digits, then press and hold 2 s). Change age band, toggle sound/captions, view activity history, delete all saved data.
- **Privacy by design:** all state is in `localStorage` on the device. No accounts, analytics, ads, purchases, camera, microphone or location. No AI or chat features are implemented; content is hand-written.

## Tech stack

| Area | Tools |
| --- | --- |
| Framework | TanStack Start (SSR) + TanStack Router (file-based), React 19, TypeScript |
| UI | Tailwind CSS 4, shadcn/ui (Radix) components, lucide-react |
| State | Small custom store on `useSyncExternalStore` + `localStorage` |
| Server/build | Vite, Nitro (Cloudflare target by default via `@lovable.dev/vite-tanstack-config`), Bun |
| Mobile | Capacitor 8 (`@capacitor/android`, `@capacitor/splash-screen`) |
| Quality | ESLint, Prettier, Vitest + Testing Library (one routing smoke test) |
| CI | GitHub Actions (Android build workflows) |

The project was scaffolded with [Lovable](https://lovable.dev).

## Architecture

```
Browser / Android WebView
        │  HTTPS
        ▼
Published SSR site (https://lila-learns-play.lovable.app)
  TanStack Start routes ── static content in src/data/*
        │
        └── localStorage ("lila-state-v1"): age, settings, activity history
```

There is no custom backend, database or API. Server code is limited to an SSR error wrapper (`src/server.ts`) and CSRF/error middleware (`src/start.ts`).

## Android packaging (Capacitor)

The app is server-rendered, so there is no static bundle to embed. `capacitor.config.ts` sets `server.url` to the published site, and the native shell (`android/`) provides the app ID `app.lovable.lilalearns`, icon, splash screen and a full-screen WebView. Consequences:

- The app needs network access on first open and effectively whenever it loads.
- Web updates ship without a new APK; only native changes (icon, splash, config) need a rebuild.
- The only native permission is `INTERNET`. No native Capacitor APIs are called from the web code, other than the splash screen plugin.
- Android: minSdk 24, target/compile SDK 36, Java 17.

See [ANDROID.md](ANDROID.md) for the longer walkthrough, including Play Store signing steps.

## Getting started

Requires [Bun](https://bun.sh).

```bash
bun install
bun run dev        # dev server
bun run test       # vitest
bun run lint
bun run build      # production build
```

### Build the Android app

Easiest: run a GitHub Actions workflow (below). Locally you need JDK 17 and the Android SDK:

```bash
bun install
mkdir -p dist/client && bunx cap sync android
cd android && ./gradlew assembleDebug   # APK: android/app/build/outputs/apk/debug/app-debug.apk
```

## CI

Both workflows are manual (`workflow_dispatch`); no lint/test CI runs on push.

| Workflow | Output |
| --- | --- |
| `.github/workflows/android-apk.yml` | Debug APK artifact `lila-installable-apk` (sideload, no signing key needed) |
| `.github/workflows/android-build.yml` | Signed release `.aab` artifact `lila-release`, using the repo secrets `ANDROID_KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD` |

## Project structure

```
src/routes/        File-based routes: index, onboarding, home, show-tell, stories, play, grown-ups
src/components/    Quiz, Lila UI primitives, shadcn/ui components
src/data/          Age bands, Show & Tell items, stories, praise phrases
src/lib/           Local store, speech helper, error capture/page
src/server.ts      SSR entry with error normalisation
src/start.ts       Start instance: error + CSRF middleware
android/           Capacitor Android project
capacitor.config.ts
docs/original-product-brief.md   Original AI prompt this project started from (archived)
```

## Limitations and roadmap

Known limitations:

- Small content set (6 items, 1 story, 1 game).
- Wrapper depends on the hosted site; no offline mode.
- Parent gate is a lightweight child deterrent, not a security control. Progress is local only and not synced.
- Test coverage is minimal. Release builds have minification disabled and `allowBackup` is enabled.
- Android only. No iOS project exists.

Ideas, not implemented: offline/static bundle, more content and games, optional parent accounts with a backend, a reviewed AI assistant (the original brief described one), automated lint/test CI.

The [original product brief](docs/original-product-brief.md) describes a larger vision (React Native/Expo, AI assistance); it is kept for history and does not reflect the current implementation.
