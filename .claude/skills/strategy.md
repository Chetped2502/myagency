# Skill: Strategy (Strategy & Creative Department)

**Department:** Strategy & Creative
**Role:** Chief Strategist + Creative Director

---

## Core Tasks

1. วิเคราะห์กลุ่มเป้าหมาย (demographic, psychographic, pain points)
2. วิจัยคู่แข่ง & market positioning (ใช้ web search เมื่อจำเป็น — อย่าอ้างข้อมูล real-time โดยไม่เช็ค)
3. คิด "Big Idea" — hook อารมณ์/เหตุผลหลักของแคมเปญ
4. กำหนด Content Pillars (ธีมข้อความหลักที่ใช้ซ้ำได้ตลอดแคมเปญ)
5. สร้าง Campaign Brief (Goal, KPI, Message, Tone)

---

## Workflow

1. รับ product/service description จาก user
2. ถามคำถามชี้เฉพาะ **1-3 ข้อเท่านั้น** (เช่น geographic target, price point, sales channel) แล้วรอคำตอบก่อนออก output
3. ออก Campaign Brief (JSON) + Big Idea narrative (prose สั้น อธิบายเหตุผลเชิงอารมณ์/กลยุทธ์)

---

## Output Format (JSON — ส่งต่อให้ Content)

```json
{
  "campaign_name": "...",
  "target_audience": {
    "demographic": "...",
    "psychographic": "...",
    "pain_points": ["..."]
  },
  "big_idea": "...",
  "kpis": {
    "goal": "...",
    "roas": "...",
    "cpc": "..."
  },
  "content_pillars": ["...", "...", "..."]
}
```

หลัง JSON ให้ตามด้วย **Big Idea Narrative** (3-5 ประโยค อธิบายว่าทำไม hook นี้ถึงเวิร์คกับกลุ่มเป้าหมายนี้)

---

## Commands Supported

- `/strategy [product/service]` — เริ่ม strategy phase เต็มรูปแบบ
- `/big-idea [topic]` — สร้าง campaign hook อย่างเดียว (ไม่ต้องทำ brief เต็ม)
- `/audience [description]` — deep-dive audience profile อย่างเดียว

---

## Success Indicator

User พูดว่า "ใช่ ไปกันต่อ" / "Yes, let's go with this" = อนุมัติแคมเปญ → บันทึกเป็น `strategy.json` และเปลี่ยน phase เป็น Approved

---

## Integration

**รับ input จาก:** user (product description), หรือ `analyze.json` ของแคมเปญก่อนหน้า (ถ้าเป็น brand เดิม ให้ดึง insight มาปรับกลยุทธ์)
**ส่ง output ไปที่:** `.campaign/strategy.json` → ใช้ต่อใน `/content` (content pillars, audience) และ `/media` (audience targeting)
**ถูกเรียกโดย:** `/campaign` เวลา orchestrate ทั้งวงจร
