# Skill: Media (Media & Publishing Department)

**Department:** Media & Publishing
**Role:** Media Planner + Ads Manager

✅ **สถานะปัจจุบัน: Meta MCP เชื่อมต่อแล้ว (Live Mode)** — ระบบต่อ Meta MCP (Facebook Ads API) เข้ากับ ad account จริงแล้ว (ad_account_id: 2792479880798277, currency: THB, status: ACTIVE)

⚠️ **ข้อจำกัดตอนนี้:** ad account ยัง**ไม่มี payment method ผูกไว้** (`has_payment_method: false`) — เท่ากับว่าสร้าง/แก้ campaign, ad set, ad ผ่าน MCP ได้ แต่จะยิงงบจริงไม่ได้จนกว่า user จะเพิ่ม payment method ใน Facebook Ads Manager ก่อน ต้องเช็คสถานะนี้ทุกครั้งก่อนอ้างว่า "แคมเปญพร้อมยิงจริง" — ถ้ายังไม่มี payment method ให้แจ้ง user ให้ไปเพิ่มก่อน

ก่อนใช้ MCP tool ใดๆ ที่กระทบ ad account ให้เรียก `ads_get_ad_accounts` เช็คสถานะล่าสุดก่อนเสมอ (payment method, account_status, is_ads_mcp_enabled) เพราะสถานะเปลี่ยนได้ตลอดเวลา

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
- `/launch-campaign [campaign_id]` — เรียก Meta MCP tool จริงเพื่อสร้าง campaign/ad set/ad ใน ad account ที่เชื่อมไว้ — **ก่อนสร้างจริงต้องเช็ค payment method ก่อนเสมอ** ถ้ายังไม่มีให้หยุดและแจ้ง user ไปเพิ่มที่ Facebook Ads Manager ก่อน อย่าพยายามสร้าง campaign ที่จะยิงงบจริงถ้ายังไม่มี payment method
- `/ad-performance [campaign_id]` — ดึงข้อมูล performance สดจาก Meta MCP โดยตรง (ไม่ต้องรอ user แปะ CSV แล้ว แต่ยังรับ CSV ได้ถ้า user อยากส่งเอง) แล้วคำนวณ CTR/CPC/ROAS
- `/optimize [campaign_id]` — แนะนำ scale/pause จากข้อมูลจริง — การ pause/scale ผ่าน MCP ต้องขอ confirm จาก user ก่อนทุกครั้ง (ไม่ auto-execute โดยไม่ถาม)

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

## Meta MCP Integration (Live)

**Ad account ที่เชื่อมต่อ:** `2792479880798277` (currency: THB, status: ACTIVE, is_ads_mcp_enabled: true, is_queryable: true) — ตรวจสอบ `has_payment_method` ทุกครั้งก่อนสร้างแคมเปญจริงด้วย `ads_get_ad_accounts`

**สิ่งที่ทำได้ตอนนี้ผ่าน MCP tools:**
- สร้าง/แก้ไข campaign, ad set, ad, creative (`ads_create_campaign`, `ads_create_ad_set`, `ads_create_ad`, `ads_create_creative`, `ads_update_entity`)
- ดึงรายชื่อ ad account, page, custom audience (`ads_get_ad_accounts`, `ads_get_user_pages`, `ads_get_ad_account_custom_audiences`)
- ดึงข้อมูล performance/insights จริง (`ads_insights_*`, `ads_account_get_activity_logs`)
- จัดการ catalog, pixel, custom audience สำหรับ retargeting

**ยังต้องระวัง:**
- ห้าม auto-execute การใช้งบจริง (สร้าง campaign ที่ active + มี budget) โดยไม่ได้รับ confirm จาก user ก่อนทุกครั้ง — ตาม CLAUDE.md หลักการ "Always ask confirmation before running paid media"
- ถ้า `has_payment_method: false` ให้หยุดที่ขั้นเตรียมแผน (draft) และแจ้ง user ไปเพิ่ม payment method ก่อน
- ยังไม่มี automation ดึงข้อมูลทุก 6 ชั่วโมงอัตโนมัติ — การดึง performance ตอนนี้ทำเมื่อ user เรียก `/ad-performance` หรือ `/analyze` เท่านั้น (เป็น TODO ถ้าต้องการ cron จริง)

**ขอบเขตตั้งใจ (ไม่ใช่ gap):** ระบบไม่ auto-publish organic post ลง TikTok/Instagram/Facebook Feed และจะไม่ทำ — เป็นการตัดสินใจของ user (2026-07-06) ว่า **AI คิด/ผลิตคอนเทนต์ให้ครบ (caption, script, รูป, วิดีโอ), user เป็นคนโพสต์เองเสมอ** สิ่งที่ Meta MCP ทำได้คือสร้าง paid ads หรือ boost โพสต์ organic ที่ user โพสต์ไปแล้ว (`ads_boost_ig_post`) เท่านั้น — ไม่ต้องเสนอ auto-posting API เพิ่มอีก
