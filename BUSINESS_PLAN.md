# WATCHSTONE — Business Plan
## Human-Attested Property Guardianship

---

## 1. Executive Summary

WATCHSTONE is a two-tier property guardianship platform serving remote and absent property owners through vetted, bonded, insured local humans. The subscription tier ($149–$299/mo) provides recurring physical inspections with attestation-grade reporting. The advocacy tier ($1,500–$5,000/project) provides independent owner's representation during renovations, including bid review and milestone inspection before payment release.

**The anti-AI moat is structural:** the product *is* a physically present, legally accountable human. No algorithm can stand in a basement, sign an attestation, or be sued for negligence.

**Financial highlights:**
- Seed required: $750K (18-month runway)
- Break-even: Month 22–26
- Year 3: $6.4M revenue, $1.4M EBITDA (22%)
- Blended gross margin trajectory: 45% → 60%

---

## 2. Value Proposition

### For Remote Property Owners (Watch Tier)
> "A named, bonded local human who walks your property, signs their name under what they saw, and answers to you — not to an algorithm."

- **Peace of mind:** Regular physical inspections catch problems before they become disasters
- **Attestation-grade reports:** Human-signed, timestamped, hash-locked evidence — defensible in insurance claims and disputes
- **Emergency response:** Storm damage, burst pipes, security issues — a human on-site within hours
- **Insurance-ready documentation:** Exportable report archive that insurers value

### For Homeowners Undergoing Renovation (Advocacy Tier)
> "An independent advocate who reads the bids, inspects the work, and gives you the evidence to decide — before you release payment."

- **Bid normalization:** 3+ bids compared side-by-side, scope gaps exposed
- **Milestone gatekeeping:** Evidence pack at each payment gate — you decide, we document
- **Lien-waiver verification:** We confirm filed waivers before final payment
- **Conflict-free:** We work exclusively for the owner, never the contractor

### The Cross-Sell Flywheel
Subscription clients mention renovations → advocacy engagement → project completes → convert back to premium subscription ("keep watching your new asset"). One relationship, three revenue layers.

---

## 3. Market Analysis

### TAM / SAM / SOM

| Layer | Size | Basis |
|-------|------|-------|
| **TAM** | ~$16–20B/yr | 7.5M second homes + 2M STRs + long-distance landlords + $450–560B renovation spend |
| **SAM** | ~$3.5–6B/yr | Sun Belt + high-migration metros with route density |
| **SOM (3yr)** | $30–60M ARR | 5–8 metros, 12K–20K subscribers, 400–800 projects |

### Target Personas

| Persona | Profile | Need | Pricing |
|---------|---------|------|---------|
| **Long-Distance Landlord** | 35–55, owns 1–5 out-of-state rentals | 12-month monitoring, emergency response | $99–199/mo/unit |
| **STR Nomad Host** | 30–50, 1–3 STRs 500+ miles away | Damage discovery, cleaner supervision | $199–299/mo |
| **Seasonal Snowbird** | 62–78, two homes (north + FL/AZ) | Freeze damage, squatters, off-season watch | Seasonal plans |
| **Anxious Renovator** | 40–60, $100K–500K project | Contractor opacity, fraud fear | $1,500–5,000/project |

### Competitive Landscape

| Competitor | Weakness | Our Wedge |
|------------|----------|-----------|
| Local home-watch operators | Solo, no brand, no insurance, cash-and-check | Bonded, insured, reputation-chained network |
| Home inspectors | One-shot, pre-purchase only | Continuous relationship across ownership |
| Ring/ADT/cameras | Sensors ≠ eyes; alerts ≠ judgment | Physical presence + human judgment |
| Angi/HomeAdvisor | Paid by contractors = conflicted | We work exclusively for the owner |
| Property managers | Won't serve small portfolios | Owner-advocacy, not tenant management |

