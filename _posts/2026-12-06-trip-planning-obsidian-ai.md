---
layout: post
title: Planning Trips with an Obsidian Vault and an AI Travel Agent
date: '2026-12-06 00:00:00 +0000'
slug: trip-planning-obsidian-ai
permalink: "/trip-planning-obsidian-ai/"
author: Varokas Panusuwan
tags: [obsidian, travel, ai-agents]
feature_image: https://images.unsplash.com/photo-1578894381163-e72c17f2d45f?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixlib=rb-4.1.0&q=80&w=2000
image: https://images.unsplash.com/photo-1578894381163-e72c17f2d45f?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixlib=rb-4.1.0&q=80&w=2000
visibility: public
mermaid: true
---

My trip planning lives in one Obsidian folder, `Projects/Travel/`. It holds my travel preferences, a template for what a trip plan looks like, and step-by-step workflows for researching flights and hotels. An AI travel agent reads those files—plus my credit card benefits notes—before it touches a trip, so a one-line prompt gets a plan that already knows I won't get up before 5 AM, want national parks and dark skies, and book Hyatt first, using unused free night awards.

This post shows the structure, excerpts of each file, and the prompts I use. Every trip example here is made up, and the excerpts are trimmed to leave out personal details.

---

## How It Works

```mermaid
graph TD
    Me["Me:<br>one-line prompt"] --> TA["Travel agent (AI)"]
    TA -- "reads first" --> AG["Projects/Travel/<br>AGENTS.md"]
    AG -- "new trip" --> R["Travel Rules +<br>Trip Planning<br>Workflow"]
    AG -- "research" --> F["Flight / Hotel<br>Workflows + vault<br>points & perks"]
    AG -- "dates" --> H["Company Holidays:<br>PTO math"]
    R --> P["Build & check plan"]
    F --> P
    H --> P
    P -- "deep dives &<br>route checks" --> RS["Research agent:<br>Google Maps times,<br>distances & links"]
    P -- "Dining Guide" --> FD["Food specialist agent:<br>Google Maps reviews,<br>Wongnai & local sites"]
    RS --> T["Trip folder:<br>plan + sub-notes"]
    FD --> T
    T -- "bookings in Todo" --> C["Me, mostly by hand<br>(booking agent for some,<br>after I approve)"]
```

The agent never needs a long prompt, because the rules live in files it has to read. When I correct something ("never schedule a sunrise hike before 5 AM"), the fix goes into a file once, and every later trip gets it.

---

## 1. The Folder Layout

```text
Projects/
├── Travel/
│   ├── AGENTS.md                     # the router: what to read when
│   ├── Travel Hub.md                 # starting point + a view of trips by status
│   ├── Travel Rules.md               # preferences and hard constraints
│   ├── Trip Planning Workflow.md     # the template and the process
│   ├── Flight Research Workflow.md   # how to research dates and fares
│   ├── Hotel Research Workflow.md    # how to research points and rates
│   ├── Company Holidays.md           # paid holidays, PTO counting rules
│   ├── Daily Brief Template.html     # phone page for each trip day
│   └── Yellowstone & Grand Teton 2027/          # one folder per trip (example)
│       ├── Yellowstone & Grand Teton 2027 Trip Plan.md
│       ├── Flights & Hotels.md
│       ├── Dining Guide.md
│       ├── Tickets & Attractions.md
│       ├── Packing List.md
│       ├── Practical Notes.md
│       ├── Bookings/                 # confirmations, tickets, screenshots
│       ├── Research/                 # deep dives, e.g. "Day 4 — …"
│       └── Daily/                    # night-before briefs while travelling
└── Credit Cards Usage/               # read by the travel agent during planning
    ├── AGENTS.md                     # folder rules for card tracking
    ├── My Credit Cards.md            # cards held + links to official benefit pages
    ├── Benefits Checklist <year>.md  # yearly checklist of credits, free nights & perks
    └── Benefits Not Tracked.md       # benefits intentionally excluded
```

