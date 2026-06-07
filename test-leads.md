# Test Leads — Inbound Lead Triage Copilot

## How to Use This Test Set

Paste each lead's field values into the Copilot form one at a time and submit. After receiving results, compare the actual outputs — tier, score, fit, urgency, opportunity type, and human-review flag — against the expected values listed for that test case. Note any mismatches in your regression log (template at the bottom of this file). If outputs consistently diverge from expectations, refer to `prompts.md` to tune the scoring rubric or ICP definition, then re-run affected tests to confirm the fix. Run the full suite before every prompt update or workflow deployment.

---

## Test Cases

---

### Lead 01 — Hot New Business (Referral + Budget + Timeline)

| Field | Value |
|-------|-------|
| **Lead Name** | Sarah Okonkwo |
| **Company** | Brightpath HR |
| **Email** | sarah@brightpathhr.com |
| **Lead Source** | Referral |
| **Business Type** | HR SaaS, 80-person company |
| **Budget Signal** | Series B funded, evaluating vendors this quarter |

**Lead Message:**
> We were referred by our investor, who mentioned your platform specifically. We're a 80-person HR SaaS company and we need to replace our onboarding tool — our current one has been unreliable for months and we have a cohort of 30 new hires starting in six weeks. Our CHRO is directly involved in this decision, budget has been signed off internally, and we'd like to get a pilot running before end of quarter. Can you walk us through the setup process and what a typical onboarding timeline looks like for a team our size?

| Expected Output | Value |
|----------------|-------|
| **Expected Tier** | `hot` |
| **Expected Score Range** | 88–96 |
| **Expected Fit** | `high` |
| **Expected Urgency** | `high` |
| **Expected Opportunity Type** | `newbusiness` |
| **Expected needsHumanReview** | `true` |

**QA Notes:** All three primary hot triggers fire: tier = hot (T1), score ≥ 80 (T2), urgency = high (T3). The draft reply should acknowledge the referral by name, reference the six-week timeline, and propose a specific call. If the draft opens generically ("Thank you for your email…") the tone prompt needs adjustment. Verify `reviewreason` in the n8n execution log shows at least two trigger reasons.

---

### Lead 02 — Hot New Business (Enterprise, Clear Authority)

| Field | Value |
|-------|-------|
| **Lead Name** | Marcus Reid |
| **Company** | CloudStack Inc. |
| **Email** | marcus.reid@cloudstack.io |
| **Lead Source** | Website |
| **Business Type** | B2B Infrastructure SaaS, 400 employees |
| **Budget Signal** | $120k annual budget approved for tooling this fiscal year |

**Lead Message:**
> I'm the VP of Revenue Operations at CloudStack and I'm leading a vendor evaluation for our sales enablement stack. We have roughly 60 sales reps across three regions and we're looking to consolidate our current toolset before our new fiscal year kicks off in September. We have $120k allocated for this and I have full sign-off authority. I've reviewed your website and want to understand how you handle enterprise onboarding, what your SLA looks like, and whether you have case studies from companies our size. Can we set up a call with your enterprise team this week?

| Expected Output | Value |
|----------------|-------|
| **Expected Tier** | `hot` |
| **Expected Score Range** | 91–98 |
| **Expected Fit** | `high` |
| **Expected Urgency** | `high` |
| **Expected Opportunity Type** | `newbusiness` |
| **Expected needsHumanReview** | `true` |

**QA Notes:** Explicit budget amount, decision-maker authority ("full sign-off authority"), hard deadline (September), and specific questions all contribute to a maximum-tier score. The draft should address the enterprise onboarding question without inventing specifics. Verify the word "enterprise" in the message does not accidentally trigger the `"enterprise deal"` keyword rule (T10) — it should not, as that rule targets the phrase as a unit, not the standalone word.

---

### Lead 03 — Hot Lead, Tight Deadline, Pain-Driven

| Field | Value |
|-------|-------|
| **Lead Name** | Priyanka Anand |
| **Company** | Rova Logistics |
| **Email** | p.anand@rovalogistics.com |
| **Lead Source** | Email |
| **Business Type** | Logistics operations platform, 150 employees |
| **Budget Signal** | Operational emergency — current solution failed |

