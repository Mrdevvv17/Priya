# Surprise Love Site

A romantic Next.js + Tailwind project with floating pink hearts and background music.

## Run locally
```bash
pnpm install
pnpm dev
```
Visit http://localhost:3000.

## Deploy
- **Vercel (recommended):** Just push this repo to GitHub and import it on Vercel.  
- **GitHub Pages:** Next.js static export needed (`next export`). Update `next.config.js` with `output: 'export'` and set `assetPrefix` if using a subpath.

## Customize
- Change texts in `app/page.tsx` (`STEPS` array).
- Replace `public/love-song.mp3` with your own audio track.
