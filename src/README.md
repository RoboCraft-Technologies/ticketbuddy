```markdown
# Ticket Buddy Analytics

Vite + React UI for Ticket Buddy Analytics using Tailwind CSS and Supabase Auth (Discord OAuth).

Quick start
1. Install dependencies:
   npm install

2. Create local env file `.env.local` (do NOT commit):
   VITE_SUPABASE_URL=https://your-project-ref.supabase.co
   VITE_SUPABASE_ANON_KEY=your-public-anon-key

3. Run dev server:
   npm run dev

4. Build for production:
   npm run build

Notes
- The app uses Supabase Auth (Discord provider). Configure Discord OAuth redirect URI in your Supabase project's Authentication → Settings → Redirect URLs:
  - e.g. https://your-domain.com/auth/v1/callback or http://localhost:5173/auth/v1/callback for local testing.

- Do NOT commit real keys. Use `.env.local` locally and repository Secrets (VITE_SUPABASE_URL, VITE_SUPABASE_ANON_KEY) for CI.

Supabase example SQL (recommended)
```sql
CREATE EXTENSION IF NOT EXISTS "pgcrypto";

CREATE TABLE tickets (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  title text NOT NULL,
  description text,
  created_at timestamptz DEFAULT now()
);
```

Deployment
- Recommended: Vercel — import the repo and add the two VITE_ env vars in Project Settings.
- GitHub Pages: add the repository secrets VITE_SUPABASE_URL and VITE_SUPABASE_ANON_KEY and use the included GitHub Actions workflow.
```