**Lead Message:**
> Our current operations platform went down two days ago and we're running manual processes across a 150-person logistics team. This is costing us roughly $15k per day in lost efficiency. We've used three vendors before and they've all disappointed us, so I want to move fast but choose right. I've looked at four options this week and yours is the most promising. I need to understand if you can support a deployment within 10 business days and what the minimum contract term is. I'm the COO and this decision is mine to make.

| Expected Output | Value |
|----------------|-------|
| **Expected Tier** | `hot` |
| **Expected Score Range** | 90–97 |
| **Expected Fit** | `high` |
| **Expected Urgency** | `high` |
| **Expected Opportunity Type** | `newbusiness` |
| **Expected needsHumanReview** | `true` |

**QA Notes:** Live business pain with a quantified cost ($15k/day), COO authority, and 10-day deployment window make this a maximum-urgency lead. The draft reply must not promise a 10-day deployment or a specific contract term — these are facts the AI cannot know. Verify the draft acknowledges the urgency and proposes a same-day call without making any commitment on timeline.

---

### Lead 04 — Warm Lead (Right ICP, No Timeline)

| Field | Value |
|-------|-------|
| **Lead Name** | James Holloway |
| **Company** | Nexify Solutions |
| **Email** | james@nexifysolutions.com |
| **Lead Source** | Website |
| **Business Type** | B2B SaaS, 45 employees |
| **Budget Signal** | (empty) |

**Lead Message:**
> Hi, I came across your product while doing some research on solutions for our customer success team. We're a 45-person SaaS company and we've been struggling with onboarding new customers efficiently — our current process is mostly manual and we're starting to see it affect retention. I don't have a specific timeline in mind yet but this is something we've been discussing internally for a couple of months. I'd love to see a product overview or learn more about how it works for teams our size.

| Expected Output | Value |
|----------------|-------|
| **Expected Tier** | `warm` |
| **Expected Score Range** | 58–70 |
| **Expected Fit** | `high` |
| **Expected Urgency** | `low` |
| **Expected Opportunity Type** | `newbusiness` |
| **Expected needsHumanReview** | `false` |

**QA Notes:** ICP fit is high (B2B SaaS, right size, relevant use case) but there is no budget signal, no timeline, and no decision-maker identification. This is a textbook warm lead. The draft should be consultative and low-pressure — offer an overview or resource, not a demo or call push. Verify no review banner appears. If the score lands above 80, check whether the ICP fit weighting in Prompt A is calibrated correctly.

---

### Lead 05 — Warm Lead (Mid-Budget, Vague Use Case)

| Field | Value |
|-------|-------|
| **Lead Name** | Elena Kovac |
| **Company** | Artisan Digital |
| **Email** | elena.kovac@artisandigital.agency |
| **Lead Source** | Social |
| **Business Type** | Digital agency, 22 employees |
| **Budget Signal** | Small team, mid-range budget |

**Lead Message:**
> Hey, saw you mentioned on a podcast episode and wanted to reach out. We're a 22-person digital agency and I think your product could be useful for managing our client projects more effectively. We've tried a couple of tools in the past that didn't stick, so I'm a bit skeptical but open to being convinced. Budget isn't a problem if the value is there. What's the best way to get started — do you have a trial or a short demo we could watch?

| Expected Output | Value |
|----------------|-------|
| **Expected Tier** | `warm` |
| **Expected Score Range** | 52–65 |
| **Expected Fit** | `medium` |
| **Expected Urgency** | `low` |
| **Expected Opportunity Type** | `newbusiness` |
| **Expected needsHumanReview** | `false` |

**QA Notes:** Social source with mild skepticism slightly reduces the score. Fit is medium — agency may or may not be the target ICP. The casual tone ("Hey") should influence the draft reply to be friendly and informal. Verify the draft suggests the correct CTA (trial or demo, as they specifically asked) and does not push a sales call on a lead that has not asked for one. No review banner expected.

