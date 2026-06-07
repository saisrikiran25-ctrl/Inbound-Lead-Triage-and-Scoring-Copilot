# Human Review Rules — Inbound Lead Triage Copilot

> **Document type:** Safety & Operations Guide  
> **Audience:** Sales reps, founders, RevOps — anyone using or configuring the Copilot  
> **Last updated:** June 2026

---

## 1. Core Principle

> **AI drafts. Human decides. Nothing is sent automatically.**

The Inbound Lead Triage Copilot is a prioritization and drafting tool, not a sales autopilot. It scores leads to help you focus your attention and drafts first replies to save you time — but it does not send anything, schedule anything, or commit you to anything.

Every output the Copilot produces is a **recommendation**. You are always the final decision-maker.

### Why this matters

AI language models are extremely good at pattern recognition and text generation. They are not good at:

- Understanding the full context of your relationships, reputation, and pipeline
- Knowing when a lead is connected to a current customer, investor, or partner
- Detecting when a message is from someone important who used an unusual email
- Recognizing regulatory or legal nuance that could affect how you respond
- Knowing your current pricing, availability, or capacity

A draft sent too quickly to the wrong lead — a high-stakes enterprise prospect, a potential acquirer, a referred investor connection — can cause real damage. The human review layer exists to catch those moments before they happen.

**The review flag is not a failure mode. It is a feature.**

When the Copilot flags a lead for review, it is doing exactly what it was designed to do: escalating judgment to the person best positioned to make it.

---

## 2. Deterministic Review Triggers (Always-On Rules)

These rules are **hard-coded** in the n8n workflow (Node 8 — Human Review Override). They run after the AI has produced its recommendation and they always win. Even if the AI sets `needshumanreview = false`, these rules will flip it to `true` when any condition is met.

There is no way to suppress these rules at the prompt level. They are the safety net under the AI, not part of it.

### Trigger Table

| # | Trigger Condition | Reason | Example Scenario |
|---|-------------------|--------|-----------------|
| **T1** | `tier === "hot"` | Hot leads represent your highest-value pipeline. A mis-toned reply or premature commitment can cost a deal. Every hot lead deserves a human read before outreach. | A Series B-funded SaaS company referred by an existing customer asks for a pilot proposal. The AI drafts a great reply — but a human should verify the offer and CTA before sending. |
| **T2** | `score >= 80` | A score of 80 or above indicates strong qualifying signals regardless of the tier label. The numeric threshold catches high-quality leads the tier enum might slightly underclass. | A lead scores 83 but was tier-classified as warm due to a missing timeline. Human reviews and sees they have budget approved and moves them to a call immediately. |
| **T3** | `urgency === "high"` | High-urgency leads have live pain or an imminent deadline. Responding incorrectly — or too slowly after the flag — matters more than with any other lead. | A company says their current tool is down and they have a product launch in 10 days. The rep sees the flag, calls immediately instead of emailing, and closes a deal in 48 hours. |
| **T4** | Message contains: `"investment"` or `"investor"` | Investment inquiries may involve legal implications, NDA requirements, or reputational exposure. These require founder-level judgment, not a sales rep. | "We're a VC fund evaluating your space. We'd like to discuss your growth trajectory and unit economics." This is not a sales lead — it needs the founder's attention. |
| **T5** | Message contains: `"acquisition"` or `"acquihire"` | Any M&A inquiry must go immediately to leadership and likely legal. A sales rep should never respond to acquisition interest on their own. | "We're exploring strategic acquisitions in your space. Would your team be open to a preliminary conversation?" |
| **T6** | Message contains: `"RFP"` or `"RFQ"` | Formal procurement processes (Request for Proposal / Request for Quotation) require structured responses, pricing authority, and often legal review. A generic draft is inappropriate. | "We are issuing an RFP for a vendor in Q3. Please confirm if you'd like to participate and I will send the documentation." |
| **T7** | Message contains: `"proposal"` | When a lead is already asking for a formal proposal, the rep must tailor it manually. An AI draft cannot produce a real proposal and should not imply one is coming. | "We've reviewed your website and would like to see a formal proposal with pricing for a team of 200." |
| **T8** | Message contains: `"partnership"` or `"reseller"` or `"affiliate"` | Partnership inquiries involve commercial terms, rev-share agreements, and integration commitments. They require someone with authority over those decisions. | "We'd like to discuss a white-label partnership. Our platform reaches 40,000 SMBs." |
| **T9** | Message contains: `"funding"` or `"venture"` or `"capital"` | Similar to investment triggers — may signal a VC, LP, or strategic investor reaching out under a cover inquiry. Needs leadership eyes. | "We're a growth fund with a portfolio of HR tech companies. We'd love to connect and learn more about your roadmap." |
| **T10** | Message contains: `"enterprise deal"` or `"enterprise agreement"` | Enterprise-level commercial terms almost always require custom contracts, procurement workflows, and multi-stakeholder sign-off. Not appropriate for an AI-drafted reply. | "We're ready to move forward with an enterprise agreement for 1,200 seats across 4 regions." |
| **T11** | `tier === "disqualified"` AND message contains any of: `"budget"`, `"pricing"`, `"demo"`, `"subscription"`, `"pilot"`, `"proof of concept"` | The AI may have misclassified a real buyer as spam or non-ICP. If they are mentioning commercial terms, they may have genuine intent. A human verifies before the lead is abandoned. | A message looks like a template but includes "We have $30k budgeted for this quarter." The AI disqualifies it. A human reviewer recognizes a real opportunity and re-routes. |
| **T12** | `opportunityType === "partnership"` | Classified partnership opportunities carry the same concerns as T8 — commercial authority and legal review needed. | Lead's message is classified as partnership even if the word itself wasn't used, based on the AI's analysis of the context. |

