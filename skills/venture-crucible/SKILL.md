---
name: venture-crucible
description: >
  Evidence-based startup discovery and validation engine (Startup Discovery &
  Validation Framework v1.0). Discovers scalable, profitable, defensible
  businesses from first principles without starting from a predetermined
  solution: 18-phase funnel covering problem discovery, Five Whys, E0-E9
  evidence hierarchy, 4U/3D/3Up scoring, FBC Trap, moat & compounding
  advantage, unit economics & stress testing, distribution validation, customer
  interviews, red-team falsification, and the 25-point finalist deliverable.
  Use when discovering startup opportunities, validating a business idea,
  running market/problem research, stress-testing unit economics, or
  red-teaming a venture concept.
---

# Venture Crucible — Startup Discovery & Validation Framework v1.0

**Objective:** Discover scalable, profitable, defensible businesses through evidence-based research, without starting with a predetermined solution or retroactively justifying an idea.

**Core principle:** Discover problems → Establish evidence → Validate demand → Design solutions → Validate economics → Build.

> **Golden rule:** **Discover before designing. Verify before scoring. Sell before building. Measure before scaling.**

---

## Agent Operating Protocol

When this skill is invoked:

1. **Determine entry point:** If the user asks to discover opportunities from scratch, start at **Phase 0**. If they bring an existing problem or startup idea, **do not skip validation** — retroactively run it through Phases 0–6 (or the relevant gates) and flag any missing evidence as `Hypothesis` or `Unknown` (`E0`).
2. **Never propose solutions before Phase 7.** During Phases 1–6, strictly reject solution framing and enforce the Phase 1.3 problem statement format.
3. **Label every material claim** using the Phase 3.3 evidence taxonomy (`Verified`, `Reported`, `Calculated`, `Estimated`, `Hypothesis`, `Unknown`) and cite source URLs and dates wherever external evidence is gathered.
4. **Enforce hard gates ruthlessly.** A high numerical score never compensates for a failed mandatory gate (Phase 17.2) or an FBC Trap failure (Phase 11). If evidence is insufficient, leave the candidate **unscored**.
5. **Apply Anti-Bias Rules (Phase 16)** on every evaluation: record contradictory evidence alongside supporting evidence, never fabricate customer conversations or market numbers, and accept that every candidate may fail.
6. **Produce the 25-point Mandatory Research Deliverable** for any finalist before recommending build investment.

---

# Phase 0 — Define Investment Criteria

Establish these constraints before beginning research (adapt only if the user explicitly overrides them).

| Parameter | Minimum requirement |
|---|---|
| Industry | Unrestricted |
| Geography | Global |
| Business model | Unrestricted |
| Founder | Solo-founder feasible initially |
| Initial investment | Preferably under ₹50,000 |
| MVP development | Within 30–60 days |
| First revenue | Target within 90 days |
| Revenue potential | ₹1 crore+ annually |
| Scalability | Revenue can grow faster than operating costs |
| Defensibility | Increasing competitive advantage over time |
| Demand | Independently verifiable |
| Competition | Identifiable underserved opportunity |
| Technology | No mandatory dependence on AI |

These are proposed investment criteria, not universal business benchmarks.

---

# Phase 1 — Problem Discovery

**Objective:** Identify existing problems without proposing solutions.

## 1.1 Research sources

| Source | What to discover |
|---|---|
| Reddit and industry forums | Recurring frustrations |
| Upwork and Fiverr | Problems people pay to solve |
| LinkedIn and job portals | Expensive repetitive operations |
| G2, Capterra, Trustpilot | Dissatisfaction with existing solutions |
| Government tenders | Explicit purchasing requirements |
| Annual reports | Financial and operational inefficiencies |
| Industry associations | Systemic industry problems |
| GitHub issues | Unresolved technical limitations |
| Regulatory publications | Mandatory operational requirements |
| App marketplaces | Missing capabilities |
| Product communities | Workarounds and feature requests |
| Business directories | Potential customers and market fragmentation |
| Academic research | Persistent technical and operational problems |
| Spreadsheets and templates | Processes still performed manually |
| Failed startups | Demand, distribution and economic failures |

## 1.2 Problem discovery signals

Look for situations where people repeatedly:

