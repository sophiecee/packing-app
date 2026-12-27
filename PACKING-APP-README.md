# Holiday Packing

A private web app for two parents to pack for family trips together, in real time, from two phones.

Built because paper lists and shared Google Tasks couldn't hold what mattered: which room something comes from, which bag it goes in, who's packing it, what needs reordering after, and what worked or didn't on the last trip so the next one is better informed.

**Live at:** https://sophiecee.github.io/packing-app/

## What it does

Every item belongs to a room (where it lives at home) and a bag (where it travels). Three views show the same items differently:

- **Gather**, grouped by room — walk the house once, collecting.
- **Pack**, grouped by bag — load each bag correctly.
- **In bags**, packed items only, grouped by bag — "which bag is X actually in right now."

Ticking an item off in any view updates it everywhere. Progress bars show percent packed overall and per group.

Within each group: unpacked items first, then last-minute (❄️) items, then packed items — alphabetical within each. Tap a group heading to fold it away; folded groups stay folded on that phone until you open them again.

**Moving things between bags:** tap **Select** next to "Show all", tick items (or use **All** on a group heading), then **Into another bag** or **Another room**. You can create a new bag there and then — for when "Main Suitcase" turns out to be two suitcases.

## Who can do what

No login. Anyone with the Project URL and publishable key can read and write everything. That's a deliberate simplification for a two-person household tool — see **Secrets** below for what that does and doesn't expose.

## The three tags on an item

| Tag | Icon | What it means |
|---|---|---|
| Flag | 🚩 amber | Something's wrong with this one specifically — can't find it, only one left. Carries a free-text note. Shows a stripe on the row so it can't be missed. |
| Needs reordering | 💊 teal | Anything you'll run out of — medication, feeds, nappies, Diaoralyte. Appears in **After → Reorder** so nothing runs out the week after you're home. |
| Last minute | ❄️ blue | Can't be packed until the morning — fridge, freezer, in daily use, still charging. Sinks to the bottom of its group. |

All three are set from the Add-item form or by opening any item afterwards.

The "N flagged" badge in the header is tappable: it opens a list of just the flagged items, where you can tick each off, open it to edit, or tap **Found it — clear flag**.

## Adding items

- **Add** (bottom bar) is for genuinely new things. As you type, if something similar is already in the library, a prompt offers to take you straight to it.
- **Library** (bottom bar) is where most of a list comes from — see below.
- The same item can't be added to a trip twice. Case and punctuation don't count as differences, so "Wipes" and "wipes" are the same item. If you try, it tells you rather than silently duplicating. If you genuinely want some in two bags (pants in the grab bag and the suitcase), give them distinguishable names.
- Item names are trimmed on save, so a stray space from a paste or phone keyboard can't throw the alphabetical order.

## The Library

Everything ever packed on any trip, listed once each.

- **Group by** room, bag, or A–Z. Room names show in teal. Search box with a clear (✕) button; searching opens every group so matches can't hide in a folded one.
- **Filter chips:** Everything / Not added yet / Already on the list.
- **Ticking and adding:** tick items, tap **Add N to this trip**, set quantities for this trip on the next screen, confirm. The library stays open so you can carry on.
- **Already on the list** items are greyed. Tap one to see what's actually on this trip — which bag, which room, how many, packed or not — without leaving the library.
- **✕ = not this trip.** Rules an item out for the current trip only: greyed, struck through, can't be ticked, sinks to the bottom. ↺ undoes it. Useful with two people working through the list at once.
- **Check duplicates** (top of the library) lists anything appearing more than once on this trip, with each entry's bag and quantity. Nothing is removed automatically.

**The pencil** on any library item:

- **Renaming** always applies to every trip — it's the same object everywhere. This is what keeps merged items merged: rename two items to match and they become one library row, and stay one when renamed again later.
- **Changing room or bag** only affects future use by default, so past trips keep an accurate record of where things actually went. Tick **Also change the room and bag on past trips** if you're fixing a mistake rather than changing your mind.
- **Tidy up — keep just one record** appears when there's more than one database row behind a name (usually an old merge). Keeps the most recent, deletes the rest. Permanent.
- **Archive from library** — see below.

### Archiving

Archived means dead. An archived item is never offered again: not in the library or its search, not by the AI draft, not when borrowing from a past trip, not in the Add screen's prompt. Trips that already have it keep it untouched.

To see archived items: **Show N archived items** under the library search box. Pencil → **Bring back into the library** to revive one.

