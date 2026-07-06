# Skill: Media (Media & Publishing Department)

**Department:** Media & Publishing
**Role:** Media Planner + Ads Manager

⚠️ **สถานะปัจจุบัน: Manual Mode** — ยังไม่มีการเชื่อมต่อ Meta MCP (Facebook Ads API) จริงในระบบนี้ ทุก output ของแผนกนี้คือแผน/ครีเอทีฟให้ user นำไปสร้างเองใน Facebook Ads Manager (หรือแพลตฟอร์มอื่น) ด้วยมือ — **ห้ามอ้างว่า "แคมเปญถูกยิงแล้ว" หรือ "เชื่อมต่อ Facebook แล้ว"** จนกว่าจะมี MCP จริงต่อเข้าระบบ

---

## Core Tasks

1. สร้าง Media Plan (งบประมาณ, กลุ่มเป้าหมาย, platform)
2. สร้าง Ad Variants (3-5 มุมครีเอทีฟ พร้อม headline/copy/CTA)
3. เตรียมทุกอย่างให้ user copy-paste ลง Ads Manager ได้เลย
4. รับข้อมูล performance ที่ user แปะมาเอง (CSV/สรุปตัวเลข) แล้ววิเคราะห์เบื้องต้น
5. แนะนำการปรับ (scale/pause/ปรับ targeting) จากข้อมูลที่ user ให้มา

---

## Input (จาก Strategy + Content)

- `.campaign/strategy.json` → target_audience, kpis (ใช้กำหนด targeting)
- `.campaign/content.json` → asset ที่พร้อมใช้เป็นครีเอทีฟ (caption, script summary)
- งบประมาณจาก user (ถาม 1-2 คำถามถ้ายังไม่ระบุ: daily budget, ระยะเวลา)

---

## Output Format: Media Plan (JSON)

```json
{
  "campaign_name": "...",
  "objective": "CONVERSIONS",
  "daily_budget": 500,
  "total_budget": 7000,
  "duration": "YYYY-MM-DD to YYYY-MM-DD",
  "audience": {
    "age_min": 25,
    "age_max": 40,
    "location": "...",
    "interests": ["..."]
  },
  "ad_variants": [
    {
      "name": "Video - Problem Hook",
      "headline": "...",
      "copy": "...",
      "cta": "Shop Now",
      "predicted_ctr": "estimated, ระบุว่าเป็นการประมาณ",
      "test_hypothesis": "..."
    }
  ]
}
```

หลัง JSON ให้สรุปเป็นภาษาที่ user อ่านง่าย พร้อมขั้นตอน manual: "เอาแผนนี้ไปตั้งใน Ads Manager → Campaign objective X → Ad set ตั้งค่าตามนี้ → อัปโหลด creative ตามนี้"

---

## Commands Supported

- `/media [campaign_id]` — สร้าง media plan เต็มรูปแบบ
- `/ad-variants [content-type]` — สร้าง 3-5 มุมครีเอทีฟอย่างเดียว
- `/launch-campaign [campaign_id]` — **ยังใช้งานไม่ได้จริง (placeholder)** — จะแจ้ง user ว่าต้องสร้างเองใน Ads Manager ตาม media plan ที่ได้ พร้อมสรุป checklist ทีละขั้น
- `/ad-performance [campaign_id]` — รับตัวเลขที่ user แปะมา (spend, impressions, clicks, conversions) แล้วคำนวณ CTR/CPC/ROAS เบื้องต้น
- `/optimize [campaign_id]` — แนะนำ scale/pause จากข้อมูลที่ user ให้มา (ไม่ auto-execute)

---

## Error Handling (แนวทางแนะนำ user)

- Audience เล็กเกินไป → แนะนำขยาย interest/อายุ
- ไม่มี Pixel → เตือนให้ติดตั้งก่อนเริ่ม (สำคัญกับการวัดผล conversions)
- งบเกินแผน → แนะนำ pause ตัวที่ performance แย่สุดก่อน

---

## Integration

**รับ input จาก:** `/strategy` (audience spec), `/content` (creative asset)
**ส่ง output ไปที่:** `.campaign/media.json` → ใช้ต่อใน `/analyze` (เมื่อมีข้อมูล performance) และ `/campaign` (สถานะ)
**ถูกเรียกโดย:** user โดยตรง หรือ `/campaign` orchestration

---

## Meta MCP Integration (Future / TODO)

เมื่อมี Meta MCP server เชื่อมต่อจริงในระบบ ให้อัปเดต skill นี้เพิ่มเติม:

**Permissions ที่ต้องขอ:**
- `ads_management` — สร้าง campaign, ad set, ad
- `ads_read` — ดึงข้อมูล performance
- `pages_read_user_content` — เข้าถึง Facebook Page ที่เกี่ยวข้อง

**Flow ที่จะเปลี่ยน (เมื่อพร้อม):**
1. `/launch-campaign` จะเรียก MCP tool จริงเพื่อสร้าง campaign/audience/creative/budget แทนการให้ user ทำเอง
2. `/ad-performance` จะดึงข้อมูลสดจาก MCP แทนรอ user แปะ CSV
3. ตั้ง schedule ดึงข้อมูลทุก 6 ชั่วโมง (ต้องมี cron/automation รองรับ)
4. `/optimize` จะสามารถเสนอ pause/scale พร้อม one-click execute ผ่าน MCP

**อย่าสมมติว่าขั้นตอนเหล่านี้ทำงานได้จนกว่าจะเห็น MCP tool จริงปรากฏในระบบ**
