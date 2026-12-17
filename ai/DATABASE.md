# Database (Supabase / Postgres)

## Schema
```sql
create extension if not exists "pgcrypto";

create type payment_status as enum ('unpaid', 'slip_uploaded', 'confirmed', 'rejected');

create table public.tickets (
  id uuid primary key default gen_random_uuid(),
  ticket_code text not null unique,
  name text not null,
  phone text not null,
  email text,
  payment_status payment_status not null default 'unpaid',
  slip_path text,
  slip_uploaded_at timestamptz,
  payment_note text,
  checked_in boolean not null default false,
  checked_in_at timestamptz,
  checked_in_by uuid references auth.users(id),
  created_at timestamptz not null default now()
);

create index tickets_status_idx on public.tickets (payment_status);
create index tickets_phone_idx on public.tickets (phone);

create table public.admins (
  user_id uuid primary key references auth.users(id) on delete cascade,
  created_at timestamptz not null default now()
);
```

## Admin helper + RLS
```sql
create or replace function public.is_admin()
returns boolean
language sql stable security definer set search_path = public
as $$
  select exists (select 1 from public.admins where user_id = auth.uid());
$$;

alter table public.tickets enable row level security;
alter table public.admins enable row level security;

-- Admins can do everything on tickets
create policy "admins all tickets" on public.tickets
  for all using (public.is_admin()) with check (public.is_admin());

-- Admins can read admins table (needed for checks)
create policy "admins read admins" on public.admins
  for select using (public.is_admin());

-- No policy for anon: public access goes through server code with the service role key.
```

## Atomic check-in function
Prevents two scanners checking in the same ticket.
```sql
create or replace function public.check_in_ticket(p_code text)
returns table (result text, name text, checked_in_at timestamptz)
language plpgsql security definer set search_path = public
as $$
declare
  t public.tickets;
begin
  if not public.is_admin() then
    raise exception 'not authorized';
  end if;

  update public.tickets
     set checked_in = true,
         checked_in_at = now(),
         checked_in_by = auth.uid()
   where ticket_code = p_code
     and checked_in = false
     and payment_status = 'confirmed'
  returning * into t;

  if found then
    return query select 'checked_in'::text, t.name, t.checked_in_at;
    return;
  end if;

  select * into t from public.tickets where ticket_code = p_code;

  if not found then
    return query select 'invalid'::text, null::text, null::timestamptz;
  elsif t.checked_in then
    return query select 'already_used'::text, t.name, t.checked_in_at;
  else
    return query select 'not_paid'::text, t.name, null::timestamptz;
  end if;
end;
$$;
```
Call it from an admin server action with the logged-in admin's Supabase client (not the service role), so `auth.uid()` is set.

## Storage
- Bucket: `slips`, **private**
- Path: `slips/{ticket_id}/{timestamp}-{filename}`
- Allowed: jpg, png, webp, pdf. Max 5 MB (enforce in server code)
- Uploads happen server-side with the service role key
- Admin views via signed URL (60 seconds)

## Ticket code
- 8 chars from `ABCDEFGHJKLMNPQRSTUVWXYZ23456789` (no 0/O/1/I)
- Format `EVT-XXXXXXXX`
- Generate with `crypto.randomInt` on the server; retry on unique collision

## First admin
Create a user in Supabase Auth, then:
```sql
insert into public.admins (user_id) values ('<auth-user-uuid>');
```
