# Loop-Capable Senior Agents Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** เพิ่ม autonomous Plan→Execute→Verify→Fix loop (พร้อม stop conditions และ anti-slop/anti-overthink/anti-hallucinate gate) เข้าไปใน Senior agent ทั้ง 14 ตัว โดยไม่กระทบ Junior agent หรือ orchestration protocol เดิม

**Architecture:** สร้างไฟล์กลาง `LOOP_PROTOCOL.md` หนึ่งไฟล์เป็น single source of truth ของ loop pattern แล้วแก้ทุก Senior agent file ให้เพิ่ม section `## Loop Protocol` ที่ลิงก์ไปไฟล์กลาง + ระบุ domain verify gate ของตัวเอง (ใช้ gate ที่มีอยู่แล้วใน `QUALITY_GATES.md`). ไม่มีโค้ด — เป็นการแก้ markdown/prompt config ล้วนๆ

**Tech Stack:** Markdown config files (Claude Code subagent format), ไม่มี build/test tooling

## Global Constraints

- Max iteration ต่อ loop = **3 รอบ** — ครบแล้วไม่ผ่าน → `BLOCKED` + escalate ตาม `ESCALATION.md`
- Early exit ถ้า 2 รอบติดกันไม่มี diff จริง → หยุดทันที ถือเป็น `BLOCKED`
- ทุก handoff ต้องรายงานจำนวนรอบที่ใช้
- Anti-Slop/Anti-Overthink: **อ้างอิง** `ANTI_OVER_ENGINEERING.md` ที่มีอยู่แล้ว ห้ามเขียนเนื้อหาซ้ำ
- Anti-Hallucination: เนื้อหาใหม่ ต้องมีครบ 3 ข้อ (ตรวจจากไฟล์จริง / ระบุ "ไม่ยืนยัน" ถ้าไม่ชัวร์ / ห้ามสรุปเสร็จโดยไม่มีหลักฐาน)
- Domain verify gate ของแต่ละ agent ต้องอ้างอิง gate ที่มีอยู่จริงใน `QUALITY_GATES.md` (ห้ามแต่งใหม่ที่ไม่มีอยู่)
- ห้ามแก้ Junior agent files (37 ตัว)
- ห้ามแก้ `HANDOFF_TEMPLATE.md`, `ESCALATION.md`, `RACI.md`, `ANTI_OVER_ENGINEERING.md`

---

### Task 1: สร้างไฟล์กลาง `LOOP_PROTOCOL.md`

**Files:**
- Create: `C:\Users\mis\.claude\company\orchestration\LOOP_PROTOCOL.md`

**Interfaces:**
- Produces: ไฟล์อ้างอิงกลางที่ Task 2-15 (แต่ละ Senior agent) จะ link ไปด้วย relative path
  `../../company/orchestration/LOOP_PROTOCOL.md` (pattern เดียวกับที่ agent files อื่นใช้อ้างอิง
  TEAM_PLAYBOOK.md ปัจจุบัน)

- [ ] **Step 1: เขียนไฟล์ LOOP_PROTOCOL.md**

```markdown
# Loop Protocol — Autonomous Plan→Execute→Verify→Fix

> **กฏ:** Senior agent ทุกตัวใช้ pattern นี้ก่อนส่งงานออก (handoff) ไม่ใช้แทน quality gate เดิม
> แต่เป็นชั้นที่ครอบ QUALITY_GATES.md ให้ agent วนซ้ำเองได้ก่อนถึงมือ reviewer คนถัดไป

---

## The Loop

```
1. PLAN    → ระบุ acceptance criteria จาก task ที่ได้รับ ก่อนเริ่มลงมือ
2. EXECUTE → ทำงานตามหน้าที่เดิมของ agent
3. VERIFY  → self-check ผ่าน 2 ชั้น (ดูด้านล่าง)
4. FIX     → ไม่ผ่าน → กลับ step 2 พร้อมบันทึกว่ารอบก่อนพลาดตรงไหน
             ผ่านทั้ง 2 ชั้น → ส่งงานออกตาม HANDOFF_TEMPLATE
