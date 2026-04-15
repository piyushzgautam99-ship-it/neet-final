# NEET Practice Pro

A full-stack NEET preparation platform for generating chapter-wise practice tests using PYQs and sample questions.

## Tech stack

- Frontend: React, React Router, Tailwind CSS, Vite
- Backend: Node.js, Express
- Data: JSON question bank

## Folder structure

```text
backend/
  data/
  package.json
  server.js
frontend/
  src/
  package.json
  vite.config.js
package.json
README.md
```

## API

- `GET /questions?subject=&chapter=&difficulty=&type=&limit=`
- `GET /meta`
- `GET /syllabus`

## Legally Safe Content Expansion

- `backend/data/questions.json` contains the active local question bank.
- `backend/data/syllabus.json` contains the official-style chapter catalog used by the UI.
- `backend/data/import-template.json` shows the safe JSON shape for adding your own licensed or original questions.
- Do not copy copyrighted question banks from random websites into the project.
- Safe sources include:
  - your own authored questions
  - licensed datasets you have permission to use
  - past papers or public-domain material only when reuse is legally allowed

## Run locally

Install everything from the project root:

```bash
npm run install:all
```

Run the full website in development mode:

```bash
npm run dev
```

This starts:

- Express API on `http://localhost:5000`
- React frontend on the Vite local URL, usually `http://localhost:5173`

Build the frontend for production:

```bash
npm run build
```

Serve the built website from Express:

```bash
npm start
```

When `frontend/dist` exists, the backend serves the full website and client-side routes directly.

If needed, set `frontend/.env`:

```bash
VITE_API_BASE_URL=http://localhost:5000
```

## Deploy

### Frontend on Vercel

- Import your GitHub repo into Vercel.
- Set `Root Directory` to `frontend`.
- Framework preset: `Vite`.
- Build command: `npm run build`
- Output directory: `dist`
- Add environment variable:
  - `VITE_API_BASE_URL=https://your-render-backend-url.onrender.com`

The file `frontend/vercel.json` is included so React Router routes work after refresh.

Recommended Vercel settings:

- `Root Directory`: `frontend`
- `Install Command`: `npm install`
- `Build Command`: `npm run build`
- `Output Directory`: `dist`
- Environment variable:
  - `VITE_API_BASE_URL=https://your-render-backend-url.onrender.com`

### Backend on Render

- Create a new `Web Service` from the same GitHub repo.
- Set `Root Directory` to `backend`.
- Build command: `npm install`
- Start command: `npm start`
- Render will provide a live backend URL.

You can also use the included `render.yaml` blueprint from the repo root.

## GitHub Upload Checklist

Before importing into Vercel or Render, push only the source project:

- include `frontend/`
- include `backend/`
- include `render.yaml`
- include root `package.json`
- exclude `node_modules/`
- exclude `frontend/dist/`
- exclude zip files

The root `.gitignore` is included to keep deployment uploads clean.