### Beachhead Market
**Tampa–Sarasota, FL corridor** (primary) + **Scottsdale/Phoenix, AZ** (metro #2).

Highest overlap of all four personas: densest snowbird corridor, top-10 STR market, explosive out-of-state landlord growth, active insurance crisis making verified reports saleable today.

---

## 4. Technology & Architecture

### Platform Overview
Mobile-first, two-persona system (client web app + verifier mobile app) with shared core services.

**Key components:**
1. **Dispatch & Routing Engine** — PostGIS geo-matching with no-repeat-pairing rules (prevents verifier/contractor collusion)
2. **Evidence Pipeline** — Device attestation (Play Integrity/DeviceCheck), GPS+timestamp binding, C2PA cryptographic signing at capture, server-side hash chaining
3. **Advocacy State Machine** — Explicit workflow: bids → milestones → sign-off → client releases payment
4. **Verifier Credentialing** — Gov ID + biometric liveness + background check + license verification, tiered (Watch/Advocacy)
5. **Reputation Ledger** — Accuracy scores from dispute outcomes + 5–10% random QA re-inspections

### Trust & Safety
- **Conflict-of-interest firewall:** Verifiers disclose prior contractor relationships; system blocks flagged pairings
- **QA spot-checks:** Independent second inspection on sample; divergence triggers review
- **Legal architecture:** "Observe, document, attest — not warrant" scope; E&O insurance required; false attestation = clawback + delisting
- **No funds handling:** We are the evidence and signature layer only; clients always control payment release

### Tech Stack
- **Mobile:** React Native (one codebase, both personas)
- **Backend:** TypeScript (Node/NestJS), PostgreSQL + PostGIS, S3-compatible storage, Redis
- **Media integrity:** C2PA open-source SDK
- **Identity:** Persona or Stripe Identity; Checkr for background checks
- **Payments:** Stripe Billing + Stripe Connect

### MVP Scope (90 days)
One metro, Watch tier only: 20 verifiers, 100 subscriptions, attested capture pipeline, manual-assist dispatch. Target: <5% churn, ≥4.5 satisfaction. Advocacy tier follows in v1.1.

---

## 5. Financial Plan

### Revenue Model

| Line | Pricing | Notes |
|------|---------|-------|
| Watch — Essential | $99/mo | Funnel entry; breakeven-ish |
| Watch — Standard | $199/mo | Core tier, 30% mix target |
| Watch — Premium | $299/mo | Weekly visits + storm response, 20% mix |
| Renovation Advocacy | $1,500–5,000/project | 0.5–1% of renovation value |
| Annual prepay | −10% | Churn defense + cash flow |
| **Blended ARPU** | **$175/mo** | 50/30/20 tier mix |

### Unit Economics

| Metric | Year 1 | Year 3 (mature) |
|--------|--------|-----------------|
| Visit cost (routed) | $55 | $30–35 |
| Gross margin/sub | ~48% | ~62–65% |
| Monthly gross profit/sub | $84 | $110–115 |
| Churn | 7%/mo | 4%/mo |
| LTV (GM basis) | ~$1,200 | ~$2,800 |
| CAC target | ≤$300 | ≤$300 |
| CAC:LTV | 1:2.5 | 1:7 |

**Advocacy tier:** ~50–55% margin per project. 1 project ≈ 12–15 months of subscription gross profit.

### 3-Year Projections

| | Year 1 | Year 2 | Year 3 |
|---|--------|--------|--------|
| Subscribers (exit) | 250 | 1,500 | 4,200 |
| Subscription revenue | $250K | $1.79M | $5.88M |
| Project revenue | $50K | $210K | $560K |
| **Total revenue** | **$300K** | **$2.0M** | **$6.4M** |
| Blended gross margin | 45% | 54% | 60% |
| EBITDA | −$345K | −$70K | **+$1.4M (22%)** |

### Capital & Break-Even
- **Seed:** $750K (team $380K, insurance $50K/yr, tech $120K, marketing $100K, onboarding $60K, contingency $40K)
- **Break-even:** ~940 subscribers + 4 projects/mo → Month 22–26
- **Expansion gate:** Do not open metro #N+1 until metro #N is >65% inspector utilization and <5% churn

---

## 6. Operations & Implementation

### Operating Model

**Watch Tier:** ZIP-clustered routes (8–15 properties/agent), 30–45 min visits, structured checklist with evidence-locked media, report within 2 hours, urgent findings → phone call within 60 min.

**Advocacy Tier:** Bid review → contract review (payment schedule rules) → milestone inspections → closeout (punch list + lien-waiver verification). Owner authorizes release; we never touch funds.

### Supply-Side Strategy
- **Profile:** Retired building inspectors, ex-GC superintendents, tradespeople, owner's reps
- **Recruiting:** InterNACHI/ASHI associations (best funnel — members want recurring income), trade retiree networks, insurance adjuster pools
- **Vetting:** Background check (property-access standard) + license verification + references. Advocacy adds: construction résumé + scenario interview
- **Compensation:** Watch = $35–55/visit + route bonus; Advocacy = 12–18% of project fee

### Quality Control
- Evidence lock (geotagged, hash-locked media per checklist item)
- 10% random re-inspection by senior agents
- Advocacy dual-review (second advocate peer-reviews every milestone report)
- Homeowner pulse survey after every visit → agent scorecard
- Escalation: 2 consecutive sub-4.2 scores → retraining; 3 → removal

### Key Partnerships
| Partner | Role |
|---------|------|
| InterNACHI/ASHI | Agent supply funnel |
| Insurance carriers | Co-sell: documented reports reduce claims |
| Property management platforms | Distribution (AppFolio, Yardi) |
| Cooperative GC network | Preferred-advocate listings |
| Real-estate attorneys | Lien-waiver referrals |

### 90-Day Pilot Plan
- **Days 1–15:** Legal foundation, E&O bound, recruit 6 agents
- **Days 16–30:** 30 founding subscriptions @ $149–199/mo
- **Days 31–60:** Route-density proof (≥6 visits/agent/day, ≤20 min inter-stop)
- **Days 61–75:** Advocacy pilot (3 projects)
- **Days 76–90:** Metrics gate → scale or re-cluster

### Team (Year 1, launch metro)
GM/Metro Lead (1), Head of Agent Ops (1), Senior Advocates (3–6), Watch Agents (6–10), Customer Success (1), Ops/Platform (1)

---

## 7. Innovation & Differentiation

### What's Genuinely Novel
1. **Lifecycle lock-in:** Nobody owns the continuous middle — occupancy, maintenance, renovation. One customer, one relationship, three revenue layers.
2. **Payment-gate advocacy:** The advocate inspects at milestones *before payment release* — inverting the renovation industry's power geometry.
3. **Attestation-grade reporting:** Human-signed, bonded, reputation-chained reports — defensible in the deepfake era when raw imagery is worthless.

### Defensibility / Moat
1. **Local human reputation networks** — which inspectors are trustworthy in which towns; contractor-behavior database
2. **Bonding/insurance/training infrastructure** — 18–24 months of cold work between us and app-cloned competitors
3. **Switching costs via relationship** — an owner whose advocate knows their roof, plumber, insurance history doesn't churn
4. **Trust asset reuse** — the same vetted pool serves future trust-verticals

### Why Now
1. Remote work permanently decoupled people from their properties
2. Renovation volume elevated with chronic contractor fraud stories
3. Deepfake inflection made "someone actually went and looked" a premium, newly scarce product

---

## 8. Risks & Mitigations

| Risk | Severity | Mitigation |
|------|----------|------------|
| Subscription churn ("nothing happened") | HIGH | Retention hooks: insurance-doc vault, annual health certificate, annual prepay discount |
| Payment-release liability | HIGH | "Advocate, not guarantor" legal framing; owner always releases funds; E&O per advocate |
| GC adversarial friction | MEDIUM | Evidence-only reporting; contractor-facing page; preferred-GC program |
| Route density economics | MEDIUM | Metro-by-metro launch gated on >65% utilization |
| Seasonality (snowbirds) | MEDIUM | Seasonal plans; prioritize 12-month personas (landlords, STR hosts) |
| Advocacy supply scarcity | MEDIUM | Separate Tier-2 recruiting track; cap projects per advocate |

---

*Prepared by the Kvasir Innovation Team. December 2026.*