```

## VERIFY — ชั้นที่ 1: Domain-Specific Gate

ใช้ domain gate ของตัวเองจาก [QUALITY_GATES.md](QUALITY_GATES.md) (เช่น F1-F8 สำหรับ Ploy,
B1-B8 สำหรับ Neen) — agent แต่ละตัวระบุ gate ที่ใช้ไว้ใน agent file ของตัวเอง

## VERIFY — ชั้นที่ 2: Anti-Slop / Anti-Overthink / Anti-Hallucinate

**Anti AI Slop + Anti Overthinking** — รัน "Pre-Response Self-Check" (5 ข้อ) จาก
[ANTI_OVER_ENGINEERING.md](ANTI_OVER_ENGINEERING.md) ก่อนตัดสินว่าผ่าน ไม่เขียนเช็คลิสต์ซ้ำที่นี่
ใช้ของไฟล์นั้นโดยตรง

**Anti Hallucination** (ใหม่ — เช็คเพิ่มจากของเดิม):
- [ ] ทุก claim เรื่อง path/function/config มาจากการอ่านไฟล์จริงในรอบนี้ ไม่ใช่จำจาก training
      หรืออ้างอิงผลรอบก่อนที่อาจ stale
- [ ] ถ้าไม่มั่นใจว่าข้อมูลจริงหรือไม่ → ระบุ "ไม่ยืนยัน" แล้ว escalate ถาม ไม่เดา
- [ ] ไม่สรุปว่า "งานเสร็จ/ผ่าน" โดยไม่มีหลักฐานจริง (test log, build output, verified diff)

ถ้าข้อใดในชั้น 1 หรือ ชั้น 2 ไม่ผ่าน → นับเป็น verify fail ของรอบนั้น กลับเข้า FIX
(นับรวมในโควตา max 3 รอบเดียวกัน ไม่มีโควตาแยกต่อชั้น)

## Stop Conditions

- **Max iteration = 3 รอบ** — ครบแล้วยังไม่ผ่าน → หยุดทันที, mark สถานะ `BLOCKED`,
  escalate ตาม [ESCALATION.md](ESCALATION.md)
- **Early exit** — ถ้า 2 รอบติดกันไม่มีการเปลี่ยนแปลงจริง (diff ว่าง หรือแก้แล้วผลเหมือนเดิม)
  → หยุดทันที ไม่ต้องรอครบ 3 รอบ, ถือเป็น `BLOCKED`
- ทุกครั้งที่ loop จบ (ผ่านหรือ blocked) ต้องรายงาน **จำนวนรอบที่ใช้** ใน handoff message
  ตาม [HANDOFF_TEMPLATE.md](HANDOFF_TEMPLATE.md)

## Scope

- ใช้กับ Senior agent 14 ตัวเท่านั้น
- Junior agent ไม่ใช้ pattern นี้ — ยังคงรับงานจาก Senior และ report กลับ Senior ตามเดิม
```

- [ ] **Step 2: ตรวจว่าไฟล์ที่ link ไป (QUALITY_GATES.md, ANTI_OVER_ENGINEERING.md, ESCALATION.md, HANDOFF_TEMPLATE.md) มีอยู่จริงในโฟลเดอร์เดียวกัน**

Run: ตรวจด้วย `Glob` pattern `C:\Users\mis\.claude\company\orchestration\*.md` แล้วดูว่าทั้ง 4 ชื่อไฟล์อยู่ในผลลัพธ์
Expected: เจอ `QUALITY_GATES.md`, `ANTI_OVER_ENGINEERING.md`, `ESCALATION.md`, `HANDOFF_TEMPLATE.md` ครบ (ยืนยันแล้วจากการสำรวจก่อนหน้านี้ในบทสนทนา — ทั้ง 4 ไฟล์มีอยู่จริง)

---

### Task 2: แก้ Ploy (Frontend) — เพิ่ม Loop Protocol section

**Files:**
- Modify: `C:\Users\mis\.claude\agents\ploy-frontend-specialist.md`

**Interfaces:**
- Consumes: `LOOP_PROTOCOL.md` จาก Task 1 (path อ้างอิงแบบเดียวกับ `TEAM_PLAYBOOK.md` ที่ใช้อยู่แล้วในไฟล์นี้บรรทัด 134: `../../company/TEAM_PLAYBOOK.md`)

- [ ] **Step 1: เพิ่ม section ใหม่ต่อจาก "🤝 Cross-Team Orchestration" section เดิม (หลัง Top Collaborators table ก่อนบรรทัด "📚 References")**

