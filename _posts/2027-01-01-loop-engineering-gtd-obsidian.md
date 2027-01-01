---
layout: post
title: "GTD Was Always a Loop. Now Agents Run It."
date: '2027-01-01 00:00:00 +0000'
lang: en
locale: en_US
ref: loop-engineering-gtd-obsidian
slug: loop-engineering-gtd-obsidian
permalink: "/loop-engineering-gtd-obsidian/"
author: Varokas Panusuwan
tags: [ai-agents, obsidian, gtd]
feature_image: https://images.unsplash.com/photo-1742480258060-78e4be26bfe0?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixlib=rb-4.1.0&q=80&w=2000
image: https://images.unsplash.com/photo-1742480258060-78e4be26bfe0?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixlib=rb-4.1.0&q=80&w=2000
visibility: public
mermaid: true
---

After writing about [running GTD in Obsidian with a team of AI agents](https://www.varokas.com/gtd-obsidian-tasks/), I started reading about **loop engineering**: how software teams keep coding agents reliable without babysitting them. The surprise was how familiar it looked. **Getting Things Done (GTD) is already two loops. It just takes a lot of manual work to keep them turning.**

If you've tried GTD, you know both. The daily loop clears the inbox and shows what matters today. The weekly loop catches stalled projects and forgotten waits. My agents already ran most of the daily loop, but the to-dos still piled up. Nothing tagged them or moved them along, so I was the one checking and ticking off every line.

Loop engineering has a nice answer for that: **let agents work the queue, under my direction.** I say yes to a to-do, an agent prepares it, the result gets checked, and a tag on the line tells me where it stands. On the very first morning, the agents suggested three tasks. I said yes to two and no to one, and the vault checker found one thing to fix.

---

## How It Works

Here's the whole setup in one picture:

```mermaid
graph TD
    In["Inbox, email,<br>calendars"] --> Brief["Daily: briefing<br>+ vault checker<br>+ repeating jobs"]
    Brief -- "suggests tasks<br>to prepare" --> Me["Me<br>(decide,<br>approve)"]
    Me -- "yes, or my own<br>#ai-ready tag" --> Prep["Prep loop:<br>twice a day"]
    Prep --> Check["Second check<br>(costly mistakes<br>only)"]
    Check --> Me
    Me -- "decisions,<br>ticked tasks" --> Vault["Obsidian vault"]
    Vault --> Week["Weekly: one run,<br>one summary,<br>one fix"]
    Week --> Me
    Vault -- "next<br>morning" --> Brief
```

Notice that everything passes through me. Agents scan, check, suggest and prepare. I decide.

---

## 1. A Quick GTD Primer

New to GTD? Here's the short version. (If you know it already, skip to section 2.)

David Allen's idea is simple: get every commitment out of your head and into a system you trust. It takes five steps:

- **Capture.** Every loose task or idea goes into one Inbox.
- **Clarify.** Decide what each one is: a next step, a project, a wait, a someday idea, reference, or trash.
- **Organize.** Put it where it belongs, with honest dates. In my vault, `🛫` hides a task until a day, and `📅` is only for real deadlines.
- **Reflect.** Review the lists daily and weekly, so you can keep trusting them.
- **Engage.** Pick from a clean list and do the work.

**Reflect** is where both loops live, and it's the step that takes the most manual work:

| | Daily check | Weekly review |
|---|---|---|
| **Looks at** | Inbox, today's calendar, recent email, what is due or back from hold, each project's next step | Every project's next few steps, what is stuck, overdue waits, someday ideas, expiring decisions |
| **Asks** | What needs me today? | What is quietly going wrong? |

One more term: a **project** is anything with more than one step. So a trip is a project too. A weekend at the coast has its own to-dos (compare cabins, book one) and gets the same two checks as replacing the water heater.

---

## 2. Loop Engineering vs. GTD

Put the two side by side and they match almost part for part:

| Loop engineering | GTD |
|---|---|
| Issue queue | Inbox and task lists |
| Triage | Clarify |
| Small, well-scoped issue | Next action |
| Acceptance criteria | A project's desired outcome |
| Blocked issue | Waiting For list |
| Backlog | Someday/Maybe list |
| Scheduled job | Tickler: a reminder that returns on its day |
| Inner loop | Daily check |
| Outer loop | Weekly review |

**So what's different? How much of it you do by hand.** In plain GTD, I start every check and read every list myself. Loop engineering hands that work to scripts and agents on a schedule. Here's what I borrowed:

| Loop engineering adds | With GTD alone | In my vault |
|---|---|---|
| Local CI | I hunt for broken dates and stalled projects | Vault checker (section 3) |
| Worker loop | To-dos pile up until I get to them | Prep loop (section 4) |
| A permanent fix for repeated friction | I clean up by hand each time | One suggested fix a week (section 5) |
| Code review | I check the results myself | Second check by another agent (section 6) |
| Heartbeat | I remember to look | A message every day (section 6) |
| Noise suppression | I remember what I settled | A table of settled decisions, each with an end date |

**The bigger change is who works the list.** Every to-do I hand over is now:

- **Approved.** An agent suggests it or I pick it. Nothing starts without my yes.
- **Tagged.** The line shows whether an agent is on it, the result is ready, or it needs my answer.
- **Checked.** The orchestrator makes sure the result answers the task. If a mistake would be expensive, a second agent checks it too.

So I set the direction and make the final call, and the agents do the legwork in between.

---

## 3. A Vault Checker (Local CI)

Let's start with the least exciting part, and the one I'd build first.

Spotting a broken GTD rule used to depend on an agent happening to notice it. Claude Code's docs draw a line that helped me here: instructions in a prompt are advice, while scripts and hooks run the same way every time.

So I moved the rules into a small read-only Python script. It looks for eight things:

- **Dates that disagree:** the text says "no deadline", but the task has one.
- **A date marker without a valid date.**
- **Ticked in a briefing, still open in its note.**
- **A wait with no nudge date.**
- **A project with no open task.**
- **Tasks hidden from my to-do views,** because the note lacks its tag.
- **A decision past its end date.**
- **An inbox that wasn't emptied.**

Here are four of them on a small example vault:

```text
$ python3 vault_check.py --vault ./Vault --tag todo \
    --decisions Agents/Decisions.md --briefings Agents/Briefings

**Vault check** (8 to fix, 8 new)
- [ ] 🆕 Dates that disagree: Order drain pan, no deadline 📅 2027-01-30: says no deadline, but has 📅 2027-01-30 — `Projects/Home/Water Heater:7` `vc-0feeec`
- [ ] 🆕 Waiting with no nudge date: Waiting on installer quote — `Projects/Home/Water Heater:11` `vc-067da7`
- [ ] 🆕 Project with no open task: Home/Garage Shelf — `Projects/Home/Garage Shelf` `vc-fcad2f`
- [ ] 🆕 Decision past its end date: Old thermostat: keep it for now (until 2027-01-10) — `Agents/Decisions:4` `vc-54d37e`
```

Three small things make it easy to live with:

- **Stable ids.** A finding keeps its id until the task's text changes, so tomorrow's run only points out what is new.
- **Muting is a decision.** If a finding is fine as it is, its id goes into the decisions table and it stays quiet.
- **It never edits, and it never fakes a pass.** If it can't run, it exits with code 2, and the briefing says "did not run", never "clean".

It's quick, too: about 0.1 seconds on my real vault.

---

## 4. A Prep Loop I Opt Into

Now for the part that does real work.

In software, a worker loop picks up issues labeled `ai-ready` and opens a draft PR. It doesn't merge. Mine does the same with to-do lines:

```markdown
- [ ] Compare 50-gallon tank water heater installers #ai-ready 📅 2027-01-22
```

From there, the tag tells me where the task stands:

| Tag | Meaning |
|---|---|
| `#ai-ready` | I want this prepared. Only I decide that. |
| `#ai-working` | An agent is on it |
| `#ai-prepped` | The result is linked on the task line |
| `#ai-blocked` | It needs one answer from me |

Twice a day, the orchestrator hands each tagged task to the agent that fits. That agent saves its result as a new note, the orchestrator checks that it really answers the task, and the line turns into this:

```markdown
- [ ] Compare 50-gallon tank water heater installers ([[Research/Water heater installers|prep 2027-01-14]]) #ai-prepped 📅 2027-01-22
```

**The agents suggest the work.** I don't have to go looking for tasks to hand over. Every morning the orchestrator suggests up to five that one agent could finish by looking up, comparing or drafting:

```text
Ready to prep:
1. [Water Heater] Compare 50-gallon tank water heater installers: Research agent brings back a short comparison with a recommendation.
Say yes, or a number, to tag it for the next prep run.
```

My part is one short reply:

| My answer | What happens |
|---|---|
| Yes, or a number | The task gets the tag, and the next run picks it up |
| "Start it now" | Work starts right away |
| No | Not suggested again for 30 days: a new row in the decisions table |
| Nothing | Nothing starts. Silence is never a yes |

**A script owns the state.** Agents never edit tags by hand. A script changes that one line, and it says no to steps that make no sense:

```text
$ python3 prep_queue.py --vault ./Vault --set ai-9dc8c0 prepped --link "Research/Water heater installers"
prep_queue: ai-9dc8c0: can't go from ready to prepped. Nothing was changed.
```

**The limits are small on purpose:**

- At most two tasks per run and three per day.
- At most five suggestions a day, and none while five or more results or questions wait for me. My attention is the bottleneck, so it sets the pace.
- Prepare only: no booking, paying, sending or filling in forms. A draft email is just text in a note.
- My OK on a result isn't an OK for the action. Booking, paying or sending asks me again.

**Stuck means stop.** If a missing preference would change the result, the agent asks me one question with two options, like "Include haul-away of the old unit, or unit and installation only?" Guessing wastes a run, and an open-ended question wastes my morning.

---

## 5. One Weekly Run (Outer Loop)

The daily loop keeps things moving. The weekly one steps back and looks at the whole picture.

Each agent used to have its own weekly schedule. Now the orchestrator starts every weekly job on Sunday, does the GTD review itself and sends me one summary. It covers:

- every active project, with its next two or three steps;
- waits past their nudge date, plus holds and deadlines in the next 7 days;
- someday ideas due for another look, and decisions about to expire;
- **one repeated annoyance, with one suggested permanent fix.**

That last line is the real outer loop: it's there to make the setup a little better every week. The fix can be a row in the decisions table, a hold date, a new check, or a rule. I pick.

**Stuck projects come first.** A project is stuck when it has no open step, its first step hasn't moved for 14 days, or it depends on a wait past its nudge date. Each one comes with the reason and one way out: a smaller first step, an agent that can prepare it, a hold date, pausing, or archiving. So if the coast weekend still says "compare cabins" two weeks later, it moves to the top, perhaps with a suggestion to let an agent do the comparing.

**The review sets priorities. It starts no work.** It suggests a new order and which steps to hand to agents. Whatever I pick gets the tag and starts in the next morning's prep run.

**Rarer jobs live in a list, not on my calendar.** Monthly, quarterly and yearly jobs are one CSV block in a Markdown note. Each morning a script reads it, does the date math and tells the orchestrator what to start or chase. A job only counts as done with proof: a link to its result, or a line saying what was checked.

---

## 6. Making the Output Trustworthy

None of this helps if I can't trust what comes back. A few rules take care of that.

**Maker and checker.** When a mistake would be expensive (money, tax or health), a second agent checks the result before I see it. The author never checks its own work. The checker opens the sources and answers one of three ways:

- **Pass.**
- **Fix,** with a numbered list. The author gets one round.
- **Disagree.** I get both views, and the orchestrator doesn't pick a side.

If the checker doesn't answer in about 12 hours, the result still reaches me, marked "not checked yet". And it does catch things: one of the first results to go through came back as Fix, and the author corrected it.

**Silence means something broke.** The old rule was to send nothing when nothing needed me. The trouble is that a quiet day then looks exactly like a crashed job. So now a message comes every day, and it says "all clear" only if every check ran and nothing needs me.

**The message has a backup.** If the morning briefing is missing when the next run starts, that run builds it without the calendar and email part, and says so.

---

## What I Learned

If you want to try this yourself, here's what I'd pass on:

- **Scripts do dates, limits and state. The model does judgment and wording.** Anything with one right answer belongs in a script.
- **A script can only count what it sees.** On the first morning, one task I said yes to went straight to a specialist agent. It never got its tag, so it didn't count toward the daily limit. That step was only an instruction, and instructions can be skipped.
- **"Could not run" must never look like "nothing to do".** That one rule shaped the exit codes, the briefing and the daily message.
- **Keep one place per fact.** The schedule is in the scheduler, the steps are in the notes, and the state is on the task line.
- **Let the agent that must follow a rule try it and tell you the gaps.** The orchestrator tried the new suggestion rule right away and found five. The best one: a suggested task could be cleared out of the Inbox before its result came back, taking the tag with it.
- **Earn trust before you automate.** Get the read-only parts right first, then add a loop that does work, and keep it opt-in. Agents propose the work. I still own the decision.

---

*Header photo by [Raymond Yeung](https://unsplash.com/@optiny) on [Unsplash](https://unsplash.com/photos/miniature-train-set-with-detailed-landscape-rNOwodoejTc).*
