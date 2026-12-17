# Flows

## 1. Register
1. User opens `/register`, enters name, phone, optional email.
2. User chooses: attach slip now, or skip.
3. Server validates (zod), generates `ticket_code`, inserts ticket.
4. If slip attached: validate type/size, upload to `slips`, set `slip_path`, `slip_uploaded_at`, status `slip_uploaded`. Otherwise status `unpaid`.
5. Redirect to `/ticket/[code]`.

## 2. Ticket page
- Shows name, code, QR (encodes `SITE_URL/ticket/CODE` or just the code), status badge.
- Status messages:
  - `unpaid`: "Payment not received. Upload your slip."
  - `slip_uploaded`: "Slip received. Waiting for admin confirmation."
  - `confirmed`: "Payment confirmed. Show this QR at the door."
  - `rejected`: "Slip rejected. Please upload again."
- Upload slip form shown for `unpaid` and `rejected`.
- If checked in: show "Checked in" with time.

## 3. Find ticket later
`/find-ticket`: enter code + phone, both must match, then redirect to the ticket page. Rate limit this.

## 4. Admin payment verification
1. Admin opens `/admin/tickets`, filters `slip_uploaded`.
2. Opens slip via signed URL.
3. Clicks Confirm or Reject (optional note).

## 5. Door scan
1. Admin opens `/admin/scan` on a phone (camera permission).
2. Scanner reads QR, extracts ticket code.
3. Call `check_in_ticket(code)` or lookup first to show details with a confirm button (choose one; default: lookup, show card, admin taps Check in).
4. Result card:
   - `checked_in`: green, name, "Checked in"
   - `already_used`: red, name, time of first check-in
   - `not_paid`: amber, name, buttons "Confirm payment & check in" / "Cancel"
   - `invalid`: red, "Ticket not found"
5. After a result, auto-reset the scanner after a few seconds for the next person.
6. Add a manual "enter code" input as fallback if the camera fails.
