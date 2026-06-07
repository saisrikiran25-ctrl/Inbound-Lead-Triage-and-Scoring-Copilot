# Customization Checklist — Inbound Lead Triage Copilot

> **Who this is for:** Anyone adapting this workflow template for their own business.  
> **What this covers:** Every configuration, prompt, and operational decision you need to make before trusting this tool with real leads.

---

## Before You Start

This checklist exists because the Copilot ships as a **general-purpose template** — it will work out of the box, but it will not be optimized for your business until you customize it. A generic ICP means imprecise scoring. A generic brand voice means replies that sound like every other SaaS company. A generic keyword list means review flags that fire too often or not enough.

The more precisely you configure the tool for your specific sales motion, the better it performs. Budget 2–4 hours to complete this checklist properly. Do it once, and you will save that time every week.

---

## Section 1 — Scoring & Tiering Logic

The default scoring rubric is tuned for a typical B2B SaaS inbound motion. If your sales cycle, deal size, or buyer profile differs significantly, the default thresholds will misclassify leads.

### What to define before customizing

Answer these questions first — your answers drive the checklist below:

- What is a realistic deal size for your business? (small = < $5k/yr, mid = $5k–$50k/yr, large = > $50k/yr)
- What does a genuinely qualified lead look like for you? What are the 3 clearest signals?
- What disqualifies a lead immediately, no exceptions?
- How quickly do hot leads need a response to stay warm? (1 hour? Same day?)

### Checklist

**Tier Definitions**

- [ ] **Review the hot tier criteria.** Default: high fit AND (clear buying intent OR strong budget signal). Adjust this definition in `prompts.md` → Prompt A → `HOT LEAD DEFINITION` to match what "hot" actually means for your pipeline. If referrals are particularly important to your business, make referral a tier-elevating signal.
- [ ] **Review the warm tier criteria.** Default: interested, partial fit, missing some qualifying info. If your pipeline is shallow and warm leads convert well, consider lowering the bar slightly and treating warm leads with more urgency.
- [ ] **Review the cold tier criteria.** Default: vague message, low intent, unknown fit. If "just browsing" leads occasionally convert for you (e.g., via a nurture sequence), note this and plan a separate workflow for cold leads rather than deprioritizing them entirely.
- [ ] **Review the disqualified criteria.** Default: spam, student research, job seekers, wrong industry, incoherent message. Add any industries, company types, or geographies that are explicit non-starters for your business. This is the most important customization if you have a narrow ICP.

**Score Thresholds**

- [ ] **Confirm the score 80+ = human review threshold.** If your average deal is large and all hot leads warrant careful attention, consider lowering this to 75. If you have high lead volume and limited review capacity, raise it to 85.
- [ ] **Confirm score bands align with your pipeline stages.** Suggested defaults: 80–100 = hot (immediate priority), 50–79 = warm (follow up within 24h), 20–49 = cold (lightweight touchpoint or nurture), 0–19 = disqualify. Adjust if your conversion data shows different breakpoints.
- [ ] **Decide what score triggers an immediate response SLA.** Pick a number. For example: "Any lead scoring 85+ must receive a reply within 2 hours." Document this in Section 6 of this checklist.

**Fit Criteria**

- [ ] **Define what `fit: high` means for your ICP.** Replace the default (B2B SaaS, 20–500 employees) with your actual target segment. See Section 2 for ICP setup.
- [ ] **Define what `fit: low` automatically means.** List the company types and industries that make a lead a poor fit regardless of how engaged their message is.
- [ ] **Decide how to treat `fit: unknown`.** Default: the AI is conservative and holds score down when fit is unknown. If you prefer to assume fit until proven otherwise, note this and adjust the scoring prompt accordingly.

**Lead Source Weighting**

- [ ] **Confirm referral gets a score bonus.** Default: +5 to +10 points. If referrals are a primary growth channel for you and convert at a significantly higher rate, increase this to +15.
- [ ] **Confirm social leads get slight reduction.** Default: modest penalty for social-sourced leads due to lower average intent. If your LinkedIn or Twitter/X content attracts high-quality leads specifically, remove this penalty.
- [ ] **Add any source-specific rules.** For example: if leads coming from a specific partner's referral link should be auto-elevated, add a note to the scoring prompt.

