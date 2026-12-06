---
layout: post
title: GTD in Obsidian with the Tasks Plugin
date: '2026-12-06 00:00:00 +0000'
slug: gtd-obsidian-tasks
permalink: "/gtd-obsidian-tasks/"
author: Varokas Panusuwan
tags: [obsidian, gtd, ai-agents]
feature_image: https://images.unsplash.com/photo-1754039985008-a15410211b67?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixlib=rb-4.0.3&q=80&w=2000
image: https://images.unsplash.com/photo-1754039985008-a15410211b67?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixlib=rb-4.0.3&q=80&w=2000
visibility: public
mermaid: true
---

My Obsidian vault runs a Getting Things Done (GTD) to-do system: capture in the Inbox, keep next actions inside each project, use dates to hide things until they matter, and park paused projects in Someday. The Obsidian Tasks plugin shows it all in one place.

Three AI agents do most of the upkeep. **Kate** captures things and ticks them off, **Claudia** builds a morning briefing from the same queries I read, and **Writer** files and archives notes. The system itself is only folders, Markdown checkboxes, and one plugin, so you can run it by hand first and add agents later.

The end result is one note, `Tasks.md`, read top to bottom: **To sort → Due in the next 7 days → Now → Waiting for → On hold**.

---

## How It Works

```mermaid
graph TD
    Me["Me"] -- "quick to-do or idea" --> Kate["Kate"]
    Kate -- "one-liner" --> QC["Inbox/<br>Quick capture.md"]
    Kate -- "longer note" --> IN["Inbox/<br>new note"]
    QC --> Claudia["Claudia:<br>morning briefing"]
    IN --> Claudia
    Claudia -- "proposes a home,<br>I approve" --> Writer["Writer"]
    Writer --> P["Projects/<br>Next actions"]
    Writer --> S["Someday/<br>revisit date"]
    Writer --> A["Archive/"]
    P -- "ticked off" --> Done["Done section"]
```

Everything lands in the Inbox. Once a day each item gets a home: a line in a project, a paused project in Someday, reference material in its folder, or the Archive. The Inbox ends each day empty.

---

## A Typical Day with Kate and Claudia

Before the details, here's what a normal day looks like from my side. The tasks, notes, and dates are made up, but the formats are the real ones; the rest of the post explains each piece.

**Capture.** I text Kate the moment something comes up:

```text
Me:    Get quotes for the water heater by mid-January.
Kate:  Noted.
```

One new line lands in `Inbox/Quick capture.md`. "By mid-January" is a real deadline, so it gets `📅`:

```markdown
- [ ] Get water heater quotes 📅 2027-01-15
```

**Morning briefing.** Claudia's saved briefing note sorts the Inbox and reviews every project. An excerpt:

```markdown
**⏫ Top priorities** (nothing overdue or due in the next 4 days)
1. ⏫ **Finish the blog draft** No deadline. Source: *Blog post note*. Owner: you.

**Inbox — sort first**
- [ ] "Get water heater quotes 📅 2027-01-15" — single task → *Water Heater*, Next actions. Owner: Writer.
- [ ] *Article about backups* — material → Archive/Dev. Owner: Writer.
(Approve all, or change items; everything gets classified today.)

**Projects**
- [ ] ⚠️ **Old side project:** no clear next action — suggested: archive.
- **Someday:** Garden redesign, next revisit 2027-03-01.
```

I open the full note only when I want to dig in. Most mornings, Kate's short version is enough:

```text
Kate:  Morning. Two Inbox items to sort, and the water heater quotes are due
       Friday. Top of the list is still the blog draft. Full briefing is in
       Daily Briefing 2027-01-12.
Me:    Approve all. Archive the side project.
```

Claudia sends the approved moves to Writer. The quote task moves under the Water Heater project's `## Next actions`, the article moves to its folder, and the Inbox is empty again.

**Tick-off.** A few days later:

```text
Me:    Quotes are in.
Kate:  Ticked off.
```