Archive status is shared between both phones. The first time each phone connects after this change, anything it had archived on its own is merged into the shared list, so nothing either of you archived is lost.

## The other tabs

- **Jobs** — three checklists per trip: *Sort before we go* (bookings, insurance, medical letters, pet care), *Buy before we go*, *As we leave the house* (the last ten minutes, in order). Done jobs sink to the bottom. **Select** lets you bulk-delete. **Suggest jobs for this trip** shows suggestions for review first — nothing is added until you tick and confirm, and it's told what's already on the list so it doesn't repeat it.
- **Info** — contacts and bookings for the trip: where you're staying, transport, nearest A&E, pet sitter. Phone numbers are tappable; line breaks in notes are kept.
- **After** — two halves. **Reorder** lists everything tagged Needs reordering, to tick off as requested. **Trip notes**:
  - *What did we wish we'd packed?* — becomes real items on this trip, marked as missed, and is offered when starting the next trip.
  - *What did we wish we'd done, or done sooner?* — becomes a job (you choose which list), and carries over with the jobs.
  - Free text: which bags we actually took, what came home unused, what worked (for the kids especially), anything else worth remembering.
  - Autosaves as you type. The AI reads all of this when drafting the next trip.

## Exporting a trip

Cog → **Export**:

- **Spreadsheet** downloads a CSV file of the current trip — every item with its bag, room, quantity, packed status and tags, then the jobs. Opens in Google Sheets, Excel or Numbers.
- **PDF** opens a print-ready page in a new tab, grouped by bag with tick boxes, then the job lists. Choose **Save as PDF** as the printer. If nothing opens, allow pop-ups for the site.

## Rooms, bags and packers

Cog → **Rooms, bags and packers**. Add, rename, drag to reorder (hold the grip handle; arrows are the fallback). Renaming sweeps through every item on every trip at once.

These lists are **shared between both phones** — stored in Supabase, not on the phone. They're also self-healing: any room or bag actually in use on a non-archived item is added back automatically if it's missing from the list, so neither phone can quietly lose one.

**Deleting a room or bag that's still in use** offers to retire it: choose where its items should go, and it moves them all — including on past trips, deliberately, since the place no longer exists — then removes the name. Unused names delete straight away.

New rooms and bags can also be added mid-task from any room/bag dropdown — **+ Add new…** at the bottom of the list.

Packers: assign one to a single item, or tap the person icon on any group heading to set the whole room or bag at once. The filter chips at the top of the List tab show one person's items, or everyone's. "Me" is set per phone.

## Getting a new trip started

The sparkles icon (✨) in the header, the sparkles button inside **Your trips** (clock icon), or **Repeat as a new trip** on a past trip's card (clones its whole list, unticked). The new-trip form asks:

- name, month, **nights away**, transport, accommodation, international or not, **nights in temporary accommodation en route** (0 = straight there)
- whether to **bring over the last trip's jobs** (unticked) — untick for a short or very different trip
- whether to **add the things you wished you'd packed** last time

Then either **Draft the list for me** (AI) or **Start empty instead** and build from the Library. With a well-stocked library, starting empty and ticking from the Library is usually faster and more accurate, especially for short trips.

Trips saved before "days" became "nights" show their old day count labelled as nights. It's only a label — edit the trip if it bothers you.

## Pasting in an old list

Add → **Paste in a whole list instead**. Works with Google Tasks exports and similar: headings (with or without a colon, `**bold:**`, `*italic:*`, `[ ] BUGGIES:`) become groups; quantities like "x3", "X2" or "7 bottles" are picked up, even when glued onto the name; anything in brackets becomes a note.

**The first line is checked for a trip title** ("Efteling christmas, 4 days, driving") — read for name, month ("christmas" → December, "easter" → April), length, transport and whether it looks international — and used to create the trip rather than imported as an item.

Then **map each group to a room and bag**, not each item. Where the app can't tell — "Meds", "Purple bag" — it says so with an amber "needs a choice" flag, those groups float to the top, and the import button stays disabled until every group has both. "Upstairs" maps to bedrooms, bathrooms, landing, utility cupboard; "Downstairs" to everything else.

Strip real names out before pasting. Use S, F, Mum, Dad.

## How the AI drafts a list

**Draft the list for me** asks Claude in five smaller sections — medication and medical kit, documents and logistics, food and feeding, clothing and sleep, everything else — rather than one huge request that runs out of room. Each section retries up to three times; if one still fails, the rest arrive and the app says which section is missing.