---

## Section 2 — Business Context & Niche

The scoring prompt in `prompts.md` (Prompt A) contains a commented-out ICP block. This is the single most impactful customization you can make. Without it, the AI's `fit` classification is generic — it cannot know what makes someone a good customer for *you*.

### Checklist

**Ideal Customer Profile (ICP)**

- [ ] **Define your target industry or industries.** Be specific. "Technology" is too broad. "B2B SaaS companies selling to SMBs" or "healthcare staffing agencies with 20–200 employees" is right.
- [ ] **Define your target company size.** Use headcount, ARR, or both. Example: "20–500 employees; or early-stage startups that have raised Series A or later."
- [ ] **Define your target geography.** If you only serve specific countries or regions, list them. If you serve globally, note that — but also note any regions you cannot support (e.g., sanctioned countries, regions without a local entity for billing).
- [ ] **Define your target personas.** Who is the typical buyer? Who is the typical champion (internal advocate)? Who is the blocker? Example: "Buyer: VP of Operations or COO. Champion: Head of Customer Success. Blocker: IT/Legal who controls vendor approvals."
- [ ] **Paste your ICP definition into Prompt A in `prompts.md`.** Use the template block provided in the Maintenance Notes section of that file. Place it immediately after the `FIELD DEFINITIONS` section.

**Disqualifying Criteria**

- [ ] **List industries that are automatic disqualifies.** Examples: direct competitors, consumer apps if you are B2B-only, highly regulated industries you cannot serve (healthcare if you have no BAA, financial services if you have no SOC 2), non-profits if you do not offer discounts.
- [ ] **List company sizes that are automatic disqualifies.** Example: "solo freelancers", "companies with fewer than 5 employees", "Fortune 500 enterprise (we are not enterprise-ready in v1)".
- [ ] **List geographies that are automatic disqualifies.** If you cannot bill or support certain regions, list them explicitly. The AI will disqualify those leads rather than routing them to review.
- [ ] **Add disqualifying criteria to Prompt A.** Append a `DISQUALIFY IMMEDIATELY IF` block beneath the ICP definition.

**Personas and Job Titles**

- [ ] **List the job titles that signal buying authority for your product.** These elevate the score when detected in the message. Examples: "Founder", "CEO", "VP of X", "Head of X", "Director of X", "CTO". Generic titles like "Manager" or "Associate" without department context should remain neutral.
- [ ] **List job titles that are low-authority signals.** Examples for a B2B tool: "Intern", "Student", "Research Assistant", "Journalist". These can be added to the disqualification guidance in the scoring prompt.

**Update Supporting Docs**

- [ ] **Update the example leads in `test-leads.md`** to reflect your actual ICP. Replace the default examples with lead messages similar to what you actually receive. This makes QA testing more meaningful.
- [ ] **Update `human-review-rules.md`** if your business has sensitive topics beyond the defaults (e.g., if "healthcare", "insurance", or "government" are trigger words specific to your compliance situation).

---

## Section 3 — Reply Tone & Playbook

The default draft reply prompt is tuned for a direct, professional B2B voice. If your brand sounds different — more casual, more technical, more formal, more founder-led — the default replies will feel slightly off. Small tone mismatches compound over time and erode trust in the tool.

### Checklist

**Brand Voice**

- [ ] **Describe your brand voice in 3–5 adjectives.** Examples: "Direct, confident, no-fluff." / "Warm, consultative, human." / "Technical, precise, peer-to-peer." Write this down before editing the prompt.
- [ ] **Add a `BRAND VOICE` block to Prompt B in `prompts.md`.** Use the template in the Maintenance Notes section of that file. Place it before the `TONE RULES` section. Include:
  - Words or phrases you never use (e.g., "excited", "thrilled", "leverage", "synergy")
  - Words or phrases you always use (e.g., your product name, your team name, a signature phrase)
  - Sentence length preference (short and punchy, or longer and explanatory)
  - Formality level (first name always, or "Dear + surname" for enterprise?)
