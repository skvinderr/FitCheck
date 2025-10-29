<div align="center">
  <h1>FitMirror</h1>
  <p>Create your personal AI model and try on outfits in seconds.</p>
</div>

## About

FitMirror is a Vite + React app that lets you:

- Upload a photo and generate your personal, photorealistic “model”
- Virtually try on garments (upload your own or pick from the default wardrobe)
- Cycle through pose variations for better angles
- Stack and remove items to refine your look
- Enjoy smooth animations and a clean, mobile-friendly UI

Powered by Google’s Gemini image generation APIs.

## Tech stack

- Vite, React 19, TypeScript 5
- Framer Motion (animations)
- Tailwind CSS (CDN)
- @google/genai (Gemini API)

## Getting started

Prerequisites: Node.js 18+ (recommend 20+)

1) Install dependencies

```powershell
npm install
```

2) Add your Gemini API key

- Option A (recommended): Create `.env.local` in the project root:

```
GEMINI_API_KEY=your_api_key_here
```

- Option B (one-off in PowerShell):

```powershell
$env:GEMINI_API_KEY="your_api_key_here"; npm run dev
```

3) Run the app

```powershell
npm run dev
```

Open http://localhost:3000

4) Optional: Production build and preview

```powershell
npm run build
npm run preview
```

Preview runs at http://localhost:4173

## Environment variables

- `GEMINI_API_KEY` (required): Your Google AI Studio (Gemini) API key

## Scripts

- `npm run dev` — start the Vite dev server
- `npm run build` — production build to `dist/`
- `npm run preview` — serve the production build locally

## Deploy to Vercel

Already pushed to GitHub? Deploy in minutes:

1) Import the repo
	- https://vercel.com/new → select your GitHub repo
	- Framework: Vite (auto)
	- Build command: `npm run build` (auto)
	- Output directory: `dist` (auto)
	- Node: 20+

2) Set environment variables
	- Project Settings → Environment Variables
	- Add `GEMINI_API_KEY` for Production, Preview, and Development
	- Redeploy so the key is available

3) SPA routing
	- The included `vercel.json` rewrites all routes to `/index.html` so client-side routing works

4) Deploy
	- Click Deploy (or push to `main`) and open your Vercel URL

## Security note

This app currently calls Gemini directly from the browser, which exposes the API key in the client bundle. For public production use, move AI calls to Vercel Serverless Functions so the key stays server-side. If you want, I can scaffold those endpoints and switch the client to use them.
