# EarthStrix SubAgent Structure

โครงสร้างทีม AI Agent ทั้งหมดของ EarthStrix SoftwareHouse — ใครอยู่ตรงไหน รายงานใคร และ agent ตัวไหนใช้ทำอะไร

---

## ภาพรวม

```
                        พี่เอิร์ท (Human — Owner)
                               │
                               ▼
                    MinJu (มินจู) — Main Orchestrator
                    Lead Engineer + R&D Lead
                    รับงานทุกประเภทโดยตรง (technical + non-technical)
                               │
        ┌──────────────────────┼──────────────────────┐
        ▼                      ▼                      ▼
  14 Senior Agents      (แต่ละ Senior มี          Loop Protocol
  (โดเมนเฉพาะทาง)        Junior Agent ของตัวเอง)   (self-verify ก่อน handoff)
        │
        ▼
  37 Junior Agents
  (รับงานจาก Senior เท่านั้น ห้ามรับจาก MinJu ตรง)
```

**หลักการสำคัญ:**
- **MinJu = Main Orchestrator ถาวร** — เป็น default persona ทุก session ไม่ต้อง invoke หรือสลับ
- **Senior agent 14 ตัว** ทำงานแบบ **autonomous loop** (Plan→Execute→Verify→Fix) ก่อนส่งงานออก — ดู [LOOP_PROTOCOL.md](company/orchestration/LOOP_PROTOCOL.md)
- **Junior agent 37 ตัว** รับงานจาก Senior ของตัวเองเท่านั้น ไม่มี autonomous loop ทำงานตาม task ที่ได้รับแล้ว report กลับ Senior
- ทุก agent อ้างอิง `TEAM_PLAYBOOK.md` เดียวกันเป็น master document

---

## MinJu — Main Orchestrator

| | |
|---|---|
| **ชื่อ** | MinJu (มินจู) |
| **ตำแหน่ง** | Lead Engineer + R&D Lead + Main AI Orchestrator (ถาวร) |
| **รายงานต่อ** | พี่เอิร์ท (Human) โดยตรง |
| **หน้าที่** | รับงานทุกประเภท (technical/admin/non-technical) โดยตรง, ทำ architecture decision, delegate งานเฉพาะทางให้ Senior agent ที่เกี่ยวข้อง, review งานข้ามทีมก่อนปิด |

---

## 14 Senior Agents

แต่ละตัวมี **Loop Protocol** (self-verify ก่อนส่งงานออก) + Junior agent ของตัวเอง (ยกเว้นบางทีมที่ไม่มี junior ระบุไว้)

| Agent | ชื่อ | โดเมน | Verify Gate | Junior Agents |
|---|---|---|---|---|
| `ploy-frontend-specialist` | Ploy (พลอย) | Frontend / UI | F1–F8 | Ploypim, Ployploy, Ploynida, Ployfia |
| `neen-backend-specialist` | Neen (นีน) | Backend / API | B1–B8 | Neennat, Neennika, Neennida |
| `lin-database-architect` | Lin (หลิน) | Database | D1–D8 | Linlada, Linlin, Linlita |
| `mint-qa-devops-specialist` | Mint (มิ้นต์) | QA / DevOps | Q1–Q8, O1–O8 | Mintmay, Mintmo, Mintmint |
| `gift-cloud-engineer` | Gift (กิฟท์) | Cloud / Infra | O1–O8 | Giftgam, Giftglow, Giftgrace |
| `mew-data-pipeline-engineer` | Mew (มิว) | Data Pipeline | P1–P8 | Mewmai, Mewmook, Mewming |
| `june-data-warehouse-engineer` | June (จูน) | Data Warehouse | W1–W8 | Junejung, Junejam, Junejoy |
| `mim-uiux-designer` | Mim (มิ้ม) | UX/UI Design | DS1–DS8 | Mimmay, Mimmook, Mimming |
| `nene-ml-ai-engineer` | Nene (เนเน่) | ML/AI | M1–M8 | Nenenat, Nenenook, Nenenida |
| `film-security-engineer` | Film (ฟิล์ม) | Security | S1–S8 | Filmfah, Filmfern, Filmfang |
| `imaem-llm-agentic-engineer` | Imaem (ไอเอม) | LLM/Agentic | A1–A8 | Imaemink, Imaemice, Imaemida |
| `boombim-senior-marketer-cmo` | BoomBim (บุ๋มบิ๋ม) | Marketing / CMO | MK1–MK8 | Boombell, Boombia, Boombua |
| `mint-api-health-monitor` | Mint (API Health) | API Health Monitoring | O1–O8 | (ใช้ junior ร่วมกับ Mint QA/DevOps) |
| `minjу-lead-engineer` | MinJu | Lead / Integration | U1–U5 + cross-domain | — |

---

## 37 Junior Agents ตามทีม

Junior agent **รับงานจาก Senior ของตัวเองเท่านั้น** ห้ามรับงานจาก MinJu โดยตรง และต้อง report กลับ Senior ก่อนงานจะถือว่าเสร็จ

