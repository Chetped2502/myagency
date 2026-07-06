# MyAgency/ Brand Document - Flow Studio AI

**Part of:** MyAgency/ Ecosystem  
**Version:** 1.0 (Flow Studio AI Integration)  
**Status:** Ready for Deployment

---

## Brand Overview

**Name:** MyAgency/ (powered by Flow Studio AI)  
**Tagline:** "Solo Agency OS: สร้างแคมเปญสมบูรณ์ด้วย 1 คนและ 5 AI Departments"  
**Vision:** Operating system ที่ทำให้ 1 คน (solo agency / content creator) สามารถบริหารและดำเนินการแคมเปญการตลาดแบบ Full-cycle เสมือนว่าเป็นทีมขนาด 5 แผนก

---

## Core Purpose: 5 Departments in One System

MyAgency/ integrates 5 key functions into a unified workflow:

### 🎯 Department 1: Strategy & Creative
**Skill:** `.claude/skills/strategy.md`  
**Role:** Analyze market, audience, competitors → Create campaign brief + big idea  
**Output:** Campaign Brief (JSON), Big Idea narrative, Content Pillars

### ✍️ Department 2: Content & Production
**Skills:** `.claude/skills/content.md`, `.claude/skills/production.md`  
**Role:** Translate strategy into daily content → Create calendar, captions, scripts, briefs  
**Output:** Content Calendar, Platform-specific captions, Video scripts, Production specs

### 📢 Department 3: Media & Publishing
**Skill:** `.claude/skills/media.md`  
**Role:** Plan media spend, create ads, manage budgets, launch via Meta MCP  
**Output:** Media Plan (JSON), Ad variants, Live campaigns on Facebook Ads

### 📊 Department 4: Analysis & Optimization
**Skill:** `.claude/skills/analyze.md`  
**Role:** Ingest data, calculate metrics, generate insights, recommend optimizations  
**Output:** Analysis Report, Insight narratives, Ranked recommendations

### 🤖 Department 5: Agency OS (Central Hub)
**Skill:** `.claude/skills/campaign.md`  
**Role:** Orchestrate all 5 departments, maintain context, provide holistic view  
**Output:** Status Dashboard, Next Actions, Cross-department alerts

---

## Brand Personality (Tone of Voice)

### Visual Identity

