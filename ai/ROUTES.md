# Routes & Access

## Public (no login)
| Route | Purpose |
|---|---|
| `/` | Event info, Register button |
| `/register` | Form: name, phone, email (optional), slip file (optional). Submit creates ticket |
| `/ticket/[code]` | Shows ticket: name, status, QR, "Upload slip" if not confirmed |
| `/find-ticket` | Enter ticket code + phone to open the ticket page |

## Admin (login required)
| Route | Purpose |
|---|---|
| `/admin/login` | Email + password (Supabase Auth) |
| `/admin` | Dashboard: total, unpaid, slip_uploaded, confirmed, checked in |
| `/admin/tickets` | Table with search by name/phone/code, filter by payment status and check-in. Row actions: view slip, confirm, reject, edit, delete |
| `/admin/scan` | Camera QR scanner, result card with Check-in button |

Protect `/admin/*` (except `/admin/login`) in `middleware.ts`, and also re-check admin status inside every server action.

## Server actions / handlers
Public:
- `createTicket(formData)`: validate, generate code, optionally upload slip, insert ticket
- `uploadSlip(code, file)`: attach slip to an existing ticket, set `slip_uploaded`
- `getTicketPublic(code)`: return limited fields (name, status, code)
- `findTicket(code, phone)`

Admin:
- `setPaymentStatus(ticketId, status)`
- `getSlipUrl(ticketId)`: signed URL, short expiry
- `lookupTicketByCode(code)`: for scanner
- `checkInTicket(code)`: atomic
- `confirmAndCheckIn(code)`: confirm payment at the door then check in
- `updateTicket`, `deleteTicket`
- `exportTicketsCsv()`
