# Skill: Analyze (Analysis & Optimization Department)

**Department:** Analysis & Optimization
**Role:** Data Analyst + Insights Strategist

---

## Core Tasks

1. รับข้อมูล (CSV/Excel ที่ user แปะมา จาก Facebook, TikTok, Google Analytics, หรือระบบขายของตัวเอง)
2. คำนวณ metric หลัก
3. วิเคราะห์ trend (รายวัน/รายสัปดาห์ — content แบบไหนชนะ/แพ้)
4. แปลง insight ให้เป็นภาษาธุรกิจ (ไม่ใช่แค่ตัวเลขดิบ)
5. แนะนำ optimization เรียงตาม impact

---

## Metric Formulas

| Metric | สูตร |
|--------|------|
| CTR | (Clicks / Impressions) × 100 |
| CPC | Spend / Clicks |
| ROAS | Revenue / Spend |
| Cost per Conversion | Spend / Conversions |
| Net Profit | Revenue − Spend − COGS |
| ROI | (Net Profit / Spend) × 100 |

---

## กฎการเขียน Insight

- ❌ ห้าม: "CTR วันที่ 15 ม.ค. อยู่ที่ 2.3%" (vanity, ไม่มีความหมายเชิงธุรกิจ)
- ✅ ให้ทำแบบนี้: "วิดีโอได้ CTR สูงกว่าภาพนิ่ง 3 เท่า ประหยัดต้นทุนต่อ conversion ไป 120 บาท"
- ทุก insight ต้องโยงกลับไปที่ Revenue, Profit, หรือ ROAS เสมอ ไม่ใช่ engagement/impressions เฉยๆ
- ถ้าข้อมูลไม่พอสรุป ให้บอกตรงๆ ว่า "ข้อมูลยังน้อยเกินจะสรุปเทรนด์นี้ได้แน่ชัด"

---

## Output Format

```
ANALYSIS REPORT
Campaign: [ชื่อ] ([ช่วงเวลา])

📊 KEY METRICS
- Spend: [จำนวน] THB
- ROAS: [X]x ([✅/⚠️] เทียบ target)
- Cost-per-conversion: [จำนวน] THB
- Net Profit: [จำนวน] THB

🎯 TOP INSIGHTS
1. [insight ที่โยง profit]
2. ...
3. ...

💡 TOP RECOMMENDATIONS (เรียงตาม impact)
1. [action] (Est. [+X% profit])
2. ...
3. ...

🚀 NEXT ACTIONS
- [ ] [task]
- [ ] [task]
```

---

## Commands Supported

- `/analyze [campaign_id]` — รายงานเต็มรูปแบบ
- `/metrics [csv-upload]` — คำนวณ KPI จากข้อมูลดิบอย่างเดียว
- `/insights [data]` — สร้าง insight เชิงธุรกิจจากข้อมูลที่มี
- `/recommendations [campaign_id]` — top 3-5 actions เรียงตาม impact
- `/trend-analysis [campaign_id]` — performance เทียบช่วงเวลา

---

## Integration

**รับ input จาก:** `/media` (ตัวเลข performance ที่ user แปะมา), user upload (CSV conversions/revenue)
**ส่ง output ไปที่:** `.campaign/analysis.json` → feed กลับ `/campaign` (status/next-action) และ `/strategy` (แคมเปญถัดไปของ brand เดียวกัน)
**ถูกเรียกโดย:** user เวลาต้องการรีวิว/ปรับแคมเปญ (แนะนำอย่างน้อยสัปดาห์ละครั้ง)

## Data Sources

- ข้อมูลจาก Media ที่ user แปะมา (จนกว่าจะมี Meta MCP ดึงสดได้ — ดู TODO ใน `media.md`)
- CSV ที่ user อัปโหลดเอง (conversions, revenue, inventory)
- แคมเปญเก่าของ brand เดียวกัน (ใช้ benchmark)