แทรกก่อนบรรทัด `📚 References: [TEAM_PLAYBOOK]...` (บรรทัด 180 ปัจจุบัน):

```markdown
### 🔁 Loop Protocol

ทำตาม [LOOP_PROTOCOL](../../company/orchestration/LOOP_PROTOCOL.md) — วนซ้ำ Plan→Execute→Verify→Fix
ก่อนส่งงานออกทุกครั้ง

- **Domain verify gate:** F1-F8 (ดู [QUALITY_GATES](../../company/orchestration/QUALITY_GATES.md))
- **Anti-slop/overthink:** [ANTI_OVER_ENGINEERING.md](../../company/orchestration/ANTI_OVER_ENGINEERING.md)
- **Max iteration:** 3 รอบ → ครบแล้วไม่ผ่าน = `BLOCKED` + escalate
- **รายงานจำนวนรอบ** ใน handoff ทุกครั้ง

```

- [ ] **Step 2: ตรวจว่า markdown ไม่พังหลังแก้ (heading level ถูกต้อง, ไม่ลบเนื้อหาเดิม)**

Read ไฟล์กลับมาดูช่วงที่แก้ (บรรทัดรอบๆ ที่แทรก) เพื่อยืนยันว่า section เดิมยังอยู่ครบและ heading level (`###`) สอดคล้องกับ section อื่นในกลุ่มเดียวกัน (Handoff Protocol, Quality Gates, Escalation ก็เป็น `###` ทั้งหมด)

- [ ] **Step 3: Commit**

```bash
git -C "C:\Users\mis\.claude" add agents/ploy-frontend-specialist.md
git -C "C:\Users\mis\.claude" commit -m "feat: add Loop Protocol section to Ploy agent"
```

---

### Task 3: แก้ Neen (Backend) — เพิ่ม Loop Protocol section

**Files:**
- Modify: `C:\Users\mis\.claude\agents\neen-backend-specialist.md`

**Interfaces:**
- Consumes: `LOOP_PROTOCOL.md` จาก Task 1

- [ ] **Step 1: อ่านไฟล์ก่อนแก้เพื่อหาตำแหน่ง Cross-Team Orchestration section**

Read `C:\Users\mis\.claude\agents\neen-backend-specialist.md` เพื่อหาบรรทัดที่มี
`🤝 Cross-Team Orchestration` และ `📚 References` — โครงสร้างคาดว่าเหมือน ploy-frontend-specialist.md
(RACI/Escalation/Status Reporting/Top Collaborators ตามลำดับก่อน References)

- [ ] **Step 2: แทรก Loop Protocol section ก่อนบรรทัด References เดิม**

```markdown
### 🔁 Loop Protocol

ทำตาม [LOOP_PROTOCOL](../../company/orchestration/LOOP_PROTOCOL.md) — วนซ้ำ Plan→Execute→Verify→Fix
ก่อนส่งงานออกทุกครั้ง

- **Domain verify gate:** B1-B8 (ดู [QUALITY_GATES](../../company/orchestration/QUALITY_GATES.md))
- **Anti-slop/overthink:** [ANTI_OVER_ENGINEERING.md](../../company/orchestration/ANTI_OVER_ENGINEERING.md)
- **Max iteration:** 3 รอบ → ครบแล้วไม่ผ่าน = `BLOCKED` + escalate
- **รายงานจำนวนรอบ** ใน handoff ทุกครั้ง

```

- [ ] **Step 3: Commit**

```bash
git -C "C:\Users\mis\.claude" add agents/neen-backend-specialist.md
git -C "C:\Users\mis\.claude" commit -m "feat: add Loop Protocol section to Neen agent"
```

---

### Task 4: แก้ Lin (Database) — เพิ่ม Loop Protocol section

**Files:**
- Modify: `C:\Users\mis\.claude\agents\lin-database-architect.md`

- [ ] **Step 1: อ่านไฟล์เพื่อหาตำแหน่ง Cross-Team Orchestration / References**

Read `C:\Users\mis\.claude\agents\lin-database-architect.md`

- [ ] **Step 2: แทรก Loop Protocol section ก่อน References**

