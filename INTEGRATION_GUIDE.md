# INTEGRATION GUIDE: Flow Studio AI → MyAgency/

**Purpose:** Merge Flow Studio AI (5-Department System) เข้า MyAgency/ architecture ที่มีอยู่  
**Status:** Ready for Implementation  
**Last Updated:** [Today]

---

## 📋 Current State (MyAgency/)

```
MyAgency/
├─ CLAUDE.md ← AI behavior config
├─ .claude/skills/ (6 skills)
│  ├─ campaign.md
│  ├─ strategy.md
│  ├─ content.md
│  ├─ production.md
│  ├─ media.md
│  └─ analyze.md
├─ Clients/
│  ├─ _template/
│  └─ example-brand/PANNA
├─ GETTING-STARTED.md
└─ (No brand.md yet)
```

---

## 🎯 Target State (Flow Studio AI Integrated)

```
MyAgency/
├─ brand.md ← NEW (Brand identity, tone, values)
├─ CLAUDE.md ← UPDATED (Merged with Flow Studio AI roles)
├─ PRD.md ← NEW (Full product spec)
├─ INTEGRATION_GUIDE.md ← THIS FILE
├─ .claude/skills/ (6 skills → 5 departments mapping)
│  ├─ campaign.md (Agency OS supervisor)
│  ├─ strategy.md (Strategy & Creative)
│  ├─ content.md (Content & Production)
│  ├─ production.md (Content & Production detail)
│  ├─ media.md (Media & Publishing)
│  └─ analyze.md (Analysis & Optimization)
├─ Clients/
│  ├─ _template/ ← UPDATED (Flow Studio AI workflow)
│  ├─ example-brand/PANNA
│  └─ [Client folders follow same structure]
├─ GETTING-STARTED.md ← UPDATED
└─ docs/
   ├─ ARCHITECTURE.md (System design)
   └─ WORKFLOWS.md (Campaign lifecycle)
```

---

## 🔀 Mapping: Skills → Departments

### Skills File → Department Responsibility

| Skill File | Department | Role | Primary Output |
|-----------|-----------|------|-----------------|
| `campaign.md` | **Agency OS (Hub)** | Project orchestrator | Campaign status, next actions |
| `strategy.md` | **Strategy & Creative** | Market analysis, ideation | Campaign brief, big idea |
| `content.md` | **Content & Production** | Calendar, captions | Content calendar, scripts |
| `production.md` | **Content & Production** | Asset specs | Graphics/video briefs |
| `media.md` | **Media & Publishing** | Ads, targeting, Meta API | Media plan, ad variants |
| `analyze.md` | **Analysis & Optimization** | Data insights | Reports, recommendations |

---

## 📂 Integration Steps

### Step 1: Update Root-Level Files

**location:** `/MyAgency/`

**Files to add/replace:**

✅ **brand.md** (NEW)
- Copy from Flow Studio AI brand.md
- Already tailored to solo agency + e-commerce focus
- No changes needed

✅ **CLAUDE.md** (REPLACE)
- Take existing MyAgency/ CLAUDE.md
- Merge with Flow Studio AI CLAUDE.md
- **Key merge points:**
  - Add Department structure (5 departments)
  - Add Commands (/strategy, /content, /media, /analyze, /status)
  - Keep existing skill references (.claude/skills/)
  - Add interaction patterns + examples

✅ **PRD.md** (NEW)
- Copy from Flow Studio AI PRD.md
- Add reference to MyAgency/ structure
- Add section: "How Skills Align with Departments"

✅ **INTEGRATION_GUIDE.md** (NEW)
- This file
- Keep for reference

✅ **GETTING-STARTED.md** (UPDATE)
- Update workflow: New user → /strategy → /content → /media → /analyze
- Add: "Using Flow Studio AI with MyAgency/ Skills"
- Link to department workflows

---

### Step 2: Update Skills (`.claude/skills/`)

**Location:** `/MyAgency/.claude/skills/`

