[README.md](https://github.com/user-attachments/files/36752574/README.md)
# Nuanu Events Calendar

Nuanu Events Calendar is a dark, responsive public event calendar inspired by the supplied calendar reference. Built with React + Vite and optional Supabase for shared event storage and admin authentication.

## Features
- Month and list views, month navigation, category filters.
- Event detail panel with venue, time, attendance, fireworks, loading and notes.
- Admin sign-in and event create/edit/delete UI.
- Public read access; write access controlled by Supabase Row Level Security.
- December 2026 and January 2027 events preloaded in `src/data.js`.

## Run locally

```bash
npm install
npm run dev
```

Without Supabase configuration, the site runs in preview mode using the bundled schedule. Changes are local to the browser and are not shared/persisted. For a real public team calendar with admin editing, configure Supabase below.

## Supabase setup (recommended for production)

1. Create a project at https://supabase.com.
2. In Project Settings → API, copy the Project URL and anon/public key.
3. Copy `.env.example` to `.env.local` and fill in:

```env
VITE_SUPABASE_URL=https://YOUR_PROJECT.supabase.co
VITE_SUPABASE_ANON_KEY=YOUR_SUPABASE_ANON_KEY
```

4. Open Supabase SQL Editor and run the contents of `supabase.sql`.
5. In Authentication → Providers, enable Email. Create an admin user (or invite the admin email).
6. Copy that user's UUID from Authentication → Users. Uncomment the final insert in `supabase.sql`, replace the UUID, and run it. Only users added to `public.admins` can write events.
7. Import the initial schedule: easiest is to run the site once with the Supabase connection configured, then use the admin UI to add events; alternatively insert the event rows into `public.events` using the field names in `supabase.sql` and values in `src/data.js`.
8. For a clean first deployment, seed the table with the 24 records in `src/data.js` converted to snake_case database fields. Once rows exist, the app loads shared Supabase data instead of the local fallback.

**Security note:** Never put a Supabase `service_role` key in this frontend. Use only the anon/public key. Row Level Security is what protects admin writes.

## Deploy to GitHub + Vercel

1. Create a GitHub repository and push this project.
2. In https://vercel.com, choose Add New → Project and import the repository.
3. Framework preset: Vite. Build command: `npm run build`. Output directory: `dist`.
4. Add `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` under Project Settings → Environment Variables.
5. Deploy. Add your custom domain in Vercel → Project → Settings → Domains when ready.

## Notes / assumptions
- The source schedule did not specify categories, so initial categories are provisional: internal, promoter, concert, commercial. Admins can change them in the editor.
- Events with date ranges appear on each day in that range. Overnight event times are displayed as supplied.
- A few source entries have missing times or confirmation status; these are retained as TBC/notes rather than guessed.