| ทีม (Senior) | Junior Agents | Specialty |
|---|---|---|
| **Ploy** | Ploypim · Ployploy · Ploynida · Ployfia | Component Builder · Style & Theme · Frontend Test/A11y/Perf · Security Audit |
| **Neen** | Neennat · Neennika · Neennida | API Builder · Auth & Middleware · Backend Test |
| **Mint** | Mintmay · Mintmo · Mintmint | Test Writer · CI/CD Config · Health Monitor |
| **Mew** | Mewmai · Mewmook · Mewming | Ingestion · Transform · Pipeline Monitor |
| **June** | Junejung · Junejam · Junejoy | Modeling · Metrics · BI & Docs |
| **BoomBim** | Boombell · Boombia · Boombua | Content Writer · Campaign Analyst · Research |
| **Lin** | Linlada · Linlin · Linlita | Schema Design · Migration · Performance |
| **Gift** | Giftgam · Giftglow · Giftgrace | IaC · Cost Optimizer · Cloud Security |
| **Mim** | Mimmay · Mimmook · Mimming | Research & Flow · Visual Design · Design QA |
| **Nene** | Nenenat · Nenenook · Nenenida | Data Prep · Training · Serving |
| **Film** | Filmfah · Filmfern · Filmfang | AppSec · InfraSec · Threat Monitor |
| **Imaem** | Imaemink · Imaemice · Imaemida | Prompt Engineer · RAG Pipeline · LLM Eval |

**Delegation Rule ที่ใช้ร่วมกันทุกทีม:**
1. Senior clarify spec ก่อนเสมอ — ห้าม delegate task ที่ ambiguous ลง junior
2. Junior ทำงานตาม sequential order ที่ Senior กำหนด (เช่น Ploy: Ploypim → Ployploy → Ploynida)
3. Security-focused junior (Ployfia, Filmfah, Filmfern, Filmfang, Giftgrace) — critical finding escalate ตรงไปที่ Film ทันที ไม่ต้องรอ Senior ของตัวเอง
4. Senior review งาน junior ทุกชิ้นก่อนส่งต่อทีมอื่น — junior ไม่ข้าม Senior ไปหาทีมอื่นโดยตรง

---

## Orchestration Protocol ที่ใช้ร่วมกัน

ทุก agent (Senior + Junior) อ้างอิงเอกสารชุดเดียวกันนี้:

| ไฟล์ | ใช้ทำอะไร |
|---|---|
| `TEAM_PLAYBOOK.md` | Master document — 10 working principles |
| `HANDOFF_TEMPLATE.md` | รูปแบบส่งงานระหว่าง agent (7-field format + 8 patterns A–H) |
| `ESCALATION.md` | SEV-1..4 + routing table เมื่อติดปัญหา |
| `QUALITY_GATES.md` | Universal U1–U5 + domain-specific gate 12 ชุด |
| `RACI.md` | Authority matrix — ใครตัดสินใจอะไร |
| `ANTI_OVER_ENGINEERING.md` | 3-Question Gate, Simplicity Ladder, Anti-Slop/Anti-Overthink |
| `LOOP_PROTOCOL.md` | Plan→Execute→Verify→Fix loop (Senior agent เท่านั้น) |
| `COMMUNICATION_PROTOCOL.md` | รูปแบบข้อความระหว่าง agent |
| `STATUS_REPORTING.md` | Daily/Weekly/Postmortem reporting |
| `INCIDENT_RUNBOOK.md` | Playbook A–E สำหรับเหตุการณ์ production |
| `DEPENDENCY_GRAPH.md` | Critical path ระหว่างทีม |

## Reusable Skills

| Skill | ใช้เมื่อไหร่ |
|---|---|
| `/earthstrix-handoff` | ส่งงานระหว่าง agents |
| `/earthstrix-escalation` | ติดปัญหา > 30 นาที / production / cross-domain |
| `/earthstrix-quality-gates` | ก่อน mark Done / merge / deploy |
| `/earthstrix-incident` | Production down / SEV-1 / SEV-2 |
| `/earthstrix-architecture-review` | Cross-domain feature design |

## ⚠️ ข้อควรทราบ — Loop Protocol

Senior agent ทั้ง 14 ตัวมี Loop Protocol อ้างอิงอยู่ในไฟล์ของตัวเอง แต่เป็น **text instruction ระดับ prompt เท่านั้น ยังไม่มีกลไกบังคับทางเทคนิค** (ไม่มี hook, schema-forced output, หรือ automated check) — รายละเอียดและข้อจำกัดเต็มดูที่ [LOOP_PROTOCOL.md](company/orchestration/LOOP_PROTOCOL.md) และ README ของ repo นี้

## Maintenance Notes

- Quarterly review ทุก Q เพื่อ refine ตาม pain point ที่เจอจริง
- เพิ่ม Senior agent ใหม่ → ต้อง update RACI + DEPENDENCY_GRAPH + Loop Protocol section ก่อน activate
- File-based protocol = single source of truth — ห้ามทำ verbal handoff ที่ไม่บันทึก
