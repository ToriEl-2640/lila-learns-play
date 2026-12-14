# Lila Learns Play

Lila is a child-friendly learning web app. Children pick an age band, then explore stories, a "show and tell" section and simple play activities with Lila and her purple bunny. A separate grown-ups' area holds settings, progress and privacy information.

The app is published at <https://lila-learns-play.lovable.app> and is also packaged as an Android app with Capacitor. The original product brief that guided the design is kept in [docs/original-product-brief.md](docs/original-product-brief.md). It describes the intended scope, not what is implemented today.

## Features

- Welcome and onboarding flow (`/`, `/onboarding`)
- Five age bands: Baby (0–12 months), Toddler (1–3), Preschool (3–5), Explorer (6–8), Big Thinkers (9–12) (`src/data/ages.ts`)
- Home screen (`/home`)
- Stories with a quiz (`/stories`, `/stories/$storyId`)
- Show and tell items (`/show-tell`, `/show-tell/$itemId`)
- Play activities (`/play`)
- Grown-ups' area for settings, progress and reset (`/grown-ups`)
- Read-aloud through the browser's speech synthesis (`src/lib/speech.ts`)
- Progress and settings are stored in the browser's `localStorage` (`src/lib/store.ts`). There is no backend or user account.

## Tech stack

- [TanStack Start](https://tanstack.com/start) and TanStack Router (file-based routes in `src/routes`), React 19, TypeScript
- Vite, Tailwind CSS 4, shadcn/ui (Radix UI) components
- Vitest and Testing Library for tests, ESLint and Prettier for linting and formatting
- Capacitor 8 for the Android shell
- [Bun](https://bun.sh) as the package manager (`bun.lock`)
- Built and hosted with [Lovable](https://lovable.dev)

## Getting started

```bash
bun install
bun run dev        # start the dev server
bun run build      # production build
bun run preview    # preview the production build
bun run lint       # ESLint
bun run test       # Vitest (single run)
bun run format     # Prettier
```

## Project layout

```
src/routes/      File-based routes (see src/routes/README.md)
src/components/  Lila UI components and shadcn/ui primitives
src/data/        Age bands, stories, show-and-tell content, praise phrases
src/lib/         Store, speech, utilities, error handling
android/         Capacitor Android project
resources/       Source icon and splash images for the Android build
docs/            Original product brief
```

## Android app

The Android app is a full-screen Capacitor shell that loads the published site (`server.url` in `capacitor.config.ts`), so website updates appear without a new build. It needs an internet connection. Package id: `app.lovable.lilalearns`.

Two GitHub Actions workflows build it (run them manually from the **Actions** tab):

- **Build installable APK** (`android-apk.yml`): a debug APK for sideloading. It needs no signing key.
- **Build Android app** (`android-build.yml`): a signed release bundle (`.aab`) for Google Play. It needs the repository secrets `ANDROID_KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS` and `KEY_PASSWORD`.

Signing keys are never stored in the repository (`*.keystore` and `*.jks` are git-ignored). See [ANDROID.md](ANDROID.md) for key creation, local builds and Play Store steps.

## Deployment

The web app is built with Vite and Nitro (the Lovable TanStack config targets Cloudflare by default) and published through Lovable. Pushes to the connected branch sync with Lovable, so avoid rewriting pushed history (see [AGENTS.md](AGENTS.md)).

## Limitations

- The Android app does not work offline.
- Content is limited to the stories and items in `src/data`. Not every feature in the original brief is built.
- There is no license file in this repository yet.
