# Project Overview

## Goal
A small, simple ticketing system for an event.

## Users
- **Public attendee**: registers, gets a ticket, optionally uploads a payment slip (now or later).
- **Admin**: manages tickets, verifies payments, scans QR at the door.

## In scope
- Public registration (name, phone, optional email)
- Ticket ID generation + QR code
- Payment slip upload at registration or later via ticket ID
- Ticket status page for the attendee
- Admin login
- Admin tickets table (search, filter, view slip, approve/reject payment, edit)
- Admin dashboard counts
- QR scanner page for door check-in
- One-time check-in (ticket cannot be reused)
- CSV export of tickets

## Out of scope (for now)
- Online payment gateway
- Multiple events / ticket tiers
- Email/SMS sending
- Seat selection

## Ticket statuses
Payment status: `unpaid` | `slip_uploaded` | `confirmed` | `rejected`
Check-in: `checked_in` boolean + timestamp + admin who did it

## Key rules
1. A ticket can be created without a slip (status `unpaid`).
2. The attendee can upload a slip later using their ticket code.
3. Only an admin can set payment to `confirmed`.
4. A ticket can be checked in only once.
5. Check-in normally requires `confirmed` payment. An admin may confirm payment on the spot at the door, then check in.