Past trips live in `Archive/Travel/` once I archive them, one folder per trip, and the agent searches them before planning somewhere nearby.

The split that matters: the **top-level notes are reusable** (preferences, template, workflows), and each **trip folder is one instance** of the template.

---

## 2. The Router: Projects/Travel/AGENTS.md

Every folder in my vault has an `AGENTS.md` that tells an agent what the folder is for and which notes to load. For travel, the important part is **Load When**: the agent reads only what the task needs.

```markdown
# Travel — Agent Context

## Scope

Active trip plans, booking records, destination research, and trip-specific checklists.

Owner: Travel Agent. Other agents ask the owner before changing anything here.
Past trips are in `Archive/Travel/`; see its `AGENTS.md`.

## Load When

- Creating or materially revising a trip: Travel Rules and Trip Planning Workflow.
- Choosing dates or computing PTO: Company Holidays.
- A small update: the main plan, owning sub-note, and relevant guidance sections only.
- Researching flight dates or fares: Flight Research Workflow, plus Travel Rules.
- Researching Hyatt/Marriott availability, points, or rates: Hotel Research Workflow.
- Before adding material: search related destinations, prior trips, loyalty
  preferences, packing notes, and any trip wishlist.

## Owns

- Travel Rules owns traveler preferences, timing constraints, loyalty
  priorities, meal rules, and packing quantities.
- Trip Planning Workflow owns file layout, plan structure, sub-note roles,
  research method, lifecycle, and self-check.
- The main plan owns summary, master Todo list, itinerary, and links; each booking
  or logistical detail belongs to its designated sub-note.

## Local Rules

- Prefer official sources for safety, access, permits, closures, and schedules;
  blogs and recent Reddit reports supply practical experience.
- Use `Assumed — confirm at booking` for details that can be settled when booking.
- **Local food first.** For every meal, start with what locals eat in that area.

## Done When

For new or materially revised trips, run the workflow's full self-check and verify
dates and PTO math against a real calendar.
```

The **Owns** section is what keeps a trip folder from rotting. A flight time lives in exactly one place, Flights & Hotels, and everything else links to it. When a flight changes, there is one line to fix.

---

## 3. Preferences: Travel Rules.md

This is the note that makes plans feel like mine. It's a list of plain rules, grouped by topic. An excerpt, lightly generalized:

```markdown
## Traveler Profile

- Planning is normally for two adults with full-time jobs.
- **Nature-first:** prioritize national parks, scenic drives, hikes, viewpoints,
  wildlife, and dark-sky opportunities.
- **Holidays and PTO:** check every date option against Company Holidays and
  count the PTO it takes; listed holidays cost no PTO. Show both in the plan.
- **Moderate pacing:** avoid overstuffed days and include recovery buffers, meals,
  check-in time, and drive-time slack.
- **Lodging:** prefer Hyatt points and Hyatt-family hotels. When Hyatt creates poor
  routing or value, favor practical alternatives based on location, sleep quality,
  parking, cancellation terms, and trailhead access rather than amenities.

## Wake-Up & Airport

- **No wake-ups before 5:00 AM**, including for flights, sunrise shoots, or early drives.
- **Budget 30 minutes between wake-up and leaving the house.**
- **Airport arrival: 2 hours before departure (3 for international).**

## Rental Car

- **Pickup:** start the rental 30–45 minutes after landing.
- **Return:** book the return time equal to the outbound flight's departure time.
- **Tolls:** for every road trip, check how tolls work at the destination and give a
  trip-specific recommendation: rental toll package, pay-by-plate, or avoid tolls.

## Loyalty Programs

Preferred programs, in priority order:

1. **<car rental program>** — car rental
2. **<main hotel program>** — lodging
3. **<backup hotel program>** — lodging, when the main one has nothing well located

## Meals

- **Sit-down meals: budget 1 hour 15 minutes.**
- **Packed meals: budget 30 minutes**, plus a separate 30-minute grocery stop.
- **Food preferences:** great local restaurants with distinctive dishes, even if
  American, as long as it's not generic. Avoid burgers and sandwiches. Pizza is
  fine. Italian and French are always welcome.
- **Michelin Guide:** where it covers the region, check it. Bib Gourmand and
  listed places are good call-outs; fine dining for its own sake is not a priority.
- **Who researches food:** restaurant picks go to my food specialist agent, which verifies them on Google Maps reviews, Wongnai, and other local review sites; the travel agent folds them into the trip's Dining Guide. Neither one books a table.

## Packing Items Rules

- One shirt per day
- One pants per 2 days
- One underwear and one pair of socks per night
- Call out gear the season and forecast need, like a warm jacket, gloves, and
  traction for winter roads and trails
```

