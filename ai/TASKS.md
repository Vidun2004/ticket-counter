# Build Tasks

Work one phase at a time. Stop after each phase and summarize.

## Phase 1: Setup
- [x] Create Next.js app (TS, Tailwind, App Router) and init shadcn/ui
- [x] Install: `@supabase/supabase-js @supabase/ssr zod qrcode.react html5-qrcode`
- [x] Add env vars and Supabase clients (`lib/supabase/server.ts`, `admin.ts`, `client.ts`)
- [ ] Run SQL from `DATABASE.md`; create private `slips` bucket (manual: run `supabase/schema.sql` in Supabase SQL editor, create private `slips` bucket)
- [ ] Create first admin user (manual: create Auth user, insert into `public.admins`)

## Phase 2: Public registration
- [ ] `lib/ticket-code.ts` and zod validators
- [ ] `/register` form + `createTicket` action (slip optional)
- [ ] `/ticket/[code]` page with QR and status
- [ ] `uploadSlip` action and upload form on ticket page
- [ ] `/find-ticket`

## Phase 3: Admin auth and tickets
- [ ] `/admin/login`, middleware protection, admin check helper
- [ ] `/admin/tickets` table: search, filters, pagination
- [ ] View slip (signed URL), confirm/reject, edit, delete

## Phase 4: Scanner and check-in
- [ ] `/admin/scan` camera scanner + manual code input
- [ ] Result cards for all four outcomes
- [ ] "Confirm payment & check in" for unpaid tickets
- [ ] Verify double-scan returns `already_used`

## Phase 5: Dashboard and polish
- [ ] `/admin` counts
- [ ] CSV export
- [ ] Rate limiting, error states, loading states, mobile polish
- [ ] Deploy to Vercel and test the scanner on a real phone