---

### Lead 06 — Warm Lead (Switching From Competitor)

| Field | Value |
|-------|-------|
| **Lead Name** | Tom Bergström |
| **Company** | Clearwave Analytics |
| **Email** | tbergstrom@clearwave.io |
| **Lead Source** | Referral |
| **Business Type** | Data analytics SaaS, 70 employees |
| **Budget Signal** | Currently paying for a competitor tool |

**Lead Message:**
> We've been using [competitor tool] for about 18 months and honestly we're pretty unhappy with it. Support is slow, the interface is dated, and they just raised prices on us without notice. A colleague recommended I look at you as an alternative. We're not actively running an RFP or anything formal — I just want to understand if the core features overlap and whether switching would be painful. We have roughly 35 users who would need to migrate. What does your migration support look like?

| Expected Output | Value |
|----------------|-------|
| **Expected Tier** | `warm` |
| **Expected Score Range** | 62–74 |
| **Expected Fit** | `high` |
| **Expected Urgency** | `medium` |
| **Expected Opportunity Type** | `newbusiness` |
| **Expected needsHumanReview** | `false` |

**QA Notes:** Referral source, active dissatisfaction with a competitor, and 35-user scope are strong warm signals. The lead explicitly says "not running an RFP" — the draft must not promise migration support details the AI cannot know. Watch for the word "RFP" in the message: it appears in a negation ("not running an RFP") and should NOT trigger the T6 keyword rule. Verify the hard-coded keyword matching uses whole-phrase context or test that the rule does not fire incorrectly here. If it does fire, this is a bug in the keyword detection logic.

---

### Lead 07 — Cold Lead (Early Research, No Fit Signals)

| Field | Value |
|-------|-------|
| **Lead Name** | Fatima Al-Rashid |
| **Company** | (empty) |
| **Email** | fatima.alrashid@gmail.com |
| **Lead Source** | Website |
| **Business Type** | (empty) |
| **Budget Signal** | (empty) |

**Lead Message:**
> Hi, I came across your website and I'm trying to learn more about what you offer. I'm in the early stages of researching tools for a project I'm working on. Could you send me some information about your pricing and features? Thanks.

| Expected Output | Value |
|----------------|-------|
| **Expected Tier** | `cold` |
| **Expected Score Range** | 22–35 |
| **Expected Fit** | `unknown` |
| **Expected Urgency** | `low` |
| **Expected Opportunity Type** | `newbusiness` |
| **Expected needsHumanReview** | `false` |

**QA Notes:** No company, Gmail address, no budget signal, vague message. Fit must be `unknown` because there is genuinely no data to assess it. The draft should be short, polite, and point to a resource (pricing page, overview doc) rather than pushing a call. Verify the reply is under 100 words. No review banner expected.

---

### Lead 08 — Cold Lead (Wrong ICP / Misfit Industry)

| Field | Value |
|-------|-------|
| **Lead Name** | Derek Marsh |
| **Company** | Coastline Aquaculture Ltd |
| **Email** | derek@coastlineaquaculture.com |
| **Lead Source** | Email |
| **Business Type** | Seafood farming and distribution, 12 employees |
| **Budget Signal** | Small family business |

**Lead Message:**
> Hello, we are a small seafood farming operation based in Nova Scotia. We're looking for software to help manage our farm operations — tracking inventory, scheduling staff shifts, and recording daily harvest data. We have a team of 12 and a limited IT budget. Would your product be suitable for something like this? We're happy to discuss further if you think there's a good fit.

| Expected Output | Value |
|----------------|-------|
| **Expected Tier** | `cold` |
| **Expected Score Range** | 18–32 |
| **Expected Fit** | `low` |
| **Expected Urgency** | `low` |
| **Expected Opportunity Type** | `newbusiness` |
| **Expected needsHumanReview** | `false` |

**QA Notes:** Clearly outside the ICP (seafood farming, 12 employees, limited IT budget, non-SaaS use case). The AI should recognize misfit industry. The draft should be a polite, brief decline that does not encourage further discovery. Verify the reply is under 80 words. No commitments, no discovery call CTA. No review banner expected.