**No new files needed** — Update existing 6 skills to explicitly support Flow Studio AI workflows:

#### 2.1 campaign.md (Agency OS Supervisor)
**Current:** Generic campaign oversight  
**Update to:** Central orchestrator for 5-department workflow

**Add these sections:**
```
# Skill: Campaign (Agency OS)

## New: Department Orchestration
- Track all 5 departments in single campaign
- Ensure Strategy → Content → Media → Analysis flow
- Alert on blockers (e.g., "Strategy not approved, can't start Content")

## New: Status Dashboard
- One-view campaign health
- Highlight KPI progress, immediate alerts
- Suggest next actions based on current phase

## Commands Supported
- `/campaign [name]` — Create new campaign
- `/status [campaign_id]` — View full campaign status
- `/next-action [campaign_id]` — What should we do now?

## Integration with Other Skills
- Calls `/strategy` for planning
- Calls `/content` for calendar/scripts
- Calls `/media` to check ad status
- Calls `/analyze` for performance data
- Synthesizes all 5 into coherent narrative
```

#### 2.2 strategy.md (Strategy & Creative)
**Current:** Generic strategy advice  
**Update to:** Flow Studio AI Strategy & Creative department

**Add these sections:**
```
# Skill: Strategy (Strategy & Creative Department)

## Core Tasks
1. Audience Analysis (demographic + psychographic + behavioral)
2. Competitive Landscape Research
3. Big Idea Generation
4. Content Pillars Definition
5. Campaign Brief Creation

## Output Format (JSON-ready for handoff to Content)
{
  "campaign_name": "...",
  "target_audience": {...},
  "big_idea": "...",
  "kpis": {...},
  "content_pillars": [...]
}

## Commands Supported
- `/strategy [product/service]` — Start strategy phase
- `/big-idea [topic]` — Generate campaign hook
- `/audience [description]` — Deep-dive audience profile

## Integration
- Output feeds into `/content` for calendar generation
- Output feeds into `/media` for audience targeting
- Called by `/campaign` for orchestration
```

#### 2.3 content.md (Content & Production)
**Current:** Generic content advice  
**Update to:** Content & Production department (calendar, captions, scripts)

**Add these sections:**
```
# Skill: Content (Content & Production Department)

## Core Tasks
1. Content Calendar Generation (4-week)
2. Caption Writing (TikTok, Instagram, Facebook platform-specific)
3. Video Script Writing
4. Production Brief Creation

## Input (from Strategy)
- Campaign brief
- Big idea
- Content pillars
- Target audience

## Output Format
- Content calendar (table or JSON)
- Each day: Platform, caption, script, production brief
- Each production brief: Graphics specs OR video specs

## Commands Supported
- `/content [campaign_id]` — Generate full 4-week calendar
- `/caption [platform] [topic]` — Write single caption
- `/script [hook/problem/product/cta]` — Write video script
- `/production-brief [asset-type]` — Graphics or video specs

## Integration
- Input from `/strategy` (briefs, pillars)
- Output to `/media` (asset specs, creative ready to upload)
- Called by `/campaign` for workflow orchestration
```

#### 2.4 production.md (Content & Production Detail)
**Current:** Asset creation specs  
**Update to:** Detailed production briefs and asset specifications

**Add these sections:**
```
# Skill: Production (Content & Production - Asset Specs)

## Core Tasks
1. Graphics Production Brief (dimensions, layout, colors)
2. Video Production Brief (shots, duration, mood, music)
3. Animation Specifications (if needed)
4. Asset Checklist & Readiness

## Output Format
### For Graphics:
- Dimensions: [width x height]
- Format: [PNG/JPG/GIF]
- Color palette: [hex colors]
- Text placement: [detailed notes]
- Fonts: [typeface recommendations]

### For Video:
- Duration: [seconds]
- Aspect ratio: [16:9 / 9:16 / 1:1]
- Scenes: [numbered breakdown]
- Music/SFX: [recommendations]
- Mood: [adjectives + emotional tone]
- Equipment/Props: [if needed]

## Commands Supported
- `/graphics-brief [content-type]` — Get graphic specs
- `/video-brief [script]` — Get video production specs
- `/asset-checklist [campaign_id]` — Review all assets ready

## Integration
- Input from `/content` (captions, scripts)
- Output specs guide actual creation (Canva, editing software, etc.)
- Feeds into `/media` (asset upload paths)
```

