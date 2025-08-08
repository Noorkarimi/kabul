# Manzel — Kabul Rentals (Vite + React + Tailwind)

This is a static MVP for Manzel (rentals-only, Kabul), built with Vite + React + Tailwind.
Data is stored in `localStorage`. Ready to deploy to Vercel/Netlify.

## Run locally
```bash
npm i
npm run dev
```

## Build
```bash
npm run build
npm run preview
```

## Deploy (Vercel)
1. Push this folder to a GitHub repo.
2. In Vercel, import the repo. Framework preset: **Vite**.
3. Build command: `npm run build`  •  Output: `dist/`
4. Deploy.

## Deploy (Netlify)
- Build command: `npm run build`
- Publish directory: `dist`
- Add site, drag-and-drop the `dist` folder if you prefer.

---
Future: swap localStorage for Supabase/Firestore, real map, phone auth.
