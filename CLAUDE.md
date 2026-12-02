# Microlynx Ticketing System

## Client context

**The client card one folder up already loaded** with this file: who they are, the
commercial shape and the standing rules. You do not need to fetch it.

Deeper client material is in `../_client-info/` and is **not** loaded. Read it for
agreements, invoices and correspondence. Skip it for routine code work in this repo.

Internal ticketing app for **Microlynx**, a computer/tech repair shop in Gig Harbor, WA.
Users: **Garrett** (owner), **Marisa** (owner), **Keith** (tech). Password-gated (one shared
shop password, enforced by `middleware.ts` / `app/login`); hosted on Vercel.

## What it does
Tracks repair tickets ranked by urgency (1 = most urgent ... 5 = least), oldest-first within
each level. Three views over the same data:
- **List** (primary, default screen) — To Do + In Progress, plus a Completed section
- **Waiting on Parts** — tickets with status `parts`, parked until parts arrive
- **Archive** — picked-up tickets land here the MOMENT they're marked picked up

(The old Urgency/Status kanban boards were removed June 2026 — Garrett didn't use them.
Status changes happen via the status pill or the quick menu in the List.)

The Archive shows the last 7 days by default; older records are kept forever and surface
when searching. A small restore button on each archive row sends a mis-clicked ticket back
to Completed.

## The ranking rule (do not break this)
- Default order: **urgency ASC, then `sortPos` ASC**. `sortPos` is assigned automatically
  from the due date & time (soonest due first, no due date last) whenever a ticket is
  created or its urgency/due date changes; dragging a row in the List overrides it manually
  and the override persists until urgency or due date changes again.
- A level-N ticket never sorts above any level-(N-1) ticket.
- The **List** shows To Do + In Progress grouped by urgency, then a **Completed** section
  (entry order) with a Picked Up button. Drag rows by the grip to reorder; moving a ticket
  ahead of sooner-due tickets asks for confirmation.
- The **Completed** section and the **Waiting on Parts** tab order by `statusChangedAt`
  (the moment they entered that status), NOT urgency.
- **Waiting on parts** (`status = "parts"`): the ticket leaves the List and the active counts
  and parks in its own tab (badge on the tab shows the shop-wide count). It is NEVER
  auto-archived. Setting any other status returns it to its old slot in the queue
  (`sortPos` is kept; it re-slots only when urgency or due date changes).
- Archive: `status = "picked"` sets `archived` immediately (store handles it); the daily
  cron sweep is just a backstop. Archive view = last 7 days; search = all records.

## Database transfer budget (do not break this)
Neon bills data transfer, and every open screen polls `getState()` every 30 s plus after
every edit. In Sept 2026 the site went down for exceeding the free-tier transfer quota
because `getState()` shipped the entire archive on every poll. So:
- `getState()` returns active tickets + only the 7-day archive window. Never widen it.
- Older archive records come from `searchArchiveAction` (server-side ILIKE, on demand).
- Hidden browser tabs skip the poll. Nothing extra may run on every read.

## Ticket fields
`date` (drop-off), `dropoffAmPm` (morning/afternoon drop-off), `dueAt` (optional half-day
pickup window — stored as a timestamp where AM = 11:00 and PM = 17:00 Pacific; no exact
times in the UI), `sortPos` (queue position), `assignedTo` (ARRAY of one or more of
keith | garrett | marisa, default [keith] — `assignees()` in lib/tickets.ts is the single
source of the default rule; the DB column is Postgres `text[]`), `deviceType` ("desktop" | "laptop" | "printer" | "misc" | null — desktops
get a cool blue-white background tint), `serviceTag` ("expedite" | "contract" | null —
mutually exclusive, purely visual chip, does NOT affect sorting), `name`, `description`,
`urgency` (1-5), `phone`, `hasCharger` (bool), `password` (device login, blank if none, prints
on the inside label), `status` (todo | prog | resp | parts | done |
picked — `resp` = "Awaiting response", behaves like `prog`: stays in the List, counts as
active), `createdAt`, `statusChangedAt`, `archived`.