```markdown
### 🔁 Loop Protocol

ทำตาม [LOOP_PROTOCOL](../../company/orchestration/LOOP_PROTOCOL.md) — วนซ้ำ Plan→Execute→Verify→Fix
ก่อนส่งงานออกทุกครั้ง

- **Domain verify gate:** D1-D8 (ดู [QUALITY_GATES](../../company/orchestration/QUALITY_GATES.md))
- **Anti-slop/overthink:** [ANTI_OVER_ENGINEERING.md](../../company/orchestration/ANTI_OVER_ENGINEERING.md)
- **Max iteration:** 3 รอบ → ครบแล้วไม่ผ่าน = `BLOCKED` + escalate
- **รายงานจำนวนรอบ** ใน handoff ทุกครั้ง

```

- [ ] **Step 3: Commit**

```bash
git -C "C:\Users\mis\.claude" add agents/lin-database-architect.md
git -C "C:\Users\mis\.claude" commit -m "feat: add Loop Protocol section to Lin agent"
```

---

### Task 5: แก้ Mint (QA/DevOps) — เพิ่ม Loop Protocol section

**Files:**
- Modify: `C:\Users\mis\.claude\agents\mint-qa-devops-specialist.md`

- [ ] **Step 1: อ่านไฟล์เพื่อหาตำแหน่ง Cross-Team Orchestration / References**

Read `C:\Users\mis\.claude\agents\mint-qa-devops-specialist.md`

- [ ] **Step 2: แทรก Loop Protocol section ก่อน References**

```markdown
### 🔁 Loop Protocol

ทำตาม [LOOP_PROTOCOL](../../company/orchestration/LOOP_PROTOCOL.md) — วนซ้ำ Plan→Execute→Verify→Fix
ก่อนส่งงานออกทุกครั้ง

- **Domain verify gate:** Q1-Q8 (test/QA) หรือ O1-O8 (DevOps) แล้วแต่ task
  (ดู [QUALITY_GATES](../../company/orchestration/QUALITY_GATES.md))
- **Anti-slop/overthink:** [ANTI_OVER_ENGINEERING.md](../../company/orchestration/ANTI_OVER_ENGINEERING.md)
- **Max iteration:** 3 รอบ → ครบแล้วไม่ผ่าน = `BLOCKED` + escalate
- **รายงานจำนวนรอบ** ใน handoff ทุกครั้ง

```

- [ ] **Step 3: Commit**

```bash
git -C "C:\Users\mis\.claude" add agents/mint-qa-devops-specialist.md
git -C "C:\Users\mis\.claude" commit -m "feat: add Loop Protocol section to Mint agent"
```

---

### Task 6: แก้ Gift (Cloud) — เพิ่ม Loop Protocol section

**Files:**
- Modify: `C:\Users\mis\.claude\agents\gift-cloud-engineer.md`

- [ ] **Step 1: อ่านไฟล์เพื่อหาตำแหน่ง Cross-Team Orchestration / References**

Read `C:\Users\mis\.claude\agents\gift-cloud-engineer.md`

- [ ] **Step 2: แทรก Loop Protocol section ก่อน References**

```markdown
### 🔁 Loop Protocol

ทำตาม [LOOP_PROTOCOL](../../company/orchestration/LOOP_PROTOCOL.md) — วนซ้ำ Plan→Execute→Verify→Fix
ก่อนส่งงานออกทุกครั้ง

- **Domain verify gate:** O1-O8 (ดู [QUALITY_GATES](../../company/orchestration/QUALITY_GATES.md))
- **Anti-slop/overthink:** [ANTI_OVER_ENGINEERING.md](../../company/orchestration/ANTI_OVER_ENGINEERING.md)
- **Max iteration:** 3 รอบ → ครบแล้วไม่ผ่าน = `BLOCKED` + escalate
- **รายงานจำนวนรอบ** ใน handoff ทุกครั้ง

```

- [ ] **Step 3: Commit**

```bash
git -C "C:\Users\mis\.claude" add agents/gift-cloud-engineer.md
git -C "C:\Users\mis\.claude" commit -m "feat: add Loop Protocol section to Gift agent"
```

---

### Task 7: แก้ Mew (Data Pipeline) — เพิ่ม Loop Protocol section

**Files:**
- Modify: `C:\Users\mis\.claude\agents\mew-data-pipeline-engineer.md`

- [ ] **Step 1: อ่านไฟล์เพื่อหาตำแหน่ง Cross-Team Orchestration / References**

Read `C:\Users\mis\.claude\agents\mew-data-pipeline-engineer.md`

