# Career Copilot

Job intake, resume tailoring, and interview prep with clear **AI estimate** disclosure for any inferred data (salary, benefits, culture, etc.).

## Setup

1. **Install dependencies**
   ```bash
   npm install
   ```

2. **Environment**
   - Copy `.env.local.example` to `.env.local`.
   - Set `NEXTAUTH_SECRET` (e.g. `openssl rand -base64 32`) and `NEXTAUTH_URL=http://localhost:3000`.
   - Optional: set `OPENAI_API_KEY` for LLM extraction and tailoring.
   - Optional: set `LINKEDIN_CLIENT_ID` and `LINKEDIN_CLIENT_SECRET` for LinkedIn sign-in.

3. **Run**
   ```bash
   npm run dev
   ```
   Open [http://localhost:3000](http://localhost:3000). Use **Demo (no password)** with any email if LinkedIn is not configured.

### Cloud preview (no local server)

To run a preview in the cloud instead of locally, see **[DEPLOY.md](./DEPLOY.md)**. Deploy to **Vercel** (or Netlify), set `NEXTAUTH_URL` and `NEXTAUTH_SECRET` in the dashboard, and use the provided URL.

## App flow (walk-through)

1. **Sign in** → Demo or LinkedIn
2. **Dashboard** → Overview and quick links
3. **Preferences** → Set location, remote, salary, benefits; **Apply changes** to save
4. **Jobs** → Paste job description → Add job → **Edit** any field → Save
5. **Resumes** → Paste resume text → Add resume → **Edit** headline, summary, experience → Save
6. **Tailor Resume** → Select job + resume → Generate → **Edit** tailored result → Copy/export to apply

## What’s in this repo (piece-by-piece)

- **Data model** (`src/types/data.ts`): `DataSource`, `SourcedValue`, job/resume/preferences/tailored types; salary, benefits, culture, reviews with `source` and `disclaimer` for AI estimates.
- **Store** (`src/lib/store.ts`): In-memory persistence; replace with DB (e.g. Prisma + PostgreSQL) for production.
- **Auth** (`src/app/api/auth/[...nextauth]/route.ts`): NextAuth with LinkedIn OAuth + Credentials “demo” provider when LinkedIn is not configured.
- **Job intake** (`src/app/api/jobs/route.ts`, `src/lib/llm.ts`): POST paste → LLM extraction → `toJobProfile()` with source labels → optional `fillMissingJobFieldsWithAI()` for salary/benefits/culture (all AI-filled fields get `ai_estimate` + disclaimer).
- **Resume** (`src/app/api/resumes/route.ts`): POST paste → simple parser (upgrade to LLM later).
- **Tailor** (`src/app/api/tailor/route.ts`): POST jobId + resumeId → LLM tailors resume → returns tailored resume + changeLog for diff view.
- **UI** (`src/app/page.tsx`, `DataSourceBadge`, `AIDisclaimerBlock`): Sign-in, paste job/resume, list jobs with **From listing** / **AI estimate** badges and disclaimer blocks, tailor flow and tailored result with diff.

## Possible next steps

- Add **preferences** (location, remote, salary, benefits weights) and **fit score** per job.
- Integrate **job APIs** (e.g. JSearch, Adzuna) and normalize into `JobProfile` with same source/disclaimer pattern.
- Replace in-memory store with **Prisma + PostgreSQL**.
- **Personas & committee**: infer department/hiring manager/peers from JD + company, build committee and interview question generator.