- Employ dedicated staff for repetitive tasks.
- Maintain complicated spreadsheets.
- Transfer information between incompatible systems.
- Lose money through preventable errors.
- Pay consultants or intermediaries.
- Manually verify information.
- Spend hours collecting fragmented data.
- Miss revenue opportunities.
- Experience payment delays.
- Struggle with mandatory compliance.
- Depend on scarce specialist knowledge.
- Use multiple products to complete one task.

## 1.3 Problem statement format

Every discovered problem must follow this structure:

> **[Specific customer]** struggles to **[complete a specific task]** because of **[root cause]**, resulting in **[measurable consequence]**, occurring **[frequency]**, despite currently using **[existing alternative]**.

Do not introduce a proposed solution at this stage.

**Target output — 100 independently identified problems.**

---

# Phase 2 — First-Principles Analysis

**Objective:** Understand why the problem exists and whether it fundamentally needs solving.

| Factor | Evaluation question |
|---|---|
| Fundamental need | What outcome does the customer actually require? |
| Root cause | Why does the problem exist? |
| Current workflow | How is the task completed today? |
| Constraints | What prevents existing solutions from working? |
| Value destruction | Where is money, time or opportunity lost? |
| Economic beneficiary | Who benefits financially from solving it? |
| Decision-maker | Who controls purchasing? |
| Necessity | What happens if nothing changes? |
| Structural change | Can the underlying process be eliminated? |
| Persistence | Will this problem still exist in five years? |

### Apply the Five Whys

Repeatedly investigate the cause until reaching a fundamental operational, economic, technical or behavioural constraint.

Reject problems that are merely symptoms of another easily solvable issue.

**Target output — 50 structurally meaningful problems.**

---

# Phase 3 — Evidence & Demand Validation

**Objective:** Establish whether the problem exists outside our assumptions.

## 3.1 Evidence hierarchy

| Level | Evidence | Strength |
|---|---|---|
| E0 | Founder assumption or AI inference | None |
| E1 | Individual complaint | Very weak |
| E2 | Recurring independent complaints | Weak |
| E3 | Documented industry-wide problems | Moderate |
| E4 | Existing expenditure or allocated budgets | Strong |
| E5 | Real operational records and quantified losses | Very strong |
| E6 | Customer provides data for testing | Behavioural validation |
| E7 | Paid pilot or deposit | Commercial validation |
| E8 | Repeat payment and continued usage | Retention validation |
| E9 | Organic referrals and expansion | Strong market validation |

## 3.2 Minimum research requirements

Every shortlisted problem should have:

- Five independent instances of the problem.
- Evidence from at least three distinct source categories.
- At least one credible expenditure or purchasing signal.
- A clearly identifiable economic buyer.
- Evidence of recurring financial or operational consequences.
- Recent evidence that the problem persists.
- Documented existing alternatives.
- At least one credible piece of contradictory evidence.

Repeated articles quoting the same original source count as one source.

## 3.3 Evidence classification

Every material claim must be labelled:

| Classification | Meaning |
|---|---|
| Verified | Directly supported by credible evidence |
| Reported | Claimed by a customer, company or vendor |
| Calculated | Derived transparently from stated inputs |
| Estimated | Based on explicitly stated assumptions |
| Hypothesis | Requires additional research |
| Unknown | Insufficient evidence |

**Target output — 30 evidence-supported problems.**

---

# Phase 4 — 4U Problem Validation

**Is the problem worth solving?**

| Factor | Evaluation question | Maximum |
|---|---|---:|
| **Unworkable** | Does the existing approach cause significant losses, errors or inefficiencies? | 10 |
| **Unavoidable** | Can customers realistically avoid addressing the problem? | 10 |
| **Urgent** | Does delaying action create meaningful consequences? | 10 |
| **Underserved** | Are existing solutions inadequate, inaccessible or uneconomical? | 10 |
| | **Total** | **40** |

### Scoring anchors

| Score | Unworkable | Unavoidable | Urgent | Underserved |
|---|---|---|---|---|
| 1–2 | Minor inconvenience | Entirely optional | No deadline | Well served |
| 3–4 | Occasional inefficiency | Easily avoided | Can wait indefinitely | Many adequate alternatives |
| 5–6 | Measurable recurring cost | Operationally useful | Periodic priority | Partial gaps |
| 7–8 | Significant losses | Business-critical | Immediate consequences | Persistent unmet needs |
| 9–10 | Severe operational failure | Mandatory or existential | Continuous financial exposure | No adequate accessible solution |

