---
layout: post
title: ออกแบบทีม OpenBot Agent ให้ Scale ได้แบบไม่รก
date: '2026-12-08 00:00:00 +0000'
lang: th
locale: th_TH
ref: scalable-openbot-agents
slug: scalable-openbot-agents
permalink: "/th/scalable-openbot-agents/"
author: Varokas Panusuwan
tags: [obsidian, ai-agents, openbot, workflow]
feature_image: https://images.unsplash.com/photo-1675044794023-2c70962f4899?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixlib=rb-4.1.0&q=80&w=2000
image: https://images.unsplash.com/photo-1675044794023-2c70962f4899?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixlib=rb-4.1.0&q=80&w=2000
visibility: public
mermaid: true
---

จาก setup ที่ลองใช้เองแล้วเวิร์ก ตอนนี้ผมรัน **AI Agent เฉพาะทางอยู่ราวๆ 20 ตัว** ใน [OpenBot](https://openbot.run/) โดยให้ทุกตัวมาแชร์ Obsidian Vault เดียวกัน แทนที่จะเอา prompt, preference กับโน้ตทำงานไปซ่อนกระจัดกระจายไว้ในหน้า settings 20 หน้า ทุกอย่างของแต่ละ Agent (instruction, ความจำ, log) จะเป็นไฟล์ Markdown ธรรมดาที่ค้นหา ดู diff และแก้ได้เหมือนโน้ตทั่วไป

ความสบายจะเห็นชัดตอนที่ Agent เริ่มคุยข้ามตัวกัน หรือเวลาเราอยากปรับกฎกลางของทีม:

- ตัวที่ทำหน้าที่หาข้อมูล (Researcher) ก็เขียนสรุปพร้อมลิงก์อ้างอิงลงโฟลเดอร์ตัวเองแล้วจบ ไม่ไปเผลอแก้ระบบข้างนอก
- ตัวที่ต้องแก้บัญชีจริง (Writer) จะเช็กรายชื่อทีมแล้วเด้ง confirm card ให้เรากดยืนยันก่อนทุกครั้ง แถมจด log ไว้ให้ดูย้อนหลัง
- อยากแก้กฎกลางทั้งทีม ก็แก้แค่ `Agents/AGENTS.md` ไฟล์เดียว ทั้ง 20 ตัวอัปเดตตามพร้อมกันหมด

ภาพรวมของทีม Agent ทั้งหมดกับวิธีที่แต่ละกลุ่มคุยกันจะประมาณนี้ (รวมทีม Engineering 6 ตัวที่สลับลุยงานข้ามหลาย Project Channel):

```mermaid
graph TD
    SEC["Secretary<br>ด่านหน้ารับเรื่อง"] --> ORCH["Orchestrator<br>กระจายงาน &amp; ตามงาน"]
    ORCH --> EXP["Experts<br>Researcher · Blog<br>Travel · Foodie"]
    EXP -- "ส่งต่อให้" --> WR["Writers &amp; Gatekeepers<br>Vault Writer · Scheduler<br>Concierge"]
    ORCH -.-> WR

    subgraph TEAM["ทีมย่อยของ Agent"]
        ENG["Engineering Team<br>Tech Lead · Architect · UX<br>Builder · QA · Code Auditor"]
    end
    ORCH -.-> TEAM
    TEAM -- "ลุยงานใน" --> CH["Project Channels<br>Repo A · Repo B"]
```

ด้านล่างคือ **7 อย่างที่ลองทำจริงแล้วเวิร์ก** กับเหตุผลว่าทำไมถึงวางระบบไว้แบบนี้

---

## 1. ให้ทุก Agent มีบ้านใน Vault ที่เปิดอ่านเองได้

ถ้าปล่อยให้ prompt กับ config กระจายอยู่ในหน้า settings 20 หน้า พอจะไล่เช็กหรือปรับอะไรทีก็ปวดหัวแล้ว เราเลยจับทุกตัวมาอยู่รวมกันใน Obsidian ให้แต่ละตัวมี `AGENTS.md` ที่เปิดอ่านเองได้ มีบริบทข้างเคียง (`Memory.md`, `Persona.md`, `Log/`) วางอยู่ใกล้ๆ มีโฟลเดอร์ส่วนตัวเก็บงาน และกำหนดขอบเขตโฟลเดอร์โปรเจกต์ที่มันเข้าไปแก้ได้ชัดเจน แบบนี้ขยายทีมได้สบายและคุมความเสี่ยงได้ง่ายกว่าเยอะ

หน้าตาการเชื่อมจากไฟล์ pointer ใน Workspace ของ Agent เข้ามาที่บ้านใน Vault และโฟลเดอร์โปรเจกต์ที่ดูแล:

```mermaid
graph TD
    WS["Agent Workspace<br>AGENTS.md (pointer)<br>+ กฎหลัก 2-3 ข้อ"]
    ROOT["Vault Root<br>AGENTS.md · CLAUDE.md"]

    ROOT --> SH["Agents/ (ของกลาง)<br>AGENTS.md · Roster.md"]
    ROOT --> DOM["Projects/ &amp; Archive/<br>Owner: Name + โน้ต"]
    WS -- "ชี้ไปที่" --> AG["Agents/Name/<br>AGENTS.md · Memory.md<br>Persona.md · Log/"]
    SH --> AG
    AG -. "ดูแล &amp; เขียน" .-> DOM
```

| ไฟล์หรือโฟลเดอร์ | เอาไว้ทำอะไร | กติกาที่ตั้งไว้ |
| --- | --- | --- |
| Workspace `AGENTS.md` | ไฟล์ pointer สั้นๆ ชี้เข้า Vault | ฝากไว้แค่กฎความปลอดภัย 2–3 ข้อหลัก ไม่ใช้ symlink |
| `Agents/AGENTS.md` | กฎกลางเรื่องโครงสร้างกับ privacy | จุดเดียวสำหรับกฎที่ใช้ร่วมกันทั้งทีม |
| `Agents/Roster.md` | รายชื่อทีม (`Role`, `Writes`, `Owns`, `Log`) | เปิดเช็กก่อนส่งต่องานหรือรับคำสั่งที่เสี่ยง |
| `Agents/<Name>/AGENTS.md` | ไฟล์ instruction หลักของ Agent ตัวนั้น | แก้ใน Obsidian และดึงกฎกลางจาก `Agents/AGENTS.md` |
| `Agents/<Name>/Memory.md` | นิสัยการทำงานกับของที่ใช้บ่อย | แยกจาก session memory ของระบบ; Agent จดเพิ่มเองได้ |
| `Agents/<Name>/Persona.md` | โทนการคุยกับคน (ใส่หรือไม่ก็ได้) | อ้างด้วย full path และใช้กฎแยกโหมดคุย |
| `Agents/<Name>/Log/YYYY-MM.md` | Log รายเดือน (รายการละ 1 บรรทัด) | บังคับกับ Writer ที่แก้ระบบข้างนอก; Vault/Git writer แล้วแต่เลือก |
| `Projects/<Domain>/AGENTS.md` | กฎประจำโฟลเดอร์โดเมน | ขึ้นต้นด้วย `Owner: <Name>` และวาง `CLAUDE.md` ข้างกันเขียนแค่ `@AGENTS.md` |

ทริคเล็กๆ 3 ข้อที่ช่วยให้โครงนี้ไม่พังง่าย:

- **ใช้ไฟล์ pointer ธรรมดาแทน symlink:** Symlink ชอบพังเวลาผ่านตัว sync หรือ sandbox สู้ทำไฟล์ text สั้นๆ แค่ 10 บรรทัดไม่ได้ ไม่เคยพัง แถมยังฝากกฎเหล็ก 2–3 ข้อติดไว้ตรงนั้นได้ด้วย เผื่อรอบไหนมันดันลืมเปิด Vault:

```markdown
# Blog Writer

- Full instructions live in `~/vault/Agents/Blog Writer/AGENTS.md`. Read and
  follow it at the start of every task.

## Core rules (always apply)
- Never commit, push, or publish until approved on a confirm card.
- Every post is public: scrub names, emails, IDs, secrets, and private quotes.
- Write only in `~/projects/blog`, `~/vault/Projects/Blog/`, and your own folder.
```

- **ปักป้ายเจ้าของโฟลเดอร์ไว้เลย จะได้ไม่เขียนทับกัน:** โฟลเดอร์ไหนมีเจ้าของก็เขียนบอกใต้ H1 ไปตรงๆ (`Owner: Blog Writer. Other agents ask the owner before changing anything here.`) แล้ววางไฟล์ `CLAUDE.md` ที่มีแค่ `@AGENTS.md` ไว้ข้างๆ กัน เวลาเปิด Claude Code มันจะได้ดึงกฎชุดเดียวกันมาใช้ทันที
- **ล็อก Sandbox ไว้แน่นก่อน ค่อยเปิดเท่าที่จำเป็น:** Agent ใหม่ทุกตัวเริ่มที่ `Workspace only` แล้วค่อย attach เฉพาะโฟลเดอร์ที่ต้องใช้ (`~/vault` หรือ repo ของมัน) ส่วนสิทธิ์ `Full` จะยอมเปิดให้แค่ตัวที่จำเป็นจริงๆ อย่างตัวที่ต้องเรียก MCP server (ตอนนี้ OpenBot ยังต้องใช้ `Full`) หรือทีม Engineering ที่ต้องวิ่งข้ามหลาย repo

---

## 2. เขียนกฎกลางไว้ที่เดียว ไม่ต้องก๊อปแปะ 20 ไฟล์

แรกๆ เวลาก๊อปกฎไปแปะไว้ในไฟล์ของแต่ละ Agent สักพักมันจะเริ่มเพี้ยนไม่ตรงกัน ที่เจอบ่อยเลยคือบรรทัด `Writes` ดันเขียนขัดกับ workflow ของตัวเอง จน Agent ล็อกตัวเองไม่ยอมเขียนลงโฟลเดอร์ทำงานซะงั้น

พอเราดึงกฎที่ใช้ร่วมกัน (โครงสร้างโฟลเดอร์, privacy, วิธีทำลิงก์) มารวมไว้ใน `Agents/AGENTS.md` ที่เดียว ไฟล์ `Agents/Researcher/AGENTS.md` ก็จะเหลือสั้นๆ แค่นี้:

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

อยากเพิ่มกฎ privacy หรือปรับ format ใหม่ ก็แก้แค่ `Agents/AGENTS.md` จุดเดียว รอบหน้าทั้ง 20 ตัวก็ทำตามหมด

---

## 3. แยกตัวอ่าน (Reader) กับตัวลงมือทำ (Writer) ออกจากกัน

ถ้าปล่อยให้ Agent ตัวเดียวทั้งค้นข้อมูลทั้งแก้บัญชีจริงไปด้วย โอกาสพลาดแบบเงียบๆ สูงมาก เราเลยแบ่งฝั่งชัดเจน: สายหาข้อมูลกับสายวางแผนให้เป็น read-only ล้วนๆ ส่วนงานที่แตะระบบข้างนอก (อีเมล ปฏิทิน จองโต๊ะ จองที่พัก) ให้วิ่งผ่าน Writer Gatekeeper แค่ไม่กี่ตัว วิธีนี้ช่วยได้ 3 เรื่องพร้อมกัน:

- **ไม่มีทางหลุด Confirm Card:** เพราะมีแค่ Writer ที่แก้ระบบข้างนอกได้ ทุกครั้งที่จะลงมือมันต้องเด้ง confirm card ให้เราดูรายละเอียดแล้วกดอนุมัติเองเสมอ ไม่มีแอบแก้กลางทาง และไม่รับการ "ฝากยืนยัน" มาจาก Agent ตัวอื่น
- **ตามรอยง่าย รู้หมดว่าเปลี่ยนอะไรไป:** Writer ไม่ต้องเสียเวลาคิดหรือค้นอะไรยาวๆ แค่ทำตามที่อนุมัติ เช็กซ้ำ แล้วสรุปสั้นๆ ในแชตว่าทำอะไรไป (ถ้า MCP พัง ก็บอก error ตรงๆ **ห้ามแอบเปิดเบราว์เซอร์ไปกดแทนเอง**) แล้วจด 1 บรรทัดลง `Agents/<Name>/Log/YYYY-MM.md` หน้าตาประมาณนี้ (`Agents/Scheduler/Log/2027-01.md`):

```markdown
- 2027-01-08 09:15 · Calendar · Move event · User · Team sync Tue -> Wed 11:00 · Done
- 2027-01-14 08:05 · Calendar · Delete event · Researcher · Out-of-remit ask rejected · Declined
```

- **ขอสิทธิ์จาก Provider ได้สะอาดกว่า:** ถ้า API หรือ MCP ตัวไหนแยกสิทธิ์อ่านกับเขียนได้ ฝั่ง Reader ก็เอาแค่ read-only ไป ส่วนสิทธิ์เขียนล็อกไว้ให้ Writer อย่างเดียว โดยฝั่ง Reader ยังต้องแนบลิงก์อ้างอิงพร้อมวันที่ `as of YYYY-MM-DD` และแปะป้าย `Unverified — …` ไว้ตรงจุดที่ยังเช็กไม่ได้

---

## 4. แยกสไตล์การคุยไปจูนใน `Persona.md`

เอาเรื่องน้ำเสียงไปยัดไว้ใน `AGENTS.md` แล้วรกมาก แถมบุคลิกยังชอบหลุดไปปนตอน Agent คุยกันเองอีก พอแยกออกมาเป็น `Agents/<Name>/Persona.md` เราก็ค่อยๆ เกลาได้ง่ายขึ้น ใส่หัวข้อ `Sounds like` / `Never sounds like` แล้วก๊อปคำตอบที่ถูกใจมาแปะสะสมไว้ได้เลย ซึ่งมันช่วยได้ 2 มุม:

- **จูนให้ตรงกับหน้าที่:** อย่าง `Secretary` ที่เป็นด่านหน้า ไม่ควรตอบยาว 3 ย่อหน้าพร้อมคำลงท้ายแบบบอต เราล็อกโทนสั้นกระชับไว้ใน `Agents/Secretary/Persona.md` ได้เลย:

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

- **เพิ่มความสนุกตอนใช้งาน:** งานบางอย่างเราอยากคุยแบบชิลๆ สนุกๆ หน่อย อย่างตัวช่วยหาร้านอาหาร `Persona.md` ก็จะจูนไปอีกฝั่งเลย คือไม่ต้องเกริ่นแนะนำตัวแบบ AI เปิดมาคุยเลยว่าจานไหนเด็ด แทรกคะแนนรีวิวกับเวลาเปิด-ปิดที่เช็กมาแล้วลงไปแบบเนียนๆ แทนที่จะโยนตารางแข็งๆ มาให้ อารมณ์เหมือนทักแชตถามเพื่อนสายกินมากกว่ากรอกฟอร์ม
- **คุยกับคนอีกโหมด คุยกันเองอีกโหมด:** โทนใน `Persona.md` เอาไว้ใช้ตอนคุยกับเราเท่านั้น พอ Agent ส่งงานหากันเองให้ถอดคาแรกเตอร์ทิ้ง เหลือแค่ฟิลด์ข้อมูลล้วนๆ จะได้ไม่มีอะไรตกหล่นเพราะมัวแต่ทักทาย:

```markdown
คุยกับเรา:           "Morning. Two Inbox notes to sort; backup research is ready."
ส่งให้ Orchestrator:  Task: Archive old list | Source: Agents/Researcher/Research/2027-01-12-backup-enclosures.md | Approval: pending
```

---

## 5. ปั้น Agent เฉพาะทางบนแพตเทิร์นเดิม พร้อมพื้นที่เก็บความจำ

เวลาอยากงอก Agent เฉพาะทางใหม่ๆ อย่างตัววางแผนทริป ตัวหาร้านอาหาร หรือตัวช่วยสรุปเอกสารเทคนิค เราไม่อยากมานั่งออกแบบระบบความปลอดภัยใหม่ทุกรอบ และไม่อยากให้มันต้องเริ่มค้นเรื่องเดิมใหม่ทุกอาทิตย์ พอเอาแพตเทิร์น Reader/Writer มาจับคู่กับโฟลเดอร์ส่วนตัวใน `Agents/<Name>/` ทุกอย่างก็ต่อยอดกันได้เองแบบไม่ต้องกลัวพัง:

```mermaid
graph TD
    P["Persona.md (ใส่หรือไม่ก็ได้)<br>จูนสไตล์คุยให้สนุกหรือตรงงาน<br>(ใช้คุยกับคน · คุยกันเองส่งแค่ข้อมูล)"]
    S["Domain Specialist (Reader)<br>โฟลเดอร์ที่ดูแล + Workflow เฉพาะกิจ<br>อ่านอย่างเดียว · ไม่แก้ระบบข้างนอก"]
    C["Confirm Card<br>ให้คนกดยืนยันรายการเป๊ะๆ"]
    W["Writer Gatekeeper<br>ลงมือแก้ · เช็กซ้ำ · จด Log/YYYY-MM.md"]

    P -. "จูนโทนคุยกับคน" .-> S
    S -- "ส่งต่อ" --> C
    C -- "อนุมัติ" --> W
```

### ขึ้นตัวใหม่บนแพตเทิร์นเดิม

- **ใช้กติกา Reader เหมือนเดิมเป๊ะ:** อ่านเว็บข้างนอกได้อย่างเดียว ถ้าจะจองโรงแรมหรือจองร้านจริง ให้รวบรายละเอียดกับลิงก์ส่งต่อไปให้ Writer Gatekeeper หลังเรากดอนุมัติแล้ว
- **โฟลเดอร์ที่ดูแล + workflow แบบ `Load when`:** แต่ละตัวมีโดเมนของตัวเอง (`Projects/Travel/`, `Archive/Foodie/`) แล้วค่อยโหลดโน้ตวิธีทำงานเฉพาะกิจมาอ่านตอนต้องใช้ เช่น เช็กลิสต์จัดทริป หรือลิสต์แหล่งหาร้านเด็ด ไฟล์ prompt หลักจะได้ไม่บวม
- **จะใส่ Persona เพิ่มก็ได้:** คุยชิลๆ ตอนวางแผนเที่ยว ออกรสออกชาติหน่อยตอนหาร้านอาหาร หรือสั้นตรงประเด็นตอนย่อยบทความยาวๆ ให้กลายเป็น action item

### โฟลเดอร์ส่วนตัว = ความจำที่เปิดดูได้

โฟลเดอร์ `Agents/<Name>/` ไม่ได้มีแค่ `AGENTS.md`, `Persona.md` กับ `Memory.md` แต่ยังเป็นที่เก็บงานลงวันที่ของมันเองด้วย (`Research/`, `Briefings/`, `Reports/`, `Status.md`):

```text
Agents/Researcher/
├── AGENTS.md
├── Memory.md                             # แหล่งข้อมูลที่ชอบใช้ & นิสัยการทำงาน
└── Research/
    ├── 2027-01-12-backup-enclosures.md   # สรุปพร้อมลิงก์อ้างอิง เอาไว้ตอบคำถามต่อยอด
    └── 2027-01-18-ups-sizing.md
```

- **ตอบต่อจากของเดิม ไม่ต้องเริ่มค้นใหม่:** พอเราถามต่อเรื่องเดิม `Researcher` ก็เปิดไล่ไฟล์ล่าสุดใน `Agents/Researcher/Research/` แล้วหยิบข้อมูลที่เคยเช็กไว้มาตอบได้เลย พร้อมดูวันที่ `as of YYYY-MM-DD` ว่าตรงไหนเก่าแล้วต้องไปหาเพิ่ม
- **อ่านข้ามกันได้ แต่เขียนแยกบ้านใครบ้านมัน:** ทุกตัวเขียนได้แค่ในบ้าน `Agents/<Name>/` ของตัวเอง (กับโฟลเดอร์โดเมนที่เป็นเจ้าของ) แต่เปิดอ่านของเพื่อนร่วมทีมได้หมด อย่างตัวจัดทริปก็ไปอ่าน `Agents/Researcher/Research/` กับ `Agents/Concierge/Log/` หรือ `Orchestrator` กวาดอ่าน `Status.md` ของทุกตัวมาสรุปตอนเช้า โดยไม่ต้องกลัวใครเขียนทับงานใคร
- **แก้ความจำได้เหมือนแก้โน้ตทั่วไป:** ไม่เหมือน memory ในระบบแชตที่ซ่อนอยู่ข้างหลัง `Memory.md` วางอยู่ข้างไฟล์งานใน Obsidian เลย Agent จดนิสัยการทำงานเก็บไว้เองได้ เราก็เปิดดู แก้ หรือลบทิ้งได้ตรงๆ

---

## 6. จับทีมเดิมไปลุยหลายโปรเจกต์ด้วย Project Channel

พอเริ่มมีหลาย repo เราคงไม่มานั่งโคลนทีม Engineering 6 ตัว (`Tech Lead`, `Architect`, `UX`, `Builder`, `QA Engineer`, `Code Auditor`) ใหม่ทุกครั้งที่เปิดโปรเจกต์ใหม่ วิธีที่ง่ายกว่าคือจับทีมชุดเดิมเข้าไปอยู่ใน **Project Channel** แยกตามโปรเจกต์ จะสั่งงานโปรเจกต์ไหนก็ทักเข้า `#repo-a` หรือ `#repo-b` ตรงๆ ได้เลย ตัว instruction ใน Vault มีชุดเดียว แต่ path ของ repo, กฎเฉพาะโปรเจกต์, แชต และไฟล์ส่งต่องานถูกแยกขาดจากกัน:

```mermaid
graph TD
    U["เรา"]
    TEAM["Engineering Team ชุดเดียว<br>Tech Lead · Architect · UX<br>Builder · QA · Code Auditor"]

    U -- "สั่งงานใน" --> CA["Channel: #repo-a<br>~/projects/repo-a<br>worktrees · eng-reports/repo-a/"]
    U -- "สั่งงานใน" --> CB["Channel: #repo-b<br>~/projects/repo-b<br>worktrees · eng-reports/repo-b/"]

    TEAM -. "ทำงานใน" .-> CA
    TEAM -. "ทำงานใน" .-> CB
```

- **ให้ Channel เป็นตัวผูกบริบทโปรเจกต์:** Instruction ของแต่ละ Channel จะบอกทีมชุดเดิมว่าตอนนี้ทำงานอยู่ที่ repo ไหน ให้อ่าน `CLAUDE.md` กับ `plan/AGENTS.md` ของ repo นั้น และใช้คำสั่ง build/test ชุดไหน ทีมเดิมเลยสลับทำงานข้ามสอง codebase ที่ต่างกันคนละขั้วได้โดยไม่ต้องไปแตะ `AGENTS.md` ใน Vault เลย:

```markdown
# Project Channel: repo-a

- Repository: `~/projects/repo-a` (follow repo-local `CLAUDE.md` and `plan/PLAN.md`).
- Handoff bus: write specs, QA logs, and audit reports to
  `~/shared/eng-reports/repo-a/<phase>/` (never inside the git tree).
- Isolation: work inside `.worktree/<phase-slug>` and never commit directly on `main`.
```

- **งานไม่ตีกันแน่นอน:** ประวัติแชต, memory ของ channel, git worktree และไฟล์ handoff ถูกแยกตามโปรเจกต์หมด `Builder` หรือ `Code Auditor` เลยไม่มีทางเอา requirement ของ Repo A มาปนกับ Repo B

**ตัวอย่างตอนใช้งานจริง:** เราแค่พิมพ์สั่งงานลง channel ของโปรเจกต์นั้นตรงๆ ไม่ต้องคอยย้ำ path หรือ tech stack ทีมเดิมก็จะหยิบ codebase กับชุดเทสต์ของโปรเจกต์นั้นมาลุยให้เอง:

```text
#repo-a (เว็บ Next.js)
  เรา:       "แก้ bug login redirect loop บน Safari ให้หน่อย"
  Tech Lead: ให้ Builder ลุยใน ~/projects/repo-a (.worktree/fix-safari-login)
             -> QA รัน Playwright -> ส่งรายงานลง eng-reports/repo-a/

#repo-b (Go CLI)
  เรา:       "เพิ่ม flag --json ให้คำสั่ง export หน่อย"
  Tech Lead: ให้ Builder ลุยใน ~/projects/repo-b (.worktree/json-export)
             -> QA รัน `go test ./...` -> ส่งรายงานลง eng-reports/repo-b/
```

---

## 7. ให้ Agent ตัวนึงรับจ็อบสร้าง Agent ตัวอื่นไปเลย

ยกหน้าที่ปั้น Agent ใหม่ให้ตัวเฉพาะทาง (`Agent Builder`) ไปเลย คุ้มสองเด้ง: อย่างแรกคือ**โครงสร้าง Vault เป๊ะทุกครั้ง** (ได้ทั้งไฟล์ pointer, โฟลเดอร์ `Agents/<Name>/`, บรรทัด `Owner:` และแถวใน `Roster.md` ครบจบในรอบเดียว) อย่างที่สองคือการงอก Agent ใหม่มัน**เร็วและสนุกขึ้นเยอะ** แค่พิมพ์สั่งในแชตประโยคเดียว ไม่ต้องมานั่งสร้างโฟลเดอร์แก้ config เอง ส่วนตัวอื่นก็ห้ามสั่ง `mkdir` ใน Vault เอง

```mermaid
graph TD
    A["1. เช็ก Roster.md &amp;<br>ส่ง spec ให้คนอนุมัติ"]
    A -- "โอเค" --> B["2. สร้าง Agent<br>AGENTS.md (pointer) +<br>Workspace only"]
    A -- "โอเค" --> C["3. สร้างโครงใน Vault<br>Agents/Name/ · Owner:<br>+ แถวใน Roster.md"]
    B --> D["4. เพิ่มสิทธิ์ Folders<br>&amp; แจ้ง Orchestrator"]
    C --> D
```

**ลองดูตัวอย่างจริง:** ผมแค่ทัก `Agent Builder` ไปประโยคเดียว: *"ช่วยสร้าง Agent แบบ read-only สำหรับเช็กโน้ต backup ของ homelab ทุกสัปดาห์ แล้วเขียนรายงานสุขภาพระบบวันอาทิตย์"* มันจะไปเช็ก `Roster.md` ก่อนว่าซ้ำกับใครไหม แล้วส่ง spec สั้นๆ กลับมาให้ดู:

```markdown
- **Name / Title:** Homelab Monitor — Weekly backup & service health reporter
- **Role / Access:** Read-only reporter · Workspace only (attach `~/vault`)
- **Writes / Owns:** `Agents/Homelab Monitor/Reports/` · owns `Projects/Homelab/Backups/`
- **Routine:** Sundays 6:00 PM — review logs, write report, flag missed runs to Orchestrator
```

พอกดโอเค `Agent Builder` ก็สร้าง Agent พร้อมไฟล์ pointer, สร้างโฟลเดอร์ `Agents/Homelab Monitor/` (instruction + `Reports/`), เติม `Owner:` กับแถวใน `Roster.md`, เตือนให้ผมไปกดเพิ่ม `~/vault` ในหน้า **Folders**, แล้วสะกิดบอก `Orchestrator` ให้รู้จักสมาชิกใหม่ทันที

---

## สรุป

เอา Obsidian Vault มาเป็นสมองกลางช่วยให้ทีม Agent 20 ตัวไม่กลายเป็นก้อน prompt ลึกลับที่ซ่อนอยู่ในหน้า settings แต่กลายเป็นไฟล์ Markdown ธรรมดาที่เราเปิดดู diff และปรับแต่งได้ตลอด พอวางกฎกลางไว้ที่เดียว แยก Reader ออกจาก Writer ที่มี log, จูนโทนคุยใน `Persona.md`, เก็บความจำในบ้านใครบ้านมัน, ใช้ Project Channel ลุยข้ามโปรเจกต์ แล้วให้ `Agent Builder` รับจ็อบสร้างตัวใหม่ — จะเพิ่มสมาชิกคนที่ 21 ก็ง่ายแค่พิมพ์ทักแชตประโยคเดียว

---

*ภาพปกโดย [Mehdi Mirzaie](https://unsplash.com/@mirzaie) บน [Unsplash](https://unsplash.com/photos/a-black-and-white-photo-of-a-group-of-spheres-ll_wD-jUHoA)*
