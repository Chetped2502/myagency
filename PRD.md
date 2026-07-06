# PRD - MyAgency/ (Flow Studio AI Integrated)

**Version:** 1.0  
**Status:** Ready for Development  
**Last Updated:** [Today]  
**Target Launch:** Phase 1 (MVP)

---

## 1. Product Vision & Scope

### 1.1 What is MyAgency/?

An **evolving web application** that enables a **solo content creator/e-commerce seller** to:
- Plan, create, deploy, and optimize full-cycle marketing campaigns
- Work as if they have a 5-person agency team (Strategy, Content, Production, Media, Analysis)
- Integrate seamlessly with existing MyAgency/ structure (clients folder, skills, templates)

### 1.2 Flow Studio AI Integration

**What's New:**
- **Media & Publishing Department** (Meta MCP integration for Facebook Ads)
- **Analysis & Optimization Department** (data ingestion, insights, recommendations)
- **Unified Commands** (`/strategy`, `/content`, `/media`, `/analyze`, `/status`)
- **Campaign Orchestration** (Agency OS that ties all 5 departments together)

**What Already Exists (Keep):**
- MyAgency/ folder structure (`.claude/skills/`, `Clients/`, etc.)
- Existing 6 skills (campaign, strategy, content, production, media, analyze)
- Client template and PANNA example
- GETTING-STARTED.md (update with new workflows)

### 1.3 MVP Scope (Phase 1)

**Included:**
✅ Strategy & Creative (Campaign planning)  
✅ Content & Production (Calendar, captions, scripts)  
✅ **Media & Publishing (Facebook Ads via Meta MCP)** ← NEW  
✅ **Analysis & Optimization (Data ingestion, insights)** ← NEW  
✅ Agency OS (Campaign orchestration)  
✅ TikTok + E-commerce focus  
✅ Thai + English language  
✅ Single-user (no team/collaboration yet)  
✅ MyAgency/ folder structure intact  

**NOT Included (Phase 2+):**
❌ Instagram Ads, TikTok Ads (Meta MCP only for now)  
❌ YouTube, Google Search Ads  
❌ Team collaboration/roles  
❌ White-label/reselling  
❌ Multi-brand/multi-account  

---

## 2. MyAgency/ Architecture

### 2.1 Folder Structure (Current + New)

```
MyAgency/
├─ brand.md ← NEW (Brand identity)
├─ CLAUDE.md ← UPDATED (5-dept roles)
├─ PRD.md ← NEW (This file)
├─ INTEGRATION_GUIDE.md ← NEW (How to integrate)
├─ GETTING-STARTED.md ← UPDATED (New workflow)
│
├─ .claude/skills/ ← 6 skills (updated)
│  ├─ campaign.md (Agency OS orchestrator)
│  ├─ strategy.md (Strategy & Creative)
│  ├─ content.md (Content & Production)
│  ├─ production.md (Production specs)
│  ├─ media.md (Media & Publishing + Meta MCP)
│  └─ analyze.md (Analysis & Optimization)
│
├─ Clients/ ← Client campaigns
│  ├─ _template/ (Copy for new campaigns)
│  │  ├─ .campaign/ (Config files)
│  │  ├─ assets/ (Graphics, video, brand)
│  │  └─ CAMPAIGN_SETUP.md
│  ├─ example-brand/PANNA
│  └─ [other client campaigns]
│
├─ docs/ ← NEW documentation
│  ├─ ARCHITECTURE.md (System design)
│  ├─ WORKFLOWS.md (Diagrams)
│  └─ EXAMPLES.md (Real campaigns)
│
└─ README.md (Overview)
```

### 2.2 Skills-to-Department Mapping

