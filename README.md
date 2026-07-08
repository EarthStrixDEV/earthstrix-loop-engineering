# EarthStrix Loop Engineering

Autonomous **Plan → Execute → Verify → Fix** loop pattern สำหรับ Senior agent ทั้ง 14 ตัวของทีม EarthStrix SoftwareHouse — ให้แต่ละ agent วนตรวจสอบงานตัวเองก่อนส่งต่อ (handoff) แทนที่จะส่งงานแบบ one-shot แล้วรอ reviewer จับผิดทีหลัง

> เอกสารนี้เป็นส่วนเสริม (layer) บนระบบ orchestration เดิมของ EarthStrix — ไม่ได้แทนที่ Quality Gates, Handoff Template, หรือ Escalation ที่มีอยู่แล้ว

---

## ทำไมต้องมี Loop Protocol

ก่อนหน้านี้ Senior agent แต่ละตัวส่งงานออกทันทีหลังทำเสร็จ (one-shot) — ถ้าพลาด ต้องรอ reviewer/QA คนถัดไปจับได้ก่อนถึงจะแก้ ทำให้ feedback loop ช้าและพลาดง่าย

Loop Protocol เพิ่มขั้นตอน **self-verify ก่อนส่งออก** ให้ agent ตรวจงานตัวเองซ้ำจนผ่านเกณฑ์ หรือหยุดและ escalate ถ้าติดจริง — ไม่ปล่อยให้วนไม่จบ (infinite loop) หรือใช้ token เกินความจำเป็น

## The Loop

```
1. PLAN    → ระบุ acceptance criteria จาก task ที่ได้รับ ก่อนเริ่มลงมือ
2. EXECUTE → ทำงานตามหน้าที่เดิมของ agent
3. VERIFY  → self-check ผ่าน 2 ชั้น (ดูหัวข้อถัดไป)
4. FIX     → ไม่ผ่าน → กลับ step 2 พร้อมบันทึกว่ารอบก่อนพลาดตรงไหน
             ผ่านทั้ง 2 ชั้น → ส่งงานออกตาม HANDOFF_TEMPLATE
```

### VERIFY — ชั้นที่ 1: Domain-Specific Gate

ใช้ quality gate เฉพาะโดเมนของตัวเอง (อ้างอิงจาก `QUALITY_GATES.md` ที่มีอยู่แล้วในระบบ orchestration หลัก) เช่น:

| Agent | Gate Code | โดเมน |
|---|---|---|
| Ploy | F1–F8 | Frontend |
| Neen | B1–B8 | Backend |
| Lin | D1–D8 | Database |
| Mint (QA/DevOps) | Q1–Q8 / O1–O8 | Test / DevOps |
| Gift | O1–O8 | Cloud Infra |
| Mew | P1–P8 | Data Pipeline |
| June | W1–W8 | Data Warehouse |
| Mim | DS1–DS8 | Design |
| Nene | M1–M8 | ML/AI |
| Film | S1–S8 | Security |
| Imaem | A1–A8 | LLM/Agentic |
| BoomBim | MK1–MK8 | Marketing |
| Mint API Health Monitor | O1–O8 | API Health |
| MinJu | U1–U5 + cross-domain | Lead/Integration |

### VERIFY — ชั้นที่ 2: Anti-Slop / Anti-Overthink / Anti-Hallucinate

**Anti AI Slop + Anti Overthinking** — อ้างอิง "Pre-Response Self-Check" จาก `ANTI_OVER_ENGINEERING.md` ที่มีอยู่แล้วในระบบ (ไม่เขียนซ้ำ):
- ไม่ทำเกิน scope ที่สั่ง
- ไม่มี boilerplate ที่ไม่ถูกใช้จริง
- ถ้า 2 รอบติดกันแก้แล้วไม่มี diff จริง → เข้าเงื่อนไข early-exit ทันที

