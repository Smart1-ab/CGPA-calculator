# GradePoint NG – CGPA Calculator

Static site (no build step) with email/password login. Each student's data is saved in Supabase.

## 1. Supabase
1. Create a project at supabase.com.
2. SQL Editor → paste `supabase/schema.sql` → Run.
3. Copy the **Project URL** (Connect dialog) and the **publishable key** `sb_publishable_...` (Settings > API Keys) into `config.js`.
4. Authentication → Providers → Email is on by default. Email confirmation is on by default too:
   new users must click the link in their email. To skip it, turn off "Confirm email".
5. After you know your Vercel URL: Authentication → URL Configuration → set **Site URL** to it.

## 2. GitHub
```bash
cd cgpa-app
git init
git add .
git commit -m "CGPA calculator with login"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/cgpa-app.git
git push -u origin main
```

## 3. Vercel
1. vercel.com → Add New → Project → import the GitHub repo.
2. Framework Preset: **Other**. Leave Build Command and Output Directory empty.
3. Deploy. Every `git push` to `main` redeploys automatically.