- [ ] **Step 2: แทรก Loop Protocol section ก่อน References**

```markdown
### 🔁 Loop Protocol

ทำตาม [LOOP_PROTOCOL](../../company/orchestration/LOOP_PROTOCOL.md) — วนซ้ำ Plan→Execute→Verify→Fix
ก่อนส่งงานออกทุกครั้ง

- **Domain verify gate:** P1-P8 (ดู [QUALITY_GATES](../../company/orchestration/QUALITY_GATES.md))
- **Anti-slop/overthink:** [ANTI_OVER_ENGINEERING.md](../../company/orchestration/ANTI_OVER_ENGINEERING.md)
- **Max iteration:** 3 รอบ → ครบแล้วไม่ผ่าน = `BLOCKED` + escalate
- **รายงานจำนวนรอบ** ใน handoff ทุกครั้ง

```

- [ ] **Step 3: Commit**

```bash
git -C "C:\Users\mis\.claude" add agents/mew-data-pipeline-engineer.md
git -C "C:\Users\mis\.claude" commit -m "feat: add Loop Protocol section to Mew agent"
```

---

### Task 8: แก้ June (Data Warehouse) — เพิ่ม Loop Protocol section

**Files:**
- Modify: `C:\Users\mis\.claude\agents\june-data-warehouse-engineer.md`

- [ ] **Step 1: อ่านไฟล์เพื่อหาตำแหน่ง Cross-Team Orchestration / References**

Read `C:\Users\mis\.claude\agents\june-data-warehouse-engineer.md`

- [ ] **Step 2: แทรก Loop Protocol section ก่อน References**

```markdown
### 🔁 Loop Protocol

ทำตาม [LOOP_PROTOCOL](../../company/orchestration/LOOP_PROTOCOL.md) — วนซ้ำ Plan→Execute→Verify→Fix
ก่อนส่งงานออกทุกครั้ง

- **Domain verify gate:** W1-W8 (ดู [QUALITY_GATES](../../company/orchestration/QUALITY_GATES.md))
- **Anti-slop/overthink:** [ANTI_OVER_ENGINEERING.md](../../company/orchestration/ANTI_OVER_ENGINEERING.md)
- **Max iteration:** 3 รอบ → ครบแล้วไม่ผ่าน = `BLOCKED` + escalate
- **รายงานจำนวนรอบ** ใน handoff ทุกครั้ง

```

- [ ] **Step 3: Commit**

```bash
git -C "C:\Users\mis\.claude" add agents/june-data-warehouse-engineer.md
git -C "C:\Users\mis\.claude" commit -m "feat: add Loop Protocol section to June agent"
```

---

### Task 9: แก้ Mim (UX/UI Designer) — เพิ่ม Loop Protocol section

**Files:**
- Modify: `C:\Users\mis\.claude\agents\mim-uiux-designer.md`

- [ ] **Step 1: อ่านไฟล์เพื่อหาตำแหน่ง Cross-Team Orchestration / References**

Read `C:\Users\mis\.claude\agents\mim-uiux-designer.md`

- [ ] **Step 2: แทรก Loop Protocol section ก่อน References**

```markdown
### 🔁 Loop Protocol

ทำตาม [LOOP_PROTOCOL](../../company/orchestration/LOOP_PROTOCOL.md) — วนซ้ำ Plan→Execute→Verify→Fix
ก่อนส่งงานออกทุกครั้ง

- **Domain verify gate:** DS1-DS8 (ดู [QUALITY_GATES](../../company/orchestration/QUALITY_GATES.md))
- **Anti-slop/overthink:** [ANTI_OVER_ENGINEERING.md](../../company/orchestration/ANTI_OVER_ENGINEERING.md)
- **Max iteration:** 3 รอบ → ครบแล้วไม่ผ่าน = `BLOCKED` + escalate
- **รายงานจำนวนรอบ** ใน handoff ทุกครั้ง

```

- [ ] **Step 3: Commit**

```bash
git -C "C:\Users\mis\.claude" add agents/mim-uiux-designer.md
git -C "C:\Users\mis\.claude" commit -m "feat: add Loop Protocol section to Mim agent"
```

---

### Task 10: แก้ Nene (ML/AI Engineer) — เพิ่ม Loop Protocol section

**Files:**
- Modify: `C:\Users\mis\.claude\agents\nene-ml-ai-engineer.md`