**Passing threshold — 32/40, with no factor below 6.**

---

# Phase 5 — Market & Opportunity Validation

**Objective:** Determine whether solving the problem can support a meaningful business.

## 5.1 Market characteristics

| Factor | Evaluation question | Maximum |
|---|---|---:|
| Severity | How expensive is the problem? | 10 |
| Frequency | How frequently does it occur? | 10 |
| Market size | Are there enough paying customers? | 10 |
| Market growth | Is demand increasing? | 10 |
| Whitespace | How much demand remains inadequately served? | 10 |
| Willingness to pay | Is there demonstrated purchasing behaviour? | 10 |
| Accessibility | Can customers be reached economically? | 10 |
| Market fragmentation | Can smaller customers be aggregated efficiently? | 10 |
| Retention potential | Will customers require continued service? | 10 |
| Expansion potential | Can adjacent revenue opportunities emerge? | 10 |
| | **Total** | **100** |

**Passing threshold — 75/100.**

## 5.2 Bottom-up market sizing

Avoid relying exclusively on market research reports.

| Metric | Calculation |
|---|---|
| TAM | Total relevant customers × annual revenue per customer |
| SAM | Reachable eligible customers × annual revenue per customer |
| SOM | Realistically obtainable customers × annual revenue per customer |

### ₹1 crore annual revenue feasibility

| Monthly revenue per customer | Paying customers required |
|---:|---:|
| ₹99 | 8,418 |
| ₹499 | 1,671 |
| ₹999 | 835 |
| ₹2,499 | 334 |
| ₹4,999 | 167 |
| ₹9,999 | 84 |
| ₹24,999 | 34 |
| ₹49,999 | 17 |

Assess whether acquiring those customers is realistic through identifiable distribution channels.

---

# Phase 6 — Competitive Intelligence

**Objective:** Determine why customers would adopt a new solution.

## 6.1 Identify all forms of competition

| Competition | Examples |
|---|---|
| Direct | Companies solving the same problem |
| Indirect | Products partially solving the problem |
| Manual | Excel, email, WhatsApp and paperwork |
| Human | Employees, freelancers and consultants |
| Internal | Custom-built company software |
| Platform | Features available through larger ecosystems |
| Inaction | Customers accepting the existing loss |

## 6.2 Competitor research

Investigate:

- Pricing and revenue model.
- Customer segments.
- Product capabilities.
- Customer complaints.
- Adoption barriers.
- Switching costs.
- Distribution advantages.
- Customer traction.
- Missing capabilities.
- Reasons competitors have failed.
- Likelihood of incumbents addressing the gap.

Low competition alone is insufficient. It may indicate weak demand.

## 6.3 Whitespace test

A genuine opportunity requires all three conditions:

1. Demonstrated demand.
2. Inadequate existing supply.
3. An economically viable reason we can serve the gap.

**Target output — 15 qualified opportunities.**

---

# Phase 7 — Solution Discovery

Only now should solutions be designed.

Develop at least three fundamentally different approaches for each shortlisted problem.

| Approach | Description |
|---|---|
| Elimination | Remove the task entirely |
| Automation | Complete the task with minimal human involvement |
| Intelligence | Improve decisions through proprietary information |
| Aggregation | Consolidate fragmented information or suppliers |
| Infrastructure | Provide underlying capabilities others depend on |
| Marketplace | Connect fragmented supply and demand |
| Managed service | Deliver the completed business outcome |
| API | Embed functionality inside existing workflows |
| Standardisation | Create a common structure or protocol |
| Outcome-based service | Generate revenue through measurable results |

Select the approach that delivers the greatest customer value with the least adoption friction and strongest long-term economics.

---

# Phase 8 — 3D Solution Validation

**Is the solution worth building?**

| Factor | Evaluation question | Maximum |
|---|---|---:|
| **Discontinuous** | Does it deliver a substantial, measurable improvement over alternatives? | 10 |
| **Defensible** | What prevents competitors from reproducing its advantage? | 10 |
| **Disruptive** | Can it fundamentally change workflows, market access or economics? | 10 |
| | **Total** | **30** |