- [ ] **Decide whether you use `we` or `I` in outbound emails.** If your company sends from a named founder ("Hi, I'm [Name] from [Company]"), the prompt should use first-person singular. If you send from a team alias, use first-person plural.
- [ ] **Choose a default sign-off.** Replace the `[Your Name]` placeholder with a convention. Example: "Best, {{senderName}}" or "Talk soon, The [Company] Team". If all emails come from the same person, hardcode their name.

**Next Steps & CTAs**

- [ ] **List your actual available next steps.** What can a rep realistically offer a hot lead right now? Common options:
  - Book a 30-minute discovery call (add your Calendly or booking link)
  - View a pre-recorded product demo
  - Receive a PDF overview or case study
  - Start a free trial
  - Request a custom proposal (for enterprise)
- [ ] **Add your booking link or demo link to Prompt B.** In the `TONE RULES → hot + high fit` section, replace the generic "Are you free for a 30-minute call?" CTA with your actual Calendly, Cal.com, or Hubspot meeting link. Example: "You can grab a slot here: [your link]"
- [ ] **Define the default next step for each tier.** Add a `DEFAULT NEXT STEPS` block to Prompt B. Example:
  - hot: "Book a discovery call this week. Link: [calendly link]"
  - warm: "Send the overview PDF and invite them to reply with questions."
  - cold: "Add to nurture sequence. Reply with a one-liner and a resource link."
  - disqualified: "No action. Archive."
- [ ] **Review the word count limits.** Default: 60–180 words for most tiers, up to 200 for hot. Adjust if your team has a house style (e.g., ultra-short replies under 100 words, or longer consultative replies for an enterprise motion).

---

## Section 4 — Integrations

The v1 Copilot is self-contained — it receives a lead, processes it, and returns a response. It does not write to any external system. These integrations are optional enhancements you can add to the n8n workflow after v1 is stable.

### CRM Integration

- [ ] **Decide which CRM to connect.** Options with native n8n nodes: HubSpot, Pipedrive, Salesforce, Zoho CRM, Airtable (semi-CRM).
- [ ] **Map the response fields to your CRM's lead object.** Decide which fields to write:
  - `tier` → Lead Stage or custom field
  - `score` → Lead Score
  - `fit` → Custom property
  - `needshumanreview` → Task trigger or internal note
  - `reason` → Internal note / activity log
- [ ] **Add a CRM node after Node 9 (Final Response) and before Node 10 (Respond to Webhook).** Use the n8n HubSpot/Pipedrive node to create or update a contact with the scored lead data.
- [ ] **Set up deduplication logic.** Before creating a new contact, check if the email already exists in your CRM. Most CRM nodes support an "upsert" mode.

### Slack Notifications

- [ ] **Decide which lead categories should alert Slack.** Recommendation: hot leads and any lead where `needshumanreview === true`.
- [ ] **Create a dedicated Slack channel.** Example: `#leads-hot` or `#inbound-alerts`. Avoid posting to a general channel — it creates noise.
- [ ] **Add a Slack node after Node 9 with a conditional.** Use an n8n IF node: if `tier === "hot"` OR `needshumanreview === true`, send a Slack message. Format the message to include: lead name, company, tier, score, and a short excerpt of the draft reply.
- [ ] **Include a deep link in the Slack message (optional).** If you log leads to a CRM or Airtable, include the direct URL to the lead record so the rep can open it in one click from Slack.

### Email Notifications

- [ ] **Decide if you want an email alert for hot leads.** Useful if your team does not monitor Slack in real time.
- [ ] **Add an n8n Gmail or SMTP node** triggered on the same hot/review condition as the Slack node. Send to the rep or founder's inbox with the lead details and draft in the email body.
- [ ] **Avoid double-alerting.** If you enable both Slack and email alerts, make sure they serve different purposes (e.g., Slack for speed, email for documentation) or different audiences.

### Lead Logging (Sheets / Notion / Airtable)

