# Reps

A small reference app for practicing Expo mobile workflows end to end: local development, Supabase backend, CI checks, and EAS Update previews on pull requests.

The app itself is intentionally simple: users sign in, log practice sessions (drill + score), and see a live leaderboard.

## Stack

- **Expo SDK 58** / React Native 0.88 / TypeScript
- **Supabase** — auth, Postgres, realtime (`profiles`, `sessions`, `leaderboard` view)
- **expo-sqlite** — `localStorage` backing for persisted auth sessions
- **EAS Update** — over-the-air previews, `runtimeVersion` policy `appVersion`
- **GitHub Actions** — typecheck + preview publish on every PR

## Getting started

```bash
npm install
npx expo start
```

Create a `.env` file with:

```bash
EXPO_PUBLIC_SUPABASE_URL=...
EXPO_PUBLIC_SUPABASE_KEY=...
```

Apply the database schema with the Supabase CLI:

```bash
npx supabase link
npx supabase db push
```

## Scripts

| Command | Purpose |
| --- | --- |
| `npx expo start` | Start the dev server |
| `npx expo install <pkg>` | Add an SDK-compatible dependency |
| `npx tsc --noEmit` | Typecheck |
| `npx expo lint` | Lint |
| `npx expo-doctor` | Diagnose dependency/config issues |

## CI / previews

`.github/workflows/preview.yml` runs on every pull request:

1. **checks** — `npm ci` and `npx tsc --noEmit`
2. **update** — publishes an EAS Update (`eas update --auto`) and comments a QR code on the PR

Required repository secrets: `EXPO_TOKEN`, `EXPO_PUBLIC_SUPABASE_URL`, `EXPO_PUBLIC_SUPABASE_KEY`.

## Project layout

```
App.tsx              UI: auth, session logging, leaderboard
lib/supabase.ts      Supabase client
supabase/migrations  Database schema
.github/workflows    CI and preview pipeline
```

## License

MIT
