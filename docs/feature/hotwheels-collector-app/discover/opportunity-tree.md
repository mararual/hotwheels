# Opportunity Solution Tree -- Hot Wheels Collector App

## Discovery Context

| Field | Value |
|-------|-------|
| Feature ID | hotwheels-collector-app |
| Phase | 2 -- Opportunity Mapping |
| Date | 2026-04-14 |
| Evidence Standard | Market signals (no live interviews) |
| Confidence | MEDIUM -- scoring based on community signal strength, not direct measurement |

> **Evidence Transparency**: Importance and Satisfaction scores are estimated from observable market signals (competitor reviews, forum complaint frequency, workaround adoption rates). These should be validated with direct interviews using the Opportunity Algorithm questionnaire before finalizing prioritization.

---

## Desired Outcome

**Minimize the time and effort for Hot Wheels collectors to maintain an accurate, valuable, and shareable record of their collection.**

---

## Opportunity Solution Tree

```
Desired Outcome: Accurate, valuable, shareable collection management
|
+-- O1: Quick, accurate cataloging of cars (Score: 15) ***
|     +-- S1a: Barcode scanning (UPC to database lookup)
|     +-- S1b: Image recognition (photo to identify car)
|     +-- S1c: Search-and-add from comprehensive database
|     +-- S1d: Bulk import from spreadsheet/CSV
|
+-- O2: Reliable identification of car variants and rarity (Score: 14) ***
|     +-- S2a: Visual comparison tool (side-by-side with known variants)
|     +-- S2b: Rarity indicators on every listing (mainline/TH/$TH/RLC)
|     +-- S2c: Community-verified identification (crowd-sourced)
|     +-- S2d: AI-assisted identification from photo
|
+-- O3: Current and accurate valuation data (Score: 13) ***
|     +-- S3a: Aggregated recent sold prices (eBay, Mercari, etc.)
|     +-- S3b: Price trend charts over time
|     +-- S3c: Collection total value dashboard
|     +-- S3d: Price alerts for owned cars
|
+-- O4: Efficient trade/sell matching (Score: 10)
|     +-- S4a: Want list + have list matching algorithm
|     +-- S4b: Nearby collector discovery (location-based)
|     +-- S4c: In-app messaging for trades
|     +-- S4d: Trade fairness calculator (value comparison)
|
+-- O5: Staying current on new releases (Score: 9)
|     +-- S5a: New release calendar with case mix details
|     +-- S5b: Push notifications for tracked series/castings
|     +-- S5c: Store availability reports (community-sourced)
|     +-- S5d: Want list alerts when new releases match interests
|
+-- O6: Digital showcase and community (Score: 7)
|     +-- S6a: Shareable collection profile (public URL)
|     +-- S6b: Collection statistics and achievements
|     +-- S6c: Community feed of notable collections
|     +-- S6d: Series completion tracking with visual progress
|
+-- O7: Duplicate prevention at point of purchase (Score: 12)
      +-- S7a: Quick search "do I own this?" at store
      +-- S7b: Wishlist/shopping list for store visits
      +-- S7c: Visual browse of owned cars by series
```

---

## Opportunity Scoring Detail

### Scoring Method
Score = Importance + Max(0, Importance - Satisfaction)

Importance and Satisfaction rated 1-10 based on market signal analysis.

| # | Opportunity | Importance | Satisfaction | Score | Rationale |
|---|------------|------------|--------------|-------|-----------|
| O1 | Quick cataloging | 9 | 3 | 15 | Most requested feature; all existing solutions score poorly on ease of entry |
| O2 | Variant/rarity ID | 8 | 2 | 14 | High demand in forums; no automated solution exists; expert knowledge required |
| O3 | Valuation data | 8 | 3 | 13 | eBay lookup is manual and time-consuming; no integrated solution |
| O7 | Duplicate prevention | 7 | 2 | 12 | Frequently cited pain; no in-store solution exists |
| O4 | Trade/sell matching | 7 | 4 | 10 | Facebook groups partially serve this; gap in matching automation |
| O5 | New release tracking | 6 | 3 | 9 | YouTube/Instagram partially serve; scattered but functional |
| O6 | Digital showcase | 5 | 3 | 7 | Nice-to-have; Instagram serves partially; lower urgency |

---

## Top 3 Opportunities (Prioritized)

### 1. O1: Quick, Accurate Cataloging (Score: 15)

**Why this matters**: The #1 barrier to collection management is the effort of data entry. Collectors with 500-5000+ cars will not manually enter each one. The solution that cracks fast, accurate cataloging wins the market.

**Key insight**: hobbyDB and Mattel's app both fail here -- incomplete databases, slow search, no scanning. This is the core "table stakes" opportunity.

**Solution directions to test**:
- S1b (image recognition) -- highest potential but highest technical risk
- S1c (comprehensive searchable database) -- most reliable, lower wow-factor
- S1a (barcode scanning) -- good for new purchases, not for existing collections (packages often discarded)

### 2. O2: Variant/Rarity Identification (Score: 14)

**Why this matters**: Hot Wheels collecting complexity comes from variations. A mainline car worth $1 can look nearly identical to a Super Treasure Hunt worth $50-200. Collectors need help telling them apart, especially newer collectors.

**Key insight**: This knowledge currently lives in expert collectors' heads and scattered YouTube videos. Codifying it is a major differentiator.

**Solution directions to test**:
- S2b (rarity indicators in database) -- most feasible, immediate value
- S2a (visual comparison tool) -- high value for the identification moment
- S2c (community verification) -- builds network effect, scales knowledge

### 3. O3: Current Valuation Data (Score: 13)

**Why this matters**: Collectors want to know what their collection is worth, both for insurance purposes and for trade/sell decisions. Currently requires manual eBay research per car.

**Key insight**: Aggregating sold prices programmatically is feasible (eBay API, Mercari data) and creates a powerful retention loop -- collectors return to check values.

**Solution directions to test**:
- S3a (aggregated sold prices) -- most straightforward, highest immediate value
- S3c (collection value dashboard) -- compelling "aha moment" for onboarding
- S3b (price trends) -- adds depth for serious collectors

---

## Job Map Coverage

| Job Step | Covered By | Coverage |
|----------|-----------|----------|
| Define (what car do I have/want) | O2 | Yes |
| Locate (find the car/information) | O5, O2 | Yes |
| Prepare (ready to catalog/trade) | O1 | Yes |
| Confirm (verify identity/value) | O2, O3 | Yes |
| Execute (add to collection/trade) | O1, O4 | Yes |
| Monitor (track collection state) | O3, O7 | Yes |
| Modify (update/correct entries) | O1 | Yes |
| Conclude (share/display result) | O6 | Yes |

**Job step coverage**: 8/8 = 100%

---

## Gate G2 Evaluation

| Criteria | Target | Status | Notes |
|----------|--------|--------|-------|
| Opportunities identified | 5+ | PASS (7) | Seven distinct opportunities mapped |
| Top scores | >8 | PASS | O1=15, O2=14, O3=13 |
| Job step coverage | 80%+ | PASS (100%) | All 8 universal steps covered |
| Team alignment | Confirmed | N/A | Solo discovery -- requires team review |

### G2 Decision: CONDITIONAL PROCEED

**Rationale**: Three clear, high-scoring opportunities identified with diverse solution directions. Scores are well above threshold. However, scoring is based on market signals rather than direct measurement.

**Required follow-up**:
- Validate importance/satisfaction scores with 5+ collector interviews
- Confirm that O1 (cataloging speed) is indeed the top priority across collector segments
- Assess feasibility of image recognition (S1b) with engineering spike
- Confirm team alignment on top 3 priorities
