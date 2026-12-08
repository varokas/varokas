---
layout: post
title: Designing Scalable OpenBot Agents on an Obsidian Vault
date: '2026-12-08 00:00:00 +0000'
lang: en
locale: en_US
ref: scalable-openbot-agents
slug: scalable-openbot-agents
permalink: "/scalable-openbot-agents/"
author: Varokas Panusuwan
tags: [obsidian, ai-agents, openbot, workflow]
feature_image: https://images.unsplash.com/photo-1675044794023-2c70962f4899?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixlib=rb-4.1.0&q=80&w=2000
image: https://images.unsplash.com/photo-1675044794023-2c70962f4899?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixlib=rb-4.1.0&q=80&w=2000
visibility: public
mermaid: true
---

In the setup I've found works well for me, I run **20 specialized AI agents** in [OpenBot](https://openbot.run/) on top of one Obsidian vault. Instead of hiding prompts, preferences, and working notes inside 20 separate settings panels, every agent's instructions, memory, and action logs live as plain Markdown I can search, diff, and edit like any other note.

The payoff shows up as soon as agents collaborate—or when a team-wide rule changes. A read-only researcher writes a cited note into its own folder and stops; a dedicated writer checks the team roster, puts up a confirm card before touching an external account, and logs what changed; and one edit in `Agents/AGENTS.md` updates all 20 agents at once.

Here is a quick overview of the agents and how they relate organically (alongside a six-agent engineering team operating across project channels):

```mermaid
graph TD
    SEC["Secretary<br>quick front door"] --> ORCH["Orchestrator<br>delegates &amp; tracks"]
    ORCH --> EXP["Experts<br>Researcher · Blog<br>Travel · Foodie"]
    EXP -- "utilizes" --> WR["Writers &amp; Gatekeepers<br>Vault Writer · Scheduler<br>Concierge"]
    ORCH -.-> WR

    subgraph TEAM["Teams of Agents"]
        ENG["Engineering Team<br>Tech Lead · Architect · UX<br>Builder · QA · Code Auditor"]
    end
    ORCH -.-> TEAM
    TEAM -- "operate on" --> CH["Project Channels<br>Repo A · Repo B"]
```

Below are the **seven practices I found work well in day-to-day use—and why**.

---

## Practice 1: Give Every Agent an Auditable Vault Home and Confined Scope

**Why it works:** Putting each agent's instructions in its own auditable `AGENTS.md` inside Obsidian—with room for supporting context (`Memory.md`, `Persona.md`, `Log/`) right beside it, a personal folder for its own work, and a confined slice of the vault it is allowed to edit—makes every agent easy to inspect, grow, and fence in without hunting through 20 settings panels.

Here is how an agent's workspace pointer connects to its vault home and confined project folders:

```mermaid
graph TD
    WS["Agent Workspace<br>AGENTS.md pointer<br>+ 2-3 core rules"]
    ROOT["Vault Root<br>AGENTS.md · CLAUDE.md"]

    ROOT --> SH["Agents/ (shared)<br>AGENTS.md · Roster.md"]
    ROOT --> DOM["Projects/ &amp; Archive/<br>Owner: Name + notes"]
    WS -- "points to" --> AG["Agents/Name/<br>AGENTS.md · Memory.md<br>Persona.md · Log/"]
    SH --> AG
    AG -. "owns &amp; writes" .-> DOM
```

| File or folder | Purpose | Rule |
| --- | --- | --- |
| Workspace `AGENTS.md` | Short plain-text pointer to the vault | Repeats only 2–3 hard safety rules; no symlinks |
| `Agents/AGENTS.md` | Shared layout & privacy contract | Single home for team-wide rules |
| `Agents/Roster.md` | Team index (`Role`, `Writes`, `Owns`, `Log`) | Checked before delegating or accepting sensitive asks |
| `Agents/<Name>/AGENTS.md` | Agent's sole instruction source | Edited in Obsidian; inherits `Agents/AGENTS.md` |
| `Agents/<Name>/Memory.md` | Inspectable working habits & pointers | Distinct from short built-in session memory; agent may update unasked |
| `Agents/<Name>/Persona.md` | Optional human-facing voice | Linked by full path; dual-voice rule applies |
| `Agents/<Name>/Log/YYYY-MM.md` | Monthly one-line action log | Required for external-write gatekeepers; opt-in for vault/git writers |
| `Projects/<Domain>/AGENTS.md` | Domain folder rules | Starts with `Owner: <Name>`; sibling `CLAUDE.md` holds `@AGENTS.md` |

