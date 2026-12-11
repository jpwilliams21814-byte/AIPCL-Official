# AIPCL+ setup
1. Supabase → SQL Editor → run schema.sql.
2. Create a NEW Discord webhook, put its URL in discord.sql (replace PASTE_NEW_WEBHOOK_URL_HERE), run it.
3. Host index.html (GitHub Pages / Netlify / Vercel).
4. Sign up on the Moderators tab, then run:
   update profiles set role='admin' where email='YOUR_EMAIL';