- [ ] **Choose a logging destination.** Google Sheets is the lowest-friction option for v1. Airtable gives you richer views. Notion works if your team lives there.
- [ ] **Define the columns to log.** Recommended minimum: timestamp, lead name, company, email, lead source, tier, score, fit, urgency, `needshumanreview`, reason, nextstep.
- [ ] **Add a Google Sheets or Airtable node after Node 9.** Append a new row per lead. This creates an audit trail and a dataset for calibration over time.
- [ ] **Set up a weekly review ritual.** Once you have 20–30 leads logged, review them as a team: are the tier classifications accurate? Are any leads mis-scored? Use this to tune the prompts.

---

## Section 5 — Thresholds for Automation vs Manual Review

One of the most important decisions you will make is which leads get heavy attention and which get minimal handling. This is a people-and-process decision, not just a tool configuration.

### Checklist

**Define Your Review Policy**

- [ ] **Decide which tiers always require the rep to read the full draft before sending.** Recommended: hot and any lead where `needshumanreview === true`. Write this down as a team policy, not just a personal habit.
- [ ] **Decide which tiers can be sent with a quick skim.** Recommended: warm leads with `needshumanreview === false`. A 30-second check is enough.
- [ ] **Decide which tiers can be handled without reading the draft at all.** Recommended: cold leads — the rep may choose to send or skip, but the draft is low-stakes either way.
- [ ] **Decide what to do with disqualified leads.** Options: a) send the AI's gracious decline, b) archive with no reply, c) add to a re-engagement list for later. Pick one and make it a default policy.

**Define Internal SLAs**

Write these down and share with your team. Without an SLA, "review required" leads sit in a queue indefinitely.

- [ ] **Hot leads:** Maximum response time = ______ (recommended: 2 hours during business hours)
- [ ] **Warm leads with review flag:** Maximum response time = ______ (recommended: same business day)
- [ ] **Warm leads without review flag:** Maximum response time = ______ (recommended: within 24 hours)
- [ ] **Cold leads:** Maximum response time = ______ (recommended: within 48 hours, or batch once per week)
- [ ] **Disqualified leads:** Maximum response time = ______ (recommended: batch once per week, or no reply)

**Define Escalation Paths**

- [ ] **Who handles partnership inquiries?** Default: founder or BD lead. Add their name/Slack handle to your internal policy doc.
- [ ] **Who handles M&A / acquisition inquiries?** Default: founding team only. Never a sales rep.
- [ ] **Who handles RFPs?** Default: whoever owns commercial proposals (sales lead, RevOps, or founder).
- [ ] **Who handles legal or compliance topics?** Default: whoever owns your legal/compliance function, or your legal counsel.
- [ ] **Set up a forwarding convention.** Agree on how escalations are communicated. Example: "Forward the Copilot output via email to founders@[company].com with subject line: [ESCALATION] Lead Triage — [lead name]".

---

## Section 6 — Deployment & Security

The default setup is optimized for ease of use, not production hardening. Before sharing the Copilot URL with your team or embedding it in a client-facing workflow, complete these steps.

### Checklist

**HTTPS and Domain**

- [ ] **Serve `index.html` over HTTPS.** Do not run in production over plain HTTP or directly from `file://`. Use Netlify, Vercel, GitHub Pages, Cloudflare Pages, or any static host that provides HTTPS automatically.
- [ ] **Use a custom subdomain if sharing internally.** Example: `leads.yourcompany.com` or `copilot.internal.yourcompany.com`. This makes it easier to remember and more trustworthy-looking than a random Netlify URL.

**n8n Webhook CORS**

- [ ] **Change the CORS setting in Node 1 (Webhook) from `*` to your frontend domain.** Open the Webhook node → Options → Allowed Origins. Set this to exactly the domain where your `index.html` is hosted. Example: `https://leads.yourcompany.com`. This prevents any other website from calling your workflow.
- [ ] **Confirm the CORS change does not break your frontend.** After updating, reload the Copilot and submit a test lead. If you get a CORS error, double-check that the domain matches exactly (including `https://`, without a trailing slash).

**n8n Access Control**