Two habits keep this file useful:

- **Rules are concrete.** "Moderate pacing" alone is vague; "sit-down meals get 1 hour 15 minutes" is something an agent can check.
- **Corrections land here.** When a plan gets something wrong, I tell the agent to fold the fix into Travel Rules, sometimes with the date I asked for it. After each trip, the workflow asks for a short retrospective and moves lasting lessons here too.

---

## 4. The Template: Trip Planning Workflow.md

The workflow is the template for every trip, plus the process to fill it in.

### The process

```markdown
1. Clarify only missing essentials that materially change the plan: destination
   or shortlist, year or season, trip length, home airport, hiking intensity,
   budget constraints, and must-see places. If details are unspecified, make
   reasonable assumptions and state them in the note.
2. Search the vault for related destinations, prior plans, lodging preferences,
   packing notes, and any wishlist in the trip folder.
3. Research with a deliberate source mix: official sources for park rules,
   permits, roads and safety; travel blogs for routing and hikes; recent Reddit
   discussions for crowds and lived experience; the local review platform for
   restaurants.
4. Check candidate dates against Company Holidays and count PTO, then build
   the route. Minimize hotel changes, backtracking, and late-night mountain driving.
5. Create the main trip plan and standard sub-notes.
6. Put each changing fact in one authoritative note. Link to it elsewhere.
7. Run the final timing, sourcing, and preference checks before finishing.
```

### The main plan

Every main plan has the same four sections: **Summary**, **Todo**, **Itinerary**, **Key Links**. The Summary is 6–8 bullets (dates, PTO math, route shape, lodging strategy, pacing, major risks). The Todo is the master checklist for bookings, deadlines, and open decisions. Itinerary days all use one format:

```markdown
#### Day 1 — Sat Sep 11 · HOME → Jackson Hole → Grand Teton

One sentence describing the day. Sunrise h:mm AM · Sunset h:mm PM (location, timezone).

| Time | Plan | Notes |
|---:|---|---|
| 9:00 AM | Depart HOME | Link to flight details in Flights & Hotels |
| 1:30 PM | Drive JAC → Jenny Lake | 🚗 ~N min · N mi via US-191 (checked in Google Maps YYYY-MM-DD) · [Directions](https://www.google.com/maps/dir/?api=1&origin=Jackson+Hole+Airport&destination=Jenny+Lake+Visitor+Center&travelmode=driving) |
| 2:15 PM | Jenny Lake Loop · [Map](https://www.google.com/maps/search/?api=1&query=Jenny+Lake+Trail+Grand+Teton+National+Park) | Hike: distance, elevation, parking |

**Hotel: <hotel name> — Night 1** (link to hotel booking details)

---
```

The rules around it are what make plans bookable: right-aligned times, real clock times for drives, one committed plan per time slot (alternatives go in a bold **Option:** note after the table), marquee hikes early in the day, and every hike row with distance, elevation, permits, and parking. Every place I visit gets a **Map** link, and the research agent verifies every drive's time and distance in Google Maps (with the check date) and adds a one-click **Directions** link from the previous stop, so on the day I tap once and go.

### The sub-notes, and what each one owns

