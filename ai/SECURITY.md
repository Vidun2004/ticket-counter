# Security Requirements

- Service role key only on the server, never in client bundles or `NEXT_PUBLIC_*` vars.
- RLS enabled on all tables; anon has no table access.
- Slip bucket is private; admins use short-lived signed URLs.
- Validate all inputs with zod; validate file MIME type and size server-side.
- Ticket codes are random and unguessable; QR holds no personal data.
- Public ticket page shows only name, code, and status (no phone/email).
- `/find-ticket` requires code + phone; rate limit (e.g. 5 tries/min per IP).
- Rate limit registration to reduce spam (per IP, optionally a honeypot field or Turnstile).
- Check-in must be atomic (`check_in_ticket` function).
- Log who confirmed payments and who checked tickets in (`checked_in_by`).
- Camera scanning needs HTTPS (Vercel provides this).
