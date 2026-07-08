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
