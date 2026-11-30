MedVault Cloud v0.2 (rebuild)
1) Upload index.html to the GitHub repo root.
2) Deploy via Netlify (drag/drop or connect GitHub).
3) Supabase Project URL is built into the app.
4) Paste Supabase Publishable key (sb_publishable_...) into app setup.
5) Supabase Auth: enable Email provider; optionally email confirmation.
6) Auth > URL Configuration: add the deployed Netlify URL to Site URL and Redirect URLs.
Database: app expects the existing public.notes table and RLS policies from prior setup.
Important: no attachments cloud upload or AI categorization in this version yet. Do not store identifiable patient information.
