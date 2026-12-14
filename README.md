# KRAG — Frontend

The web app for **KRAG**, a multi-tenant RAG platform: companies upload their
internal PDFs and employees ask questions in plain language, getting answers
with sources — each company's data fully isolated from every other's.

Backend: [KRAG---BACKEND](https://github.com/karthikeya-kompella/KRAG---BACKEND)

---

## Features

- **Company sign-up** — registers a company (tenant) and its first admin in one step
- **Dashboard** — document and user counts, recent documents
- **Documents** — upload PDFs and watch their status (pending → processing → ready)
- **Users** — invite employees or admins, deactivate accounts (admin)
- **Chat** — ask questions, see the sources each answer came from, and a badge
  when the answer was served from cache
- **Settings** — account details, role, tenant and sign-out
- Animated landing page

## Tech Stack

| | |
|---|---|
| Framework | React 19 + Vite |
| Routing | React Router 7 |
| Styling | Tailwind CSS |
| API | `fetch` wrapper with JWT handling (`src/lib/api.js`) |
| Linting | oxlint |

## Pages

| Route | Access | Description |
| --- | --- | --- |
| `/` | public | Landing page with hero and features |
| `/register` | public | Register a company plus its first admin |
| `/login` | public | Sign in |
| `/dashboard` | signed in | Document/user counts and recent documents |
| `/documents` | signed in | Document list and PDF upload |
| `/users` | signed in | User table, invite and deactivate |
| `/chat` | signed in | RAG chat with sources and cache badge |
| `/settings` | signed in | Account details and sign out |

## Getting Started

Requires Node.js 20+ and the KRAG backend running at `http://127.0.0.1:8000`
with CORS allowing `http://localhost:3000`.

```bash
git clone https://github.com/karthikeya-kompella/KRAG---OCEAN-OF-KNOWLEDGE-.git
cd KRAG---OCEAN-OF-KNOWLEDGE-
npm install
npm start        # dev server on http://localhost:3000
```

| Command | Does |
|---|---|
| `npm start` / `npm run dev` | Dev server |
| `npm run build` | Production build to `dist/` |
| `npm run preview` | Serve the production build |
| `npm run lint` | Lint with oxlint |

To point at another backend, copy `.env.example` to `.env.local` and set
`VITE_API_BASE_URL`.

## Auth

The JWT is stored in `localStorage` under `krag_token` and sent as
`Authorization: Bearer <token>` on every protected request. A `401` clears the
token and redirects to `/login`. Protected routes redirect signed-out users to
`/login`; visiting `/login` or `/register` while signed in goes to `/dashboard`.
The UI reads the user's email, role and tenant from the token's claims; the
backend still checks permissions on every request.

## Project Structure

```
src/
├── pages/        Landing, Login, Register, Dashboard, Documents, Users, Chat, Settings
├── components/   layout, form fields, badges, landing-page animations
├── context/      AuthContext (token + decoded claims)
├── lib/          api.js (requests), jwt.js (decode), format.js
└── App.jsx       routes
```

## Author

**Karthikeya Kompella** — [GitHub](https://github.com/karthikeya-kompella) ·
[LinkedIn](https://www.linkedin.com/in/karthikeyakompella/)