## List rows are accordions
Clicking a queue row expands it inline (one at a time); the expansion edits every field —
buttons save instantly via `patchTicketAction`, text saves on blur and on collapse. The
collapsed row shows name/desc, both dates, phone, status, and actions; charger + assignee
live in the expansion. Rows collapse automatically when a drag starts.

## Person filter
All | Keith | Garrett | Marisa tabs filter every view. A multi-assigned ticket shows under
EACH of its people's tabs. Manual drag-reordering is disabled while a person filter or
search is active (hidden rows would get jumped silently and the sooner-due confirmation
can't see them).

## UI conventions
- Will says "native UI" to mean **app-styled** (matching this design system), not browser/OS
  controls. Date, time, and status pickers are custom popovers (`Pop`/`CalendarPop`/`TimePop`/
  `StatusPillMenu` in `app/_client/ui.tsx`) — never bare `<select>` or `<input type="date">`.

## Stack
Next.js App Router + TypeScript, plain CSS design system (from Claude design, in
`app/globals.css`), lucide-react icons, native HTML5 drag & drop, Neon Postgres + Drizzle ORM,
Next.js Server Actions, Vercel Cron, deployed on Vercel. Build uses `--webpack` (this dev
machine is Intel/x64 where Turbopack native bindings are unavailable).

## Where things live
- `lib/tickets.ts` — shared types, constants, sorting rules (the ranking rule).
- `lib/store.ts` — the data layer: Neon Postgres when `DATABASE_URL` (or `POSTGRES_URL`) is set,
  otherwise an in-memory fallback so it runs locally before the DB exists. Reads AND writes.
- `lib/actions.ts` — `"use server"` actions the client calls (fetch/save/urgency/status/sweep).
- `lib/schema.ts` — Drizzle table. `app/_client/*` — ported UI (client components).
- `app/api/cron/archive` — daily archive sweep, the only automatic sweep (backstop; status change archives immediately).

## Shipping safely — read this before touching the database
`main` **is** production. Every push to `main` deploys to the live shop within about a minute, and
historically 83% of pushes land while the shop is open with customers at the counter.

- **A schema change without its migration takes the WHOLE app down**, not just the new field.
  `lib/schema.ts` *describes* the table, it does not create the column. Code that selects a column
  Postgres doesn't have makes every query fail, so the queue, Parts and Archive all go blank for
  everyone. This has happened twice (both on 2026-07-29, reverted 7 and 2 minutes later).
- So: **anything touching `lib/schema.ts`, or adding/renaming a column, goes on a branch, and
  `npm run db:push` (or the `ALTER TABLE`) runs against the database BEFORE that branch merges.**
  Never the other way round.
- **A clean build proves nothing about the database.** `next build` type-checks `lib/schema.ts`
  happily; a missing column only fails at runtime against real Postgres. The only check that
  catches it is opening the PR's Vercel preview URL and clicking through the app.
- Everything else — UI, sorting, styling, copy, new non-DB fields — is safe to ship straight to
  `main` as before.
- **If the live site breaks and one push doesn't fix it, stop pushing and tell Will.** A Vercel
  rollback restores the previous working version in seconds, which is faster and safer than
  fixing forward while the shop is blind.

## Conventions
- Changing a ticket's status MUST update `statusChangedAt` (store handles this).
- Run the DB setup with `npm run db:push` after `DATABASE_URL` is set.

## Workflow note
The visual frontend is built in **Claude design** (claude.ai) and exported as a ZIP, then wired
into this app. The design defines look & feel; the app provides data, drag-and-drop persistence,
and deployment.

## For Will (non-technical owner of this project)
Explain changes in plain English first, then show the diff. Define any technical term the first
time it's used. Pacific timezone.
