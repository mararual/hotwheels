# Solution Testing -- Hot Wheels Collector App

## Discovery Context

| Field | Value |
|-------|-------|
| Feature ID | hotwheels-collector-app |
| Phase | 3 -- Solution Testing |
| Date | 2026-04-14 |
| Evidence Standard | Market signals + competitor analysis (no prototype testing conducted) |
| Confidence | LOW-MEDIUM -- no real users tested; based on competitor failure analysis and domain reasoning |

> **Evidence Transparency**: No prototypes were built or tested with users. Solution hypotheses are informed by competitor product analysis (what failed and why), community feature requests, and technical feasibility assessment. All hypotheses require prototype testing with 5+ real collectors before proceeding to build.

---

## Solution Concepts

### Concept 1: "Quick Add" Collection Cataloger

**Addresses**: O1 (Quick cataloging), O7 (Duplicate prevention)

**Core experience**: Collector opens app, searches or scans a car, taps to add. Under 10 seconds per car for known models. Visual confirmation prevents duplicates.

#### Hypothesis H1.1: Search-First Cataloging
```
We believe providing a comprehensive, fast search (by name, series, year, toy number)
for Hot Wheels collectors will achieve >80% of cars findable in <3 searches.
We will know this is TRUE when 80%+ of test users successfully add 5 cars in <2 minutes.
We will know this is FALSE when users abandon search or resort to manual entry >30% of the time.
```

**Status**: UNTESTED
**Feasibility note**: Requires a comprehensive database. The Hot Wheels Wiki (hotwheels.fandom.com) documents 20,000+ castings. hobbyDB has a large database. Building/licensing a database is the critical path item.

#### Hypothesis H1.2: Barcode Scanning for New Purchases
```
We believe UPC barcode scanning for newly purchased (still packaged) cars
will achieve instant identification for 90%+ of retail purchases.
We will know this is TRUE when scanned UPCs resolve to correct car >90% of the time.
We will know this is FALSE when UPCs map to series-level only (not specific car) or fail to resolve.
```

**Status**: UNTESTED
**Feasibility concern**: Hot Wheels UPC barcodes often encode the series/assortment, not the individual car within the assortment. This may limit barcode scanning to narrowing results rather than exact identification. Requires technical spike.

#### Hypothesis H1.3: Duplicate Detection
```
We believe showing "Already in your collection" warnings during add flow
will reduce duplicate purchases by 50%+ for active collectors.
We will know this is TRUE when users report fewer duplicate purchases after 30 days.
We will know this is FALSE when users ignore warnings or duplicates are intentional (army building).
```

**Status**: UNTESTED
**Design note**: Must account for intentional duplicates ("army builders" who collect multiples of the same car).

---

### Concept 2: "What Is This?" Identification Engine

**Addresses**: O2 (Variant/rarity identification)

**Core experience**: Collector finds a car at retail or in a lot purchase. Opens app, sees comparison images and rarity indicators. Knows within seconds if it's special.

#### Hypothesis H2.1: Rarity Badges in Database
```
We believe displaying clear rarity indicators (Mainline/Treasure Hunt/Super TH/RLC/Convention)
on every car listing will reduce identification questions by 70%+.
We will know this is TRUE when users can correctly identify rarity level for 5 test cars in <30 seconds each.
We will know this is FALSE when users still cannot distinguish variants despite indicators.
```

**Status**: UNTESTED
**Feasibility**: HIGH -- this is a data annotation task, not a technical challenge. Rarity information is well-documented in the community.

#### Hypothesis H2.2: Visual Comparison Tool
```
We believe side-by-side images showing key differences between regular and rare variants
will enable new collectors to self-identify rare finds without expert help.
We will know this is TRUE when 80%+ of novice testers correctly identify a Super TH from a set of 3 similar cars.
We will know this is FALSE when users still cannot distinguish after viewing comparisons.
```

**Status**: UNTESTED
**Feasibility**: MEDIUM -- requires high-quality comparison images. Community may contribute these.

---

### Concept 3: "What's It Worth?" Valuation Dashboard

**Addresses**: O3 (Valuation data)

**Core experience**: Every car in collection shows estimated market value based on recent sold data. Collection total value updates automatically. Trends visible over time.

#### Hypothesis H3.1: Aggregated Market Value
```
We believe showing recent sold prices (30-day average from eBay/Mercari)
for each car in collection will be the #1 retention driver.
We will know this is TRUE when users who see valuations have 2x+ return rate vs. those who don't.
We will know this is FALSE when users question accuracy or find values unreliable.
```

**Status**: UNTESTED
**Feasibility concern**: eBay API provides sold listings data. Matching sold listings to specific car variants (not just castings) is non-trivial. Condition-based pricing adds complexity.

