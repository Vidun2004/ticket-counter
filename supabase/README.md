# Supabase setup

1. Create a Supabase project and copy credentials into `.env` (see `.env.example`).
2. In the Supabase SQL editor, run `supabase/schema.sql`.
3. Create a **private** Storage bucket named `slips` (Storage > New bucket > name: `slips`, Public bucket: OFF).
4. Create the first admin user:
   - Supabase Dashboard > Authentication > Users > Add user (email + password).
   - Copy the user's UUID, then run in SQL editor:
     ```sql
     insert into public.admins (user_id) values ('<auth-user-uuid>');
     ```

Notes:
- The `slips` bucket is private. The app uploads via the service role key and serves to admins via short-lived signed URLs.
- Public (anon) users have no direct table access; all public reads/writes go through server code using the service role key.