- [ ] **Set a webhook authentication token (optional but recommended).** In n8n, you can add a header authentication requirement to your webhook. Add a secret token to the webhook node, then pass it from `index.html` in the request headers. This prevents anyone who discovers your webhook URL from calling it directly.
- [ ] **Restrict access to your n8n instance.** If your n8n is self-hosted, ensure it is not publicly accessible without authentication. Use n8n's built-in basic auth or put it behind a reverse proxy with access control (Nginx + Cloudflare Access, for example).
- [ ] **Set up n8n error alerting.** In n8n → Settings → Error Workflow, configure an error workflow that notifies you (via email or Slack) if the Triage workflow crashes. This is important for production — silent failures mean leads are lost.

**Frontend Access Control**

- [ ] **Decide who should have access to the Copilot.** Is it internal-only? If yes, do not publish the URL publicly.
- [ ] **Gate access using one of:** Cloudflare Access (zero-config SSO, free tier available), a basic HTTP auth layer (Nginx or Caddy), or a simple password page prepended to `index.html` (lowest security, but better than nothing).
- [ ] **Remove the Copilot from public search engines.** Add `<meta name="robots" content="noindex, nofollow">` to the `<head>` of `index.html` if the tool is internal-only.

**API Key Security**

- [ ] **Rotate your OpenRouter API key before going live.** If you tested with a key in a shared or public environment, generate a fresh one.
- [ ] **Set a spending limit on your OpenRouter API key.** Prevent runaway costs if the webhook URL is ever discovered. Most providers allow per-key rate limits or monthly spending caps.
- [ ] **Store the API key only in n8n credentials.** Never put the API key in `index.html`, a public repo, or any client-side code.

---

## Section 7 — Final "Go-Live" Checklist

Complete every item on this list before treating the Copilot as production-ready. This is your sign-off checklist.

**Configuration**

- [ ] 1. The `CONFIG.WEBHOOK_URL` in `index.html` points to the Production Webhook URL (not the n8n test URL)
- [ ] 2. The n8n workflow is set to **Active** (not in test/draft mode)
- [ ] 3. Both AI nodes (AI Lead Scoring and AI Draft Reply) have the `OpenRouter API Key` credential attached
- [ ] 4. The ICP definition has been added to Prompt A in `prompts.md` and pasted into the n8n AI Lead Scoring node
- [ ] 5. The brand voice and CTA (including booking link) have been added to Prompt B and pasted into the n8n AI Draft Reply node

**Security**

- [ ] 6. The Webhook node CORS is restricted to your frontend domain (not `*`)
- [ ] 7. `index.html` is served over HTTPS from a static host
- [ ] 8. Access to the Copilot URL is restricted to authorized team members
- [ ] 9. Your OpenRouter API key has a spending cap configured

**Testing**

- [ ] 10. At least one hot lead test case from `test-leads.md` has been run end-to-end and produced correct tier, score, and a review flag
- [ ] 11. At least one disqualified lead test case has been run and produced no unnecessary review flag
- [ ] 12. The copy-to-clipboard button has been tested on the browser and device your team will actually use
- [ ] 13. The error state has been tested (temporarily set `WEBHOOK_URL` to an invalid URL, confirm the error banner appears and Retry works)
- [ ] 14. The layout has been tested on a mobile screen (≤ 375px wide)

**Operations**

- [ ] 15. Your team's internal SLAs have been written down and shared (hot = respond within X hours, warm = within Y hours, etc.)

---

## After Go-Live

This checklist is a starting point, not a destination. The Copilot improves with use. Plan for two ongoing rituals:

**Weekly lead log review (15 minutes)**  
Scan the leads you processed that week. Note any that were mis-tiered, mis-scored, or produced a draft that felt off. Accumulate these observations until you have enough to make a meaningful prompt update.

**Monthly calibration session (30–60 minutes)**  
Review your logged leads and outcomes. Which hot leads converted? Which warm leads went cold? Which disqualified leads turned out to be real? Use this data to tune your ICP definition, score thresholds, and keyword triggers. Test any prompt changes against `test-leads.md` before deploying.

The goal is a Copilot that knows your business as well as your best salesperson — and gets there through iteration, not through a perfect first configuration.

---

*This checklist is part of the Inbound Lead Triage Copilot system. For the workflow spec, see `lead-triage-copilot-spec.md`. For AI prompts, see `prompts.md`. For safety rules, see `human-review-rules.md`. For test scenarios, see `test-leads.md`.*