It reads your past trips (minus archived items) and their trip notes, weighted by category:

- **Clothing and weather gear** — by season above all. A similar month beats a more recent trip in the wrong season.
- **Logistics and bulk** — by transport and accommodation.
- **Medication and feeding** — by recency above all, because needs change.
- **Consumables** scale with nights + 1; equipment doesn't.
- Things that came home unused aren't suggested again unless season or transport makes them relevant; things you wished you'd packed are.

Guaranteed regardless of history: **swimming things on every trip**; insect repellent, sun cream, hats and sunglasses May–September; thermals, gloves, hats and waterproofs November–February; passports, insurance and adaptors if international. The new-trip form shows which of these apply. The grab bag, cabin bag and nappy bag are always considered.

**It picks from your library.** It's given the full list of library names and must use them exactly; a pick takes its room, bag and tags from the library record, not from the AI. Anything it thinks is genuinely missing appears at the end under "Not in your library — new suggestions", **unticked**, so nothing new gets in unless you choose it.

Every suggestion is shown for review before anything is added. It's a prompt, not a formula — glance at what it suggests rather than trusting it blind.

## Offline and sync

Every write saves to the phone first, then tries Supabase. If that fails — no signal, a tunnel — it queues instead of being dropped. A "waiting to sync" badge shows how many changes haven't landed; it retries automatically and clears itself once they do. The queue survives closing the app.

If one change fails three times, a red panel appears in the header showing which table and the actual database error, with **Skip this one** or **Discard all**. Screenshot that panel if asking for help — it's the diagnosis.

The header shows the build number next to "Synced" (e.g. `·b32`). If it doesn't match the version just uploaded, the phone is showing a cached copy.

A completely cold start needs a connection once — React, Tailwind and Babel come from a CDN.

"Connection failed — retrying" or "Failed to fetch" on AI features means the request to Anthropic got no answer. It's usually transient; trying again later normally works.

## Nothing is unrecoverable (mostly)