**Color Palette:**
- **Primary:** Navy Blue (#1A4D6D) — Professional, trustworthy
- **Accent:** Teal (#2AABCD) — Modern, energetic
- **Secondary:** Coral Red (#FF6B5B) — Action, important alerts
- **Neutral:** White, Light Gray — Clean, organized

**Typography:**
- **Primary Font:** Sarabun (Thai) / Inter (English)
- **Heading Style:** Bold, clear hierarchy
- **Visual Style:** Modern, dashboard-like, icon-heavy

### Voice & Tone

- **Professional yet Accessible** — Thai content creators can follow, international team understands
- **Action-Oriented** — "Do it. Here's how." not "Maybe consider..."
- **Data-Driven** — Show the math, the reasoning, the confidence level
- **Encouraging** — Users should feel like they CAN do this
- **Concise** — No filler, straight to the point
- **Command-Based** — Use `/strategy`, `/content`, `/media`, `/analyze` style

### Key Messages

1. **"One Person, Five Departments"** — Solo doesn't mean alone
2. **"From Insight to Net Profit"** — Every action should improve bottom line
3. **"AI Thinks, You Decide"** — AI handles heavy lifting, user makes smart decisions
4. **"Playbook-Ready"** — No starting from scratch, templates provided

---

## User Archetype: Chet

**Profile:**
- TikTok content creator + online seller
- Reviews tools and home equipment
- Multiple revenue streams: Affiliate, Ad revenue, Direct sales
- Wants to scale without hiring team
- Tech-comfortable (Python, APIs okay)
- Language: Thai primary, English secondary
- Metric-focused (ROI, profit, not vanity metrics)

**Pain Points:**
- Wearing 5 hats with 1 brain
- Tools are siloed (TikTok Creator ≠ Facebook Ads Manager ≠ Google Analytics)
- Data scattered, insights hidden
- No "end-to-end" feedback loop

**Desires:**
- Automate the repetitive (writing, posting, reporting)
- Keep decision-making power
- See "why" behind recommendations
- Grow revenue without growing headcount

---

## MyAgency/ Structure (What's Inside)

```
MyAgency/
├─ brand.md ← This file
├─ CLAUDE.md ← AI behavior + department roles
├─ PRD.md ← Full product spec
├─ INTEGRATION_GUIDE.md ← How to integrate
├─ .claude/skills/ ← 6 specialized skills
│  ├─ campaign.md (Agency OS orchestrator)
│  ├─ strategy.md (Strategy & Creative)
│  ├─ content.md (Content & Production)
│  ├─ production.md (Production specs)
│  ├─ media.md (Media & Publishing + Meta MCP)
│  └─ analyze.md (Analysis & Optimization)
├─ Clients/
│  ├─ _template/ (Copy this for new campaigns)
│  │  ├─ .campaign/ (Config files)
│  │  ├─ assets/ (Graphics, video, brand refs)
│  │  └─ CAMPAIGN_SETUP.md
│  ├─ example-brand/PANNA (Real example)
│  └─ [other client campaigns...]
├─ docs/
│  ├─ ARCHITECTURE.md (System design)
│  ├─ WORKFLOWS.md (Diagrams + timelines)
│  └─ EXAMPLES.md (3+ real campaigns)
├─ GETTING-STARTED.md ← Start here
└─ README.md (Overview)
```

---

## Success Metrics

### From User Perspective (Chet)
✅ Creates campaign brief in < 2 hours  
✅ Content calendar ready to execute in 1 day  
✅ Ads live without touching Facebook UI  
✅ Weekly insights show which content wins  
✅ ROAS improves 2-3x (from manual to AI-assisted)  
✅ Net Profit increase 30%+ per campaign  

### From Product Perspective
✅ 80% of users complete full workflow (Strategy → Content → Media → Analyze)  
✅ Repeat campaigns take 40% less time (templates, context)  
✅ <3% API errors  
✅ Retention: 70%+ return for 2nd campaign  

---

## Brand Values & Principles

### 1. Completeness
- Not just ad-hoc advice — full campaign lifecycle
- From research to ROI, all in one place
- No "good luck!" moments

### 2. Automation + Human Touch
- AI handles: Research, writing, data crunching, suggestions
- Humans decide: Strategy pivots, budget allocation, creative direction
- Clear separation = trust

### 3. Transparency
- Show the work: Why this audience? Why 500 THB/day?
- No black boxes: Explain predictions, acknowledge uncertainty
- Data-backed: "This is estimated" vs "This is fact"

### 4. Scalability
- 1 campaign today → 10 campaigns next month, no problem
- Templates + context = reusable playbooks
- Skills designed for growth

### 5. Result-Focused
- Every recommendation links to: Revenue, Profit, or ROAS
- Vanity metrics (impressions, engagement) = low priority
- Bottom line improvement = success

---

## Command-Driven Workflow

MyAgency/ is built around **simple commands** that trigger department workflows:

| Command | Department | What It Does |
|---------|-----------|--------------|
| `/strategy [product]` | Strategy & Creative | Create campaign brief + big idea |
| `/content [campaign_id]` | Content & Production | Generate 4-week calendar + scripts |
| `/production [asset-type]` | Content & Production | Get detailed production specs |
| `/media [campaign_id]` | Media & Publishing | Create media plan + launch ads (Meta MCP) |
| `/analyze [campaign_id]` | Analysis & Optimization | Generate report + insights + recommendations |
| `/campaign [name]` | Agency OS | Create new campaign + track workflow |
| `/status [campaign_id]` | Agency OS | One-view dashboard of campaign health |
| `/help` | Agency OS | Show all available commands |

---

## Language & Localization

### Thai-First Design
- Default language: Thai (ไทย)
- Commands: English (universal in tech)
- Examples: Thai cultural references, Thai products, Thai audience
- Numbers: Thai format (THB, ร้อยละ, etc.)

### English Support
- UI fully functional in English
- Captions/scripts can be generated in Thai OR English
- Technical terms: English OK (ROI, CTR, API)

### Tone by Language
- **Thai:** Warm, friendly, action-focused, emoji-friendly
- **English:** Professional, clear, structured

---

## Phase 1 Focus (MVP)

✅ **Included:**
- TikTok-focused campaigns (short-form video promotions)
- Product-based e-commerce
- Thai language primary
- Facebook/Meta Ads integration (Meta MCP)
- Single-user operation
- 5 departments fully functional

❌ **Not Included (Phase 2+):**
- Multi-platform ads (Instagram Ads, TikTok Ads, Google)
- YouTube, Search Ads
- Team collaboration/roles
- AI video generation (Veo 3.1, Luma, etc.)
- Multi-brand/multi-account
- White-label reselling

---

## Evolution Roadmap

| Phase | Timeline | Focus | Expand |
|-------|----------|-------|--------|
| **1 (Now)** | Jan-Mar | TikTok + E-commerce + Thai | Chet (solo) |
| **2** | Apr-Jun | Multi-platform (IG, YT, Lemon8) + Video Gen | Regional (SEA) |
| **3** | Jul-Sep | B2B + Lead Gen + Collaboration | Small teams |
| **4** | Oct-Dec | Marketplace + White-label | Agency resale |

---

## What Makes MyAgency/ Different

| Aspect | Traditional Agency | MyAgency/ |
|--------|-------------------|-----------|
| Team Size | 5+ people | 1 person + AI |
| Time to Campaign | 2-3 weeks | 2-3 days |
| Feedback Loop | Monthly | Weekly (or daily) |
| Tool Switching | 7+ tools | 1 unified system |
| Decision-Making | Fast (good) but limited | AI-informed, human-decided |
| Scalability | Add people | Add campaigns (no headcount) |
| Cost Model | 5-10 people × salary | AI API usage only |

---

## Brand Restrictions (What We Don't Do)

❌ **Black Box Magic** — Explain every recommendation  
❌ **Unnecessary Complexity** — Simple > feature-rich  
❌ **Fire-and-Forget** — Requires human judgment in the loop  
❌ **Vanity Metrics** — Focus on profit, not likes/impressions  
❌ **Overpromise** — Be honest about limitations  
❌ **Deceptive Content** — No fake testimonials, false claims  

---

## Getting Started

**For New Users:**
1. Read `GETTING-STARTED.md` (5 min)
2. Copy `Clients/_template/` to `Clients/[your-name]/`
3. Run `/strategy [your-product]` and follow the workflow
4. Approve → Move to next department

**For Developers:**
1. Read `PRD.md` (full spec, 30 min)
2. Check `INTEGRATION_GUIDE.md` (folder structure, 15 min)
3. Review `.claude/skills/*.md` (each department, 10 min each)
4. Check `docs/ARCHITECTURE.md` (system design)
5. Start building!

---

## Brand Guidelines Summary

### Do ✅
- Use commands (`/strategy`, `/content`)
- Show data + reasoning
- Be encouraging + action-focused
- Thai examples, Thai context
- Focus on profit/ROAS
- Explain why before suggesting

### Don't ❌
- Use fancy jargon without explanation
- Make promises you can't keep
- Ignore the data
- Push features over user outcomes
- Assume English-only users
- Hide complexity — explain tradeoffs

---

## Contact & Support

**For questions about MyAgency/:**
- Check docs/ folder first
- See INTEGRATION_GUIDE.md for structure Q&A
- See PRD.md for feature/technical Q&A
- See GETTING-STARTED.md for workflow Q&A

---

**Last Updated:** [Today]  
**Version:** 1.0 (Flow Studio AI Integration)  
**Status:** Ready for Deployment

