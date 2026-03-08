# Deploy to the cloud (preview)

Deploy this Next.js app to **Vercel** for a live preview URL. No local server needed.

---

## Option A: Deploy with Vercel (recommended)

### 1a. Deploy from your machine (no GitHub required)

If you have Node and the Vercel CLI installed:

```bash
cd /Users/devanandsharma/Documents/cursor/resume
npm install
npx vercel
```

Follow the prompts (log in if needed, accept defaults). You’ll get a URL like `https://resume-xxx.vercel.app`. Then add environment variables in the [Vercel dashboard](https://vercel.com/dashboard) (see step 3 below) and redeploy.

### 1b. Deploy via GitHub (best for updates)

Push the project to GitHub:

If you haven’t already:

```bash
cd /Users/devanandsharma/Documents/cursor/resume
git init
git add .
git commit -m "Career Copilot app"
git branch -M main
# Create a new repo on GitHub, then:
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git push -u origin main
```

### 2. Import the project on Vercel (if you used 1b)

1. Go to **[vercel.com](https://vercel.com)** and sign in (GitHub is easiest).
2. Click **Add New…** → **Project**.
3. **Import** the GitHub repo for this app (e.g. `resume` or `career-copilot`).
4. Leave **Framework Preset** as **Next.js** and **Root Directory** as `.`.
5. Click **Deploy**.  
   Vercel will build and give you a URL like `https://your-project-xxx.vercel.app`.

### 3. Set environment variables

After the first deploy:

1. Open your project on Vercel → **Settings** → **Environment Variables**.
2. Add:

   | Name             | Value                    | Notes                          |
   |------------------|--------------------------|--------------------------------|
   | `NEXTAUTH_URL`   | `https://YOUR_VERCEL_URL`| Your Vercel app URL (no slash)  |
   | `NEXTAUTH_SECRET`| (random 32+ chars)       | e.g. `openssl rand -base64 32` |

3. Optional (for AI features):

   | Name             | Value        |
   |------------------|-------------|
   | `OPENAI_API_KEY` | Your key    |

4. **Redeploy**: **Deployments** → ⋮ on latest → **Redeploy**.

### 4. Use the preview URL

- Open the URL Vercel shows (e.g. `https://career-copilot-xxx.vercel.app`).
- Sign in with **Demo** (any email) and use the app.  
- Data is in-memory and will reset on new deployments; add a database later for persistence.

---

## Option B: Deploy with Netlify

1. Push the repo to GitHub (same as above).
2. Go to **[netlify.com](https://netlify.com)** → **Add new site** → **Import an existing project** → choose GitHub and the repo.
3. Build settings:
   - **Build command:** `npm run build`
   - **Publish directory:** `.next` (Netlify may suggest this; for Next.js they often use a Next.js runtime).
4. For **Next.js on Netlify**, use **Netlify’s Next.js runtime** so **Publish directory** is set automatically. If asked, enable **Next.js** in the build settings.
5. Add `NEXTAUTH_URL` (your Netlify URL), `NEXTAUTH_SECRET`, and optional `OPENAI_API_KEY` in **Site settings** → **Environment variables**.
6. Deploy and open the site URL.

---

## Notes

- **In-memory data**: Jobs, resumes, and preferences are stored in memory and **reset when the server restarts** (e.g. new deploy or serverless cold start). For a real preview with persistence, you’d add a database (e.g. Vercel Postgres, Supabase).
- **NextAuth**: In production, `NEXTAUTH_URL` must be the exact URL of your deployed app (e.g. `https://your-app.vercel.app`).
- **LinkedIn OAuth**: To use “Sign in with LinkedIn” in production, add your app’s production redirect URL in the LinkedIn Developer Console.
