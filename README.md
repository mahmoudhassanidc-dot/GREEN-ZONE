# Farm Management App

RTL React/Vite farm-management application generated from Figma and connected to Firebase for authentication, Firestore persistence, Storage-ready uploads, and Firebase Hosting.

## Stack

- React 18 + Vite
- TypeScript/TSX
- Tailwind CSS v4 and shadcn-style UI primitives
- Recharts and lucide-react
- Firebase Authentication, Cloud Firestore, Storage, and Hosting

## Architecture

- `src/app/App.tsx` is the authenticated app shell, section switchboard, and compatibility export for the existing storage helpers.
- `src/app/firebase/` initializes Firebase and provides the auth context.
- `src/app/services/dataStore.ts` maps existing app data keys to Firestore subcollections and keeps localStorage as an offline cache only.
- `src/app/components/` contains the Figma-generated screens: dashboard, animal management, vaccinations, health, breeding, calf care, sales, invoices, finance, reports, cameras, users, alerts, feed, and improvement guidance.

## Environment

Copy `.env.example` to `.env.local` and fill it with the Firebase web app configuration:

```env
VITE_FIREBASE_API_KEY=
VITE_FIREBASE_AUTH_DOMAIN=
VITE_FIREBASE_PROJECT_ID=
VITE_FIREBASE_STORAGE_BUCKET=
VITE_FIREBASE_MESSAGING_SENDER_ID=
VITE_FIREBASE_APP_ID=
```

Do not commit real Firebase credentials.

## Run Locally

```bash
npm install
npm run dev
```

If Firebase env values are missing, the app shows a setup screen instead of exposing private farm pages.

## Data Model

Authenticated user data is stored under:

```text
users/{uid}
users/{uid}/farmData/{collection}/records/{recordId}
```

Main Firestore collections under `farmData`:

- `animals`
- `exitedAnimals`
- `healthRecords`
- `matingRecords`
- `pregnancyRecords`
- `birthRecords`
- `calfRecords`
- `feedingRecords`
- `weightRecords`
- `financialRecords`
- `salesRecords`
- `customers`
- `invoices`
- `vaccinations`
- `vaccineLibrary`
- `smartAlerts`
- `reports`
- `cameraFeeds`
- `cameraAlerts`
- `farmUsers`
- `milkProductionRecords`

Records keep the existing UI fields and add sync metadata such as `appKey`, `createdBy`, `updatedBy`, and `updatedAtServer`.

## Authentication

Firebase Email/Password authentication is implemented. Registration creates a `users/{uid}` profile with `owner` role. Farm pages are protected until auth state is verified.

## Storage

Firebase Storage is configured and `src/app/services/storageService.ts` provides an upload helper for future file/image workflows. No active file-upload screen was present in the Figma export.

## Security Rules

`firestore.rules` and `storage.rules` restrict reads/writes to the signed-in user’s own profile, farm data, and storage folder.

## Seed Data

The app no longer inserts demo business records on first load. To seed sample records explicitly:

```bash
SEED_USER_UID=<firebase-auth-uid> npm run seed:firestore
```

Use `-- --force` to overwrite matching seed ids.

## Build

```bash
npm run build
```

The production build outputs to `dist/`.

## Firebase Hosting

Set the real project id:

```bash
firebase use <project-id>
```

Then deploy:

```bash
npm run build
firebase deploy
```

`firebase.json` rewrites all routes to `index.html` for SPA refresh support.