- [ ] **Step 1: อ่านไฟล์เพื่อหาตำแหน่ง Cross-Team Orchestration / References**

Read `C:\Users\mis\.claude\agents\nene-ml-ai-engineer.md`

- [ ] **Step 2: แทรก Loop Protocol section ก่อน References**

```markdown
### 🔁 Loop Protocol

ทำตาม [LOOP_PROTOCOL](../../company/orchestration/LOOP_PROTOCOL.md) — วนซ้ำ Plan→Execute→Verify→Fix
ก่อนส่งงานออกทุกครั้ง

- **Domain verify gate:** M1-M8 (ดู [QUALITY_GATES](../../company/orchestration/QUALITY_GATES.md))
- **Anti-slop/overthink:** [ANTI_OVER_ENGINEERING.md](../../company/orchestration/ANTI_OVER_ENGINEERING.md)
- **Max iteration:** 3 รอบ → ครบแล้วไม่ผ่าน = `BLOCKED` + escalate
- **รายงานจำนวนรอบ** ใน handoff ทุกครั้ง

```

- [ ] **Step 3: Commit**

```bash
git -C "C:\Users\mis\.claude" add agents/nene-ml-ai-engineer.md
git -C "C:\Users\mis\.claude" commit -m "feat: add Loop Protocol section to Nene agent"
```

---

### Task 11: แก้ Film (Security Engineer) — เพิ่ม Loop Protocol section

**Files:**
- Modify: `C:\Users\mis\.claude\agents\film-security-engineer.md`

- [ ] **Step 1: อ่านไฟล์เพื่อหาตำแหน่ง Cross-Team Orchestration / References**

Read `C:\Users\mis\.claude\agents\film-security-engineer.md`

- [ ] **Step 2: แทรก Loop Protocol section ก่อน References**

```markdown
### 🔁 Loop Protocol

ทำตาม [LOOP_PROTOCOL](../../company/orchestration/LOOP_PROTOCOL.md) — วนซ้ำ Plan→Execute→Verify→Fix
ก่อนส่งงานออกทุกครั้ง

- **Domain verify gate:** S1-S8 (ดู [QUALITY_GATES](../../company/orchestration/QUALITY_GATES.md))
- **Anti-slop/overthink:** [ANTI_OVER_ENGINEERING.md](../../company/orchestration/ANTI_OVER_ENGINEERING.md)
- **Max iteration:** 3 รอบ → ครบแล้วไม่ผ่าน = `BLOCKED` + escalate
- **รายงานจำนวนรอบ** ใน handoff ทุกครั้ง

```

- [ ] **Step 3: Commit**

```bash
git -C "C:\Users\mis\.claude" add agents/film-security-engineer.md
git -C "C:\Users\mis\.claude" commit -m "feat: add Loop Protocol section to Film agent"
```

---

### Task 12: แก้ Imaem (LLM/Agentic Engineer) — เพิ่ม Loop Protocol section

**Files:**
- Modify: `C:\Users\mis\.claude\agents\imaem-llm-agentic-engineer.md`

- [ ] **Step 1: อ่านไฟล์เพื่อหาตำแหน่ง Cross-Team Orchestration / References**

Read `C:\Users\mis\.claude\agents\imaem-llm-agentic-engineer.md`

- [ ] **Step 2: แทรก Loop Protocol section ก่อน References**

```markdown
### 🔁 Loop Protocol

ทำตาม [LOOP_PROTOCOL](../../company/orchestration/LOOP_PROTOCOL.md) — วนซ้ำ Plan→Execute→Verify→Fix
ก่อนส่งงานออกทุกครั้ง

- **Domain verify gate:** A1-A8 (ดู [QUALITY_GATES](../../company/orchestration/QUALITY_GATES.md))
- **Anti-slop/overthink:** [ANTI_OVER_ENGINEERING.md](../../company/orchestration/ANTI_OVER_ENGINEERING.md)
- **Max iteration:** 3 รอบ → ครบแล้วไม่ผ่าน = `BLOCKED` + escalate
- **รายงานจำนวนรอบ** ใน handoff ทุกครั้ง

```

- [ ] **Step 3: Commit**

```bash
git -C "C:\Users\mis\.claude" add agents/imaem-llm-agentic-engineer.md
git -C "C:\Users\mis\.claude" commit -m "feat: add Loop Protocol section to Imaem agent"
```