| Sub-note | Owns |
| --- | --- |
| **Flights & Hotels** | Flight numbers, confirmations, seats, cost or points, hotel nights, rental car |
| **Dining Guide** | A pick and one or two backups per meal, by day (verified by the food specialist agent on Google Maps reviews, Wongnai, and local sites), with booking method and lead time |
| **Tickets & Attractions** | Shuttles, tours, passes, permits, timed-entry bookings |
| **Packing List** | Trip-specific list, using the quantities from Travel Rules |
| **Practical Notes** | Altitude, cell coverage, cash, driving constraints, sunrise/sunset, the weather forecast |

### Lifecycle and self-check

The main plan carries `status: planning | booked | done`, plus the `todo` tag so its checkboxes show up in my daily to-do view. Trips more than three months out get re-verification items at T−3 months, T−1 month, and T−1 week.

The workflow ends with a self-check the agent runs before it says it's done:

```markdown
- Every wake time is 5:00 AM or later, with 30 minutes before departure.
- Airport arrival is two hours before domestic and three hours before international flights.
- Sit-down meals receive 1 hour 15 minutes; packed meals 30 minutes, plus a
  separate 30-minute grocery stop when needed.
- Drive-time totals, dates, weekdays, PTO math, sunrise/sunset, and time zones are
  internally consistent.
- No itinerary rows overlap.
- Every drive leg has its time and distance checked in Google Maps, the check date,
  and a Directions link; every place visited has a Map link.
- Required bookings, permits, cancellation deadlines, and assumptions appear in Todo.
- Booking facts live in their owning sub-note and are not duplicated across the plan.
```

The quality bar at the bottom of the workflow sums it up: *specific enough to book from, sourced enough to audit later, and paced well enough to enjoy without turning the trip into logistics work.*

---

## 5. Research Workflows: Flights, Hotels, and Food

Flights, hotels, and food each get their own short workflow, so research is repeatable instead of improvised.

**Flight Research Workflow** fills in what I usually leave out: two adults in economy, my home airport, the main destination airport plus alternates within driving range, and the trip length plus one day shorter and one day longer. It then scans a whole month on Google Flights (the calendar, date grid, and price graph), cross-checks on Skyscanner, and suggests better dates unasked when they save roughly $100 or more for two, need one fewer PTO day, or have a much better schedule. The output is always a table (made-up example for the Yellowstone & Grand Teton trip):

| Dates | PTO | Outbound | Return | Airline | Main for 2 | Saver for 2 | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Sat Sep 11 – Sun Sep 19 (9d) | 5d | HOME → JAC 9:00 AM nonstop | BZN → HOME 2:15 PM nonstop | Airline A | $1,140 | $940 | Requested dates; clean open-jaw |
| Sun Sep 12 – Sun Sep 19 (8d) | 5d | HOME → JAC 10:15 AM nonstop | BZN → HOME 2:15 PM nonstop | Airline A | $980 | $810 | 1 day shorter; saves $160 for two |
| Sat Sep 4 – Sun Sep 12 (9d) | 4d | HOME → JAC 9:00 AM nonstop | BZN → HOME 1:40 PM 1-stop | Airline B | $1,220 | $1,010 | Labor Day Mon Sep 6 saves 1 PTO day |

**Hotel Research Workflow** searches Hyatt first, then Marriott, and records URL patterns for the pages that show award prices without signing in, such as Hyatt's Points Calendar and Marriott's rate calendar (checked signed out on 2026-11-30, per my notes). It computes the value of points the same way every time:

```text
Cents per point = (cash all-in − cash you'd still pay on an award stay) ÷ points × 100
```

and reports one table, sorted by distance to the base, not by price (made-up example for Nights 1–2):

| Hotel (brand) | Area · drive | Nights checked | Points/night | Cash all-in/night | ¢/pt | Fees · parking | Cancel by | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Park Lodge (independent) | Jenny Lake · 5 min | Sep 11–13 (2n) | — | $420 | — | Free parking | Aug 28 | Bookable (cash) |
| Hyatt-family hotel (example) | Jackson · 25 min | Sep 11–13 (2n) | 20,000 | $460 | 2.3¢ | $0 on award · free parking | Sep 9 | Award open (free night fits) |
| Marriott-family hotel (example) | Jackson · 30 min | Sep 11–13 (2n) | 55,000 | $410 | 0.7¢ | $25 parking | Sep 8 | Cash beats points |

