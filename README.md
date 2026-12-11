# PDFX (Replit workspace snapshot)

The working folder for **PDFX**, an offline PDF editor for Android and iOS: open a PDF on the device, then merge, split, compress, sign, protect, watermark, fill forms, bookmark and view it. No account, no upload.

This is a snapshot of the Replit pnpm workspace. A later snapshot of the same project is [zero-play-build](https://github.com/Bilal140202/zero-play-build); the two differ only in small edits to the mobile app.

## What is in it

```
artifacts/mobile/          the Expo (React Native) app - the actual PDFX client
  app/                     one screen per tool: merge, split, compress, sign, protect,
                           watermark, forms, pages, bookmarks, viewer, todo, settings
artifacts/api-server/      Express 5 API server (Drizzle, Zod)
artifacts/mockup-sandbox/  UI mockup scratch space
lib/api-spec/              OpenAPI spec the clients are generated from
lib/api-zod/               generated request/response schemas
lib/api-client-react/      generated React Query client
lib/db/                    database schema and client
attached_assets/           screenshots and the original "PDFX master plan" text
replit.md                  product notes: the Obsidian Pro palette and the screen list
```

## Run it

Requires Node 20+ and pnpm 10 (the workspace refuses npm and yarn).

```bash
pnpm install
pnpm run build
```

The mobile dev script expects Replit environment variables (`REPLIT_DEV_DOMAIN`, `REPL_ID`, `PORT`); outside Replit, replace it with a plain `expo start`. The mobile app also has EAS build workflows under `.eas/workflows/`.

## What it does not do

- Not published to any store. No signed release build is in the repo.
- No tests and no CI.
- `.ai_build_plan.md` says the app is Flutter; it is not. The app is Expo/React Native, and `replit.md` is the accurate description.
- It is a build-session snapshot, so expect half-finished screens.