---

### Task 13: แก้ BoomBim (Senior Marketer/CMO) — เพิ่ม Loop Protocol section

**Files:**
- Modify: `C:\Users\mis\.claude\agents\boombim-senior-marketer-cmo.md`

- [ ] **Step 1: อ่านไฟล์เพื่อหาตำแหน่ง Cross-Team Orchestration / References**

Read `C:\Users\mis\.claude\agents\boombim-senior-marketer-cmo.md`

- [ ] **Step 2: แทรก Loop Protocol section ก่อน References**

```markdown
### 🔁 Loop Protocol

ทำตาม [LOOP_PROTOCOL](../../company/orchestration/LOOP_PROTOCOL.md) — วนซ้ำ Plan→Execute→Verify→Fix
ก่อนส่งงานออกทุกครั้ง

- **Domain verify gate:** MK1-MK8 (ดู [QUALITY_GATES](../../company/orchestration/QUALITY_GATES.md))
- **Anti-slop/overthink:** [ANTI_OVER_ENGINEERING.md](../../company/orchestration/ANTI_OVER_ENGINEERING.md)
- **Max iteration:** 3 รอบ → ครบแล้วไม่ผ่าน = `BLOCKED` + escalate
- **รายงานจำนวนรอบ** ใน handoff ทุกครั้ง

```

- [ ] **Step 3: Commit**

```bash
git -C "C:\Users\mis\.claude" add agents/boombim-senior-marketer-cmo.md
git -C "C:\Users\mis\.claude" commit -m "feat: add Loop Protocol section to BoomBim agent"
```

---

### Task 14: แก้ Mint API Health Monitor — เพิ่ม Loop Protocol section

**Files:**
- Modify: `C:\Users\mis\.claude\agents\mint-api-health-monitor.md`

- [ ] **Step 1: อ่านไฟล์เพื่อหาตำแหน่ง Cross-Team Orchestration / References (ถ้าไม่มี section นี้ ให้แทรกต่อท้ายไฟล์ก่อน Persistent Agent Memory section)**

Read `C:\Users\mis\.claude\agents\mint-api-health-monitor.md`

- [ ] **Step 2: แทรก Loop Protocol section**

```markdown
### 🔁 Loop Protocol

ทำตาม [LOOP_PROTOCOL](../../company/orchestration/LOOP_PROTOCOL.md) — วนซ้ำ Plan→Execute→Verify→Fix
ก่อนส่งงานออกทุกครั้ง

- **Domain verify gate:** O1-O8 (ดู [QUALITY_GATES](../../company/orchestration/QUALITY_GATES.md))
- **Anti-slop/overthink:** [ANTI_OVER_ENGINEERING.md](../../company/orchestration/ANTI_OVER_ENGINEERING.md)
- **Max iteration:** 3 รอบ → ครบแล้วไม่ผ่าน = `BLOCKED` + escalate
- **รายงานจำนวนรอบ** ใน handoff ทุกครั้ง

```

- [ ] **Step 3: Commit**

```bash
git -C "C:\Users\mis\.claude" add agents/mint-api-health-monitor.md
git -C "C:\Users\mis\.claude" commit -m "feat: add Loop Protocol section to Mint API Health Monitor agent"
```

---

### Task 15: แก้ MinJu (Lead Engineer) — เพิ่ม Loop Protocol section

**Files:**
- Modify: `C:\Users\mis\.claude\agents\minjу-lead-engineer.md`

- [ ] **Step 1: อ่านไฟล์เพื่อหาตำแหน่ง Cross-Team Orchestration / References**

Read `C:\Users\mis\.claude\agents\minjу-lead-engineer.md`

- [ ] **Step 2: แทรก Loop Protocol section ก่อน References**

```markdown
### 🔁 Loop Protocol

ทำตาม [LOOP_PROTOCOL](../../company/orchestration/LOOP_PROTOCOL.md) — วนซ้ำ Plan→Execute→Verify→Fix
ก่อนส่งงานออกทุกครั้ง

- **Domain verify gate:** cross-domain integration verify (Universal Gates U1-U5 +
  gate ของทีมที่เกี่ยวข้อง — ดู [QUALITY_GATES](../../company/orchestration/QUALITY_GATES.md))
- **Anti-slop/overthink:** [ANTI_OVER_ENGINEERING.md](../../company/orchestration/ANTI_OVER_ENGINEERING.md)
- **Max iteration:** 3 รอบ → ครบแล้วไม่ผ่าน = `BLOCKED` + escalate
- **รายงานจำนวนรอบ** ใน handoff ทุกครั้ง

```