**Food Research Workflow** is handed off to my food specialist agent, which keeps its own research rules alongside a growing `Food Sources.md` note indexed by country and city. Every time it researches a new destination, useful local guides, food subreddits, and review sites get saved back into that file so the next trip doesn't start from scratch.

A few rules keep the recommendations grounded instead of reading like a generic top-10 blog post:

- **Start with the local platform.** Every search starts on Google Maps for ratings, review counts, current hours, and logistics, then pairs with whichever platform locals actually use—Tabelog in Japan, Wongnai in Thailand, and local dining guides or city subreddits in the US. Where the Michelin Guide covers the region, each candidate is checked on Michelin's own site (`★`, `Bib`, or `Listed`), purely as a label—it never reorders the list.
- **Show the full ranked list first.** All dining research starts from the platform's ranking sorted by rating. The agent doesn't silently drop or reorder a restaurant for price, counter-only seating, booking difficulty, or the current route—a great meal is worth shifting the day for. Those constraints go in columns instead.
- **Local food first, and what to order.** Deep notes open with what locals actually eat in that area and the top spots for each regional dish, leaning toward long-standing local shops over national chains. For each pick, the agent opens the restaurant's own page (never copying scores off search results) and reads recent reviews to pull out the signature dishes diners actually praise, along with real hours, closing days, and booking rules for the trip's dates.

Output comes in two levels. For the main plan, the **Dining Guide** gets a short preliminary shortlist per meal: one strong pick and one or two backups, each with what to order, a direct map link, and any deal-breaker (last order, queue, or booking lead time). When I ask to *"dive in more"*, the agent writes a full ranked note in `Research/` (made-up example for Day 2 dinner in Jackson):

| Rank | Restaurant | Area · drive | Type | Hours | Booking | Score (reviews) | What to order |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Teton Hearth (example) | Town Square · 5 min | Regional American | 5:00–9:30 PM (closed Tue) | OpenTable, 30d out | 4.7 (1,420) | Elk ragu, charred trout |
| 2 | Valley Osteria (example) | West Jackson · 10 min | Italian | 5:30–10:00 PM | Resy, 14d out | 4.6 (890) | Handmade tajarin, tiramisu |
| 3 | Pine & Dough (example) | Town Square · 6 min | Wood-fired pizza | 11:30 AM–9:00 PM | Walk-in only | 4.5 (1,150) | Wild mushroom pie (backup if late) |

Like flights and hotels, food research is strictly read-only: neither the travel agent nor the food specialist agent calls a restaurant or reserves a table. Anything that needs a booking lands in Todo, with the link, lead time, and party size ready to book by hand or hand to a booking agent after I approve.

**Unused points and card perks:** In `Projects/Credit Cards Usage/`, I keep notes tracking my cards, annual travel credits, free-night certificates, and points, along with their expiry dates. When the travel agent compares flights, hotels, or rental cars, it reads those notes and tries to put unused points and expiring perks to work where they fit—or flags when one is better saved for another trip—so nothing goes to waste. I still make the final call before anything gets redeemed.

All three workflows share the same browser rules: read only, never sign in, book, or enter payment details unless I ask, stop at a CAPTCHA, and record every price with a source link and an `as of` date.

---

## 6. What a Trip Looks Like

Here's the top of the made-up example trip's main plan:

```markdown
---
tags:
  - trip-planning
  - todo
status: planning
---
## Summary

- Yellowstone & Grand Teton, Sat Sep 11 – Sun Sep 19, 2027 (9 days).
- PTO: 5 days (Mon–Fri); both weekends are free.
- Route: fly into Jackson, two nights in Grand Teton, five nights around
  Yellowstone's loop, fly home from Bozeman.
- Lodging: Hyatt where it fits the route; park lodges inside Yellowstone
  to cut drive time. Assumed — confirm at booking.
- Pacing: one marquee hike per day, early; scenic drives in the afternoon.
- Risks: early-season snow on high roads, wildlife traffic jams.

## Todo

### Bookings
- [ ] Book flights (see Flights & Hotels) 📅 2027-03-01
- [ ] Book park lodge nights 3–5 (see Flights & Hotels)

### Re-verification
- [ ] T−1 month: re-check road status and closures 🛫 2027-08-11
- [ ] T−1 week: pull the weather forecast into Practical Notes 🛫 2027-09-04
```