#### Hypothesis H3.2: Collection Value Dashboard
```
We believe a total collection value display will create an "aha moment"
that drives word-of-mouth sharing among collectors.
We will know this is TRUE when 30%+ of users share their collection value on social media within 7 days.
We will know this is FALSE when users dismiss the value as inaccurate or uninteresting.
```

**Status**: UNTESTED

---

## Competitive Analysis (Proxy for Solution Testing)

### Why Competitors Fail (App Store Review Analysis)

| Competitor | Primary Failure | Our Learning |
|-----------|----------------|--------------|
| hobbyDB | Incomplete database, slow search, poor UX | Database completeness is table stakes; search speed matters |
| Hot Wheels ID (discontinued) | Required special NFC cars, limited to ID line | Don't gate features behind hardware; support ALL cars |
| Collectible Manager apps | Generic (not Hot Wheels specific) | Domain-specific knowledge is a differentiator |
| Spreadsheets | Manual, no images, no valuation, no sharing | Visual, fast, and connected beats flexible-but-empty |

### What Users Praise in Existing Solutions

| Feature | Source | Implication |
|---------|--------|-------------|
| "When hobbyDB has the car, it's great" | App reviews | Database accuracy when present is valued |
| "I love seeing my collection value on hobbyDB" | Forum posts | Valuation is a strong engagement driver |
| "The Hot Wheels wiki is my bible" | Reddit | Community-curated data is trusted |
| "I use a spreadsheet because I can customize it" | Forums | Flexibility matters; don't over-constrain |

---

## Risk Assessment by Solution Concept

### Value Risk
| Concept | Risk Level | Rationale |
|---------|-----------|-----------|
| Quick Add Cataloger | LOW | Clear demand signal from every competitor's failure |
| Identification Engine | LOW | Constant community questions prove unmet need |
| Valuation Dashboard | MEDIUM | Valued but accuracy concerns could undermine trust |

### Usability Risk
| Concept | Risk Level | Rationale |
|---------|-----------|-----------|
| Quick Add Cataloger | MEDIUM | Data entry UX is the make-or-break moment |
| Identification Engine | LOW | Visual comparison is intuitive |
| Valuation Dashboard | LOW | Dashboard display is well-understood pattern |

### Feasibility Risk
| Concept | Risk Level | Rationale |
|---------|-----------|-----------|
| Quick Add Cataloger | MEDIUM | Database sourcing/building is significant effort |
| Identification Engine | MEDIUM | High-quality variant images needed at scale |
| Valuation Dashboard | HIGH | Price matching sold listings to specific variants is hard |

### Viability Risk
| Concept | Risk Level | Rationale |
|---------|-----------|-----------|
| Quick Add Cataloger | LOW | Core feature, drives adoption |
| Identification Engine | LOW | Differentiator, drives word-of-mouth |
| Valuation Dashboard | MEDIUM | Data costs (API fees) could impact unit economics |

---

## Recommended MVP Scope

Based on opportunity scores and risk assessment:

### Must Have (MVP)
1. **Comprehensive searchable database** (O1) -- search by name, series, year, toy number
2. **Quick add to collection** (O1) -- tap to add, visual confirmation
3. **Rarity indicators** (O2) -- clear badges on every car entry
4. **Duplicate detection** (O7) -- "already owned" warnings
5. **Basic collection view** -- browse, filter, sort owned cars

### Should Have (V1.1)
6. **Valuation estimates** (O3) -- aggregated sold prices
7. **Collection value total** (O3) -- dashboard with total value
8. **Visual comparison for variants** (O2) -- side-by-side images
9. **Want list** (O7) -- track desired cars

### Could Have (V1.2+)
10. **Barcode scanning** (O1) -- for packaged cars
11. **Trade matching** (O4) -- want/have matching
12. **Shareable collection profile** (O6) -- public URL
13. **New release calendar** (O5) -- upcoming releases

---

## Gate G3 Evaluation

| Criteria | Target | Status | Notes |
|----------|--------|--------|-------|
| Users tested | 5+ | FAIL (0) | No prototype testing conducted |
| Task completion | >80% | UNTESTED | No prototype exists |
| Value perception | >70% would use | UNTESTED | Market signals suggest high interest |
| Key assumptions validated | >80% | FAIL | 0 of 8 hypotheses tested |

### G3 Decision: CONDITIONAL PROCEED (with caveats)

**Rationale**: Competitor failure analysis provides strong directional guidance on what NOT to do and what matters most. The MVP scope is conservative and addresses the highest-scored opportunities. However, no actual prototype testing has occurred.

**Required before build**:
1. Build clickable prototype of "Quick Add" flow (search > identify > add)
2. Test with 5+ collectors across segments (casual, serious, vintage)
3. Measure task completion rate for "add 5 cars to collection"
4. Validate that database coverage is sufficient (test against 50 random cars from a collection)
5. Technical spike on database sourcing (Hot Wheels Wiki scraping feasibility, hobbyDB API, community contribution model)
6. Technical spike on barcode-to-car mapping accuracy