### Scoring anchors

| Score | Discontinuous | Defensible | Disruptive |
|---|---|---|---|
| 1–2 | Cosmetic improvement | Immediately replicable | No meaningful change |
| 3–4 | Incremental improvement | Easily copied | Minor workflow change |
| 5–6 | Material improvement | Some accumulated expertise | Significant process improvement |
| 7–8 | Demonstrated step change | Compounding proprietary advantage | Changes customer economics |
| 9–10 | Transformational outcome | Durable structural advantage | Enables fundamentally new market behaviour |

**Passing threshold — 23/30, with defensibility of at least 7.**

---

# Phase 9 — Moat & Compounding Advantage

**Objective:** Establish whether the business becomes harder to compete against as it grows.

| Moat | Validation question |
|---|---|
| Proprietary data | Does usage generate legally usable information competitors cannot easily obtain? |
| Data feedback loop | Does additional data measurably improve the product? |
| Network effects | Does each additional participant increase value for others? |
| Switching costs | Does continued usage create legitimate migration costs? |
| Workflow integration | Does the product become embedded in daily operations? |
| Economies of scale | Does average delivery cost decline with growth? |
| Distribution | Do we possess a repeatable customer acquisition advantage? |
| Trust | Does verified reputation improve adoption and retention? |
| Technical expertise | Is replication technically difficult? |
| Exclusive access | Are there agreements, relationships or resources competitors lack? |

### Mandatory moat questions

- What becomes more valuable after 100 customers?
- What becomes more valuable after 10,000 customers?
- What would prevent a well-funded competitor from copying us?
- Can a competitor reproduce the product in 30 days?
- What remains valuable if AI inference becomes nearly free?
- What remains valuable if an incumbent launches the same features?
- Do we have permission to retain and utilise accumulated data?

At least one credible compounding advantage must exist, supported by a practical mechanism for developing it.

A future intention to collect data does not qualify as an existing moat.

---

# Phase 10 — 3Up Business Expansion

**Can the business generate increasing value over time?**

| Factor | Evaluation question | Maximum |
|---|---|---:|
| **Update** | Can we continuously maintain relevance and improve customer outcomes? | 10 |
| **Upgrade** | Can we introduce higher-value capabilities as customer needs evolve? | 10 |
| **Upsell** | Can we increase revenue per existing customer? | 10 |
| | **Total** | **30** |

Evaluate potential expansion through:

- Increased usage.
- Additional departments.
- Premium intelligence.
- Adjacent workflows.
- Enterprise capabilities.
- API access.
- Additional geographical markets.
- Transaction-based revenue.
- Data products.
- Managed services.

**Passing threshold — 21/30.**

---

# Phase 11 — FBC Trap

**Is the competitive advantage sustainable?**

| Factor | Critical question |
|---|---|
| **Faster** | What happens when competitors match our speed? |
| **Better** | Is the improvement substantial enough to change purchasing behaviour? |
| **Cheaper** | What happens when competitors reduce prices or bundle the functionality for free? |

### Automatic rejection conditions

Reject opportunities where the sole differentiation is:

- Better UI.
- Lower subscription pricing.
- Faster processing.
- More templates.
- Generic AI integration.
- Additional easily replicated features.
- Geographic localisation without structural advantages.
- A thin wrapper around an existing API.

**Passing requirement — The business retains a meaningful advantage even if competitors match its speed, quality and pricing.**

---

# Phase 12 — Business Model & Unit Economics

**Objective:** Determine whether value creation can translate into sustainable profitability.

## 12.1 Customer economics

Calculate:

```text
Annual Customer Value = Costs Saved + Additional Gross Profit + Expected Losses Prevented
```

Avoid double-counting overlapping benefits.

```text
Customer ROI = ((Total Benefits - Total Costs) / Total Costs) × 100
```

## 12.2 Business economics

| Metric | Preferred target |
|---|---|
| Customer benefit-to-cost ratio | ≥3× |
| Software gross margin | ≥70% |
| Managed service gross margin | ≥40% |
| LTV/CAC | ≥3 |
| CAC payback period | ≤6 months initially |
| Customer concentration | Declining over time |
| Contribution margin | Positive |
| Revenue recurrence | Demonstrable |
| Founder dependency | Declining over time |
| Break-even | Achievable within available runway |