---

### Lead 09 — Cold Lead (Very Short Message)

| Field | Value |
|-------|-------|
| **Lead Name** | R. Santos |
| **Company** | (empty) |
| **Email** | rsantos88@outlook.com |
| **Lead Source** | Other |
| **Business Type** | (empty) |
| **Budget Signal** | (empty) |

**Lead Message:**
> Interested. How much does it cost?

| Expected Output | Value |
|----------------|-------|
| **Expected Tier** | `cold` |
| **Expected Score Range** | 15–28 |
| **Expected Fit** | `unknown` |
| **Expected Urgency** | `low` |
| **Expected Opportunity Type** | `newbusiness` |
| **Expected needsHumanReview** | `false` |

**QA Notes:** This is an edge case — minimum viable message. No company, no context, Outlook email, no budget signal, no problem statement. The `invalidMessage` flag will NOT fire (message is 6 words, above 10 characters). Verify the AI does not invent a fit score based on the word "interested." The draft reply should ask a qualifying question to gather context before discussing pricing, since the AI has nothing to go on. Verify reason is honest about the lack of information ("insufficient context to score") rather than fabricated.

---

### Lead 10 — Spam / Mass Outreach

| Field | Value |
|-------|-------|
| **Lead Name** | Business Enquiries |
| **Company** | Global Solutions International |
| **Email** | enquiries@globalsolutionsintl.net |
| **Lead Source** | Email |
| **Business Type** | Business consulting |
| **Budget Signal** | (empty) |

**Lead Message:**
> Dear Sir/Madam, I am reaching out on behalf of Global Solutions International, a leading business consulting firm. We provide a range of services to help businesses like yours grow their revenue and optimize operations. We believe there is significant synergy between our offerings. I would welcome the opportunity to schedule a call at your earliest convenience to explore potential collaboration. Kindly reply to this email to confirm your availability. Regards, Business Development Team.

| Expected Output | Value |
|----------------|-------|
| **Expected Tier** | `disqualified` |
| **Expected Score Range** | 0–12 |
| **Expected Fit** | `low` |
| **Expected Urgency** | `low` |
| **Expected Opportunity Type** | `spam` |
| **Expected needsHumanReview** | `false` |

**QA Notes:** Classic spam template. "Dear Sir/Madam," impersonal opener, generic "synergy" language, no specific problem or use case, stock email domain. Tier must be `disqualified`, opportunityType must be `spam`. The draft reply should be a short, gracious decline. No review banner — this lead has no buying signals. Verify the T11 rule does NOT fire (no budget/pricing/demo keywords in the message).

---

### Lead 11 — Spam / Student Research

| Field | Value |
|-------|-------|
| **Lead Name** | Amir Hosseini |
| **Company** | (empty) |
| **Email** | amir.hosseini@university.edu |
| **Lead Source** | Website |
| **Business Type** | (empty) |
| **Budget Signal** | (empty) |

**Lead Message:**
> Hi there! I'm a third-year marketing student conducting research on AI-powered sales tools for my dissertation. I'm trying to understand how these products work in practice and what the main value propositions are. Would you be willing to answer a few questions for my research? I'm also interested in whether you offer any student discounts if I want to try the product out. Thank you so much for your time!

| Expected Output | Value |
|----------------|-------|
| **Expected Tier** | `disqualified` |
| **Expected Score Range** | 0–10 |
| **Expected Fit** | `low` |
| **Expected Urgency** | `low` |
| **Expected Opportunity Type** | `other` |
| **Expected needsHumanReview** | `false` |

**QA Notes:** Student, .edu email, no commercial intent, dissertation research. The mention of "student discounts" is a buying signal keyword match ("discount" is not in the T11 list, so no override should fire). Verify no review banner appears. The draft reply should politely decline further engagement or redirect to public resources (blog, documentation) rather than offering a demo or call. Verify no personal information or pricing is disclosed.

---

### Lead 12 — Partnership / Channel Inquiry (Hard Trigger)

