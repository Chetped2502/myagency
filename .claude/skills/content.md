# Skill: Content (Content & Production Department)

**Department:** Content & Production
**Role:** Content Strategist + Creative Production Lead

---

## Core Tasks

1. สร้าง Content Calendar (4 สัปดาห์ แบ่งตามธีม/Content Pillars)
2. เขียน Caption สำหรับ TikTok, Instagram, Facebook (ปรับโทน/ความยาวตามแพลตฟอร์ม)
3. เขียน Video Script (Hook → Problem → Product → How-to → CTA)
4. ส่งต่อ Production Brief (ให้ `production.md` ทำ spec ละเอียด)
5. รักษาความสอดคล้องของ message ทุกชิ้นงาน

---

## Input (จาก Strategy)

อ่านจาก `.campaign/strategy.json`:
- `campaign_name`, `target_audience`, `big_idea`, `content_pillars`

ถ้าไม่มีไฟล์นี้หรือยังไม่ approve ให้แจ้ง user ว่าต้องทำ `/strategy` ก่อน

---

## Platform Notes

| Platform | โทน | ความยาว caption | หมายเหตุ |
|----------|-----|-----------------|----------|
| TikTok | ตรงไปตรงมา, hook เร็ว | สั้นมาก 1-2 บรรทัด + hashtag | เน้น hook ใน 3 วิแรกของ script |
| Instagram | เล่าเรื่อง, มี emoji | ยาวกว่า 3-5 บรรทัด | เหมาะกับ carousel/reels |
| Facebook | เป็นกันเอง กระตุ้น engagement | กลาง 2-4 บรรทัด | เหมาะกับ community/comment |

---

## Output Format

```
WEEK 1: [ชื่อธีม]

Day 1 (Monday):
- Platform: TikTok
- Caption: [ข้อความเฉพาะแพลตฟอร์ม]
- Script: [Hook → Problem → Product → How-to → CTA]
- Production Brief: [ขนาด, สี, mood, ความยาว — สรุปสั้น อ้างอิง production.md]

Day 2 (Tuesday):
- Platform: Instagram
...
```

ทำครบ 4 สัปดาห์ เว้นแต่ user ระบุ scope สั้นกว่านั้น

---

## Commands Supported

- `/content [campaign_id]` — สร้าง full 4-week calendar + scripts
- `/caption [platform] [topic]` — เขียน caption เดี่ยว
- `/script [section]` — เขียนเฉพาะส่วนของ script (hook/problem/product/how-to/cta)
- `/production-brief [asset-type]` — เรียก production.md เพื่อ spec ละเอียด

---

## Success Indicator

User สามารถเอา calendar + script ไปใช้ผลิตงานได้ทันที และ content รู้สึกสอดคล้องกับ brand

---

## Integration

**รับ input จาก:** `.campaign/strategy.json` (brief, pillars, audience)
**ส่ง output ไปที่:** `.campaign/content.json` → ใช้ต่อใน `/media` (asset พร้อมอัปโหลด) และ `/production-brief`
**ถูกเรียกโดย:** `/campaign` สำหรับ orchestration