| Skill File | Department | Purpose | Output |
|-----------|-----------|---------|--------|
| `campaign.md` | **Agency OS** | Orchestrate all 5, track status | Status dashboard, next actions |
| `strategy.md` | **Strategy & Creative** | Market analysis, ideation | Campaign brief, big idea |
| `content.md` | **Content & Production** | Content calendar, captions | Calendar, scripts, captions |
| `production.md` | **Content & Production** | Asset specs | Graphics/video briefs |
| `media.md` | **Media & Publishing** | Ads, targeting, Meta MCP | Media plan, ad variants, live campaigns |
| `analyze.md` | **Analysis & Optimization** | Data analysis, insights | Reports, recommendations |

---

## 3. New Features (Flow Studio AI Integration)

### 3.1 Media & Publishing Department (NEW)

**Location:** `.claude/skills/media.md`

**Core Capabilities:**

1. **Media Plan Generation**
   - Budget allocation strategy (daily/total)
   - Audience targeting specs (age, interests, behaviors)
   - Bidding strategy recommendations
   - Platform selection (Facebook primary for MVP)

2. **Ad Variant Creation**
   - 3-5 creative angles (headline + copy + CTA variations)
   - Predicted CTR/CPC for each
   - Testing hypothesis for each variant

3. **Meta MCP Integration** ⭐ KEY FEATURE
   ```
   User connects Facebook Ads account (OAuth)
   ↓
   Claude generates Media Plan (JSON)
   ↓
   Claude calls Meta MCP API to:
   - Create campaign in Ads Manager
   - Create audience
   - Upload creatives (headlines, images, videos)
   - Set budget, schedule, optimization goal
   ↓
   Campaign LIVE (no manual Facebook UI needed)
   ↓
   Meta MCP fetches live data every 6 hours
   ↓
   Claude monitors + suggests optimizations
   ```

4. **Performance Monitoring**
   - Fetch live campaign data via Meta MCP
   - Calculate: Spend, Impressions, Clicks, CTR, CPC, Conversions, ROAS
   - Daily/weekly summaries
   - Alerts on underperformers

5. **Optimization Recommendations**
   - "Audience A outperforming by 50%, scale to 60% budget"
   - "Variant 3 has 3x CTR, pause Variants 1-2"
   - "Frequency too high (seen 4x+), tighten targeting"

**Commands:**
```
/media [campaign_id]           Generate media plan + launch
/ad-variants [content-type]    Create 3-5 angles
/launch-campaign [id]          Deploy via Meta MCP
/ad-performance [campaign_id]  Fetch live data
/optimize [campaign_id]        Scaling/pausing recommendations
```

**Output Example:**
```json
{
  "campaign_name": "Premium Coffee - Bangkok",
  "objective": "CONVERSIONS",
  "daily_budget": 500,
  "total_budget": 7000,
  "duration": "2024-01-15 to 2024-02-12",
  "audience": {
    "age_min": 25,
    "age_max": 40,
    "location": "Bangkok",
    "interests": ["Coffee", "Wellness"]
  },
  "ad_sets": [
    {
      "name": "Video - Problem Hook",
      "creative": {
        "headline": "Your Back Hurts 😫",
        "copy": "We fixed ours...",
        "cta": "Shop Now"
      }
    }
  ]
}
```

---

### 3.2 Analysis & Optimization Department (NEW)

**Location:** `.claude/skills/analyze.md`

**Core Capabilities:**