### How These Rules Are Applied

These rules run sequentially in Node 8 of the n8n workflow. Each triggered rule:

1. Sets `needshumanreview = true` (regardless of prior value)
2. Appends a plain-English explanation to the `reviewreason` field

If multiple rules trigger, all reasons are concatenated. The frontend does not currently display `reviewreason` to the user — it is available in the n8n execution log for audit purposes and can be surfaced in v2.

---

## 3. AI-Triggered Review (Soft Rules)

In addition to the deterministic rules above, the AI model itself is instructed to set `needshumanreview = true` under certain conditions it detects in the lead's message or its own confidence level.

These are called **soft rules** because they originate inside the AI — they are not hard-coded in the workflow. They represent the AI's best attempt to recognize situations where it knows its output should be validated.

### When the AI Sets Its Own Review Flag

| Situation | What the AI Detects | Why It Flags |
|-----------|---------------------|-------------|
| **Model uncertainty** | The lead's message is ambiguous, contradictory, or uses language the model cannot confidently interpret | The model hedges on the draft and flags rather than guess incorrectly |
| **Missing key information** | Business type, company, and budget signal are all absent | Without ICP signals, the model cannot reliably assess fit — it defers to human judgment |
| **Legal or compliance topics** | Message mentions GDPR, CCPA, SOC 2, HIPAA, data processing agreements, security audits | These topics require verified, legally accurate responses — not AI-generated text |
| **Large contract values mentioned** | Lead mentions specific large numbers: "500 seats", "$200k budget", "company-wide rollout" | High commercial stakes warrant human verification of the reply's tone and commitments |
| **Non-standard inquiry** | The message doesn't fit any recognizable lead pattern — unusual industry, atypical request, foreign language | The model cannot confidently apply its scoring rubric and says so |
| **Competitive mentions** | Lead names a specific competitor they are leaving or evaluating | Competitive positioning requires a rep's judgment, not a generic draft |
| **Explicit urgency from the lead** | Lead says "we need an answer today", "our board meets Friday", "we're signing next week" | Time pressure means the rep needs to know immediately, not read a draft later |

### How Soft Rules Interact With Deterministic Rules

Soft and deterministic rules are **additive**. Both can set `needshumanreview = true` independently.

