# Supabase setup

Mediwind remains local-first. Supabase is optional; without configuration or sign-in, the app continues using the browser's `mediwind_v1` localStorage record. Cloud sync stores the app state for the signed-in user and never uploads the locally stored Gemini API key. The app asks you to choose explicitly when local and cloud data both exist.

## Finish configuring the Supabase project

The project URL and public publishable key are already filled in `supabase-config.js`. No further client-key editing is needed. The URL and publishable/legacy anon key are intended for browser use; never add a `service_role` key, database password, or other secret to the client config.

1. In the Supabase dashboard for this project, open **SQL Editor**, paste and run [`supabase/schema.sql`](supabase/schema.sql). It creates the per-user state table and enables row-level policies tied to `auth.uid()`.
2. In **Authentication → Providers**, enable Email sign-in. Configure email confirmation as desired.
3. Under **Authentication → URL Configuration**, set the Site URL to your deployed GitHub Pages URL and add that URL to the allowed redirect URLs.
4. Deploy or refresh GitHub Pages with `index.html` and `supabase-config.js` at the same site path. Open **Settings → Supabase Account & Sync**, create an account or sign in, and choose whether to upload this device's data or use an existing cloud copy when prompted. Choosing local-only leaves sync paused.

## Data and deployment notes

- Each authenticated account can access only its own `user_app_state` row; the SQL grants no table access to unauthenticated users and constrains row operations with `auth.uid()`.
- Sync is for this app's full saved state, including profile details, care logs, growth and vaccine records, community data, and chat history. Treat the Supabase project and account as sensitive; use a strong password and secure access to the device.
- The Gemini API key is excluded from cloud payloads and blocked by a database check constraint. It remains in this browser's localStorage and is included in local JSON backups, as before.
- A CDN connection is needed for Supabase features. If the SDK cannot load, local-only app behavior remains available.
- This setup is not a claim of regulatory or clinical compliance. The project configuration is prefilled, but live authentication and cloud access still need verification after the dashboard steps above are complete.
