# Lean Canvas -- Hot Wheels Collector App

## Discovery Context

| Field | Value |
|-------|-------|
| Feature ID | hotwheels-collector-app |
| Phase | 4 -- Market Viability |
| Date | 2026-04-14 |
| Evidence Standard | Market signals + domain analysis |
| Confidence | MEDIUM -- based on market data, competitor analysis, and community signals |

> **Evidence Transparency**: This Lean Canvas is built from market research, competitor analysis, and community observation -- not from validated customer interviews or prototype testing. All sections should be stress-tested with real evidence before committing resources. Confidence levels are marked per section.

---

## Lean Canvas

### 1. PROBLEM (Confidence: HIGH)

Top 3 problems validated by market signals:

1. **Collection tracking is manual and fragmented** -- Collectors with 500-5000+ cars use spreadsheets, memory, or incomplete apps. They buy duplicates, lose track of what they own, and spend hours on manual data entry.

2. **Car identification and rarity assessment is difficult** -- 20,000+ castings with subtle variations. Distinguishing a $1 mainline from a $200 Super Treasure Hunt requires expert knowledge that's scattered across YouTube and forums.

3. **Valuation data is scattered and manual to obtain** -- Checking eBay sold listings per car is time-consuming. No aggregated, current pricing exists in a collector-friendly format.

**Existing alternatives**: Spreadsheets, hobbyDB (incomplete/slow), eBay (manual), Facebook groups (ephemeral), memory, Hot Wheels Wiki (reference only, no tracking).

---

### 2. CUSTOMER SEGMENTS (Confidence: HIGH)

Segmented by Job-to-Be-Done, not demographics:

| Segment | JTBD | Size Estimate | Priority |
|---------|------|---------------|----------|
| **Active Catalogers** | "I need to know exactly what I have across 500+ cars" | ~2M globally | PRIMARY |
| **Retail Hunters** | "I need to identify and value cars I find at stores" | ~5M globally | PRIMARY |
| **Traders/Sellers** | "I need to efficiently trade/sell my extras" | ~1M globally | SECONDARY |
| **Casual Collectors** | "I want to track my small collection and see what's cool" | ~8M globally | TERTIARY |

**Early adopters**: Active Catalogers with 500+ cars who currently use spreadsheets. They feel the pain most acutely and will evangelize a solution that works.

---

### 3. UNIQUE VALUE PROPOSITION (Confidence: MEDIUM)

**"Know every car you own, what it's worth, and what makes it special -- in seconds."**

Key differentiators vs. existing alternatives:
- **Comprehensive**: Covers ALL Hot Wheels (not just a subset like Hot Wheels ID)
- **Fast**: Search and add in <10 seconds (vs. minutes with spreadsheets)
- **Smart**: Rarity indicators and variant identification built-in
- **Current**: Live valuation from aggregated market data

---

### 4. SOLUTION (Confidence: MEDIUM)

Top features mapped to top problems:

| Problem | Solution Feature |
|---------|-----------------|
| P1: Manual tracking | Fast search-and-add from comprehensive database with duplicate detection |
| P2: Identification difficulty | Rarity badges, variant comparison images, community verification |
| P3: Scattered valuation | Aggregated sold prices, collection value dashboard, price trends |

---

### 5. CHANNELS (Confidence: MEDIUM)

| Channel | Type | Rationale |
|---------|------|-----------|
| Reddit r/HotWheels (350k+) | Community | High-concentration, engaged collectors |
| Hot Wheels YouTube (T-Hunted, RaceGrooves, etc.) | Influencer | Trusted voices, review-driven discovery |
| Hot Wheels Facebook Groups | Community | Active trading/discussion communities |
| Instagram #hotwheelscollector | Social | Visual discovery, shareable collections |
| App Store / Google Play SEO | Organic | "Hot Wheels collection tracker" searches |
| Collector conventions/meets | In-person | High-intent, word-of-mouth multiplier |
| Mattel Creations community | Platform | Direct access to serious collectors |

**Primary channel hypothesis**: Reddit + YouTube influencer reviews will drive initial adoption. Collection sharing features will drive organic viral growth.

---

### 6. REVENUE STREAMS (Confidence: LOW)

| Model | Description | Estimate |
|-------|------------|----------|
| **Freemium** | Free: track up to 100 cars. Premium: unlimited + valuation + advanced features | $4.99/mo or $39.99/yr |
| **One-time purchase** | Unlock all features permanently | $9.99-$14.99 |
| **Data/API licensing** | Aggregated market data for dealers/insurers | TBD |