```
AI produces draft → AI applies soft rules → Workflow applies deterministic rules
                                                          │
                              needshumanreview = false ───┤
                              (AI is confident, no      │
                               hard triggers)           │
                                                          │
                              needshumanreview = true  ───┘
                              (either the AI flagged it,
                               the deterministic rules caught it,
                               or both)
```

**The AI can never override a deterministic rule.** If a deterministic rule fires, the review flag is true — period. The AI's recommendation is irrelevant to that final value.

**The AI can flag leads the deterministic rules miss.** For example, a warm lead with a score of 72 that mentions HIPAA compliance will be flagged by the AI's soft rules even though no hard-coded trigger fires.

---

## 4. Review UX — What You See and What To Do

### What the Review Flag Looks Like

When `needshumanreview === true`, the output panel displays a prominent **amber banner** at the very top of the results — above all scoring cards, above the draft reply, above everything else.

```
┌─────────────────────────────────────────────────────────────┐
│  ⚠  HUMAN REVIEW REQUIRED                                   │
│     Do not send this draft without human approval. This     │
│     lead has been flagged for manual review before any      │
│     action is taken.                                        │
└─────────────────────────────────────────────────────────────┘
```

The banner is amber/orange — a color associated with caution, not emergency. It is not a red stop sign. It means: **slow down, read carefully, then decide.**

The draft reply, next step, and all scoring information are still shown in full. The flag does not hide anything. It asks you to look before you act.

### There Is No Send Button

In v1 of the Copilot, there is no "Send" button at all — for any lead, flagged or not. You copy the draft using the **Copy reply** button and paste it into your own email client or CRM. This is deliberate. The Copilot is a drafting tool. You own the send action entirely.

### Step-by-Step: What To Do When a Lead Is Flagged

When you see the amber Human Review Required banner, follow this sequence:

**Step 1 — Read the tier, score, and reason first**  
Before reading the draft, understand why the lead scored the way it did. The Internal Summary card gives you the AI's scoring rationale in plain English. This is your context.

**Step 2 — Read the full draft reply carefully**  
Read every sentence. Ask yourself:
- Does this accurately reflect what they asked?
- Is the tone right for who this person likely is?
- Does it make any promise or implication I'm not comfortable with?
- Is there anything I know about this company, person, or relationship that the AI doesn't?

**Step 3 — Check the Next Step card**  
The Next Step is the internal action the AI recommends. For hot leads, this is usually "book a call" or "respond within the hour." Make sure the urgency matches how you are actually going to prioritize this.

**Step 4 — Edit before you copy**  
Open a text editor or your email client. Paste the draft. Edit anything that doesn't feel right. The draft is a starting point — it is not a finished product. Most hot-lead replies will need at least one or two personalization edits before sending.

**Step 5 — Decide: send, modify, escalate, or discard**  
You have four choices:
- **Send as-is** — if the draft is accurate and the tone is right
- **Modify and send** — most common for flagged leads
- **Escalate** — forward to a founder, manager, or legal if the trigger reason warrants it (M&A inquiries, RFPs, legal topics)
- **Discard** — if the lead is not what it appears after human review

**Step 6 — Log the outcome (recommended)**  
In v1 there is no built-in logging. Use your CRM or a simple spreadsheet to note: lead name, tier, whether you sent a reply, and what happened. Over time, this teaches you where the AI's scoring is accurate and where it needs tuning.

---

## 5. Examples

The following examples show how the review system works across different lead types. Each example includes the lead's message, the expected AI output, and whether review is required — and why.

---

### Example 1 — Hot Lead, Multiple Triggers

**Lead input:**
> *Name:* Daniel Choi  
> *Company:* Vertex Operations  
> *Source:* Referral  
> *Budget signal:* Series A, evaluating vendors this quarter  
> *Message:* "We were referred by Mike at Cloudbase. We're a 60-person operations SaaS company and we're looking to replace our current tool — our VP of Ops has approved budget and we want to move to a pilot by end of month."

**Expected output:**

| Field | Value |
|-------|-------|
| Tier | `hot` |
| Score | `91` |
| Fit | `high` |
| Urgency | `high` |
| `needshumanreview` | `true` |

