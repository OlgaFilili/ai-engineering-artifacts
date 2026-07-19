# Prompt Template: User Story and Acceptance Criteria Generator

**Date:** 2026-07-19
**Author:** Olga Filippova — Python Mentee / Engineering track
**Project:** Omnichannel Commerce Platform for a Global Retailer
**Model:** GPT-4.1 2025-04-14
**DIAL location:** 
**Committed location:** GitHub repository ai-engineering-artifacts / 020_kata_2/ prompt-template-user-story-and-acceptance-criteria-generator.md

---

## Purpose

This prompt helps Business Analysts transform new feature requests into user stories and acceptance criteria during sprint planning and refinement sessions on the Requirements stage of the SDLC.

---

## Variable Placeholders

| Placeholder | Description | Example value |
|---|---|---|
| `{{feature_description}}` | Short description of the feature to implement. | Allow customers to redeem loyalty points when purchasing products in physical stores. |
| `{{target_user}}` | User persona for whom the story is written. | customer. |
| `{{constraints}}` | Business or technical constraints relevant to this feature. | Phase 2 rollout. Must coexist with legacy systems. No downtime allowed. |


---

## Output Format Instruction

Return the result in Markdown.
Generate up to three user stories.
For each user story:
- use the format As a..., I want..., so that...
- provide exactly three acceptance criteria.
- limit each user story and its associated acceptance criteria to a maximum of 100 words.
Do not include any introduction, explanation or conclusion.

---

## Prompt Body
Project context:
The platform unifies 22 country websites, 12 mobile apps and 1400 POS systems into a single omnichannel commerce platform. MRG grew through acquisitions: each region runs its own e-commerce stack, its own mobile app, and its own loyalty program. There is no unified customer identity, no shared inventory view between online and store, and no shared promotions engine. The board approved an 18-month program to consolidate onto a single headless commerce platform with one customer identity, one cart, one loyalty program, and a live inventory view across channels.
Discovery wrapped two months ago. Phase 1 (unified identity + cart + checkout) is being built now. Phase 2 (loyalty + cross-channel inventory) starts in month 8. Phase 3 (ML personalization, marketing automation) starts in month 14. There is no acceptable downtime window — stores must keep selling throughout.

Draft user stories and acceptance criteria based on the following feature description: 
{{feature_description}}
for the Meridian Commerce Platform. 
Use the following user persona: {{target_user}} 
Taking into account the following constraints: {{constraints}}
Ensure that each user story represents a distinct user goal and avoid duplicating the same functionality across stories.


---

## Test Run (Author)

**Input values used:**
- `{{feature_description}}` = Customers should be able to use one shopping cart across web and mobile.
- `{{target_user}}` = customer.
- `{{constraints}}` = Phase 1 only. No downtime. GDPR compliant.


**Output quality:** 
Usable after one revision. The initial output followed the required format, but the prompt was improved to reduce overlap between generated user stories.

---

## Peer Review

**Reviewer:** [Name — Role]
**Date reviewed:** YYYY-MM-DD
**Model used by reviewer:** [Model name]

**Reviewer input values used:**
- `{{feature_description}}` = [value reviewer used]
- `{{target_user}}` = [value reviewer used]
- `{{constraints}}` = [value reviewer used]

| Review question | Reviewer answer |
|---|---|
| Could you run the template without asking the author anything? | Yes / No — [one sentence] |
| Was the output format what you expected? | Yes / No — [one sentence] |
| Would you use this template on your own work? | Yes / No — [one sentence] |
| One concrete improvement suggestion | [One sentence] |

---

## Revision History

| Version | Date | Change | Author |
|---|---|---|---|
| 1.0 | 2026-07-19 | Initial prompt template | Olga Filippova |
| 1.1 | 2026-07-19 | Added instruction to generate distinct user goals and avoid overlapping stories | Olga Filippova |