**Recommended model**: Freemium with generous free tier (100 cars) to drive adoption, premium for serious collectors (500+ cars). This aligns with collector behavior -- casual collectors stay free, serious collectors (who get most value) pay.

**Willingness-to-pay signals**:
- hobbyDB charges $5/mo premium and has paying users despite poor reviews
- Collectors routinely spend $50-200+/mo on cars -- $5/mo tool cost is <3% of hobby spend
- No validated WTP data from direct interviews (required before finalizing)

---

### 7. COST STRUCTURE (Confidence: MEDIUM)

| Cost Category | Estimate (Monthly) | Notes |
|--------------|-------------------|-------|
| Hosting/infrastructure | $200-500 | Next.js on Vercel, database, image storage |
| Database building/maintenance | $500-2000 | Initial build is largest cost; ongoing maintenance |
| eBay/marketplace API costs | $100-500 | For valuation data aggregation |
| Image storage/CDN | $100-300 | Car images at scale |
| Development (if team) | Variable | Primary cost center |
| App store fees | 15-30% of revenue | Apple/Google take |

**Key cost driver**: Database building and maintenance. The comprehensiveness and accuracy of the car database is the #1 differentiator and the #1 cost.

---

### 8. KEY METRICS (Confidence: MEDIUM)

| Metric | Target | Rationale |
|--------|--------|-----------|
| Cars added per user (first session) | 10+ | Activation -- proves value immediately |
| Weekly active users | 30%+ of registered | Engagement -- collectors check regularly |
| Collection size growth rate | 5+ cars/week per active user | Core behavior signal |
| Free-to-premium conversion | 5-8% | Industry benchmark for hobby/niche apps |
| 30-day retention | 40%+ | Hobby apps with utility retain well |
| NPS | 50+ | Word-of-mouth driven growth requires high NPS |

**North Star Metric**: Weekly cars cataloged across all users (combines adoption + engagement + value delivery).

---

### 9. UNFAIR ADVANTAGE (Confidence: LOW-MEDIUM)

| Advantage | Defensibility | Timeline |
|-----------|--------------|----------|
| **Comprehensive, accurate database** | HIGH -- months of curation, hard to replicate quickly | 3-6 months to build |
| **Community-contributed data** | MEDIUM -- network effect grows over time | 6-12 months to reach critical mass |
| **Collector behavioral data** | MEDIUM -- insights into what's collected/valued | 6+ months of user data |
| **Aggregated pricing data** | MEDIUM -- historical data compounds over time | 3+ months |

**Honest assessment**: No strong unfair advantage exists at launch. The database is the primary moat and takes time to build. Community data and pricing history compound over time into stronger advantages. First-mover advantage in the "good Hot Wheels app" space is real but not permanent.

---

## 4 Big Risks Assessment

### Value Risk: Will collectors want this?
| Signal | Assessment |
|--------|-----------|
| Community requests for collection app | Strong positive signal |
| Competitor apps exist with paying users despite poor quality | Validates willingness to use |
| hobbyDB premium subscribers | Validates willingness to pay (weakly) |
| **Overall** | **GREEN** -- high confidence problem is real and valued |

### Usability Risk: Can collectors use this?
| Signal | Assessment |
|--------|-----------|
| Competitor UX complaints are specific and actionable | We know what to avoid |
| Core flow (search > add) is well-understood pattern | Low novelty risk |
| Data entry speed is critical differentiator | Needs prototype validation |
| **Overall** | **YELLOW** -- directionally confident, prototype testing required |

### Feasibility Risk: Can we build this?
| Signal | Assessment |
|--------|-----------|
| Next.js is well-suited for this application | Technical stack is appropriate |
| Database sourcing is the critical challenge | Requires spike/POC |
| Barcode/image recognition adds complexity | Can be deferred to post-MVP |
| Valuation data aggregation is non-trivial | API availability confirmed, matching is hard |
| **Overall** | **YELLOW** -- core app is feasible, database sourcing needs validation |

### Viability Risk: Does the business model work?
| Signal | Assessment |
|--------|-----------|
| Market size (16M+ collectors) | Large enough for niche app |
| Comparable hobby apps monetize at $5-10/mo | Pricing model has precedent |
| hobbyDB proves WTP exists despite poor product | Upside if we execute better |
| Cost structure is manageable for indie/small team | Sustainable at modest scale |
| **Overall** | **YELLOW** -- plausible but unvalidated unit economics |

---

## Unit Economics Estimate (Unvalidated)