Dates come in two flavors, and the difference matters: `📅` is a real deadline, `🛫` hides a task until the day it becomes relevant. The re-verification items stay out of my daily view until their week comes around.

---

## 7. During the Trip: The Daily Brief

While travelling, the agent writes tomorrow's brief every evening, after the evening forecast update: `Daily/Day N — Ddd Mmm D Brief.md` with the restaurant picks and checks, plus a matching large-print HTML page made from `Daily Brief Template.html`. The page has four parts:

- **Weather:** morning, afternoon, and night cards with the temperature, feels-like, and rain chance.
- **Where to go:** a simple route drawing and roughly where to be in the morning, midday, afternoon, and evening.
- **Local food:** three or four local dishes worth trying, with a drawing each. No restaurant names.
- **Tonight:** one line.

The template draws everything as inline SVG, with no external images, fonts, or scripts, so the page works offline.

---

## 8. Sample Prompts

Because the rules are in files, the prompt that starts a new trip is short:

```text
Plan a 9-day trip to Yellowstone and Grand Teton in mid-September 2027.
```

The agent reads `Projects/Travel/AGENTS.md`, which sends it to Travel Rules and the workflow. It asks only about missing essentials that change the plan, and states its other assumptions in the note.

If you use the same files with a general-purpose agent, such as Claude Code started in the vault, spell out the contract once:

```text
Plan a new trip: Yellowstone and Grand Teton, 9 days in mid-September 2027, two adults.

1. Read Projects/Travel/AGENTS.md first and load the notes it says to load for
   creating a trip (Travel Rules, Trip Planning Workflow, Company Holidays).
2. Search Archive/Travel/ for past trips nearby and reuse what fits.
3. Create Projects/Travel/Yellowstone & Grand Teton 2027/ with the main Trip Plan
   and the standard sub-notes, following the workflow's structure.
4. Research flights with the Flight Research Workflow and hotels with the Hotel
   Research Workflow (Hyatt first, then Marriott). Read only; don't sign in or book.
5. Put every booking, deadline, and open decision in the plan's Todo, with 📅 for
   real deadlines and 🛫 for re-verification dates.
6. Give load-bearing facts a source and an "as of" date. Mark anything you can't
   confirm "Assumed — confirm at booking".
7. Run the workflow's final self-check and tell me what failed or is still open.
```

Follow-ups stay just as short, because each one maps to a section of a workflow:

```text
Find flight options for those dates and compare one day earlier and later.
Check Hyatt and Marriott near Old Faithful for nights 3–5, points vs cash.
Dive in more on dinner options near Jackson for Day 2.
Write tomorrow's brief.
```

---

## What I Learned

- **Write rules, not prompts.** Anything I said twice became a line in Travel Rules or the workflow. Prompts got shorter as the files got longer.
- **One fact, one note.** The Owns section stops the classic failure where the flight time in the itinerary and the one in the booking note disagree.
- **Make preferences checkable.** "No wake-ups before 5:00 AM" and "1 hour 15 minutes per sit-down meal" can be verified in a self-check. "Relaxed pace" can't.
- **Label uncertainty.** `Assumed — confirm at booking` and `as of YYYY-MM-DD` make it obvious which parts of a plan still need a human.
- **Keep the agent read-only on the outside world.** It researches and writes notes, and every booking lands in the Todo list. For now I make most bookings myself by hand; a booking agent handles a few, and only after I approve.

---

*Header photo by [Charlotte Noelle](https://unsplash.com/@charlottenoelle_) on [Unsplash](https://unsplash.com/photos/black-dslr-camera-near-passport-98WPMlTl5xo).*
