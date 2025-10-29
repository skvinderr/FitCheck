<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

# Run and deploy your AI Studio app

This contains everything you need to run your app locally.

View your app in AI Studio: https://ai.studio/apps/bundled/fitcheck

## Run Locally

Prerequisites: Node.js 18+ (recommended 20+)

1) Install dependencies

```powershell
npm install
```

2) Provide your Gemini API key

- Option A (recommended): Create a file named `.env.local` in the project root:

```
GEMINI_API_KEY=your_api_key_here
```

- Option B (one-off in PowerShell):

```powershell
$env:GEMINI_API_KEY="your_api_key_here"; npm run dev
```

3) Start the dev server

```powershell
npm run dev
```

The app will be available at http://localhost:3000

4) Optional: Production build and preview

```powershell
npm run build
npm run preview
```

Preview runs at http://localhost:4173
