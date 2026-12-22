# CodeLumina AI – Frontend

CodeLumina AI is a research platform for measuring how accurately large language models find security vulnerabilities in Node.js code. This repository contains its web client, built with Next.js as part of a CSE final year thesis project.

A researcher submits a code snippet with a known label (the *ground truth*). An LLM reviews the snippet, and the platform compares the two to build a confusion matrix and calculate accuracy, precision and recall.

## Features

- **Audit engine:** submit Node.js code through a Monaco editor, label it `Vulnerable` or `Safe`, and get a security rating, detected issues with severity, and refactoring tips.
- **Audit history:** search, filter by classification, page through past audits, open the full report, and mark entries as verified.
- **Analytics:** view the confusion matrix distribution and performance metrics as charts.
- **Authentication:** registration with email OTP verification, login, and OTP-based password reset.
- **Account settings:** edit profile details and photo, and change the password.
- **Public pages:** landing page, methodology, documentation and contact form.

### How results are classified

| Ground truth | LLM says vulnerable | LLM says safe |
| --- | --- | --- |
| **Vulnerable** | True Positive (TP) | False Negative (FN) |
| **Safe** | False Positive (FP) | True Negative (TN) |

## Tech stack

| Area | Technology |
| --- | --- |
| Framework | Next.js 16 (App Router), React 19 |
| Language | TypeScript 5 |
| Styling | Tailwind CSS 4, shadcn/ui, Radix UI |
| Server state | TanStack Query 5 |
| HTTP client | Axios |
| Code editor | Monaco Editor |
| Charts | Recharts |
| Icons and notifications | Lucide React, Sonner |

## Getting started

### Prerequisites

- Node.js 20.9 or later
- Yarn
- A running instance of the CodeLumina backend API, which is not part of this repository

### Installation

```bash
git clone https://github.com/Rayhan108/code-lumina-frontend.git
cd code-lumina-frontend
yarn install
```

Create a `.env` file in the project root:

```env
NEXT_PUBLIC_SERVER_URL=http://localhost:5000/api/v1
```

| Variable | Required | Description |
| --- | --- | --- |
| `NEXT_PUBLIC_SERVER_URL` | Yes | Base URL of the backend API. The value above is an example; use your backend's address and path prefix. |

`NEXT_PUBLIC_` variables are included in the browser bundle, so never put secrets in them.

Start the development server:

```bash
yarn dev
```

Then open [http://localhost:3000](http://localhost:3000).

### Scripts

| Command | Description |
| --- | --- |
| `yarn dev` | Start the development server |
| `yarn build` | Create a production build |
| `yarn start` | Serve the production build |
| `yarn lint` | Run ESLint |

## Project structure

```text
src/
├── app/
│   ├── (auth)/login/      # Login, registration, OTP and password reset
│   ├── (home)/            # Landing, methodology, documentation, contact
│   ├── dashboard/         # Overview, audit, history, analytics, settings
│   ├── globals.css        # Global styles and theme
│   └── layout.tsx         # Root layout and providers
├── assets/                # Images
├── components/
│   ├── modules/           # Feature components, grouped by area
│   ├── providers/         # TanStack Query provider
│   └── ui/                # shadcn/ui components
├── lib/                   # Axios instance and utilities
├── services/              # Auth, user and contact API calls
├── types/                 # Shared TypeScript types
└── middleware.ts          # Route protection
```

## Routes

| Route | Access | Purpose |
| --- | --- | --- |
| `/` | Public | Landing page |
| `/methodology` | Public | Research methodology |
| `/documentation` | Public | Usage guide |
| `/contact` | Public | Contact form |
| `/login` | Signed-out users | Login and registration (`?tab=register` opens registration) |
| `/dashboard` | Signed-in users | Overview and recent audits |
| `/dashboard/audit` | Signed-in users | Run a new audit |
| `/dashboard/history` | Signed-in users | Browse past audits |
| `/dashboard/history/[id]` | Signed-in users | Full audit report |
| `/dashboard/analytics` | Signed-in users | Metrics and charts |
| `/dashboard/settings` | Signed-in users | Profile and password |

## Backend integration

All requests go through the Axios instance in [`src/lib/axios.ts`](src/lib/axios.ts), which sends cookies with every call and redirects to `/login` on a `401` response.

[`src/middleware.ts`](src/middleware.ts) checks for an `accessToken` cookie before serving dashboard routes. It only checks that the cookie exists, so the backend must validate the token on every request.

For authentication to work, the backend must:

- set an `accessToken` cookie that the frontend's domain can also read
- allow credentialed CORS requests from the frontend's origin

## Deployment

Set `NEXT_PUBLIC_SERVER_URL` before building, because its value is fixed at build time. Then run:

```bash
yarn build
yarn start
```

### Known issue

`yarn build` currently fails while prerendering `/login`, because the page calls `useSearchParams()` outside a `<Suspense>` boundary. The development server is not affected. See the [Next.js guide](https://nextjs.org/docs/messages/missing-suspense-with-csr-bailout) for the fix.
