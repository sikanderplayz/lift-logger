# Lift Logger

Personal hypertrophy training log. Cycle-based workout rotation, RIR + rest tracking, lift timelines, deload-aware progression. Local-only storage, offline-capable PWA.

## Stack
React + Vite + Tailwind, vite-plugin-pwa for offline/install support, lucide-react for icons. No backend, no analytics, no tracking. All data lives in `localStorage` on your device.

## Develop locally
```bash
npm install
npm run dev
```

## Build for production
```bash
npm run build
```
Outputs static files to `dist/`.

## Deploy
Push to GitHub, connect to Vercel. Vercel auto-detects Vite and builds on every push.