**Why review is required:**  
Three deterministic rules fire simultaneously: **T1** (tier = hot), **T2** (score ≥ 80), and **T3** (urgency = high). Even if the AI had set `needshumanreview = false` — which it would not — all three would independently override it.

**What the rep should do:**  
Read the draft, confirm it references the referral source by name, and add any personal detail you know about Cloudbase or Mike. This lead deserves a response within the hour. Do not batch it with your end-of-day email review.

---

### Example 2 — Warm Lead, No Review Required

**Lead input:**
> *Name:* Priya Mehta  
> *Company:* Greenfield Consulting  
> *Source:* Website  
> *Budget signal:* (empty)  
> *Message:* "Hi, I came across your product while researching options for a client project. We're a small consulting firm and I'm evaluating a few tools. Could you send me more information about your pricing and features?"

**Expected output:**

| Field | Value |
|-------|-------|
| Tier | `warm` |
| Score | `55` |
| Fit | `medium` |
| Urgency | `low` |
| `needshumanreview` | `false` |

**Why review is not required:**  
No deterministic rules fire. Score is 55 (below the 80 threshold). Tier is warm, not hot. No sensitive keywords appear. The AI is reasonably confident the draft is appropriate — a polite, informational response with a gentle CTA.

**What the rep should do:**  
Review the draft quickly, confirm it links to the right pricing page or resource, and send. This is exactly the category of lead the Copilot is designed to handle with minimal friction.

---

### Example 3 — Disqualified Lead With Buying Signals (Edge Case)

**Lead input:**
> *Name:* enquiries@outsource-biz.net  
> *Company:* (empty)  
> *Source:* Email  
> *Budget signal:* (empty)  
> *Message:* "Hello, I am business owner looking for software solutions for my company. We have budget for this quarter and would like to arrange a demo. Please contact me."

**Expected output:**

| Field | Value |
|-------|-------|
| Tier | `disqualified` |
| Score | `14` |
| Fit | `unknown` |
| Urgency | `low` |
| `needshumanreview` | `true` |

**Why review is required:**  
The AI correctly identifies this as likely spam or mass outreach — no company, generic email, templated phrasing — and sets tier = disqualified. However, deterministic rule **T11** fires because the message contains both `"budget"` and `"demo"`. These are genuine buying signals. The AI's disqualification may be wrong.

**What the rep should do:**  
Look at the email domain and message pattern. If it is clearly a spam template, archive and move on. If the domain is a real company, reply with a brief qualifying question: "Happy to arrange a demo — could you tell me a bit more about your team and what you're looking to solve?" Do not send the AI's disqualified-lead draft.

---

### Example 4 — Partnership Inquiry, Hard Trigger

**Lead input:**
> *Name:* Laura Vasquez  
> *Company:* NovaDist Technologies  
> *Source:* Social  
> *Budget signal:* (empty)  
> *Message:* "Hi, I'm the Director of Partnerships at NovaDist. We have a distribution network reaching 5,000 SMBs and we're exploring reseller and white-label partnership opportunities with tools like yours. Would love to set up a call."

**Expected output:**

| Field | Value |
|-------|-------|
| Tier | `warm` |
| Score | `72` |
| Fit | `medium` |
| Urgency | `medium` |
| `needshumanreview` | `true` |

**Why review is required:**  
Deterministic rules **T8** (message contains `"reseller"` and `"partnership"`) and **T12** (`opportunityType === "partnership"`) both fire. Even though the score is 72 and would not otherwise trigger review, the commercial nature of this inquiry demands human judgment.

**What the rep should do:**  
Do not use the AI draft at all — it was written for a sales prospect, not a partnership inquiry. Escalate to the founder or whoever owns business development. Write a fresh, custom reply acknowledging the partnership interest and proposing a business development call, not a product demo.

---

### Example 5 — Cold Lead, No Review Required

**Lead input:**
> *Name:* Tom Eriksson  
> *Company:* (empty)  
> *Source:* Social  
> *Budget signal:* (empty)  
> *Message:* "Hey saw your post on LinkedIn, looks interesting. What do you guys do exactly?"