#### 2.5 media.md (Media & Publishing)
**Current:** Generic media planning  
**Update to:** Media & Publishing with Meta MCP integration

**Add these sections:**
```
# Skill: Media (Media & Publishing Department)

## Core Tasks
1. Media Plan Generation (budget, audience, platforms)
2. Ad Variant Creation (3-5 creative angles)
3. Meta MCP Integration (Facebook Ads API)
   - Campaign creation
   - Audience setup
   - Creative upload
   - Schedule/budget
4. Performance Monitoring
5. Optimization Recommendations

## Input (from Strategy + Content)
- Campaign brief (audience targeting)
- Content calendar (creative assets ready)
- Budget allocation

## Output Format
### Media Plan (JSON-ready for Meta API):
{
  "campaign_name": "...",
  "objective": "CONVERSIONS",
  "daily_budget": 500,
  "audience": {
    "age_min": 25,
    "age_max": 40,
    "interests": [...]
  },
  "ad_variants": [...]
}

### Ad Variants:
- Headline
- Copy
- CTA
- Predicted CTR/CPC
- Testing hypothesis

## Commands Supported
- `/media [campaign_id]` — Generate media plan
- `/ad-variants [content-type]` — Create 3-5 ad angles
- `/launch-campaign [campaign_id]` — Deploy via Meta MCP
- `/ad-performance [campaign_id]` — Fetch live data
- `/optimize [campaign_id]` — Scaling/pausing recommendations

## Integration
- Input from `/strategy` (audience specs)
- Input from `/content` (creative assets)
- Uses Meta MCP for: Create, Monitor, Optimize
- Output fed to `/campaign` (status) and `/analyze` (data)

## Meta MCP Integration
- Connects user's Facebook Ads Manager account
- Creates campaigns without manual UI
- Fetches performance every 6 hours
- Alerts on underperformers, suggests scaling
```

#### 2.6 analyze.md (Analysis & Optimization)
**Current:** Generic performance analysis  
**Update to:** Data analysis with business insights

**Add these sections:**
```
# Skill: Analyze (Analysis & Optimization Department)

## Core Tasks
1. Data Ingestion (CSV/Excel from Facebook, user uploads)
2. Metric Calculation (CTR, CPC, ROAS, Cost-per-conversion, Net Profit)
3. Trend Analysis (daily/weekly, which content wins)
4. Insight Generation (business translation, not just numbers)
5. Recommendation Generation (ranked by impact)

## Input (from Media + Live Data)
- Campaign spend, impressions, clicks
- Conversions, revenue
- Content type, audience segment, platform

## Output Format
### Analysis Report:
- Summary metrics (spend, ROAS, Net Profit)
- Top insights (data + business translation)
- Top recommendations (action + estimated impact)
- Next actions checklist

### Recommendations:
- Action: [Specific task]
- Estimated impact: [+X% revenue/profit]
- Timeline: [When to execute]
- Reasoning: [Why this will work]

## Commands Supported
- `/analyze [campaign_id]` — Full analysis + report
- `/metrics [csv-upload]` — Calculate KPIs from data
- `/insights [data]` — Generate business insights
- `/recommendations [campaign_id]` — Top 3-5 actions
- `/trend-analysis [campaign_id]` — Performance over time

## Integration
- Input from `/media` (live performance data via Meta MCP)
- Input from user (conversion/revenue data CSV)
- Output to `/campaign` (feeds status + next actions)
- Called by user when they want to review/optimize

## Data Sources
- Meta MCP (Facebook Ads performance)
- User uploads (CSV: conversions, revenue, inventory sold)
- Historical campaigns (benchmarking)
```

