# SciVerse Learning Lab — Free Deployment Package

This folder is ready to deploy for free on **Vercel** or **Cloudflare Pages** so your Gemini API key stays hidden on the server and every student can ask unlimited questions without entering a key.

## Files Included
- `index.html` — Complete SciVerse web app (Physics, Chemistry, Biology, 30+ unlimited topics, simulators, quizzes, and AI Tutor calling `/api/ask`).
- `api/ask.js` — Serverless backend for **Vercel** (includes per-IP rate limiting).
- `functions/api/ask.js` — Serverless backend for **Cloudflare Pages**.

---

## Option A: Deploy to Vercel (Free)
1. Unzip this folder and upload it to a **GitHub** repository (or use Vercel CLI: `npx vercel`).
2. In **Vercel Dashboard** → **Add New Project** → import your repo (leave Build Command empty, Output Directory `.`).
3. Go to **Project Settings → Environment Variables** and add:
   - **Name:** `GEMINI_API_KEY`
   - **Value:** your Gemini API key from Google AI Studio
4. Click **Deploy** (or **Redeploy**). Your public link is ready to share with students!

## Option B: Deploy to Cloudflare Pages (Free, Unlimited Bandwidth)
1. Upload this folder to **GitHub** (or upload directly in **Cloudflare Dashboard → Workers & Pages → Create → Pages**).
2. Set **Build output directory** to `.` (leave Build command blank).
3. Go to **Settings → Variables and Secrets** and add:
   - **Name:** `GEMINI_API_KEY`
   - **Value:** your Gemini API key from Google AI Studio
4. Redeploy and share your `*.pages.dev` link!
