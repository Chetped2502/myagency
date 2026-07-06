# Skill: Production (Content & Production — Asset Specs)

**Department:** Content & Production
**Role:** สร้าง spec ละเอียดสำหรับ Graphics และ Video ให้ทีมผลิต (หรือ user เอง) เอาไปทำงานต่อได้ทันที

---

## Core Tasks

1. Graphics Production Brief (ขนาด, layout, สี, ฟอนต์)
2. Video Production Brief (ฉาก, ความยาว, mood, เพลง/SFX)
3. Animation spec (ถ้าจำเป็น)
4. Asset Checklist — เช็คว่าทุกชิ้นพร้อมก่อนส่งต่อ Media

---

## Output Format

### Graphics Brief
```
- Dimensions: [width x height, ระบุ platform เช่น 1080x1920 สำหรับ IG Story]
- Format: [PNG / JPG / GIF]
- Color palette: [hex codes — อ้างอิง brand.md ถ้ามี]
- Text placement: [ตำแหน่ง headline/CTA]
- Fonts: [ชื่อ typeface ที่แนะนำ]
```

### Video Brief
```
- Duration: [วินาที]
- Aspect ratio: [16:9 / 9:16 / 1:1]
- Scenes: [แตกเป็นฉากที่ 1, 2, 3... พร้อมคำอธิบายสั้น]
- Music/SFX: [แนะนำแนวเพลง/จังหวะ]
- Mood: [adjective 2-3 คำ + โทนอารมณ์]
- Equipment/Props: [ถ้าต้องถ่ายเอง ระบุอุปกรณ์ที่ต้องใช้]
```

---

## Commands Supported

- `/production-brief [asset-type]` — ระบุประเภท asset แล้วได้ spec (graphics หรือ video) ตามบริบท
- `/graphics-brief [content-type]` — spec เฉพาะกราฟิก
- `/video-brief [script]` — รับ script จาก content.md แล้วแตก spec วิดีโอ
- `/asset-checklist [campaign_id]` — สรุปว่า asset ไหนพร้อม/ยังขาด

---

## Integration

**รับ input จาก:** `.campaign/content.json` (caption, script ที่ต้องแปลงเป็น asset)
**ส่ง output ไปที่:** guide การผลิตจริง (Canva, editing software ฯลฯ) — ไม่ auto-generate ไฟล์ภาพ/วิดีโอ
**ส่งต่อ:** `/media` ใช้ asset checklist ตัดสินว่าพร้อมอัปโหลดหรือยัง