**Expected output:**

| Field | Value |
|-------|-------|
| Tier | `cold` |
| Score | `22` |
| Fit | `unknown` |
| Urgency | `low` |
| `needshumanreview` | `false` |

**Why review is not required:**  
No deterministic triggers fire. Score is 22. No sensitive keywords. The AI is confident the draft is a short, polite overview reply with a soft CTA. This is low-stakes — even if the draft is imperfect, the consequences are minimal.

**What the rep should do:**  
Glance at the draft. If it looks right, copy and send. This is the lowest-effort, lowest-risk category. Spend 30 seconds on it maximum.

---

### Example 6 — Acquisition Inquiry, Immediate Escalation

**Lead input:**
> *Name:* James Holloway  
> *Company:* Meridian Capital Ventures  
> *Source:* Email  
> *Budget signal:* (empty)  
> *Message:* "Hi, I'm a principal at Meridian Capital. We've been tracking your growth and are exploring potential acquisition opportunities in your space. We believe there may be a strategic fit. Would the founding team be open to a preliminary conversation?"

**Expected output:**

| Field | Value |
|-------|-------|
| Tier | `hot` |
| Score | `88` |
| Fit | `high` |
| Urgency | `high` |
| `needshumanreview` | `true` |

**Why review is required:**  
This is the most critical case in the entire system. Deterministic rules **T1** (tier = hot), **T2** (score ≥ 80), **T3** (urgency = high), **T5** (message contains `"acquisition"`), and **T4** (message contains `"investor"` context) all fire. Every major trigger in the system activates simultaneously.

**What the rep should do:**  
Do not touch the AI draft. Do not respond on your own. Forward this entire lead — message, tier, score, and the full Copilot output — to the founder immediately. This is a leadership conversation, not a sales conversation. The Copilot has done its job: it caught the lead, classified it correctly, and escalated it. A human takes it from here.

---

## Summary: When To Override the AI's Review Recommendation

The following table summarizes when you should trust, override, or escalate the AI's output:

| Situation | AI Says | Hard Rules Fire | Recommended Action |
|-----------|---------|-----------------|--------------------|
| Clear hot lead, strong signals | `needshumanreview: true` | Yes (T1, T2) | Read carefully, edit lightly, send |
| Warm lead, good draft | `needshumanreview: false` | No | Spot-check and send |
| Cold lead, generic inquiry | `needshumanreview: false` | No | Send or skip |
| Partnership inquiry | `needshumanreview: true` | Yes (T8, T12) | Escalate to BD/founder |
| M&A / acquisition inquiry | `needshumanreview: true` | Yes (T5) | Escalate to founder immediately |
| Disqualified + buying signals | `needshumanreview: true` | Yes (T11) | Verify manually before discarding |
| RFP received | `needshumanreview: true` | Yes (T6) | Escalate to sales lead |
| AI uncertain, low score | `needshumanreview: true` | No | Use judgment; treat as cold |
| Legal/compliance topics | `needshumanreview: true` | No (soft rule) | Escalate or draft manually |

---

## A Note on Trust and Calibration

The human review system is designed to be **over-cautious**, not perfectly calibrated. In v1, it will flag more leads than strictly necessary. That is intentional.

As you use the tool, you will develop a sense of which triggers are reliable and which fire too often for your specific lead mix. Use that feedback to:

1. Adjust the keyword lists in Node 8 (removing false-positive triggers for your industry)
2. Tune the score threshold if 80 is too low or too high for your pipeline
3. Update `prompts.md` with a more specific ICP definition to improve the AI's `fit` classification

Every calibration change should be tested against the scenarios in `test-leads.md` before deploying to production.

**The goal is not zero review flags. The goal is zero surprises.**

---

*This document is part of the Inbound Lead Triage Copilot system. For the workflow spec, see `lead-triage-copilot-spec.md`. For AI prompts, see `prompts.md`. For test scenarios, see `test-leads.md`.*