1. **Data Ingestion**
   - Accept CSV/Excel uploads (Facebook export, Google Sheets, user's e-commerce platform)
   - Parse: Date, Campaign, Spend, Impressions, Clicks, CTR, CPC, Conversions, Revenue
   - Validate data integrity

2. **Metric Calculation**
   - CTR = (Clicks / Impressions) × 100
   - CPC = Spend / Clicks
   - ROAS = Revenue / Spend
   - Cost Per Conversion = Spend / Conversions
   - Net Profit = Revenue - Spend - COGS
   - ROI = (Net Profit / Spend) × 100

3. **Trend Analysis**
   - Daily/weekly aggregation
   - Identify peaks (which days/content win)
   - Identify drops (what caused dips)
   - Seasonal patterns (if multiple campaigns)

4. **Insight Generation** (Business Translation)
   - NOT: "CTR was 2.3% on Jan 15"
   - YES: "Video content gets 3x higher CTR than carousel, saving 120 THB per conversion"
   - Link EVERY insight to profit impact

5. **Optimization Recommendations** (Ranked by Impact)
   - Action: [Specific task]
   - Estimated impact: [+X% profit]
   - Timeline: [When to execute]
   - Reasoning: [Why this will work]

**Commands:**
```
/analyze [campaign_id]        Full analysis + report
/metrics [csv-upload]         Calculate KPIs
/insights [data]              Generate business insights
/recommendations [campaign_id] Top 3-5 actions
/trend-analysis [campaign_id] Performance over time
```

**Output Example:**
```
ANALYSIS REPORT
Campaign: Premium Coffee - Bangkok (Week 1-2)

📊 KEY METRICS
Spend: 1,000 THB | ROAS: 5.0x ✅ | Net Profit: 40,000 THB

🎯 TOP INSIGHTS
1. Video content crushes (5.2% CTR vs 1.8% image)
2. Age 28-35 most valuable (6.8x ROAS)
3. Friday peak (2x better than weekday)

💡 TOP RECOMMENDATIONS (Ranked by Impact)
1. Scale video to 75% budget (Est. +35% profit)
2. Focus spend on Fri-Sun (Est. +20% profit)
3. Expand 20-24 age group (Est. +15% profit, test with 10%)

🚀 NEXT ACTIONS
- [ ] Update media plan
- [ ] Create new video variants
- [ ] Schedule budget increase Fri-Sun
```

---

### 3.3 Agency OS Enhancement

**Location:** `.claude/skills/campaign.md`

**Enhanced Capabilities:**

1. **Campaign Orchestration**
   - Track: Draft → Approved → Live → Completed
   - Track: Decisions made in each phase
   - Alert on dependencies (e.g., "Can't launch Media without Content finalized")

2. **Contextual Memory**
   - Remember campaign specifics without user re-explaining
   - Example: "Your coffee campaign targets Bangkok, premium, 3x ROAS goal"

3. **Cross-Department Sync**
   - Strategy informs Content (pillars → calendar topics)
   - Content informs Media (assets ready? upload to Meta)
   - Media informs Analysis (campaign running, data flowing)
   - Analysis informs Strategy (insights for next campaign)

4. **Status Dashboard**
   - One-view overview: Phase, KPI progress, alerts
   - Department status (✅ Complete, ⏳ In Progress, ❌ Blocked)
   - Immediate alerts (budget spent 60%, ROAS dropped 10%)

5. **Next Action Recommendations**
   - Based on current phase + performance
   - Example: "Week 2 content lagging — swap in high-performer video?"
   - Example: "25-30 age weak — expand targeting or pause?"

**Commands:**
```
/campaign [name]              Create new campaign
/status [campaign_id]         Campaign health dashboard
/next-action [campaign_id]    What to do now?
```

---

## 4. Integration Steps (Technical)

### 4.1 Phase 1: Update Documents

**Location:** `/MyAgency/`

- ✅ Add `brand.md` (from Flow Studio AI, adapted)
- ✅ Replace `CLAUDE.md` (merged with MyAgency/ style)
- ✅ Add `PRD.md` (this file)
- ✅ Add `INTEGRATION_GUIDE.md` (step-by-step integration)
- ⬜ Update `GETTING-STARTED.md` (new workflow)
- ⬜ Create `docs/ARCHITECTURE.md` (system design)
- ⬜ Create `docs/WORKFLOWS.md` (campaign lifecycle diagrams)

### 4.2 Phase 2: Update Skills

**Location:** `.claude/skills/`

- ⬜ Update `strategy.md` with dept tasks + output formats
- ⬜ Update `content.md` with calendar/caption/script specs
- ⬜ Update `production.md` with graphics/video brief format
- ⬜ **Update `media.md`** with Meta MCP integration guide
- ⬜ **Add/Update `analyze.md`** with metrics + insights format
- ⬜ Update `campaign.md` with orchestration patterns + `/status` format

### 4.3 Phase 3: Update Client Template

**Location:** `/MyAgency/Clients/_template/`

- ⬜ Create `.campaign/` folder (config files)
  - `strategy.json` (template)
  - `content.json` (template)
  - `media.json` (template)
  - `analysis.json` (template)
- ⬜ Create `CAMPAIGN_SETUP.md` (Flow Studio workflow)
- ⬜ Organize `assets/` folder

### 4.4 Phase 4: Code Implementation

**Tech Stack (No Changes):**
- Frontend: Next.js 14 + Tailwind CSS
- Backend: Node.js (Next.js API routes)
- Database: SQLite (dev), PostgreSQL (prod)
- Auth: NextAuth.js + OAuth
- AI: Anthropic Claude API
- External APIs: **Meta MCP** (new), Web Search

**New Implementations:**
- ⬜ `/media` command (Meta MCP integration)
- ⬜ `/analyze` command (data processing + insights)
- ⬜ `/status` command (campaign orchestration)
- ⬜ Meta MCP OAuth flow (Facebook Ads account connection)
- ⬜ Live data fetching (Meta MCP every 6 hours)
- ⬜ Analysis engine (metrics calculation, trend detection)

---

## 5. User Workflows (Campaign Lifecycle)

### 5.1 New User: First Campaign

**Day 1 - Strategy**
```
User: "/strategy I want to promote premium coffee"
Claude: Asks 2-3 clarifying questions
User: Answers (Bangkok, premium, own website)
Claude: Outputs Campaign Brief + Big Idea
User: Approves or requests changes
Status: ✅ Strategy Complete
```

**Day 2-3 - Content**
```
User: "/content campaign_1"
Claude: Generates 4-week calendar + captions + scripts
User: Reviews, approves, edits if needed
Claude: Finalizes calendar
Status: ✅ Content Complete
```

**Day 4-5 - Media**
```
User: "/media campaign_1"
Claude: Creates Media Plan, 5 ad variants
User: Reviews, approves budget + targeting
Claude: "Connect Facebook account now?"
User: (OAuth flow)
Claude: Launches campaign via Meta MCP
Status: ✅ Media Live
Campaign is NOW RUNNING on Facebook Ads
```

**Week 2+ - Analysis**
```
User: (Weekly) "/analyze campaign_1"
Claude: Fetches live data from Meta MCP
Claude: Calculates metrics, generates insights
Claude: Recommends optimizations (ranked by impact)
User: "Do it" or "Let me think"
Claude: Updates media plan, reports new projections
```

**Status Check Anytime**
```
User: "/status campaign_1"
Claude: Shows one-view dashboard (all 5 depts)
```

---

## 6. Data Model (Enhanced)

```sql
-- Existing tables (keep)
CAMPAIGNS
CAMPAIGN_BRIEFS
CONTENT_CALENDARS
...

-- New/Updated tables
CAMPAIGNS (add columns)
- facebook_campaign_id (NULL if not using Meta MCP)
- media_plan_id (FK to new table)

MEDIA_PLANS (NEW)
- id (PK)
- campaign_id (FK)
- budget_daily
- budget_total
- audience (JSON)
- ad_sets (JSON: { name, creative, budget })
- status (draft, live, paused, completed)

CAMPAIGN_PERFORMANCE (NEW - for analysis)
- id (PK)
- campaign_id (FK)
- date
- spend
- impressions
- clicks
- ctr
- cpc
- conversions
- revenue
- cpc
- roas
- net_profit

ANALYSIS_REPORTS (NEW)
- id (PK)
- campaign_id (FK)
- date_generated
- insights (text)
- recommendations (JSON: [{ action, impact, timeline }])
```

---

## 7. Key Integrations

### Meta MCP (Facebook Ads API) — CRITICAL

**Required Permissions:**
- `ads_management` (create campaigns, ad sets, ads)
- `ads_read` (fetch performance data)
- `pages_read_user_content` (access Facebook pages)

**Typical Flow:**
```
1. User: "/media campaign_1"
2. Claude: Generates Media Plan (JSON)
3. Claude: "Connect Facebook? (OAuth)"
4. User: Clicks, OAuth login
5. Claude: API calls to Meta MCP:
   - Create campaign
   - Create audience
   - Upload creatives
   - Set budget, schedule
6. Claude: Returns facebook_campaign_id
7. Status: ✅ Campaign Live
8. Scheduled: Fetch performance every 6 hours
```

**Error Handling:**
- Invalid audience (too small) → Suggest expansion
- Pixel not installed → Alert, pause campaign
- Budget exceeded → Pause lowest-performer first

### Anthropic Claude API (Existing, Enhanced)

**For Media:** Generate media plans, ad variants, optimization suggestions  
**For Analysis:** Generate insights, recommendations, business translations

### Web Search (Existing, Not Changed)

**For Strategy:** Competitor research, trend analysis

---

## 8. Success Metrics

### Product Metrics
✅ 80% of users complete full workflow (Strategy → Content → Media → Analyze)  
✅ Repeat campaigns take 40% less time (templates, context)  
✅ <3% API errors (Claude + Meta MCP combined)  
✅ Retention: 70%+ return for 2nd campaign  

### User Metrics (Chet's perspective)
✅ Campaign brief in < 2 hours  
✅ Content calendar ready in 1 day  
✅ Ads live without touching Facebook UI  
✅ Weekly insights reveal what wins  
✅ ROAS improves 2-3x (manual → AI-assisted)  
✅ Net Profit increases 30%+ per campaign  

---

## 9. Phase 2+ Roadmap

| Phase | Timeline | Focus | Expand |
|-------|----------|-------|--------|
| **1 (Now)** | Jan-Mar | TikTok + Facebook Ads + Thai | Solo (Chet) |
| **2** | Apr-Jun | IG Ads, TikTok Ads, Video Gen | Regional (SEA) |
| **3** | Jul-Sep | B2B + Lead Gen + Collab | Small teams |
| **4** | Oct-Dec | Marketplace + White-label | Agency resale |

---

## 10. Launch Checklist

### Pre-Launch (Week 1)
- ✅ Update all docs (brand.md, CLAUDE.md, PRD.md, INTEGRATION_GUIDE.md)
- ✅ Update skills (.claude/skills/media.md, analyze.md)
- ✅ Update client template

### Development (Week 2-4)
- ⬜ Implement `/media` command
- ⬜ Implement `/analyze` command
- ⬜ Implement `/status` command
- ⬜ Meta MCP OAuth integration
- ⬜ Live data fetching (every 6 hours)
- ⬜ Analysis engine (metrics + insights)

### QA & Launch (Week 5)
- ⬜ End-to-end testing
- ⬜ Performance optimization
- ⬜ Deploy to production (Vercel)
- ⬜ Beta testing with Chet + 2-3 users

---

## Appendix: Glossary

- **ROAS:** Return on Ad Spend (Revenue ÷ Spend)
- **CPC:** Cost Per Click (Spend ÷ Clicks)
- **CTR:** Click-Through Rate (Clicks ÷ Impressions × 100)
- **Meta MCP:** Facebook Ads API integration
- **Media Plan:** Budget, audience, creative strategy
- **Campaign Brief:** Goal, KPI, target audience, messaging
- **Big Idea:** Central emotional/rational hook
- **Content Pillar:** Core messaging theme
- **Agency OS:** Central orchestration hub

---

**Last Updated:** [Today]  
**Version:** 1.0  
**Status:** Ready for Handoff to Development

