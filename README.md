# TAS — Employee Portal (`EMP_TAS-ORG`)

Employee and team-member web application for the **Task & Project Management (TAS)** platform. Supports task execution, progress reporting, calendar scheduling, project documentation, and internal ticket creation.

> **Platform Context:** One of three internal frontend portals in the TAS platform (`CEO_TAS-ORG`, `EMP_TAS-ORG`, `ADMIN_TAS-ORG`), backed by shared Firebase Authentication and Cloud Firestore services.

---

## Architecture & Tech Stack

| Layer | Technologies |
| --- | --- |
| UI & Styling | React 18, TypeScript 5.5, Tailwind CSS 3, Ant Design 5, Framer Motion, Lucide React |
| Build & Tooling | Vite 5, ESLint 9, PostCSS, Autoprefixer |
| State & Routing | Zustand 4, React Router DOM v6 |
| Backend Services | Firebase Authentication, Cloud Firestore |
| Reporting & Docs | React Quill, FullCalendar, Recharts, Chart.js (`react-chartjs-2`), `jspdf`, `xlsx` |
| Testing | Vitest 2, React Testing Library, `@testing-library/jest-dom`, `jsdom` |

---

## Repository Layout

```text
EMP_TAS-ORG/
├── src/
│   ├── components/             # Authentication, ProjectSelector, Layout
│   ├── lib/                    # Firebase initialization & sanitization utilities
│   ├── pages/                  # Route-level feature modules
│   ├── store/                  # Zustand stores (authStore, taskStore)
│   └── test/                   # Vitest test environment setup
├── .env.example                # Environment template for local emulator mode
├── .firebaserc                 # Firebase CLI project alias
├── firebase.json               # Local Auth & Firestore emulator configuration
├── firestore.rules             # Role-based Firestore security rules
├── vite.config.ts              # Vite build configuration
└── vitest.config.ts            # Vitest test runner configuration
```

---

## Prerequisites

- **Node.js** >= 18 LTS
- **npm** >= 9
- **Firebase CLI** (required for `npm run emulators`)

---

## Local Development

```bash
npm install
npm run dev
```

The development server runs at `http://localhost:5173` by default.

### Local Emulator Mode

```bash
cp .env.example .env.emulator
npm run emulators
# In a separate terminal:
npm run dev:emulator
```

---

## Configuration & Environment Variables

Use `.env.example` as the baseline template. Never commit `.env.local`, `.env.emulator`, or company credentials.

| Variable | Description |
| --- | --- |
| `VITE_USE_FIREBASE_EMULATOR` | `"true"` for local Auth/Firestore emulators; `"false"` for live environments |
| `VITE_FIREBASE_AUTH_EMULATOR_HOST` | Auth emulator URL (default `http://127.0.0.1:9099`) |
| `VITE_FIREBASE_FIRESTORE_EMULATOR_HOST` | Firestore emulator host (default `127.0.0.1`) |
| `VITE_FIREBASE_FIRESTORE_EMULATOR_PORT` | Firestore emulator port (default `8081`) |
| `VITE_FIREBASE_API_KEY` | Firebase Web API key |
| `VITE_FIREBASE_AUTH_DOMAIN` | Firebase Auth domain |
| `VITE_FIREBASE_PROJECT_ID` | Firebase project identifier |
| `VITE_FIREBASE_STORAGE_BUCKET` | Firebase Storage bucket |
| `VITE_FIREBASE_MESSAGING_SENDER_ID` | Firebase Cloud Messaging sender ID |
| `VITE_FIREBASE_APP_ID` | Firebase Web App ID |

---

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start local Vite development server |
| `npm run dev:emulator` | Start Vite using `.env.emulator` |
| `npm run emulators` | Start Firebase Auth & Firestore emulators (`demo-tas-employee`) |
| `npm run build` | Run `tsc` type-checking and output production bundle to `dist/` |
| `npm run lint` | Run ESLint across `.ts`/`.tsx` (`--max-warnings 0`) |
| `npm run preview` | Serve the `dist/` production build locally |
| `npm test` | Execute Vitest unit test suite (`vitest run`) |
| `npm run test:watch` | Run Vitest in watch mode |

---

## Security & Engineering Controls

- **Authentication (`src/store/authStore.ts`, `src/components/LoginForm.tsx`):** Returns generic authentication and password-reset responses to prevent account enumeration.
- **Input Sanitization (`src/lib/utils.ts`, `src/store/taskStore.ts`):** `sanitizeExternalUrl` restricts `progress_link` values to `http://` and `https://`; `sanitizeHtml` strips `<script>`, `<iframe>`, inline event handlers, and unsafe URLs.
- **Least-Privilege Queries (`src/components/ProjectSelector.tsx`):** Non-admin users query only projects where `members` includes `user.uid`.
- **Firestore Security Rules (`firestore.rules`):** Enforces `isSignedIn()`, `isOwner()`, `isTeamLeader()`, `isAdmin()`, assignee-only progress field updates, and default deny (`allow read, write: if false`).
- **Pull Request Gate:** All PRs targeting `main` must pass `npm test`, `npm run lint`, and `npm run build`.