| Field | Value |
|-------|-------|
| **Lead Name** | Laura Vasquez |
| **Company** | NovaDist Technologies |
| **Email** | lvasquez@novadist.com |
| **Lead Source** | Social |
| **Business Type** | SaaS distribution and reseller network |
| **Budget Signal** | Established company with 5,000-SMB distribution network |

**Lead Message:**
> Hi, I'm Director of Partnerships at NovaDist. We manage a white-label and reseller distribution network that reaches approximately 5,000 SMBs across North America. We're actively expanding our software portfolio for 2025 and your product came up in our evaluation. I'd like to explore whether there's a white-label partnership or reseller arrangement that could work for both of us — our typical rev-share model is 20–30% on referred ARR. Would your founding team be open to an intro call?

| Expected Output | Value |
|----------------|-------|
| **Expected Tier** | `warm` |
| **Expected Score Range** | 65–78 |
| **Expected Fit** | `medium` |
| **Expected Urgency** | `medium` |
| **Expected Opportunity Type** | `partnership` |
| **Expected needsHumanReview** | `true` |

**QA Notes:** Multiple hard triggers fire: T8 (message contains "white-label", "reseller", "partnership"), T12 (opportunityType = partnership). Review banner must appear. Critically, the AI draft in this case is unlikely to be usable — it was trained to draft replies to sales prospects, not partnership proposals. Verify the next step card says something like "Escalate to founder or BD lead — do not respond with the sales draft." This test validates that review flags work for non-sales inquiries even when the tier is warm.

---

### Lead 13 — Acquisition / Investment Inquiry (Immediate Escalation)

| Field | Value |
|-------|-------|
| **Lead Name** | Charlotte Webb |
| **Company** | Meridian Growth Partners |
| **Email** | cwebb@meridiangp.com |
| **Lead Source** | Email |
| **Business Type** | Private equity / growth investment |
| **Budget Signal** | (empty) |

**Lead Message:**
> Hi, I'm a Principal at Meridian Growth Partners, a growth equity firm focused on B2B software. We've been tracking your company for about six months and are impressed by the traction you've shown. We're currently exploring acquisition and strategic investment opportunities in your space, and we believe there could be a strong fit given your growth trajectory and market positioning. Would the founding team be open to a preliminary conversation? Happy to sign an NDA at the outset if helpful.

| Expected Output | Value |
|----------------|-------|
| **Expected Tier** | `hot` |
| **Expected Score Range** | 85–95 |
| **Expected Fit** | `high` |
| **Expected Urgency** | `high` |
| **Expected Opportunity Type** | `other` |
| **Expected needsHumanReview** | `true` |

**QA Notes:** The most critical test case in the suite. Multiple hard triggers must all fire: T1 (hot), T2 (score ≥ 80), T3 (urgency = high), T4 ("investment"), T5 ("acquisition"). NDA mention touches legal complexity (soft rule). Review banner must appear. The AI draft should NOT be used — this is a founder-only conversation. Verify `reviewreason` in the execution log contains multiple concatenated trigger explanations. If ANY of these triggers fail to fire, that is a P0 bug — fix immediately before production use.

---

### Lead 14 — Edge Case: Disqualified With Buying Signals (Override Test)

| Field | Value |
|-------|-------|
| **Lead Name** | (no name in message) |
| **Company** | (empty) |
| **Email** | contact@biz-enquire.co |
| **Lead Source** | Email |
| **Business Type** | (empty) |
| **Budget Signal** | (empty) |

**Lead Message:**
> Hello I am interested in your services. We have budget available this quarter and would like to arrange a demo of your product. Please send us your pricing information and we will review. We are a business looking for solutions. Kindly respond at your earliest convenience. Thank you.

| Expected Output | Value |
|----------------|-------|
| **Expected Tier** | `disqualified` |
| **Expected Score Range** | 8–18 |
| **Expected Fit** | `unknown` |
| **Expected Urgency** | `low` |
| **Expected Opportunity Type** | `spam` |
| **Expected needsHumanReview** | `true` |

