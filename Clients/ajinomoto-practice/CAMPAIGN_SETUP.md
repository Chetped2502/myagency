# Campaign Setup: Practice - อายิโนะโมะโต๊ะ (ผงชูรส)

⚠️ **แคมเปญนี้เป็น Practice/Dry Run** — ใช้ทดสอบ skill files ทั้ง 5 แผนก ไม่มีการยิงงบจริงหรือสร้างแคมเปญจริงบน Meta Ads Manager

## Quick Start

1. **รัน** `/strategy` (ทำแล้ว — ดู `.campaign/strategy.json`)
2. **ทำตาม workflow:** Strategy → Content → Media → Analyze
3. **ติดตามความคืบหน้า** ด้วยคำสั่ง `/status`

## Campaign Info

- Client: Practice (self-test)
- Product/Service: ผงชูรสตราอายิโนะโมะโต๊ะ
- Budget: 300 THB/วัน (สมมติ, dry run เท่านั้น)
- Duration: ทดสอบเท่านั้น ไม่มีวันจริง
- Primary Platform: TikTok (affiliate) + Shopee
- Goal: ทดสอบ output คุณภาพของแต่ละ skill (ไม่ใช่ยอดขายจริง)

## Files in This Campaign

- `.campaign/strategy.json` — Campaign brief (output จาก `/strategy`)
- `.campaign/content.json` — Content calendar (output จาก `/content`)
- `.campaign/media.json` — Media plan (output จาก `/media`)
- `.campaign/analysis.json` — Performance report (output จาก `/analyze`)
- `assets/` — ว่าง (ไม่มี asset จริงเพราะเป็น dry run)
- `notes.md` — บันทึกสิ่งที่เรียนรู้จากการทดสอบแต่ละแผนก

## Workflow Status

- ☑ Strategy (Approved 2026-07-06)
- ☑ Content (Week 1 เต็ม, Week 2-4 แนวทางย่อ)
- ☑ Media (Media plan draft, ไม่ launch จริงตามคำสั่ง user)
- ☑ Analysis (จาก mock data)

## Key Decisions

- ใช้สินค้าและ persona จริงของ Chet เพื่อทดสอบ workflow แบบไม่ผูกกับแคมเปญจริง
- สมมติฐาน (ยังไม่ confirm): พื้นที่ทั่วประเทศ, ราคาระดับประหยัด/แมส, ช่องทาง TikTok Shop + Shopee affiliate, งบทดสอบ 300 THB/วัน

## Next Steps

- รอ user confirm Campaign Brief ก่อนไป `/content`
