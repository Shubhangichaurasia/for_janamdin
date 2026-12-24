# Birthday Guestbook

## Included
- `index.html`: responsive birthday message website
- `schema.sql`: Supabase table and insert-only security policy

## Connect Supabase
1. Create a project at https://supabase.com/.
2. Open SQL Editor, paste `schema.sql`, and run it.
3. In project API settings, copy the Project URL and anon/publishable key.
4. Replace `YOUR_SUPABASE_PROJECT_URL` and `YOUR_SUPABASE_ANON_KEY` in `index.html`.
5. Never put a `service_role` or secret key in frontend code.

## Test
Open `index.html` in a browser after configuring Supabase. Submit a test message, then view it in Supabase Table Editor under `birthday_messages`.

## Manual Vercel deployment
1. Install Node.js from https://nodejs.org/.
2. Open Command Prompt/PowerShell and run `npm install -g vercel`.
3. Extract this ZIP and open a terminal in the `birthday_guestbook` folder.
4. Run `vercel` and follow the prompts.
5. Publish the production deployment with `vercel --prod`.

This is a static HTML site and needs no build command. You can also upload the files to a GitHub repository and import that repository into Vercel.

## Privacy notes
Anonymous mode saves no nickname and the page does not request email or phone. It cannot guarantee technical anonymity because hosting/network providers may process connection metadata. Visitors can submit messages but cannot read the inbox. Read submissions privately in Supabase. CAPTCHA and rate limiting are not included in this starter.
