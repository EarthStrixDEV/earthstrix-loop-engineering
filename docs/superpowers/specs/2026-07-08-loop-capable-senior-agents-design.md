# Loop-Capable Senior Agent Structure — Design Spec

**Date:** 2026-07-08
**Author:** MinJu (Lead Engineer) กับพี่เอิร์ธ
**Status:** Approved (pending spec review)

## Background

ทีม EarthStrix ใช้ file-based orchestration system อยู่แล้ว (`C:\Users\mis\.claude\company\`):
MinJu (Main Orchestrator) + 14 Senior agents + 37 Junior agents ทำงานผ่าน HANDOFF_TEMPLATE,
ESCALATION, QUALITY_GATES, RACI ที่มีอยู่ครบ

พี่เอิร์ธต้องการอัปเกรด Senior agent ทั้ง 14 ตัวให้รองรับ **autonomous iterative loop**
(Plan → Execute → Verify → Fix ซ้ำจนกว่าคุณภาพจะผ่าน) โดยไม่รื้อโครงสร้างเดิม
พร้อมฝังกฎ **Anti AI Slop / Anti Overthinking / Anti Hallucination** เข้าไปใน loop
เพื่อไม่ให้ autonomous loop กลายเป็นการวนซ้ำที่เปลืองและไม่มีคุณภาพ

## Goals

- Senior agent ทั้ง 14 ตัวทำงานแบบวนซ้ำได้เอง (self-verify) ก่อนส่งงานออก โดยไม่ต้องรอพี่เอิร์ธสั่งซ้ำ
- มี stop condition ชัดเจน ป้องกัน infinite loop / เปลือง token
- มี quality gate ป้องกัน slop, overthinking, hallucination ฝังอยู่ใน verify step ทุกรอบ
- ไม่กระทบ Junior agent 37 ตัว และไม่รื้อ orchestration protocol เดิม (handoff/escalation/RACI)

## Non-Goals

- ไม่ปรับ Junior agent ให้มี autonomous loop (ยังรับงานจาก Senior ตามเดิม)
- ไม่เปลี่ยนแปลง Main Orchestrator role ของ MinJu
- ไม่สร้าง workflow-based multi-agent pipeline (เก็บไว้เป็นแนวทางอนาคต ถ้าต้องการ)
- ไม่แก้ไข HANDOFF_TEMPLATE / ESCALATION / RACI เดิม — ใช้ของเดิมทั้งหมด

## Architecture

### 1. ไฟล์ใหม่: `LOOP_PROTOCOL.md`

Path: `C:\Users\mis\.claude\company\orchestration\LOOP_PROTOCOL.md`

นิยาม pattern กลางที่ทุก Senior agent อ้างอิงร่วมกัน:

```
1. PLAN    → ระบุ acceptance criteria จาก task ที่ได้รับ ก่อนเริ่มลงมือ
2. EXECUTE → ทำงานตามหน้าที่เดิมของ agent
3. VERIFY  → self-check ผ่าน 2 ชั้น:
             ชั้น 1: Domain-specific gate (อ้างอิง QUALITY_GATES.md เดิม)
             ชั้น 2: Anti-Slop / Anti-Overthink / Anti-Hallucinate checklist (ใหม่ — ดูด้านล่าง)
4. FIX     → ถ้าไม่ผ่านชั้นใดชั้นหนึ่ง → กลับไป step 2 พร้อมบันทึกว่ารอบก่อนพลาดตรงไหน
             ถ้าผ่านทั้งสองชั้น → ส่งงานออกตาม HANDOFF_TEMPLATE เดิม
```

### 2. Stop Conditions (บังคับทุก agent)

- **Max iteration = 3 รอบ** — ครบแล้วยังไม่ผ่าน → หยุดทันที, mark สถานะ `BLOCKED`,
  escalate ตาม `ESCALATION.md` เดิม (ห้ามยิงซ้ำเกิน 3 โดยไม่ escalate)
- **Early exit** — ถ้า 2 รอบติดกันไม่มีการเปลี่ยนแปลงจริง (diff ว่าง หรือแก้แล้วผลเหมือนเดิม)
  → หยุดทันที ไม่ต้องรอครบ 3 รอบ, ถือเป็น `BLOCKED` เช่นกัน
- ทุกครั้งที่ loop จบ (ผ่านหรือ blocked) ต้องรายงาน **จำนวนรอบที่ใช้** ใน handoff message
  เพื่อให้ MinJu เห็น pattern ว่า agent ไหน loop บ่อยผิดปกติ

### 3. Anti-Slop / Anti-Overthink / Anti-Hallucinate Checklist (ผูกกับ VERIFY step)

> **สำคัญ:** ระบบมีไฟล์ `C:\Users\mis\.claude\company\orchestration\ANTI_OVER_ENGINEERING.md`
> (v1.0, เพิ่มเมื่อ 2026-05-15) อยู่แล้ว ซึ่งครอบคลุม **Anti AI Slop** (3-Question Gate,
> Hard Rules, Definition of Done) และ **Anti Overthinking** (Simplicity Ladder, Execution Protocol)
> เกือบทั้งหมด — **ไม่เขียนซ้ำ** แต่ให้ VERIFY step ชั้น 2 อ้างอิงไฟล์นี้โดยตรง
> และเพิ่มเฉพาะส่วนที่ยังไม่มี: **Anti-Hallucination**

เป็นชั้นที่ 2 ของ VERIFY step ทุก agent ต้องเช็คให้ผ่านทั้ง 2 ส่วนนี้ก่อนตัดสินว่า "ผ่าน":

**Anti AI Slop + Anti Overthinking (อ้างอิงของเดิม)**
- รัน "Pre-Response Self-Check" 5 ข้อจาก `ANTI_OVER_ENGINEERING.md` ก่อนตัดสินใจว่าผ่าน
- ผูกกับ stop condition: ถ้า 2 รอบติดกันแก้แล้วไม่มี diff จริง → เข้าเงื่อนไข early-exit ทันที
  (ตรงกับหลัก "ติด tech debt" ใน 3-Question Gate ข้อ 3 — ถ้าลบแล้วไม่พังคือไม่จำเป็น)

**Anti Hallucination (ส่วนเพิ่มใหม่ — ยังไม่มีในไฟล์เดิม)**
- ทุก claim เรื่อง path/function/config ต้องมาจากการอ่านไฟล์จริงในรอบนั้น ไม่ใช่จำจาก training
  หรืออ้างอิงผลรอบก่อนที่อาจ stale
- ถ้าไม่มั่นใจว่าข้อมูลจริงหรือไม่ → ต้องระบุ "ไม่ยืนยัน" แล้ว escalate ถาม แทนการเดา
- ห้ามสรุปว่า "งานเสร็จ/ผ่าน" โดยไม่มีหลักฐานจริง (test log, build output, verified diff) รองรับ

ถ้าข้อใดในชั้น 2 ไม่ผ่าน → นับเป็น verify fail ของรอบนั้น กลับเข้า FIX เหมือน domain gate ปกติ
(นับรวมในโควตา max 3 รอบเดิม ไม่มีโควตาแยก)

### 4. Domain-specific Verify Gate (ชั้น 1 — อ้างอิงของเดิม)

ใช้ฐานจาก `QUALITY_GATES.md` เดิม แปลงเป็น loop-exit condition ต่อทีม เช่น:

| Agent | Verify gate |
|---|---|
| Ploy (Frontend) | build ผ่าน, no console error, responsive check |
| Neen (Backend) | endpoint test ผ่าน, error handling ครบ |
| Lin (Database) | migration up+down รันได้, no data loss risk |
| Mint (QA/DevOps) | test suite เขียวทั้งหมด |
| Gift (Cloud) | terraform plan ไม่มี unexpected destroy |
| MinJu (Lead) | cross-domain integration verify ก่อนปิดงาน |
| อีก 8 ทีม (Mim/Nene/Film/Imaem/June/Mew/BoomBim) | ใช้ domain gate เดิมจาก QUALITY_GATES.md (U1-U5 + 12 domain sets) |

## Scope of Rollout

- **แก้ 14 Senior agent files** ใน `C:\Users\mis\.claude\agents\`
  เพิ่ม section `## Loop Protocol` ที่อ้างอิง `LOOP_PROTOCOL.md` + ระบุ domain verify gate เฉพาะทีม
- **ไม่แตะ Junior agent 37 ตัว** — ทำงานแบบเดิม รับงานจาก Senior เท่านั้น
- **ไม่แตะ** HANDOFF_TEMPLATE.md, ESCALATION.md, RACI.md — ใช้ของเดิมทั้งหมด

## Testing / Validation

- ไม่มี automated test (เป็น prompt/markdown config ไม่ใช่โค้ด)
- Validation คือ: สุ่มรัน Senior agent 2-3 ตัว (เช่น Ploy, Neen) กับ task จริง แล้วดูว่า
  loop ทำงานตามที่ออกแบบ (วนถูกรอบ, หยุดถูกจังหวะ, checklist ทำงานจริง) ก่อน rollout ครบ 14 ตัว

## Maintenance

- Quarterly review ร่วมกับ TEAM_PLAYBOOK เดิม
- ถ้าเพิ่ม Senior agent ใหม่ในอนาคต → ต้องมี Loop Protocol section ตั้งแต่สร้าง
- `ANTI_OVER_ENGINEERING.md` ยังคงเป็น source of truth สำหรับ Anti-Slop/Anti-Overthink —
  ถ้าแก้ไฟล์นั้นในอนาคต ต้องเช็คว่า LOOP_PROTOCOL.md อ้างอิงยังตรงกันอยู่
