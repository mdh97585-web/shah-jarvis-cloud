# SHAH JARVIS CLOUD — Android-first PWA starter

This is a mobile-first installable web app starter for the SHAH JARVIS multi-agent workspace.

## Included
- Dashboard and 8 agent cards
- Assistant chat UI (demo mode until an AI backend is deployed)
- Local task creation/completion/deletion
- Business Hub starter pages for Taj Fruits Hub and MRS Fresh Fruits
- Settings for Supabase and Cloudflare Worker endpoint
- PWA manifest and service worker
- Cloudflare Worker starter for an OpenAI-compatible API
- Supabase SQL schema with owner-based row-level security

## Run locally
Use any static web server and open `index.html`. PWA installation requires HTTPS or localhost.
For a simple local test, run `python -m http.server 8000` in this folder and open `http://localhost:8000`.

## Deploy as an app
1. Upload this folder to a static hosting provider that supports HTTPS.
2. Open the HTTPS URL in Chrome on Android.
3. Chrome menu → Install app / Add to Home screen.

## Supabase setup
1. Open your existing `shah-jarvis-cloud` project.
2. In SQL Editor, run `supabase-schema.sql` statements. If the editor accepts only one statement, run each statement separately.
3. In the app Settings, enter the project URL and publishable/anon key.
4. Important: the current UI initializes the Supabase client but does not yet implement authentication screens or sync tasks to Supabase. Those are the next development step. Never use a service-role key in the browser.

## AI backend setup
1. Deploy `cloudflare-worker.js` as a Cloudflare Worker.
2. Configure Worker variables `AI_API_URL` (OpenAI-compatible chat completions endpoint) and optionally `AI_MODEL`.
3. Add secret `AI_API_KEY` using Cloudflare's secret manager.
4. Paste the deployed Worker URL into app Settings.
5. Test in AI Assistant.

The Worker starter currently handles text chat only. It does not yet have external tools, WhatsApp/Zomato/Swiggy integrations, autonomous background jobs, or agent-specific workflows. Those need separate secure integrations and user authorization.

## Security and production checklist
- Restrict CORS to your deployed app domain before production.
- Add Supabase Auth (email/OTP) and verify user sessions in the Worker.
- Validate Supabase JWTs in the Worker before processing private requests.
- Add rate limits, usage limits, logging and error monitoring.
- Keep all provider secrets in server-side secret storage.
- Add explicit confirmation for sending messages, changing menus, spending ad budget or other external actions.