**Anti Hallucination** (ส่วนที่เพิ่มใหม่):
- ทุก claim เรื่อง path/function/config ต้องมาจากการอ่านไฟล์จริงในรอบนั้น ไม่ใช่จำจาก training หรืออ้างอิงผลรอบก่อนที่อาจ stale
- ไม่มั่นใจ → ระบุ "ไม่ยืนยัน" แล้ว escalate ถาม ไม่เดา
- ห้ามสรุปว่า "งานเสร็จ/ผ่าน" โดยไม่มีหลักฐานจริง (test log, build output, verified diff)

ไม่ผ่านข้อใดในชั้น 1 หรือ 2 → นับเป็น verify fail ของรอบนั้น กลับเข้า FIX (นับรวมในโควตาเดียวกัน ไม่มีโควตาแยกต่อชั้น)

## Stop Conditions

| เงื่อนไข | ผลลัพธ์ |
|---|---|
| ครบ 3 รอบยังไม่ผ่าน | หยุดทันที → mark `BLOCKED` → escalate ตาม `ESCALATION.md` |
| 2 รอบติดกันไม่มี diff จริง | หยุดทันที (early exit) → ถือเป็น `BLOCKED` |
| ทุกครั้งที่ loop จบ (ผ่าน/blocked) | ต้องรายงานจำนวนรอบที่ใช้ใน handoff message |

## Scope

- ใช้กับ **Senior agent 14 ตัวเท่านั้น**
- **Junior agent ไม่ใช้ pattern นี้** — ยังคงรับงานจาก Senior และ report กลับ Senior ตามเดิม ไม่มี autonomous loop
- ไม่แก้ไข `HANDOFF_TEMPLATE.md`, `ESCALATION.md`, `RACI.md`, `ANTI_OVER_ENGINEERING.md` เดิม — ใช้ของเดิมทั้งหมด

## โครงสร้าง Repo

```
.
├── company/orchestration/
│   └── LOOP_PROTOCOL.md              ← ไฟล์กลาง single source of truth ของ pattern
├── agents/
│   └── *.md                          ← Senior agent 14 ไฟล์ (แต่ละไฟล์อ้างอิง Loop Protocol
│                                         + ระบุ domain verify gate ของตัวเอง)
└── docs/superpowers/
    ├── specs/2026-07-08-loop-capable-senior-agents-design.md   ← design spec
    └── plans/2026-07-08-loop-capable-senior-agents.md          ← implementation plan
```

## ⚠️ ข้อจำกัดที่ทราบอยู่แล้ว (Known Limitation)

Loop Protocol ในเวอร์ชันนี้เป็น **text instruction ในระดับ system prompt เท่านั้น** — ไม่มีกลไกบังคับทางเทคนิค (ไม่มี hook, ไม่มี schema-forced tool call, ไม่มี automated check)

จากการทดสอบจริง (validate ด้วย Ploy และ Neen) พบว่า agent **ไม่ได้แสดงพฤติกรรมวน Plan→Verify→Fix ที่มองเห็นได้เสมอไป** แม้จะมี instruction ระบุไว้ทั้งในโซน reference และโซน Workflow แล้วก็ตาม — เป็นข้อจำกัดโดยธรรมชาติของแนวทาง prompt-based instruction ไม่ใช่บั๊กที่แก้ได้ด้วยการจัดตำแหน่งข้อความใหม่

**ถ้าต้องการ enforcement จริง** ต้องเพิ่มกลไกระดับ harness แยกต่างหาก เช่น:
- Stop hook ที่ตรวจ output format ก่อนปิด session
- Schema-forced structured output ผ่าน tool call
- Automated CI check บน handoff document

งานส่วนนี้ยังไม่ได้ทำ — อยู่นอก scope ของ rollout ครั้งนี้

## Credits

ออกแบบและ implement โดยทีม EarthStrix SoftwareHouse (2026-07-08) ผ่านกระบวนการ brainstorm → spec → implementation plan → subagent-driven rollout