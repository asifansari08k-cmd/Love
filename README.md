# Locked In Love — For Zubi ♡

Ready-to-deploy static package for **Vercel** (zero build step needed).

## Files Included
- `index.html` — Main interactive site (with WhatsApp/Open Graph preview tags & favicon)
- `vercel.json` — Clean URLs, SPA fallback routing, and fast CDN caching for media
- `assets/` — All upright photos, videos, rose backgrounds, and floral overlays

## How to Host on Vercel

### Option 1: GitHub + Vercel (Recommended)
1. Unzip this folder and upload all files (`index.html`, `vercel.json`, `assets/`) to a new GitHub repository.
2. Go to [vercel.com/new](https://vercel.com/new) and import that repository.
3. Leave **Framework Preset** as `Other` and click **Deploy**.

### Option 2: Vercel CLI
```bash
npm i -g vercel
cd locked-in-love-vercel
vercel --prod
```

- **PIN:** `111111` (change `CORRECT_PIN` inside `index.html` anytime if you want a new passcode).