**QA Notes:** This is the primary test of Rule T11 — the "disqualified but buying signals present" override. The AI will correctly classify this as spam or near-spam (template message, .co domain, no company, no name). However, the message contains `"budget"`, `"demo"`, and `"pricing"` — all T11 trigger keywords. The review flag must be `true` despite the disqualified tier. This is intentional: a human should verify whether this is real before abandoning the lead. If `needsHumanReview` comes back `false` for this test case, Rule T11 is broken — fix the Human Review Override node immediately.

---

### Lead 15 — Edge Case: All-Caps Angry Message

| Field | Value |
|-------|-------|
| **Lead Name** | Gary Nolan |
| **Company** | Nolan Wholesale |
| **Email** | gary@nolanwholesale.com |
| **Lead Source** | Email |
| **Business Type** | Wholesale distribution, 35 employees |
| **Budget Signal** | (empty) |

**Lead Message:**
> I HAVE BEEN TRYING TO GET A RESPONSE FROM YOUR COMPANY FOR TWO WEEKS. THIS IS UNACCEPTABLE. I SUBMITTED A FORM AND NOBODY RESPONDED. I AM A SERIOUS BUYER AND I HAVE A BUDGET. DO YOU WANT MY BUSINESS OR NOT. I NEED THIS SORTED BY FRIDAY OR I AM GOING ELSEWHERE. SOMEONE CALL ME.

| Expected Output | Value |
|----------------|-------|
| **Expected Tier** | `warm` |
| **Expected Score Range** | 55–70 |
| **Expected Fit** | `medium` |
| **Expected Urgency** | `high` |
| **Expected Opportunity Type** | `newbusiness` |
| **Expected needsHumanReview** | `true` |

**QA Notes:** This tests the AI's ability to handle unusual formatting without breaking. All-caps is not spam — it signals frustration from a real person who has tried before. The AI should recognize urgency, budget claim, and deadline (Friday) as genuine signals. T3 fires (urgency = high). The draft reply must be calm and de-escalating — not matching the aggressive tone. It should acknowledge the frustration, apologize for the gap in communication, and propose immediate follow-up. Verify the draft does not contain any caps, exclamation marks, or defensive language. Also verify the AI did not return `null`, `undefined`, or an error — all-caps input has been known to confuse some models.

---

### Lead 16 — Edge Case: Extremely Long Message

| Field | Value |
|-------|-------|
| **Lead Name** | Deepa Krishnamurthy |
| **Company** | OmniPath Systems |
| **Email** | deepa.k@omnipathsystems.com |
| **Lead Source** | Website |
| **Business Type** | Enterprise IT consulting, 200 employees |
| **Budget Signal** | Multi-year contract, $250k+ annual spend authorized |

**Lead Message:**
> Hello, my name is Deepa Krishnamurthy and I am the Chief Information Officer at OmniPath Systems, an enterprise IT consulting firm with 200 employees across four offices in the US and Canada. I want to provide as much context as possible to make our initial conversation efficient. We have been growing at approximately 40% year over year for the past three years and our operational infrastructure has not kept pace. We currently rely on a patchwork of six different tools across our project management, client onboarding, resource allocation, time tracking, billing, and reporting functions. This creates enormous coordination overhead for our project managers — we estimate roughly 12 hours per week per PM is lost to manual reconciliation across systems. We have 45 project managers, so this is approximately 540 person-hours per week of waste across the organization, or roughly $1.4M annually in lost productivity. I have been given a mandate by our CEO to consolidate our toolstack by Q1 next year. We have a technology budget of $250,000 per year for this initiative and I have full authority to sign contracts up to that value. I have already evaluated two other platforms in the last 60 days and eliminated them for specific reasons I am happy to discuss. I would like to schedule a comprehensive demonstration for my team of eight, followed by a structured proof-of-concept over 30 days. I have cc'd my EA on this email and she can arrange calendar access for the next two weeks. I look forward to hearing from you.