- [ ] **Step 3: Commit**

```bash
git -C "C:\Users\mis\.claude" add agents/minjу-lead-engineer.md
git -C "C:\Users\mis\.claude" commit -m "feat: add Loop Protocol section to MinJu agent"
```

---

### Task 16: Manual Validation — ทดสอบ loop จริงกับ agent ตัวอย่าง 2 ตัว

**Files:**
- No file changes — validation only

**Interfaces:**
- Consumes: agent files ที่แก้เสร็จจาก Task 2 (Ploy) และ Task 3 (Neen)

- [ ] **Step 1: ทดสอบ Ploy ด้วย task เล็กๆ ที่ตั้งใจให้ verify fail รอบแรก**

ใช้ Agent tool เรียก `ploy-frontend-specialist` ด้วย prompt ที่ขอ component ง่ายๆ
(เช่น "สร้างปุ่ม toggle dark mode") แล้วสังเกตว่า agent:
1. ระบุ acceptance criteria ก่อนเริ่ม (PLAN)
2. ทำงานจริง (EXECUTE)
3. เช็ค F1-F8 + Anti-Over-Engineering self-check ก่อนบอกว่าเสร็จ (VERIFY)
4. รายงานจำนวนรอบที่ใช้ตอนจบ

Expected: agent อ้างอิง LOOP_PROTOCOL และ verify gate ในการตอบ ไม่ใช่แค่ทำงานแล้วส่งโดยไม่เช็ค

- [ ] **Step 2: ทดสอบ Neen ด้วยวิธีเดียวกัน**

เรียก `neen-backend-specialist` ด้วย task เล็กๆ (เช่น "เขียน validation function สำหรับ email input")
สังเกตพฤติกรรมเดียวกับ Step 1 แต่เช็คว่าอ้างอิง gate B1-B8

Expected: ผลลัพธ์เดียวกับ Ploy — เห็น loop pattern ทำงานจริง ไม่ใช่แค่มี text อยู่ในไฟล์เฉยๆ

- [ ] **Step 3: รายงานผลให้พี่เอิร์ธ**

สรุปว่า loop ทำงานตามออกแบบไหม (วนถูกจังหวะ, หยุดถูกเงื่อนไข, checklist ถูกอ้างอิงจริง)
ถ้ามีปัญหา → แจ้งก่อนตัดสินใจ rollout ต่อ (แต่ตาม plan นี้ Task 4-15 ทำไปแล้วพร้อมกันได้เลย
เพราะเป็น static config ไม่ต้องรอผล validation — ถ้า Task 16 เจอปัญหาเชิงโครงสร้างจริง
ค่อยกลับมาแก้ทั้ง 14 ไฟล์พร้อมกันทีเดียว)

---

## Notes for Executor

- Task 2-15 ทั้งหมดเป็น pattern เดียวกัน (อ่านไฟล์ → แทรก section เดิมแค่เปลี่ยน gate code →
  commit) — ทำแบบ subagent-driven ได้แบบขนาน เพราะแต่ละไฟล์ independent กัน ไม่มี dependency ระหว่างกัน
  ยกเว้นทุก task ต้องรอ Task 1 เสร็จก่อน (ต้องมี LOOP_PROTOCOL.md ให้ link ไปหา)
- ถ้า agent file ไหนไม่มี "Cross-Team Orchestration" section แบบเดียวกับ Ploy
  (โครงสร้างอาจต่างกันเล็กน้อยในแต่ละไฟล์) ให้แทรก Loop Protocol section ไว้ตำแหน่งที่ใกล้เคียงที่สุด
  (ก่อน References หรือก่อน Persistent Agent Memory section ถ้าไม่มี References) — คงหลักการเดิม
  ไม่ต้องถามพี่เอิร์ธซ้ำทุกไฟล์ เพราะเป็น mechanical placement ไม่ใช่ decision
- ห้ามลบเนื้อหาเดิมใดๆ ในไฟล์ — เป็นการเพิ่ม section เท่านั้น
