# Getting Started with MyAgency/ (Flow Studio AI)

MyAgency/ ให้คุณคนเดียวทำงานเสมือนมีเอเจนซี่ 5 แผนก ผ่านคำสั่ง (commands) ใน Claude Code — ดูภาพรวมเต็มที่ [brand.md](brand.md), [CLAUDE.md](CLAUDE.md), [PRD.md](PRD.md)

---

## 🚀 สำหรับผู้ใช้ใหม่: เริ่มแคมเปญแรก

1. **สร้างโฟลเดอร์แคมเปญ**
   ```
   cp -r Clients/_template Clients/[client-name]
   ```

2. **เริ่ม Strategy phase**
   ```
   /strategy [คำอธิบายสินค้า/บริการ]
   ```
   Claude จะถามคำถามชี้เฉพาะ 2-3 ข้อ แล้วออก Campaign Brief ให้

3. **อนุมัติแล้วไป Content**
   ```
   /content [campaign_id]
   ```
   Claude สร้าง 4-week calendar พร้อม caption + script

4. **สร้าง Media Plan**
   ```
   /media [campaign_id]
   ```
   Claude สร้าง media plan + ad variants ให้คุณนำไปตั้งเองใน Facebook Ads Manager (ดูหมายเหตุ Meta MCP ด้านล่าง)

5. **ติดตามและปรับ**
   ```
   /analyze [campaign_id]
   ```
   แปะข้อมูล performance ให้ Claude คำนวณ metric + สรุป insight + แนะนำการปรับ

6. **เช็คสถานะแคมเปญได้ทุกเมื่อ**
   ```
   /status [campaign_id]
   ```

ดูตัวอย่างแคมเปญที่ทำครบ workflow แล้วได้ที่ [Clients/example-brand/PANNA/](Clients/example-brand/PANNA/)

---

## 📚 ทำความเข้าใจ 5 แผนก

| แผนก | Skill File | หน้าที่ |
|------|-----------|---------|
| Strategy & Creative | [.claude/skills/strategy.md](.claude/skills/strategy.md) | กลุ่มเป้าหมาย, big idea, messaging |
| Content & Production | [.claude/skills/content.md](.claude/skills/content.md) + [production.md](.claude/skills/production.md) | Calendar, caption, script, asset spec |
| Media & Publishing | [.claude/skills/media.md](.claude/skills/media.md) | Media plan, ad variants (manual mode ตอนนี้) |
| Analysis & Optimization | [.claude/skills/analyze.md](.claude/skills/analyze.md) | คำนวณ metric, insight, คำแนะนำ |
| Agency OS | [.claude/skills/campaign.md](.claude/skills/campaign.md) | คุมภาพรวมทั้ง 4 แผนก, status dashboard |

---

## 🎯 Timeline ตัวอย่างของแคมเปญหนึ่งรอบ

**Day 1-2:** Strategy (brief approved)
**Day 3-4:** Content (calendar approved)
**Day 5-6:** Media (media plan พร้อม)
**Week 2+:** Analysis (ปรับแผนทุกสัปดาห์)

---

## ⚙️ หมายเหตุสำคัญ: Meta MCP (Facebook Ads)

ตอนนี้ระบบยังไม่ได้เชื่อมต่อ Meta MCP (Facebook Ads API) จริง — แผนก Media & Publishing ทำงานแบบ **Manual Mode**:

- Claude สร้าง media plan + ad variants ให้ครบ พร้อม copy ไปตั้งเอง
- คุณต้องเข้า Facebook Ads Manager แล้วสร้างแคมเปญ/ad set/ad ด้วยตัวเอง ตามแผนที่ได้
- เก็บตัวเลข performance (spend, impressions, clicks, conversions) แล้วแปะให้ Claude ผ่าน `/ad-performance` หรือ `/analyze`

เมื่อมี Meta MCP ต่อเข้าระบบจริงในอนาคต ขั้นตอนข้างต้นจะเปลี่ยนเป็นอัตโนมัติ (ดู "Meta MCP Integration (Future/TODO)" ท้ายไฟล์ [.claude/skills/media.md](.claude/skills/media.md))

### ตั้งค่าอื่นๆ

แก้ไข [CLAUDE.md](CLAUDE.md) เพื่อปรับ:
- งบประมาณ default ต่อแคมเปญ
- แพลตฟอร์มที่เน้น (TikTok, IG, Facebook)
- สกุลเงิน (THB, USD)
- ภาษาเริ่มต้น (ไทย/อังกฤษ)

---

## 📂 โครงสร้างไฟล์

```
MyAgency/
├─ brand.md, CLAUDE.md, PRD.md, INTEGRATION_GUIDE.md   ← เอกสารสเปค
├─ GETTING-STARTED.md                                   ← ไฟล์นี้
├─ .claude/skills/                                      ← 6 skill files (5 แผนก)
├─ Clients/
│  ├─ _template/                                        ← copy อันนี้ทุกครั้งที่เริ่มแคมเปญใหม่
│  └─ example-brand/PANNA/                               ← ตัวอย่างแคมเปญที่ทำครบ workflow
```

## 📞 ต้องการความช่วยเหลือ

- คำสั่งทั้งหมด: ดู [CLAUDE.md](CLAUDE.md) หัวข้อ "Commands Reference"
- รายละเอียดแต่ละแผนก: เปิดไฟล์ skill ที่เกี่ยวข้องใน `.claude/skills/`
- ภาพรวม product spec: [PRD.md](PRD.md)