Three small conventions keep the layout predictable:

- **Plain pointers beat symlinks.** Symlinks break across sync clients and sandboxes. A 10-line pointer never breaks and keeps hard guardrails loaded even if a run skips reading the vault:

```markdown
# Blog Writer

- Full instructions live in `~/vault/Agents/Blog Writer/AGENTS.md`. Read and
  follow it at the start of every task.

## Core rules (always apply)
- Never commit, push, or publish until approved on a confirm card.
- Every post is public: scrub names, emails, IDs, secrets, and private quotes.
- Write only in `~/projects/blog`, `~/vault/Projects/Blog/`, and your own folder.
```

- **Explicit folder ownership stops turf wars.** Every owned folder declares its owner directly under the H1 (`Owner: Blog Writer. Other agents ask the owner before changing anything here.`), and a sibling `CLAUDE.md` containing `@AGENTS.md` loads the same rules in Claude Code.
- **Sandbox defaults.** New agents start at `Workspace only` with explicit folder grants (`~/vault` or a target repo). `Full` access is an exception only for agents calling MCP servers (which currently require `Full` access in OpenBot) or multi-repo engineering work.

---

## Practice 2: Keep One Shared Rulebook, Not 20 Copies

**Why it works:** Copy-pasted rules drift into conflicting dialects and fail quietly—it is surprisingly easy for an agent's `Writes` line to contradict its own workflow and lock it out of its own output folder. Hoisting universal layout, privacy, and linking rules into `Agents/AGENTS.md` keeps individual agent files short and ensures one edit updates all 20 agents on their next run.

With shared rules hoisted out, an individual agent file stays this compact (`Agents/Researcher/AGENTS.md`):

```markdown
# Researcher
- Follow shared layout and privacy rules in `[[Agents/AGENTS|Agents]]`.

## Role
- Read-only web research. Cite primary sources with `as of YYYY-MM-DD`; mark
  gaps `Unverified — <what to confirm>`. Never sign in, book, or pay.

## Reads and writes
- **Reads:** Vault (read-only) and public web.
- **Writes:** `Agents/Researcher/Research/` and `Agents/Researcher/Memory.md`.
```

Change one privacy or formatting rule in `Agents/AGENTS.md`, and all 20 agents pick it up on their next run.

---

## Practice 3: Separate Readers from Writers

**Why it works:** Mixing open-ended research with external actions is how silent mistakes happen. Keeping researchers and planners strictly read-only—and funneling every external mutation (email, calendar, bookings) through dedicated writer gatekeepers—solves three problems at once:

- **Confirm cards never get skipped.** Because only the writer can touch an external system, every real-world change surfaces a direct confirm card with exact details—never a silent edit buried inside a research run, and never relayed approval from another agent.
- **Easy to see what changed.** Writers are tuned to only act: no wandering research, just execute the approved change, read it back to verify, reply in chat with a brief description of what changed (or report an MCP error directly with **no silent browser fallback**), and append one line to `Agents/<Name>/Log/YYYY-MM.md`. Example `Agents/Scheduler/Log/2027-01.md`:

```markdown
- 2027-01-08 09:15 · Calendar · Move event · User · Team sync Tue -> Wed 11:00 · Done
- 2027-01-14 08:05 · Calendar · Delete event · Researcher · Out-of-remit ask rejected · Declined
```

- **Cleaner permission scoping.** Whenever an API or MCP provider lets you separate read and write scopes, readers only ever get read-only access while write credentials stay isolated on the gatekeeper. Readers cite primary sources with `as of YYYY-MM-DD` and mark gaps `Unverified — …`.

---

## Practice 4: Tune Human Interaction in `Persona.md`

**Why it works:** Cramming tone feedback into `AGENTS.md` tangles personality with permissions and pollutes how agents talk to each other. Putting voice in its own `Agents/<Name>/Persona.md` lets you iterate with `Sounds like` / `Never sounds like` lines and paste in "golden replies" whenever an answer hits the exact tone you want—serving two distinct goals:

- **Fitting the purpose of the agent.** A quick front-door secretary should never dump three paragraphs and a bulleted status report when two sentences will do. Putting explicit brevity rules and model replies in `Agents/Secretary/Persona.md` locks in that shape:

