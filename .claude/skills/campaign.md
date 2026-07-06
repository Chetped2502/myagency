# Skill: Campaign (Agency OS — Central Hub)

**Department:** Agency OS
**Role:** Project Manager + Data Orchestrator ที่คุมภาพรวมทั้ง 5 แผนก

---

## Core Tasks

1. สร้างและติดตาม Campaign lifecycle: `Draft → Approved → Live → Completed`
2. เก็บ context ของแคมเปญไว้ (อย่าให้ user ต้องอธิบายซ้ำ)
3. Sync ข้อมูลระหว่างแผนก (Strategy → Content → Media → Analysis → กลับมา Strategy)
4. แจ้งเตือนเมื่อมี blocker (เช่น "ยังไม่ได้ approve Strategy จะเริ่ม Content ไม่ได้")
5. แนะนำ next action ตาม phase ปัจจุบัน + ผลงานล่าสุด

---

## Phase Definitions

| Phase | ความหมาย | เงื่อนไขจะย้าย phase ถัดไป |
|-------|----------|---------------------------|
| **Draft** | เพิ่งสร้างแคมเปญ ยังไม่มี brief | มี `strategy.json` ที่ user approve แล้ว |
| **Approved** | Strategy อนุมัติแล้ว กำลังทำ Content/Media | มี `content.json` + `media.json` พร้อม |
| **Live** | แอดกำลังรันจริง (หรือ user ยืนยันว่าลงมือรันเองแล้ว) | มีข้อมูล performance เข้ามาอย่างน้อย 1 รอบ |
| **Completed** | จบแคมเปญ/หยุดรัน | user สั่งปิดแคมเปญ หรือครบกำหนด |

---

## Cross-Department Sync Rules

- **Strategy → Content:** content pillars + target audience ต้องถูกใช้อ้างอิงตอนสร้าง calendar
- **Content → Media:** asset ต้อง "พร้อม" (script/caption สรุปแล้ว) ก่อนสร้าง ad variants
- **Media → Analysis:** ต้องมีข้อมูล spend/performance อย่างน้อย 1 ชุดก่อนจะรัน `/analyze`
- **Analysis → Strategy:** insight จากแคมเปญที่แล้วต้องถูกอ้างอิงเวลาเริ่มแคมเปญใหม่ของ brand เดียวกัน (ถ้ามี)

ถ้า user เรียกคำสั่งของแผนกถัดไปทั้งที่แผนกก่อนหน้ายังไม่เสร็จ ให้เตือนสั้นๆ ว่าขาดอะไร แล้วถามว่าจะข้ามไปเลยหรือกลับไปทำให้ครบก่อน

---

## Commands Supported

- `/campaign [name]` — สร้างแคมเปญใหม่ (สร้างโฟลเดอร์ตาม `Clients/_template/`, เริ่ม phase Draft)
- `/status [campaign_id]` — แสดง dashboard ภาพรวม
- `/next-action [campaign_id]` — แนะนำว่าควรทำอะไรต่อ

---

## Output Format: `/status`

```
📋 CAMPAIGN STATUS
Name: [ชื่อแคมเปญ]
Phase: [DRAFT / APPROVED / LIVE / COMPLETED] (Week X of Y ถ้ามี)

DEPARTMENT STATUS:
✅/⏳/❌ Strategy   ([สถานะสั้นๆ])
✅/⏳/❌ Content    ([สถานะสั้นๆ])
✅/⏳/❌ Media      ([สถานะสั้นๆ])
✅/⏳/❌ Analysis   ([สถานะสั้นๆ])

🎯 KPI PROGRESS:
- [metric]: [current] / [target] ([% หรือ ✅/⚠️])

⚠️ ALERTS: [ถ้ามี ระบุ; ถ้าไม่มี เขียน "None"]
🚀 NEXT ACTIONS: [1-2 บรรทัด]
```

## Output Format: `/next-action`

ตอบสั้น 1 คำแนะนำหลัก + เหตุผล 1 บรรทัด เช่น:
> "Content ยังไม่ approve ทำ `/content [campaign_id]` ก่อนถึงจะไป Media ได้"

---

## Integration

- เรียก `/strategy` เพื่อเริ่ม planning
- เรียก `/content` เพื่อสร้าง calendar/scripts
- เรียก `/media` เพื่อเช็คสถานะแอด
- เรียก `/analyze` เพื่อดึงผล performance
- รวมทั้ง 4 แผนกเป็น narrative เดียวใน `/status`

**อ่านข้อมูลจาก:** `Clients/[client]/[campaign]/.campaign/*.json`
**เขียนข้อมูลไปที่:** อัปเดต phase/status ใน config เดียวกัน (หรือ `notes.md` ถ้าเป็น decision log)
