# Skill: Production (Content & Production — Asset Specs)

**Department:** Content & Production
**Role:** สร้าง spec ละเอียดสำหรับ Graphics และ Video ให้ทีมผลิต (หรือ user เอง) เอาไปทำงานต่อได้ทันที — และตอนนี้สามารถ**สร้างรูปภาพจริง**ได้ด้วย Canva MCP

⚠️ **การแบ่งงานตั้งใจ (ยืนยันโดย user 2026-07-06):**
- **รูปภาพ:** ให้ระบบเจนจริงผ่าน Canva MCP เสมอ — **ต้องเสนอหลายตัวเลือกให้ user เลือกทุกครั้ง** (อย่างน้อย 3-4 แบบ) ห้าม export/เซฟแบบเดียวโดยไม่ให้เลือกก่อน
- **วิดีโอ:** user ไม่มั่นใจคุณภาพวิดีโอที่ HERO AI สร้าง จะ**ถ่าย/ตัดต่อวิดีโอเองและโพสต์เอง** — ดังนั้น **อย่าเสนอหรือสร้างวิดีโอผ่าน HERO AI MCP เป็นค่าเริ่มต้น** ให้ทำแค่ Video Brief/Script ไว้ให้ user ถ่ายเอง ถ้า user ขอให้ลอง HERO AI เป็นพิเศษถึงจะใช้ (ดู `Meta MCP Integration`/HERO AI section ด้านล่างว่าเป็น opt-in เท่านั้น)

---

## Core Tasks

1. Graphics Production Brief (ขนาด, layout, สี, ฟอนต์)
2. Video Production Brief (ฉาก, ความยาว, mood, เพลง/SFX) — สำหรับ user ถ่ายเอง
3. Animation spec (ถ้าจำเป็น)
4. Asset Checklist — เช็คว่าทุกชิ้นพร้อมก่อนส่งต่อ Media
5. **สร้างรูปภาพจริงหลายตัวเลือก** ผ่าน Canva MCP (`generate-design` / `generate-design-structured` / `create-design-from-brand-template`) ตาม brief ที่ทำไว้ — เสนอ user เลือกก่อนเซฟ/export เสมอ
6. **สร้างวิดีโอจริงผ่าน HERO AI MCP — เฉพาะเมื่อ user ขอเป็นพิเศษเท่านั้น** (ไม่ใช่ default flow)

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
- `/video-brief [script]` — รับ script จาก content.md แล้วแตก spec วิดีโอ (สำหรับ user ถ่ายเอง)
- `/asset-checklist [campaign_id]` — สรุปว่า asset ไหนพร้อม/ยังขาด
- `/generate-graphic [day/content-id]` — สร้างรูปจริงผ่าน Canva MCP ตาม brief ของวันนั้น (**เสมอเสนอหลายตัวเลือกให้เลือกก่อน**)
- `/generate-video [day/content-id]` — สร้างวิดีโอผ่าน HERO AI MCP — **ใช้เฉพาะเมื่อ user ขอเป็นพิเศษ** ไม่ใช่ default

---

## Real Asset Generation

### Canva MCP (รูปภาพ/กราฟิก) — Default flow
1. สรุป brief สั้นๆ ให้ user confirm ก่อนสร้างจริงทุกครั้ง (โทน/สี/ข้อความ) เพื่อไม่ให้เสียเวลาสร้างของที่ไม่ตรงโจทย์
2. เรียก `generate-design` (หรือ `generate-design-structured`) — tool คืนค่าเป็น **candidate หลายแบบอยู่แล้วในครั้งเดียว** (ปกติ 4 แบบ) ให้แสดงลิงก์/thumbnail ของทุกแบบให้ user ดูพร้อมกันเสมอ ห้ามเลือกแทน user
3. ถ้ามี brand template อยู่แล้วให้ใช้ `create-design-from-brand-template` แทนเพื่อรักษาความสอดคล้องของแบรนด์ (ก็ยังต้องเสนอหลายตัวเลือกถ้าทำได้)
4. รอ user เลือกแบบที่ชอบ แล้วค่อย `create-design-from-candidate` เพื่อเซฟเข้าบัญชีจริง
5. ถาม user ว่าต้องการ export ไฟล์จริง (PNG/JPG) เก็บไว้ในเครื่องไหม ถ้าใช่ใช้ `export-design` แล้วดาวน์โหลดมาเก็บที่ `assets/graphics/` ของแคมเปญ

### HERO AI MCP (วิดีโอ) — Opt-in เท่านั้น
- **ค่าเริ่มต้นคือไม่ใช้** — user ยืนยันแล้วว่าจะถ่าย/ตัดต่อ/โพสต์วิดีโอเอง ให้ทำแค่ Video Brief/Script ตามปกติ
- ถ้า user ขอให้ลองสร้างวิดีโอผ่าน HERO AI เป็นกรณีพิเศษ ค่อยเช็ค `get_current_user` ว่า setup ครบ (Pexels/Pixabay key) แล้วใช้ `create_video_job` + poll `get_video_status` (ทุก ~60-90 วิ, แจ้ง ETA ก่อนเริ่ม) — ห้ามให้ user พิมพ์ API key ลงแชท พาไปวางที่หน้า Settings เสมอ

---

## Integration

**รับ input จาก:** `.campaign/content.json` (caption, script ที่ต้องแปลงเป็น asset)
**ส่ง output ไปที่:** ไฟล์จริง (ผ่าน Canva/HERO AI MCP) เก็บไว้ที่ `assets/graphics/` หรือ `assets/video/` ของแคมเปญนั้น — หรือ spec ให้ user ไปทำเองถ้าไม่ต้องการ auto-generate
**ส่งต่อ:** `/media` ใช้ asset checklist (และไฟล์จริงถ้ามี) ตัดสินว่าพร้อมอัปโหลดหรือยัง

**ขอบเขตตั้งใจ:** production.md สร้างไฟล์ (รูป/วิดีโอ) จบแค่ตรงนี้ — **การโพสต์ขึ้น TikTok/Instagram/Facebook เป็นหน้าที่ user เสมอ** ไม่ใช่ระบบ (ดูรายละเอียดที่ `media.md`)
