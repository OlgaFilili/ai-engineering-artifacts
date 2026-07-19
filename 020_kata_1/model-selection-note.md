# Model Selection Note

**Date:** 2026-06-11
**Author:** Olga Filippova — Python Mentee / Engineering track
**Project:** Omnichannel Commerce Platform for a Global Retailer
**Task:** Draft the Meridian Constitution v0 (project context one-pager) from the discovery brief
**Committed location:** EPAM Chat File Manager (uploaded artifact: model-selection-note.md)

---

## Evaluation Criteria

| # | Criterion | Why it matters for this task |
|---|-----------|------------------------------|
| 1 | Clarity | Ensures the document is easy to read and understand without additional explanation |
| 2 | Structure | Determines whether information is logically organized for executive consumption |
| 3 | Completeness | Checks whether all required sections (scope, metrics, risks) are covered |
| 4 | Executive Tone | Ensures the document is suitable for VP-level decision making, not technical drafting |
| 5 | Format compliance | Validates adherence to constraints such as “one-page”, formatting simplicity, and absence of unnecessary complexity |
| 6 | Context window fit | Measures whether the model maintains coherence across long structured inputs without drift or overload |

---

## Prompt Used

Draft the Meridian Constitution v0 (project context one-pager) from the discovery brief.
Create a one-page executive document that includes:
- purpose of the platform
- scope and boundaries
- success metrics
- high-level risks

Make it readable for a VP-level stakeholder. The document must be concise, structured.
No jargon.

Brief:
Omnichannel Commerce Platform for a Global Retailer
Meridian Retail Group is unifying 22 country sites, 12 mobile apps, and 1,400 in-store POS systems into a single headless commerce platform with shared identity, cart, and loyalty — 18 months, $42M, no Big Bang cutover.

Client snapshot:
Name: Meridian Retail Group (MRG)
Industry: Multi-category retail — home goods, electronics, fashion
Footprint: 1,400 stores across 22 countries (EU, APAC, North America)
Headcount: 12,000 employees
Revenue: $8.2B annual
Digital share: 31% of revenue, growing 18% YoY

The project:
MRG grew through acquisitions: each region runs its own e-commerce stack (some Shopify, some bespoke .NET), its own mobile app, and its own loyalty program. There is no unified customer identity, no shared inventory view between online and store, and no shared promotions engine. The board approved an 18-month program to consolidate onto a single headless commerce platform with one customer identity, one cart, one loyalty program, and a live inventory view across channels.
Discovery wrapped two months ago. Phase 1 (unified identity + cart + checkout) is being built now. Phase 2 (loyalty + cross-channel inventory) starts in month 8. Phase 3 (ML personalization, marketing automation) starts in month 14. There is no acceptable downtime window — stores must keep selling throughout.


Constraints:
Budget: $42M over 18 months, with quarterly stage gates.
Timeline: Phase 1 GA in month 8; full program complete in month 18.
Regulatory: GDPR (EU), CCPA (California), PCI-DSS Level 1, PSD2 SCA for EU payments, local payment-method requirements (Postepay/Satispay in Italy, PayPay in Japan, Klarna across Nordics).
Technical: Must coexist with legacy SAP ERP (inventory ground truth) and 6 regional CRMs that will not be migrated in this program. Strangler-fig pattern mandated by CTO — no rip-and-replace.
Organizational: Three SI partners involved (the firm running this course is one). Internal MRG product team is junior and learning the platform alongside delivery.

Team:
~80 people across three SIs and MRG. Six product squads (8–10 people each), one BA cell (4 people), one QA chapter (2 leads + 8 engineers), one architecture team (1 lead + 3), two PMs, one delivery manager, three embedded designers. Mixed seniority — about a third of the squad engineers are mid-level or junior.