---

### Step 3: Update Client Template

**Location:** `/MyAgency/Clients/_template/`

**Create Flow Studio AI campaign template:**

```
MyAgency/Clients/_template/
├─ CAMPAIGN_SETUP.md ← NEW (Flow Studio workflow)
├─ .campaign/ ← NEW (Campaign-specific configs)
│  ├─ strategy.json (Campaign brief template)
│  ├─ content.json (Content calendar template)
│  ├─ media.json (Media plan template)
│  └─ analysis.json (Analysis report template)
├─ assets/
│  ├─ graphics/ (Placeholder for client graphics)
│  ├─ video/ (Placeholder for client videos)
│  └─ refs/ (Client brand guidelines, examples)
└─ notes.md (Campaign-specific notes, decisions)
```

**CAMPAIGN_SETUP.md template content:**

```markdown
# Campaign Setup: [Client Name] - [Campaign Name]

## Quick Start

1. **Copy this folder** to `/MyAgency/Clients/[client-name]/`
2. **Run** `/strategy [product]` to start
3. **Follow workflow:** Strategy → Content → Media → Analyze
4. **Track progress** with `/status` command

## Campaign Info
- Client: [Name]
- Product/Service: [Description]
- Budget: [Amount]
- Duration: [Dates]
- Primary Platform: [TikTok / IG / Facebook]
- Goal: [Sales / Leads / Brand Awareness]

## Files in This Campaign
- `.campaign/strategy.json` — Campaign brief (output from `/strategy`)
- `.campaign/content.json` — Content calendar (output from `/content`)
- `.campaign/media.json` — Media plan (output from `/media`)
- `.campaign/analysis.json` — Performance report (output from `/analyze`)
- `assets/` — Client graphics, videos, brand guidelines
- `notes.md` — Decisions, client feedback, iterations

## Workflow Status
- ☐ Strategy (Big idea approved)
- ☐ Content (Calendar approved)
- ☐ Media (Ads launched)
- ☐ Analysis (Week 1 review)

## Key Decisions
[Record client decisions, approvals, pivots]

## Next Steps
[Immediate action items]
```

---

### Step 4: Update GETTING-STARTED.md

**Location:** `/MyAgency/GETTING-STARTED.md`

**Add new section after intro:**

```markdown
# Getting Started with Flow Studio AI (MyAgency/)

## 🚀 For New Users: Start Your First Campaign

1. **Create campaign folder**
   ```
   cp -r Clients/_template Clients/[client-name]
   ```

2. **Start Strategy phase**
   ```
   /strategy [product description]
   ```
   Claude will ask 2-3 clarifying questions, then output Campaign Brief.

3. **Approve & move to Content**
   ```
   /content [campaign_id]
   ```
   Claude generates 4-week calendar, captions, scripts.

4. **Launch Media**
   ```
   /media [campaign_id]
   ```
   Claude creates media plan, ad variants, launches via Facebook Ads API.

5. **Monitor & Optimize**
   ```
   /analyze [campaign_id]
   ```
   Upload data weekly, get insights + recommendations.

6. **Check Campaign Status Anytime**
   ```
   /status [campaign_id]
   ```

## 📚 Understanding the Departments

Flow Studio AI splits workflow into 5 departments, each a specialized skill:

- **Strategy & Creative** (`strategy.md`) — Audience, big idea, messaging
- **Content & Production** (`content.md` + `production.md`) — Calendar, captions, scripts, specs
- **Media & Publishing** (`media.md`) — Ads, targeting, launch (Meta API)
- **Analysis & Optimization** (`analyze.md`) — Data, insights, recommendations
- **Agency OS** (`campaign.md`) — Orchestrates all 5, provides status

## 🎯 Typical Campaign Timeline

**Day 1-2:** Strategy (brief approved)  
**Day 3-4:** Content (calendar approved)  
**Day 5-6:** Media (ads live)  
**Week 2+:** Analysis (optimize weekly)

## ⚙️ Configuration

### Connect Facebook Ads Account (First Time)
1. Go to `Settings` in the app (future version)
2. Connect Facebook account (OAuth)
3. Grant permissions: ads_management, ads_read
4. ✅ Ready to launch campaigns via `/media`

### Set Defaults
Edit `MyAgency/CLAUDE.md` to customize:
- Default budget per campaign
- Preferred platforms (TikTok, IG, Facebook)
- Currency (THB, USD, etc.)
- Language (Thai, English)

[Continue with rest of GETTING-STARTED.md...]
```