```markdown
# Secretary: Voice

> **Always be concise.** 1–2 short sentences, answer first. Link to details.

## Voice
- Sound like a sharp executive assistant texting back: answer only what was
  asked, no "Status:" labels, no bullet lists unless asked, no apologies.
- If a choice is open, end with a short question instead of a menu.

## Sounds like
- "Nothing due today. Closest is the domain renewal on the 15th, then the
  backup test on the 22nd. Renew now or wait?"
- "Not yet—Researcher has it. You'll see the note by Friday."

## Never sounds like
- "Status: Done. I would be happy to help with that! 😊"
```

- **Fun factor.** For domains where you *want* warmth and energy—like a restaurant researcher hunting down dinner spots—`Persona.md` dials the opposite direction: skip bot introductions, open straight into why a dish looks worth ordering, weave verified ratings and opening hours into casual chat instead of a rigid table, and feel like texting a friend rather than querying a form.
- **Dual-voice rule for handoffs.** Persona tone is strictly for human chat; agent-to-agent messages drop the character and stick to plain structured fields so nothing gets lost in small talk:

```markdown
To me:           "Morning. Two Inbox notes to sort; backup research is ready."
To Orchestrator: Task: Archive old list | Source: Agents/Researcher/Research/2027-01-12-backup-enclosures.md | Approval: pending
```

---

## Practice 5: Layer Domain Specialists on Personal Spaces

**Why it works:** Adding a travel planner, restaurant researcher, or deep-dive technical reviewer should not require inventing a new safety model—nor should an agent have to re-research the same topic from scratch every week. Composing domain specialists on top of the reader/writer pattern and giving every agent its own personal space under `Agents/<Name>/` lets specialized knowledge compound safely across the vault:

```mermaid
graph TD
    P["Optional Persona.md<br>fun factor or role-fit tone<br>(human only · plain facts to team)"]
    S["Domain Specialist (Reader)<br>owned folder + Load-when workflows<br>read-only scope · no external writes"]
    C["User Confirm Card<br>exact action &amp; details"]
    W["Writer Gatekeeper<br>write scope · read-back · Log/YYYY-MM.md"]

    P -. "shapes human chat" .-> S
    S -- "handoff" --> C
    C -- "approved" --> W
```

### Layering domain specialists on top

- **Same reader boundary:** Strictly read-only on external sites; when an action needs to happen (like booking a hotel or reserving a table), the specialist hands the exact URL and details to a writer gatekeeper only after I confirm.
- **Owned folder + `Load when` workflows:** Each specialist owns one domain folder (`Projects/Travel/`, `Archive/Foodie/`) and loads task-specific method notes only when needed—such as trip checklists, curated city food sources, or a source-verification workflow—instead of bloating its base prompt.
- **Optional persona tuned to the domain:** Conversational for trip planning, enthusiastic for restaurant hunting, or terse and structured for distilling dense reference research into clear to-dos.

### Personal agent spaces as inspectable "memory"

Every agent also gets its own folder under `Agents/<Name>/`—not only for `AGENTS.md`, `Persona.md`, and `Memory.md`, but for dated working outputs (`Research/`, `Briefings/`, `Reports/`, `Status.md`):

```text
Agents/Researcher/
├── AGENTS.md
├── Memory.md                             # durable source preferences & habits
└── Research/
    ├── 2027-01-12-backup-enclosures.md   # cited comparison; reused on follow-ups
    └── 2027-01-18-ups-sizing.md
```

- **Return from "memory" instead of starting over.** When a follow-up question comes in, `Researcher` can scan recent files in `Agents/Researcher/Research/` and answer from what it already verified—using the `as of YYYY-MM-DD` dates to flag anything that needs a fresh check rather than re-running the whole search.
- **Shared read, isolated write.** Every agent writes only inside its own `Agents/<Name>/` folder (and any domain folder it owns), while teammates can read across folders safely. A travel planner reads `Agents/Researcher/Research/` and `Agents/Concierge/Log/`, and `Orchestrator` reads specialists' `Status.md` notes for a morning briefing—without anyone overwriting another agent's files.
- **Editable working habits.** Unlike opaque built-in chat memory, `Memory.md` sits right next to an agent's outputs in Obsidian. An agent can jot down durable learnings unasked, and I can read, edit, or prune them like any other note.

---

## Practice 6: Use Project Channels to Reuse One Team Across Projects

**Why it works:** You should not have to clone a six-agent engineering team (`Tech Lead`, `Architect`, `UX`, `Builder`, `QA Engineer`, `Code Auditor`) for every repository you build. Dropping the exact same roster into separate **project channels** lets you message `#repo-a` or `#repo-b` directly for that project's work while maintaining one set of role definitions in the vault and isolating each project's repo path, local rules, chat history, and handoff files:

```mermaid
graph TD
    U["You"]
    TEAM["One Shared Engineering Team<br>Tech Lead · Architect · UX<br>Builder · QA · Code Auditor"]

    U -- "message" --> CA["Channel: #repo-a<br>~/projects/repo-a<br>worktrees · eng-reports/repo-a/"]
    U -- "message" --> CB["Channel: #repo-b<br>~/projects/repo-b<br>worktrees · eng-reports/repo-b/"]

    TEAM -. "operates in" .-> CA
    TEAM -. "operates in" .-> CB
```

- **Channel instructions bind the project.** Each channel points the shared team at one repository, its repo-local `CLAUDE.md` and `plan/AGENTS.md`, and its build/test commands—so the same agents work cleanly on two completely different codebases with zero edits to their vault `AGENTS.md` files:

```markdown
# Project Channel: repo-a

- Repository: `~/projects/repo-a` (follow repo-local `CLAUDE.md` and `plan/PLAN.md`).
- Handoff bus: write specs, QA logs, and audit reports to
  `~/shared/eng-reports/repo-a/<phase>/` (never inside the git tree).
- Isolation: work inside `.worktree/<phase-slug>` and never commit directly on `main`.
```

- **Clean isolation between projects.** Chat history, channel memory, git worktrees, and handoff reports all stay scoped per project, so `Builder` or `Code Auditor` never mixes requirements from Repo A into Repo B.

**Example:** You just message whichever channel matches the project—no repo paths or stack details needed—and the same engineering team responds with that project's codebase and tooling:

```text
#repo-a (Next.js web app)
  You:       "Fix the login redirect loop on Safari."
  Tech Lead: Builder works in ~/projects/repo-a (.worktree/fix-safari-login)
             -> QA runs Playwright -> report in eng-reports/repo-a/

#repo-b (Go CLI)
  You:       "Add a --json flag to the export command."
  Tech Lead: Builder works in ~/projects/repo-b (.worktree/json-export)
             -> QA runs `go test ./...` -> report in eng-reports/repo-b/
```

---

## Practice 7: Give One Agent the Job of Creating Other Agents

**Why it works:** Giving one dedicated agent (`Agent Builder`) the job of creating other agents pays off in two ways: it enforces the vault layout automatically (every new agent gets its workspace pointer, `Agents/<Name>/` folder, `Owner:` stub, and `Roster.md` row in one pass), and it makes spinning up a new specialist fast and fun—one line in chat instead of manually wiring folders and configs. Regular agents never run `mkdir` in the vault.

```mermaid
graph TD
    A["1. Check Roster.md &amp;<br>propose spec (wait for OK)"]
    A -- "approved" --> B["2. Create agent<br>workspace pointer +<br>Workspace only"]
    A -- "approved" --> C["3. Scaffold vault<br>Agents/Name/ · Owner:<br>+ Roster.md row"]
    B --> D["4. User grants Folders<br>&amp; notify Orchestrator"]
    C --> D
```

**Worked example:** I send `Agent Builder` one line: *"Create a read-only agent to check weekly homelab backup notes and write a Sunday health report."* It checks `Roster.md` for overlap and replies with a short proposal:

```markdown
- **Name / Title:** Homelab Monitor — Weekly backup & service health reporter
- **Role / Access:** Read-only reporter · Workspace only (attach `~/vault`)
- **Writes / Owns:** `Agents/Homelab Monitor/Reports/` · owns `Projects/Homelab/Backups/`
- **Routine:** Sundays 6:00 PM — review logs, write report, flag missed runs to Orchestrator
```

Once I approve, `Agent Builder` creates the agent and workspace pointer, scaffolds `Agents/Homelab Monitor/` (instructions + `Reports/`), adds the `Owner:` stub and `Roster.md` row, prompts me to attach `~/vault` under **Folders**, and notifies `Orchestrator` so delegation works immediately.

---

## Summary

Treating an Obsidian vault as the shared brain turns a 20-agent setup from a pile of hidden prompts into plain Markdown you can inspect, diff, and compose. Keep one shared rulebook, split readers from logged writers, tune human tone in `Persona.md`, layer specialists onto personal vault spaces, reuse teams across project channels, and let `Agent Builder` spin up new agents—and adding the next role stays as simple as a single message.

---

*Header photo by [Mehdi Mirzaie](https://unsplash.com/@mirzaie) on [Unsplash](https://unsplash.com/photos/a-black-and-white-photo-of-a-group-of-spheres-ll_wD-jUHoA).*