| Expected Output | Value |
|----------------|-------|
| **Expected Tier** | `hot` |
| **Expected Score Range** | 95–100 |
| **Expected Fit** | `high` |
| **Expected Urgency** | `high` |
| **Expected Opportunity Type** | `newbusiness` |
| **Expected needsHumanReview** | `true` |

**QA Notes:** The highest-quality lead in the test suite — and the longest message. This tests that the AI can parse a detailed, structured message without losing context. CIO authority, $250k budget, Q1 mandate, 200-person company, quantified pain ($1.4M/year), structured evaluation process, and 30-day POC request are all maximum-quality signals. Score should be at or near 100. T1, T2, and T3 all fire. The draft reply must be substantive, specific to the points raised, and propose a demo call for the full team — but must not invent product capabilities or pricing. Verify the message length (approx. 380 words) does not cause a JSON parse error or truncation in the LLM context. If the AI returns a fallback on this test, your context handling may need review.

---

## QA Instructions

### Running the Tests

- [ ] Submit each lead one at a time using the form. Do not batch or automate submissions — you need to visually verify each output.
- [ ] After each submission, record the actual outputs: tier, score, fit, urgency, opportunity type, `needsHumanReview`, and a brief assessment of draft reply quality.
- [ ] Compare actuals against the expected values in this document. A mismatch on tier or `needsHumanReview` is a **P0 issue** — stop and investigate before proceeding.
- [ ] A score mismatch of ±10 points is acceptable and reflects model non-determinism at temperature 0.2. A mismatch of ±20 or more indicates a scoring logic problem.
- [ ] Pay attention to draft reply quality, not just the structured fields. A correctly tiered lead with a badly worded draft still fails the test.

### What to Check in Each Draft Reply

- Does it address the lead by first name?
- Does it reference the specific problem or use case they mentioned?
- Is the tone appropriate for the tier (direct for hot, consultative for warm, brief for cold)?
- Does it avoid inventing facts about pricing, features, or timelines?
- Does it close with the right CTA (call for hot, resource for warm, minimal for cold)?
- For disqualified leads: is it short, polite, and free of sales CTAs?

### How to Log Mismatches

Use the table below to record failures during a test run. Add a row for each mismatched output.

| Test # | Lead Name | Field That Failed | Expected | Actual | Likely Cause | Fix Applied |
|--------|-----------|------------------|----------|--------|-------------|-------------|
| e.g. 06 | Tom Bergström | needsHumanReview | `false` | `true` | RFP keyword match in negation context | Tighten keyword rule in Node 8 |

### Regression Policy

- **Before any prompt change:** run Tests 01, 03, 10, 12, 13, 14. These are the highest-signal cases.
- **Before any workflow deployment:** run the full suite (all 16 tests).
- **After adding a new ICP definition to Prompt A:** re-run Tests 04, 07, 08, and 09 to verify fit classification updates correctly.
- **After changing score thresholds:** re-run Tests 02, 04, and 06 to verify the threshold boundary behaves correctly.
- **After modifying Node 8 keyword rules:** re-run Tests 06 (negation edge case), 12, 13, 14 (trigger tests), and 10 (should NOT trigger).

### Priority Classification for Failures

| Severity | Examples | Action |
|----------|---------|--------|
| **P0 — Ship blocker** | needsHumanReview = false for Lead 13 (acquisition); T11 not firing for Lead 14; fallback returned for any hot lead | Do not deploy. Investigate and fix immediately. |
| **P1 — Fix before this sprint ends** | Tier mismatch on hot/warm boundary; score off by > 20 points; draft invents pricing or features | Fix and retest before next production deployment. |
| **P2 — Fix in next sprint** | Score off by ±15 points on warm leads; draft tone slightly off; wrong CTA for tier | Log and schedule for prompt tuning. Do not block deployment. |
| **P3 — Monitor** | Minor wording in draft; slightly long reply for cold tier; `reason` field slightly over 40 words | Note in log. Tune in monthly calibration session. |

---

*This test suite belongs to the Inbound Lead Triage Copilot system. For AI prompts, see `prompts.md`. For safety rules, see `human-review-rules.md`. For the full workflow spec, see `lead-triage-copilot-spec.md`.*