The line in the project note becomes:

```markdown
- [x] Get water heater quotes 📅 2027-01-15 ✅ 2027-01-14
```

**"What's next?"** Kate answers from today's briefing in a sentence or two: the urgent items first, then Claudia's top picks.

```text
Me:    What's next?
Kate:  Nothing's due in the next few days. I'd finish the blog draft, then book
       the installer.
```

**Bigger asks go up.** Anything that needs research or several agents, Kate hands to Claudia instead of trying to do it herself:

```text
Me:    Compare tankless and tank water heaters and plan the swap.
Kate:  That one needs the whole team. I've handed it to Claudia.
```

---

## 1. The Layout

Each GTD bucket maps to one place in the vault:

| GTD bucket | Where in the vault |
| --- | --- |
| Capture | `Inbox/` (longer things as their own note) |
| One-line to-dos | `Inbox/Quick capture.md` |
| Active work | `Projects/`, where each project lists its own to-dos |
| Paused projects | `Someday/`, with `revisit: YYYY-MM-DD` in the frontmatter |
| Done | `Archive/` |
| Fixed appointments | The calendar, not the vault |

On disk it looks like this. The `.base` files are Obsidian [Bases](https://obsidian.md/help/bases): a small YAML file that shows matching notes as a live table, like a saved database view.

```text
Vault/
├── AGENTS.md            # rules every agent reads first
├── GTD.md               # how this system works
├── Tasks.md             # the daily view
├── Inbox.base           # Inbox notes, newest first
├── Someday.base         # paused projects by revisit date
├── Inbox/
│   ├── AGENTS.md
│   └── Quick capture.md
├── Projects/
│   ├── AGENTS.md
│   └── <Domain>/
│       ├── AGENTS.md    # optional: scope and rules for this domain
│       └── <Project>.md
├── Someday/
│   ├── AGENTS.md
│   └── <Paused project>.md
├── Archive/
└── Agents/              # one folder per AI agent
```

`Projects/` is split into domains such as home, work, or a side project. A small project is one note. A bigger one gets its own folder with the main note plus quotes, research, and attachments.

The calendar is the GTD "hard landscape": it holds only commitments tied to a time or a day, like meetings, flights, and appointments. Flexible to-dos stay in the vault and never go on the calendar as fake appointments.

---

## 2. Every Folder Explains Itself: AGENTS.md

Each top-level folder, and any domain with its own rules, has an `AGENTS.md`. An agent (or I) reads every `AGENTS.md` from the root down to the folder it's about to touch. A closer file can make the rules more specific, but it can't weaken the root's privacy or preservation rules.

They all use the same few headings, and leave out the ones that would be empty:

- **Scope**: what belongs in this folder.
- **Load When**: which extra notes to read, and only when a condition applies. This keeps agents from reading the whole vault.
- **Local Rules**: the folder's own conventions.
- **Owns**: which note is the single source of truth for which fact.
- **Done When**: what to check before calling a change finished.

`Someday/AGENTS.md` is a good small example:

```markdown
# Someday — Agent Context

## Scope

Deferred or someday-maybe projects: intentionally not active, not finished.

## Local Rules

- Each item is a note, or a folder when it already has research notes.
- Frontmatter: optional `revisit: YYYY-MM-DD`, the tickler date.
- Activate: move the item to the right `Projects/<domain>/` and remove `revisit`.
- Drop: move it to `Archive/`.
- Defer again: change `revisit`.
- Moves only with user approval. Writer does moves on request.
```

A domain folder uses the same headings for its own rules. `Projects/Travel/AGENTS.md`, trimmed:

```markdown
# Travel — Agent Context

## Scope

Active trip plans, booking records, destination research, and trip-specific checklists.

Owner: Travel Agent. Other agents ask the owner before changing anything here.

## Load When

- Creating or materially revising a trip: Travel Rules and Trip Planning Workflow.
- Choosing dates or computing PTO: Company Holidays.
- A small update: the main plan, owning sub-note, and relevant guidance sections only.

## Owns

- Travel Rules owns traveler preferences, timing constraints, and packing quantities.
- The main plan owns summary, master Todo list, itinerary, and links; each booking
  detail belongs to its designated sub-note.
```

**Load When** keeps a small edit cheap: fixing one flight time doesn't make the agent read the whole planning workflow.

`Inbox/AGENTS.md` sorts every capture into one of three kinds, and each kind has its own destination:

- **Instruction**: an ask like "plan X" or "research Y". It goes to the project folder that owns it.
- **Material**: information to keep. It goes to an existing note or the best current folder.
- **Deferred**: something I decided not to do now. It goes to `Someday/` with a revisit date.

When a folder belongs to one agent, its `AGENTS.md` starts with an owner line:

```text
Owner: <agent>. Other agents ask the owner before changing anything here; Writer edits only at the owner's request.
```

Claude Code reads `CLAUDE.md`, not `AGENTS.md`, so the root and each top-level folder also have a one-line `CLAUDE.md` that imports the other file:

```text
@AGENTS.md
```

---

## 3. Anatomy of a Project Note

A project note with real to-dos carries the `todo` tag and three sections. The example below is made up:

```markdown
---
tags:
  - todo
---
Replace the water heater before winter.

## Next actions
- [ ] Get three quotes 📅 2027-01-15
- [ ] Book the install 🛫 2027-01-16

## Waiting for
- [ ] Waiting on plumber: quote for the tankless option 🛫 2027-01-08

## Done
- [x] Measure the closet ✅ 2027-01-02
```

- **Next actions**: the first ready line is the project's next action. That's the line the briefing shows for the project.
- **Waiting for**: one line per thing I'm waiting on, as `Waiting on <who>: <what> 🛫 <nudge date>`. The start date is when to chase it.
- **Done**: finished lines move here.

Only tagged notes appear in the to-do views. Nested tags like `todo/home` count too. Reference checklists such as a packing list stay untagged, so their checkboxes never show up as to-dos. The briefing lists untagged notes that still have open lines, so nothing disappears silently.

A folder project can put a live query in its main note that covers every note in the folder:

{% raw %}
````markdown
```tasks
not done
folder includes {{query.file.folder}}
```
````
{% endraw %}

---

## 4. Start Dates vs. Real Deadlines

Every line uses the [Tasks emoji format](https://publish.obsidian.md/tasks/Reference/Task+Formats/Tasks+Emoji+Format), and dates are always `YYYY-MM-DD`:

| Marker | Meaning |
| --- | --- |
| `🛫 2027-01-16` | Start / hold until. The task is hidden from **Now** before this date. |
| `📅 2027-01-15` | A real deadline, and only a real deadline. |
| `✅ 2027-01-02` | The date it was done (optional). |
| `⏫` | One of my top two or three items. It shows up every day until done, unless it has a future `🛫`. |

The rule that makes this work: **never use `📅` as a fake do-date.** If I say "hold this until March", the line gets `🛫 2027-03-01`. A due date then always means a real cutoff, so the "Due in the next 7 days" list stays short and honest.

The hiding works because of how Tasks treats start dates. Per the [Tasks filter docs](https://publish.obsidian.md/tasks/Queries/Filters): "When filtering queries by start date, the result will include tasks without a start date." So the **Now** query, `starts before tomorrow`, shows every undated task plus every task whose start date has come. A `🛫` in the future is the only thing that takes a line out of view, which is exactly what a hold should do.

Tasks also has a scheduled date (`⏳`). I don't use it; start and due cover everything.

---

## 5. Someday Notes with Revisit Dates

A paused project is a note in `Someday/` with one frontmatter field:

```yaml
---
revisit: 2027-03-01
---
```

`Someday.base` (an Obsidian Bases view) lists these by revisit date and has a second view for the ones that are due:

```yaml
filters:
  and:
    - file.inFolder("Someday")
    - file.ext == "md"
    - not:
        - file.basename == "AGENTS"
        - file.basename == "CLAUDE"
views:
  - type: table
    name: By revisit date
    order:
      - file.name
      - revisit
    sort:
      - property: revisit
        direction: ASC
  - type: table
    name: Due for revisit
    filters:
      and:
        - revisit <= today()
    order:
      - file.name
      - revisit
    sort:
      - property: revisit
        direction: ASC
```

On or after the revisit date, the morning briefing asks one question: activate, defer to a new date, or archive? Activating moves the note to the right `Projects/` domain and removes `revisit`. Deferring changes the date. Archiving moves it to `Archive/`. Once a month, the briefing also lists Someday items with no revisit date so they don't rot.

Someday notes are never flagged for a missing next action. Being paused is the point.

---

## 6. The Daily View: Tasks.md

`Tasks.md` is five queries in a fixed order. Every project query shares the same first three lines: open tasks, under `Projects/`, in notes tagged `todo`:

````markdown
## To sort

```tasks
not done
path includes Inbox/Quick capture
```

## Due in the next 7 days

```tasks
not done
path includes Projects
filter by function (task.file.property('tags') ?? []).some(t => String(t).replace(/^#/, '').toLowerCase().split('/')[0] === 'todo')
due before in 8 days
sort by due
```

## Now

```tasks
not done
path includes Projects
filter by function (task.file.property('tags') ?? []).some(t => String(t).replace(/^#/, '').toLowerCase().split('/')[0] === 'todo')
starts before tomorrow
description does not include Waiting on
sort by due
group by filename
```

## Waiting for

```tasks
not done
path includes Projects
filter by function (task.file.property('tags') ?? []).some(t => String(t).replace(/^#/, '').toLowerCase().split('/')[0] === 'todo')
description includes Waiting on
sort by start
```

## On hold

```tasks
not done
path includes Projects
filter by function (task.file.property('tags') ?? []).some(t => String(t).replace(/^#/, '').toLowerCase().split('/')[0] === 'todo')
starts after today
sort by start
```
````

Under **To sort**, the note also embeds the `Inbox.base` view, so Inbox notes show up next to the one-liners. The `filter by function` line reads each note's `tags` property, drops a leading `#`, and keeps the note if the first part of any tag is `todo`. That's how `todo/home` counts and an untagged checklist doesn't.

The daily routine is short: clear **To sort**, handle anything **Due**, then pick from **Now**. Once a week, glance at **On hold** and `Someday.base`.

---

## 7. The Per-Device Gotcha: Enable Custom Searches

That `filter by function` line is JavaScript, and [since Tasks 8.0.0, JavaScript in Tasks queries is disabled by default](https://publish.obsidian.md/tasks/Scripting/JavaScript+in+Tasks+Queries). Turn it on in:

**Settings → Tasks → Searches → Enable custom searches**

Then do it again on every device. The docs say: "This setting is stored on this device only. If you sync this vault to other devices, you must enable the setting separately on each device." In my setup that means turning it on separately on the Mac and on the iPhone.

The trade-off: with it on, any Tasks query in the vault can run code. Keep it on only while you trust everything in the vault, including synced or copied files.

To install Tasks (by Clare Macrae and Ilyas Landikov; free, works on Mac and iOS): **Settings → Community plugins** → turn off Restricted mode → **Browse** → search "Tasks" → **Install** → **Enable**. Keep the default emoji date format.

---

## 8. The Agents: Kate, Claudia, and Writer

The agents follow the same files I do. Each has a narrow job and a short list of what it may write.

### Kate: capture, tick-offs, and "what's next?"

Kate is the quick front door. When I message her a one-line to-do, she appends it to `Inbox/Quick capture.md` as `- [ ] <text>`, adding `🛫` for "hold until X" and `📅` for a real deadline. Anything longer, like an idea or a pasted email, becomes its own note in `Inbox/`. She never files things out of the Inbox herself.

To tick something off, she finds the matching open line, changes `- [ ]` to `- [x]`, and adds `✅` with today's date. She changes nothing else in the note. For "what's next?", she answers read-only from today's briefing and the to-do scan in a line or two. Anything bigger she hands to Claudia.

### Claudia: the morning briefing and orchestration

Claudia is the orchestrator. She delegates work to the right agent and tracks it, and she's read-only on the vault. Her only writes are new Inbox notes and her own briefing notes.

Every morning her briefing:

- runs the to-do scan and applies the date rules: hide future `🛫`, flag `🛫` = today as "Resurfaced today", and rank overdue and due-soon `📅` items;
- lists every Inbox item with its kind (instruction, material, deferred, done) and a proposed destination for me to approve;
- reviews every project for a clear next action, and flags projects that have none or look finished (she suggests archiving; I decide);
- brings back Someday items whose revisit date has come;
- adds the day's schedule, which she gets from my calendar agent.

The full briefing is saved as a note. Only the urgent slice reaches me: overdue items, anything due within four days, things resurfacing today, and the `⏫` items. Kate turns that into a three-to-five-line morning message. Everything further out stays quiet until it's close.

### Writer: filing, moving, and archiving

Writer edits vault notes only on request. After I approve the Inbox list, Writer does the moves: a task becomes a `- [ ]` line under the right project's `## Next actions`, a paused project goes to `Someday/` with its revisit date, and finished or obsolete notes go to `Archive/`. Before touching a folder that has an owner, Writer asks that owner agent first. After any move or rename, Writer searches for the old path and fixes the links.

The [typical day](#a-typical-day-with-kate-and-claudia) near the top shows all three working together.

### Other specialists

Kate, Claudia, and Writer aren't the whole team. Specialist agents handle their own areas: a **food research agent** finds restaurants, a **health research agent** handles health questions and owns that folder's task lines, and **BB** audits transactions every week and leaves a report that Claudia summarizes in the briefing. They follow the same rules as everyone else (owner lines, dates on the task line, the note as the source of truth), but each one is a job for another post.

### How the agents read tasks without reading the vault

No agent reads every file. One ripgrep search pulls only the open lines, with file and line number:

```bash
rg -n '^\s*- \[ \] ' Projects "Inbox/Quick capture.md"
```

A small script then filters those lines by `🛫` and `📅` against today, keeps the first ready line under each project's "Next actions", and reads the `revisit:` field in `Someday/`. A second search finds the `⏫` items:

```bash
rg -n '^\s*- \[ \] .*⏫' Projects "Inbox/Quick capture.md"
```

Both run in well under a tenth of a second on my vault.

The note is always the single source of truth. Dates live on the task line, never in an agent's memory. If I tell an agent "hold this until Friday", the note's owner writes `🛫` on that line, so the hold survives chat resets and shows up in Obsidian like any other.

---

## Gotchas

- **Enable custom searches on every device**, or the tag filter in the project queries won't work there.
- **Tag project notes `todo`.** An untagged note's checkboxes don't show up in the views.
- **`📅` means deadline.** As soon as you use it as a do-date, "Due in the next 7 days" fills with noise and stops meaning anything.
- **Start filters include undated tasks.** That's what makes **Now** work. Unverified — whether the **On hold** query (`starts after today`) also lists undated tasks; if it does, adding `has start date` should fix it, as the [filter docs](https://publish.obsidian.md/tasks/Queries/Filters) suggest for start-date queries.
- Unverified — whether `due before in 8 days` skips tasks with no due date. The Tasks docs don't say.
- Unverified — iOS needs Obsidian 1.13.1 or newer for this setup (from my setup notes; not checked against Obsidian's release notes).
- **`Quick capture.md` stays in the Inbox.** Only its lines move out, and the file should be empty at the end of each day.

---

That's the whole system: four folders, one note per project with three sections, two date markers used strictly, and one daily view. The agents only make the upkeep cheaper. They follow the same rules, so I can still work the list by hand when I want to.