Current pain points:
- Customer creates an account on the web, can't use it in-store. Store staff manually retype emails into the POS to look up loyalty.
- Inventory shown online doesn't match what's in store. ~7% of "click & collect" orders are cancelled at pickup due to phantom stock.
- One customer can have 3–4 fragmented loyalty accounts across regions, with points not transferable.
- Mobile app crashes during peak — Black Friday 2024 had a 40-minute outage in the EU.
- Marketing can't run cross-channel campaigns; each region runs its own promotions, sometimes conflicting.
- Regions release at different cadences (Italy weekly, Japan monthly, US bi-weekly), making any shared change painful.

Tech stack:
Legacy (per region, varies): Shopify Plus, custom .NET monoliths, Magento 2, on-prem Oracle DBs, SAP ECC for inventory and finance, region-specific CRMs (Salesforce, Hubspot, Dynamics).
Target platform: commercetools (headless commerce), Apollo GraphQL gateway, microservices on AWS EKS, Kafka for eventing, React Native for mobile, Next.js for web, Auth0 for identity, Segment for CDP.
Data layer: Snowflake for analytics, dbt for transformations, MRG keeps SAP as inventory ground truth (read-only sync to platform).

---

## Output Comparison

### Model A: GPT-4.1 2025-04-14
> Scope and Boundaries
> In-Scope:
> - Consolidation of 22 country sites, 12 mobile apps, and 1,400 point-of-sale systems into a single headless commerce architecture.
> - Implementation of unified customer identity, cart, checkout, loyalty programs, and inventory views across all channels.
> - Integration with existing SAP ERP (inventory source-of-truth) and six regional CRMs.
> - Phased rollout over 18 months:
>	- Phase 1 (Month 0-8): Unified identity, cart, and checkout
>	- Phase 2 (Month 9-14): Loyalty, cross-channel inventory
>	- Phase 3 (Month 14-18): Personalization, marketing automation

### Model B: Bedrock Claude Sonnet 4.6
> SCOPE & BOUNDARIES
> ✅ In Scope
> Area	What We Are Building
> Customer Identity	One login that works across web, app, and in-store POS in all 22 countries
> Cart & Checkout	Unified cart persisted across channels; compliant checkout (PCI-DSS, GDPR, CCPA, PSD2) with local payment methods (Klarna, PayPay,> Postepay, Satispay)
> Loyalty	Consolidated loyalty program — merging fragmented regional accounts, points portable across all channels
> Inventory Visibility	Real-time stock view across online and physical stores, synced from SAP (read-only)
> Personalization & Marketing	ML-driven recommendations and cross-channel campaign automation (Phase 3, from Month 14)
> Mobile & Web Storefront	New React Native apps and Next.js web storefronts, rolled out region by region

---

## Scorecard

| Criterion | Model A score (1–3) | Model A evidence | Model B score (1–3) | Model B evidence |
|-----------|---------------------|------------------|---------------------|------------------|
| Clarity | 3 | Clean paragraph structure with clear section headers | 1 | Dense information, harder to scan quickly, overloaded |
| Structure | 3 | Clear executive sections aligned exactly to prompt | 1 | Over-structured beyond requirement (tables, extra layers) |
| Completeness | 3 | Covers all required sections without missing elements | 3 | Includes all required + additional non-requested detail |
| Executive Tone | 3 | Proper VP-level summary, no overengineering | 2 | Mixes executive + implementation detail, slightly overloaded for board view |
| Format compliance | 3 | Fits single-page style and avoids visual overload | 1 | Breaks “one-page executive document” constraint |
| Context window fit | 3 |  Maintains coherence without structural drift | 3 | Handles long structured generation without collapse |
| **Total**     | 18 | | 11 | |

---

## Decision

**Selected model:** Model A: GPT-4.1 2025-04-14

**Rationale:** Model A better satisfies the requirement for a concise executive one-page document. It includes all required sections (purpose, scope, success metrics, risks) while maintaining clarity and strict adherence to format constraints. Model B provides more detail but violates the intended executive-level simplicity by introducing unnecessary structure and implementation-level expansion.

---

## Active Constraint

**What could change this decision within 30 days:**
- Output quality requirements for executive documents increase or decrease.
- Model or token limits change.

---

## Revision history

| Version | Date       | Change         |
|---------|------------|----------------|
| 1.0     | 2026-06-11 | Initial commit |