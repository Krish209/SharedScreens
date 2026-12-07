# SharedScreens

Next.js 15 + Tailwind 4 + TypeScript. Two people, two passwords, two ratings per title. Movie data comes from TMDB.

## Run locally (do this once before deploying)
```
npm install
cp .env.example .env.local   # fill in the values
npm run build                # should finish without errors
npm run dev
```
Without database variables the app keeps data in memory only and shows an amber warning banner.

## Deploy on Vercel
1. Push this folder to a **private** GitHub repo (`.env` files are already git-ignored).
2. Vercel dashboard: **Add New → Project**, import the repo, keep the defaults (Next.js is detected), press **Deploy**.
3. Project → **Storage** tab → **Create Database** → **Upstash for Redis** (Marketplace) → pick the region closest to you and the Free plan → **Connect to project** (all environments).
4. Project → **Settings → Environment Variables**. Check that the database added `KV_REST_API_URL` and `KV_REST_API_TOKEN` (or `UPSTASH_REDIS_REST_URL` and `UPSTASH_REDIS_REST_TOKEN`). Then add:
   - `TMDB_API_KEY`
   - `NAME_A`, `NAME_B` (the names shown on the site)
   - `PASSWORD_A`, `PASSWORD_B` (one for each of you)
   - `AUTH_SECRET` (a long random string, for example from `openssl rand -hex 32`)
5. **Deployments → ⋯ on the latest one → Redeploy** (variables only apply to new deployments).
6. Open the site, sign in, and press **Import our starter list** on the Home tab.

## How your data is saved
Everything you add, rate or edit is written to the Upstash Redis database (one record named `library`). It does not live in the code, so redeploying or pushing new code never erases it. Changing code: `git push` and Vercel redeploys by itself. Changing a password or name: edit the variable in Vercel and redeploy.

## If Vercel says "No Output Directory named public"
The project's Framework Preset is set to "Other". `vercel.json` in this repo forces Next.js. You can also fix it in Settings → Build & Development Settings: set Framework Preset to **Next.js** and turn off any Output Directory override.