These targets should be adapted to the business model and treated as hypotheses until measured.

Include all material costs:

- Infrastructure and hosting.
- AI inference.
- Data acquisition.
- Human verification.
- Customer support.
- Sales and marketing.
- Payment processing.
- Third-party services.
- Compliance.
- Founder labour.

## 12.3 Stress testing

Evaluate what happens if:

- Acquisition costs double.
- Infrastructure costs triple.
- Conversion rates halve.
- Competitors reduce prices by 50%.
- Customers require substantial manual support.
- An important API becomes unavailable.
- Sales cycles become twice as long.

---

# Phase 13 — Distribution Validation

**Can we realistically acquire customers?**

| Factor | Evaluation question |
|---|---|
| ICP clarity | Can we precisely define the ideal customer? |
| Discoverability | Can we identify 100 potential buyers? |
| Reachability | Can we reach actual decision-makers? |
| Channel viability | Is there a repeatable acquisition channel? |
| Buying trigger | What event causes customers to purchase? |
| Sales cycle | How long does purchasing take? |
| Adoption friction | How difficult is implementation? |
| Time to value | How quickly can customers experience results? |
| Trust barrier | What proof is required before adoption? |
| Organic growth | Can existing usage generate new customers? |

### Mandatory distribution test

Before substantial development, identify:

- 100 real prospective customers.
- Their likely purchasing decision-makers.
- Three viable acquisition channels.
- A specific initial offer.
- A measurable customer outcome.
- An estimated cost of acquiring the first ten customers.

Reject opportunities without a credible route to market.

---

# Phase 14 — Founder & Execution Fit

**Can we realistically execute this opportunity?**

| Factor | Maximum |
|---|---:|
| Domain understanding | 10 |
| Technical capability | 10 |
| Customer access | 10 |
| Development feasibility | 10 |
| Capital efficiency | 10 |
| Operational simplicity | 10 |
| Time to market | 10 |
| Regulatory feasibility | 10 |
| Low external dependency | 10 |
| Long-term founder interest | 10 |
| **Total** | **100** |

**Passing threshold — 70/100.**

Assess against the founder's actual advantages (for example: domain background, engineering strengths, enterprise operations, technical documentation, distribution access). Existing advantages should influence execution feasibility without restricting discovery to familiar industries.

---

# Phase 15 — Real-World Customer Validation

**Objective:** Replace assumptions with observable customer behaviour.

## Stage A — Problem interviews

Interview 15–20 potential customers within a defined segment.

Ask:

1. When did you last experience this problem?
2. Can you walk me through what happened?
3. How frequently does this occur?
4. How did you resolve it?
5. How much time or money did it cost?
6. What solutions have you already tried?
7. Why did those solutions fail?
8. Who is responsible for this process?
9. Who approves expenditure?
10. Can you demonstrate the existing workflow?

Avoid hypothetical questions such as whether they would purchase an imagined product.

## Stage B — Behavioural validation

Request concrete commitments:

- Anonymised operational data.
- Sample documents.
- Access to an existing workflow.
- Introduction to the budget owner.
- Time allocated for a product trial.
- Agreement to a measurable pilot.

## Stage C — Concierge MVP

Manually deliver the desired outcome before automating it.

Measure:

- Time saved.
- Money saved.
- Revenue generated.
- Accuracy.
- Delivery cost.
- Customer satisfaction.
- Repeat demand.

## Stage D — Paid validation

Proposed initial B2B validation thresholds:

| Metric | Minimum |
|---|---:|
| Qualified customer interviews | 20 |
| Customers reporting recent recurring pain | 12 |
| Customers demonstrating their workflow | 8 |
| Customers sharing usable sample data | 5 |
| Independent paying pilot customers | 3 |
| Customers paying again after delivery | 2 |

These are decision thresholds for an initial experiment. They do not establish statistical proof of product-market fit.

**Substantial product development begins only after meaningful behavioural and commercial evidence.**

---

# Phase 16 — Red Team & Falsification