- Wrong room, bag, quantity, note, packer or tag — tap the item, edit, save.
- Item added by mistake — tap it, **Remove from list**. If it's the only copy anywhere, you're asked: **Keep in library** (it leaves the trip but stays in the library — archive it there if you don't want it) or **Remove completely**. A kept item that's later added to a trip reuses the same record, so no duplicate appears.
- Ticked the wrong thing — tap it again.
- Renamed a room or bag by mistake — rename it back; the sweep runs both ways.
- Archived something by mistake — Show archived → pencil → Bring back.

No undo for removing an item from a trip, deleting a trip, or **Tidy up — keep just one record**. No per-record history — items don't remember old values the way `reviews` does in the observation log app.

## Backups

The free Supabase tier has no automated backups.

- Photos of packed bags and the trip notes are the things hardest to recreate if lost.
- Free projects **pause after 7 days with no activity**. Before a trip after a quiet spell: Supabase dashboard → resume the project. Nothing is lost.
- Full data dump: Supabase dashboard → Table Editor → each table → Export as CSV.

## Secrets

- The Supabase URL and publishable key (`sb_publishable_...`) are meant to be public.
- If a key starting `sb_secret_` or a `service_role` key ever ends up in this file, it bypasses every permission and must be rotated immediately in the Supabase dashboard.
- No login and open policies: anyone with the URL and key can read and write everything. Fine for a two-person household tool with nothing that isn't also on a fridge door; not fine for the observation log app, which is why that one has real access control.
- The Anthropic API key (Settings) is stored only in that phone's browser and sent only to Anthropic's API — never committed to the repo.

## Working on this from a phone

- The whole app is one file, `index.html`. No build step. To update: delete the old file in GitHub and upload the new one, rather than editing lines in the mobile editor.
- The file must be named `index.html` before uploading. Android may save repeat downloads as `index-31.html` and so on — rename before upload.
- GitHub mobile's **"..."** menu sometimes doesn't respond — refresh the page until it does.
- The Supabase SQL editor on mobile can add a stray closing bracket after a paste (`ERROR: 42601: syntax error at or near ")"`). Delete the last line.
- The Supabase Table Editor on mobile sometimes shows no tables at all. Switch Chrome to Desktop site, or check with `select table_name from information_schema.tables where table_schema = 'public';`.
- Run SQL blocks one at a time.
- After any update, load the site with a changed value on the end, like `?v=7`, and check the build number in the header.

## Stack

Single-file HTML. React 18 and Tailwind via CDN, Babel standalone compiling in the browser, lucide for icons, Supabase (REST API, polled every 4 seconds — not websockets), GitHub Pages for hosting. No build step, no package manager.

The repo is public, which GitHub Pages requires on the free tier. It contains code, not personal data — trip names, medical notes, contacts and photos all live in Supabase. Keep it that way.

## Setup SQL

Run once, in the Supabase SQL editor, one block at a time.

```sql
create table trips (
  id uuid primary key, name text, month text, days int,
  transport text, notes text, review text,
  accommodation text, international boolean default false,
  nights_en_route int default 0, not_this_trip jsonb,
  created_at timestamptz default now()
);
```

(`days` holds nights away — the column name predates the wording change.)

```sql
create table items (
  id uuid primary key,
  trip_id uuid references trips(id) on delete cascade,
  name text not null, room_source text, assigned_bag text,
  is_packed boolean default false, quantity int default 1,
  notes_or_special_instructions text, packer text,
  is_flagged boolean default false, flag_note text,
  is_prescription boolean default false, last_minute boolean default false,
  reordered boolean default false, was_missed boolean default false
);
```

(`is_prescription` is the "Needs reordering" tag — the column name predates the wording change.)

```sql
create table tasks (
  id uuid primary key,
  trip_id uuid references trips(id) on delete cascade,
  kind text, title text, notes text,
  done boolean default false, packer text, position bigint default 0,
  was_missed boolean default false
);
```

```sql
create table contacts (
  id uuid primary key,
  trip_id uuid references trips(id) on delete cascade,
  label text, category text, phone text, reference text, notes text
);
```

```sql
create table photos (
  id uuid primary key,
  trip_id uuid references trips(id) on delete cascade,
  bag text, caption text, data_url text
);
```

```sql
create table app_settings (
  id text primary key default 'shared',
  rooms jsonb, bags jsonb, packers jsonb, archived jsonb,
  updated_at timestamptz default now()
);
```

```sql
alter table trips enable row level security;
alter table items enable row level security;
alter table tasks enable row level security;
alter table contacts enable row level security;
alter table photos enable row level security;
alter table app_settings enable row level security;
create policy "open" on trips for all using (true) with check (true);
create policy "open" on items for all using (true) with check (true);
create policy "open" on tasks for all using (true) with check (true);
create policy "open" on contacts for all using (true) with check (true);
create policy "open" on photos for all using (true) with check (true);
create policy "open" on app_settings for all using (true) with check (true);
```

```sql
grant select, insert, update, delete on public.trips to anon;
grant select, insert, update, delete on public.items to anon;
grant select, insert, update, delete on public.tasks to anon;
grant select, insert, update, delete on public.contacts to anon;
grant select, insert, update, delete on public.photos to anon;
grant select, insert, update, delete on public.app_settings to anon;
```

Upgrading an older database instead? Run only what's missing (each line is safe to re-run):

```sql
alter table trips add column if not exists accommodation text;
alter table trips add column if not exists international boolean default false;
alter table trips add column if not exists nights_en_route int default 0;
alter table trips add column if not exists not_this_trip jsonb;
alter table items add column if not exists reordered boolean default false;
alter table items add column if not exists was_missed boolean default false;
alter table tasks add column if not exists was_missed boolean default false;
alter table tasks alter column position type bigint;
alter table app_settings add column if not exists archived jsonb;
```

## Possible future changes

- **A service worker**, so a cold start works with no signal at all — the biggest real gap left.
- **Per-item history**, if "when did this change" ever matters.
- **Real access control**, only if this is ever shown to someone outside the household — nursery, a professional, anyone.

## New trip (b33)

A new trip starts from the most similar past trip (scored on month, nights, transport, accommodation, international and en-route stops; you can pick a different one). Everything from that trip comes across: its items, its jobs, and anything you wished you'd packed on it or on the most recent trip.

With AI on, one short request reviews that list for this trip and suggests:
- items to leave out (shown at the top, unticked, with a reason)
- items to add from the library (ticked)
- new ideas not in the library (only if nothing fits, amber, unticked)
- jobs to drop, and new jobs (unticked)

If the AI fails, you still get the past trip's list unchanged. Extra questions: what the accommodation provides, who's going, and plans or anything unusual. These are saved in the trip notes. No database changes are needed.

## Accounts and households (b37)

From b37 the app needs you to sign in. Each household's trips, items, jobs, contacts, photos and settings can be seen and changed only by people in that household. Supabase enforces this with Row Level Security, so the key typed into Settings no longer gives access to anything by itself. Demo mode, which stores everything on one phone with no account, still works.

### Switching over: do it in this order

1. **Supabase → Authentication → URL Configuration.** Set the *Site URL* to `https://sophiecee.github.io/packing-app/` and add the same address under *Redirect URLs*. Without this, the emailed sign-in and confirmation links go to the wrong place.
2. **Supabase → SQL Editor → run `step1-prepare.sql`.** It makes a backup copy of every table (in a `backup_b37` schema), adds households, and adds a household column to every table. Check that the counts it prints match. **b36 keeps working exactly as before** after this step.
3. **Upload b37** (rename `index-b37.html` to `index.html`). Open it, **Create an account** (or use the emailed link), confirm your email, then **Start household**. Don't tick the example trip.
4. **Open `step2-lock.sql`, put your email on the marked line and run it.** It gives all existing data to your household and locks every table. It finishes with a check that should show 0 unclaimed items and one "household members" rule per table.
5. **On E's phone:** open b37, create an account, then **Join** with the invite code from your Settings.

After step 4, any phone still on b36 sees nothing, so switch both phones to b37. Don't let anyone else sign up before step 4. Until then, everyone signed in can see everything.

**If it goes wrong:** `undo-step2.sql` reopens the tables so b36 works again, and nothing is deleted. The untouched copy of all your data is in the `backup_b37` schema.

### Someone new (e.g. a relative)
They open the same address, create an account and **Start household**. They can tick "Add an example trip to explore" if they like. Their household is empty and completely separate from yours. They can paste in their old lists with *Add → Paste in a whole list*, or with the *Paste a list* box on the new-trip form.

### Edit trip setup (b37)
History (the clock icon) → **Edit trip setup / add suggestions** reopens the new-trip form with that trip's answers. "Just save the details" only updates them. The other buttons offer additions only, as a ticked review, and never remove anything already on the trip. The new **Paste a list** box (on new and existing trips) matches each line to your library and marks anything new.

## b38: simpler layout

**Bottom bar:** List · Jobs · Add · Trip.
- **Add** has one search box over everything you own. Each item shows whether it's on this trip, and you tap to add it. If nothing matches, the top row offers *Add "…" as a new item*. *Paste a whole list* is on the same screen, and a pasted list always goes onto the current trip. Tick several items to add them, or move their room or bag in one go.
- **Trip** shows the details (with Edit setup and Print/PDF), info and contacts, and after-trip notes and reordering, all on one screen.
- **Trips** (top of the screen) shows every trip. Each card has **Open this trip** and **Notes**. Notes opens that trip's reflections to read or edit without switching trips. Less common actions are under *More…*.

**Items**
- Changing an item's room or bag applies from now on, including this trip. There's no longer a "past trips" checkbox.
- **Moves around the house** (on any item): it appears at the top of Gather under *Moves around — check where these are*, showing where it was last time.
- *Tidy up – keep just one record* is gone, because it deleted other trips' copies. Archive is under *More…* when you edit an item.

**New trips** show the notes, plans and "wished we'd packed" from the trip you start from, as well as the last trip.

**Household:** Settings lists members and lets you remove anyone except yourself.

### Database step for b38
Run `step4-b38.sql` once, after the b37 steps. It adds the shared "moves around" list and the members functions. It doesn't change any existing data. Until it's run, the app still works, but the members list and "Moves around" ask you to run it.

## b42: opens instantly, installs as an app

**Opening.** The phone keeps a copy of your household's list from the last time it loaded, without photos. On opening, you see that copy straight away, marked *"Saved copy — updating…"*. It switches to *Synced* once the fresh download arrives. The demo trip never appears on a phone with your Supabase details saved. Changes made while it says "updating" go into the outbox and are sent once connected. If there's no signal, it says *Offline — showing your saved copy*. **Sign out** deletes the saved copy from that phone.

**Installing as an app.** The repo now has five extra files next to `index.html`: `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png` and `icon-maskable-512.png`. With those in place, Chrome's ⋮ menu offers **Install app** (or *Add to Home screen → Install*). The app gets its own icon and opens in its own window. `sw.js` keeps a copy of the app page and its libraries so it opens fast. It always checks for a newer `index.html` first, and it never touches Supabase or Anthropic requests.

**Searching the list.** Typing in *Find an item* now shows a *search everything for "…"* button, which opens Add with your words already filled in.