| Metric | Estimate | Confidence |
|--------|----------|------------|
| CAC (organic/community) | $2-5 | LOW |
| CAC (paid acquisition) | $10-20 | LOW |
| Monthly ARPU (blended) | $0.30-0.50 | LOW |
| Premium ARPU | $4.99/mo | MEDIUM |
| Free-to-paid conversion | 5-8% | LOW |
| Monthly churn (premium) | 3-5% | LOW |
| LTV (premium user) | $80-160 | LOW |
| LTV/CAC ratio | 8-30x (organic), 4-16x (paid) | LOW |

> These are rough estimates. LTV > 3x CAC appears achievable via organic channels but requires validation with real conversion and retention data.

---

## Gate G4 Evaluation

| Criteria | Target | Status | Notes |
|----------|--------|--------|-------|
| Lean Canvas complete | Yes | PASS | All 9 sections populated |
| Value risk | Green/Yellow | GREEN | Strong demand signals |
| Usability risk | Green/Yellow | YELLOW | Prototype testing needed |
| Feasibility risk | Green/Yellow | YELLOW | Database spike needed |
| Viability risk | Green/Yellow | YELLOW | Unit economics unvalidated |
| Channel validated | 1+ viable | PARTIAL | Channels identified, not tested |
| Unit economics | LTV > 3x CAC | PARTIAL | Estimated but not validated |
| Stakeholder signoff | Confirmed | N/A | Solo project |

### G4 Decision: CONDITIONAL PROCEED

**Rationale**: The market opportunity is real and large. Problems are clearly validated by market signals. Solution direction is informed by competitor failure analysis. Business model is plausible. However, significant gaps remain in direct validation.

---

## Go / No-Go Recommendation

### Recommendation: CONDITIONAL GO

**Go because**:
- Large, passionate collector market (16M+) with clear, unmet needs
- Existing competitors demonstrate demand but fail on execution
- Problems are real, frequent, and emotionally charged
- Technical stack (Next.js) is appropriate for web-first approach
- Cost structure is manageable for indie/small team
- Multiple monetization paths available

**Conditional on**:
1. **5+ Mom Test interviews** with real collectors validating P1 (tracking) as top pain and revealing willingness to pay
2. **Database feasibility spike** confirming a comprehensive Hot Wheels database can be built/sourced within reasonable effort
3. **Clickable prototype test** with 5+ collectors showing >80% task completion on core flow (search > identify > add)
4. **UPC barcode mapping test** determining whether barcodes resolve to specific cars or only series

**Kill signals to watch for**:
- Collectors are satisfied with current spreadsheet solutions and resist switching
- Database cannot achieve >80% coverage of cars collectors actually own
- WTP is below $3/mo across all segments
- Mattel launches a competent official collection app

---

## Key Decisions Log

| Decision | Rationale | Evidence | Confidence |
|----------|-----------|----------|------------|
| Web-first (Next.js) not mobile-first | Faster to build and iterate; PWA provides mobile-like experience; can add native later | Technical assessment | MEDIUM |
| Freemium not paid-only | Maximize adoption in a market used to free apps; convert serious collectors | Competitor pricing analysis | MEDIUM |
| Database-first not scanning-first | Database is required for all features; scanning only helps packaged cars | Community behavior analysis | HIGH |
| Focus on cataloging before trading | Cataloging is higher-scored opportunity and prerequisite for trading | Opportunity scoring O1=15 vs O4=10 | HIGH |
| Rarity indicators in MVP | Low feasibility risk, high differentiation, addresses #2 pain | Competitor gap analysis | HIGH |
| Defer image recognition to post-MVP | High technical risk, not required for core value | Risk assessment | HIGH |

---

## Validated vs. Invalidated Assumptions

### Validated (by market signals -- requires interview confirmation)
| Assumption | Evidence |
|-----------|----------|
| Collectors want a digital tracking tool | Forum requests, competitor adoption despite poor quality |
| Current solutions are inadequate | App store reviews, community complaints |
| Collection size creates tracking pain | Forum posts about losing track of 500+ car collections |
| Valuation data is desired | Community engagement with pricing discussions |
| Rarity identification is a real need | Constant community questions about TH/$TH identification |

### Unvalidated (requires testing)
| Assumption | Test Method |
|-----------|------------|
| Collectors will switch from spreadsheets | Mom Test interviews + prototype testing |
| $4.99/mo is acceptable price point | Pricing experiments / interview commitment signals |
| Comprehensive database can be built | Technical spike |
| 10-second add time is achievable | Prototype testing |
| Community will contribute data | Community engagement test |

### Invalidated (or at high risk)
| Assumption | Evidence Against |
|-----------|-----------------|
| Barcode scanning solves cataloging | UPCs likely map to series, not individual cars |
| Mobile app is required for launch | Web app with PWA may be sufficient initially |
| All collectors want social features | Forum signals suggest utility > social for core segment |