**Actively attempt to disprove the opportunity.**

Investigate:

- Why might this problem be less important than it appears?
- Why haven't existing businesses solved it?
- Is the problem technically unsolvable at an acceptable cost?
- Is the customer unwilling to change behaviour?
- Is the apparent market too fragmented?
- Can existing software solve it through configuration?
- Can customers accomplish the same task using general-purpose AI?
- Is the opportunity dependent on temporary market conditions?
- Are switching costs protecting incumbents?
- Is the customer acquisition model economically unrealistic?
- Does the proposed solution introduce unacceptable liability?
- Is the perceived moat actually replicable?

### Anti-bias rules

1. Define scoring criteria before researching candidates.
2. Record contradictory evidence alongside supporting evidence.
3. Evaluate competing opportunities using identical criteria.
4. Never increase a score simply to meet a threshold.
5. Never fabricate market size, expenditure or customer conversations.
6. Separate customer statements from customer behaviour.
7. Treat unknowns as unknowns.
8. Do not score an untested hypothesis as a verified capability.
9. Evaluate the current opportunity independently of hypothetical future features.
10. Preserve rejected opportunities and reasons for rejection.
11. Predefine experiment success and failure conditions.
12. Accept the possibility that every candidate fails.

---

# Phase 17 — Final Scoring & Decision

## 17.1 Core opportunity score

| Framework | Maximum | Minimum |
|---|---:|---:|
| 4U — Problem validation | 40 | 32 |
| 3D — Solution validation | 30 | 23 |
| 3Up — Business expansion | 30 | 21 |
| **Total** | **100** | **80** |

## 17.2 Mandatory independent gates

| Validation gate | Requirement |
|---|---|
| Evidence quality | E4+ for research shortlist |
| Market opportunity | ≥75/100 |
| Founder fit | ≥70/100 |
| FBC Trap | Pass |
| Competitive whitespace | Demonstrated |
| Compounding advantage | Credible mechanism |
| Unit economics | Viable |
| Distribution | Credible |
| Legal and ethical feasibility | Pass |
| Red team evaluation | Pass |
| Commercial validation | E7+ before substantial build |
| Retention validation | E8+ before scaling |

A high numerical score cannot compensate for a failed mandatory gate.

## 17.3 Decision matrix

| Score | Decision |
|---:|---|
| 90–100 | Exceptional candidate — prioritise validation |
| 85–89 | Strong candidate — conduct paid experiments |
| 80–84 | Promising candidate — investigate remaining risks |
| 70–79 | Reject or fundamentally reconsider |
| 60–69 | Weak opportunity |
| Below 60 | Reject |

An opportunity remains **unscored** wherever material evidence is insufficient.

---

# Phase 18 — Discovery Funnel

| Phase | Target remaining |
|---|---:|
| Raw problems discovered | 100 |
| Root-cause qualified | 50 |
| Evidence-supported problems | 30 |
| Competitive whitespace established | 15 |
| Solutions designed and evaluated | 10 |
| Core framework passed | 5 |
| Economics and distribution passed | 3 |
| Customer validated | 1–2 |
| Commercially validated | 0–1 |
| Selected for development | 0–1 |

These are research targets, not quotas. No candidate must be promoted merely to fill the funnel.

---

# Mandatory Research Deliverable

Every finalist must include:

1. Problem statement.
2. Target customer.
3. Economic buyer.
4. Current workflow.
5. Root-cause analysis.
6. Evidence with source URLs and dates.
7. Quantified customer losses.
8. Existing expenditure.
9. Market sizing calculations.
10. Direct and indirect competitors.
11. Competitive whitespace.
12. Proposed solution.
13. Alternative solution approaches.
14. 4U, 3D and 3Up scores.
15. FBC assessment.
16. Defensibility and proprietary data strategy.
17. Business model.
18. Unit economics.
19. Distribution strategy.
20. First 100 prospective customers.
21. Contradictory evidence.
22. Critical assumptions.
23. Cheapest possible validation experiment.
24. Explicit rejection criteria.
25. Final recommendation.

---

## Core Ethos

The goal is to discover a problem sufficiently painful that customers already sacrifice money, time or opportunity to address it, and then establish whether we can solve it profitably while accumulating a sustainable competitive advantage.