---

## 🔄 Migration Checklist

### Phase 1: Integrate Documents (Week 1)

- [ ] Add `brand.md` to `/MyAgency/`
- [ ] Replace `CLAUDE.md` with merged version (Flow Studio AI + MyAgency/)
- [ ] Add `PRD.md` to `/MyAgency/`
- [ ] Add `INTEGRATION_GUIDE.md` to `/MyAgency/`
- [ ] Create `docs/ARCHITECTURE.md` (system design overview)
- [ ] Create `docs/WORKFLOWS.md` (campaign lifecycle diagrams)

### Phase 2: Update Skills (Week 1)

- [ ] Update `strategy.md` with dept tasks + outputs
- [ ] Update `content.md` with calendar/caption/script specs
- [ ] Update `production.md` with graphics/video briefs
- [ ] Update `media.md` with Meta MCP integration guide
- [ ] Update `analyze.md` with metrics + recommendations format
- [ ] Update `campaign.md` with orchestration patterns

### Phase 3: Update Client Template (Week 2)

- [ ] Create `Clients/_template/.campaign/` folder
- [ ] Create `.campaign/strategy.json` template
- [ ] Create `.campaign/content.json` template
- [ ] Create `.campaign/media.json` template
- [ ] Create `.campaign/analysis.json` template
- [ ] Create `CAMPAIGN_SETUP.md` template
- [ ] Test with example-brand/PANNA

### Phase 4: Update Docs (Week 2)

- [ ] Update `GETTING-STARTED.md` with Flow Studio workflow
- [ ] Add `/strategy`, `/content`, `/media`, `/analyze` command docs
- [ ] Create FAQ: Common workflows, troubleshooting
- [ ] Create EXAMPLES: 2-3 real campaign walkthroughs

### Phase 5: Code Implementation (Week 3+)

- [ ] Build dashboard (Next.js)
- [ ] Implement `/strategy` command (Claude API calls)
- [ ] Implement `/content` command
- [ ] Implement `/media` + Meta MCP integration
- [ ] Implement `/analyze` command (data processing)
- [ ] Implement `/status` command (campaign orchestration)
- [ ] Deploy to Vercel

---

## 🎯 Key Success Factors

✅ **Backward Compatibility**
- Existing skills still work
- New department structure is overlay, not replacement
- Old clients can migrate gradually

✅ **Command-Driven**
- `/strategy`, `/content`, `/media`, `/analyze`, `/status`
- Exact same as Flow Studio AI spec
- Easy to learn, hard to forget

✅ **Skill-Based Organization**
- Skills in `.claude/skills/` map to departments
- Each skill file is self-contained
- Easy to update one department without breaking others

✅ **Template-Driven**
- New campaigns copy `_template/`
- Standard folder structure = easier to manage
- Easy to extract learnings from completed campaigns

---

## 📞 Support & Questions

If anything is unclear during integration:

1. Check `PRD.md` for detailed specs
2. Check `CLAUDE.md` for command syntax
3. Check skill files for department-specific behavior
4. Check `docs/` folder for architecture diagrams

---

## Version History

| Version | Changes | Date |
|---------|---------|------|
| 1.0 | Initial integration guide | [Today] |

