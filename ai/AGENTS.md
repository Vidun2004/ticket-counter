# Agent Rules

## Project
Simple event ticketing web app. Public users register and get a ticket ID + QR. Admins verify payment slips and scan QR codes at the door to check tickets in (one-time use).

## Stack
- Next.js (App Router, TypeScript)
- Tailwind CSS + shadcn/ui
- Supabase: Postgres, Auth (admins only), Storage (private bucket `slips`)
- QR generation: `qrcode` (or `qrcode.react`)
- QR scanning: `html5-qrcode` or `@yudiel/react-qr-scanner`
- Validation: `zod`
- Deploy: Vercel

## Conventions
- TypeScript strict. No `any`.
- Use Server Actions or Route Handlers for all writes. Never write to the DB directly from client components.
- Public (anonymous) users have NO direct Supabase table access. All public reads/writes go through server code using the service role key (`SUPABASE_SERVICE_ROLE_KEY`, server-only, never exposed to the client).
- Admin pages are protected by middleware + a server-side admin check on every action.
- Validate every input with zod on the server.
- Keep UI simple, mobile-first (the door scanner is used on a phone).
- Keep files small; put shared logic in `lib/`.

## Folder layout
```
app/
  (public)/
    page.tsx
    register/page.tsx
    ticket/[code]/page.tsx
    find-ticket/page.tsx
  admin/
    login/page.tsx
    page.tsx              (dashboard)
    tickets/page.tsx
    scan/page.tsx
  actions/                (server actions)
components/
lib/
  supabase/ (server.ts, admin.ts, client.ts)
  ticket-code.ts
  validators.ts
middleware.ts
```

## Env vars
```
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=      # server only
NEXT_PUBLIC_SITE_URL=
```

## Do / Don't
- DO make check-in atomic (see `DATABASE.md`).
- DO use signed URLs for slip viewing.
- DON'T put personal data in the QR. QR contains only the ticket code (or `SITE_URL/ticket/CODE`).
- DON'T expose the service role key.
- DON'T add features outside `PROJECT.md` scope without asking.
