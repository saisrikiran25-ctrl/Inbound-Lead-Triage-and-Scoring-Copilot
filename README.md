# Inbound Lead Triage Copilot

**AI-powered lead scoring and reply drafting — with humans firmly in the loop.**

You paste in a lead's details. The Copilot classifies it, scores it, writes a draft reply, and tells you exactly what to do next. Nothing is sent automatically. You stay in control.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Built with n8n](https://img.shields.io/badge/Workflow-n8n-orange.svg)](https://n8n.io)
[![No build required](https://img.shields.io/badge/Frontend-No%20Build%20Required-green.svg)]()

---

## What It Does

- **Takes any inbound lead** — paste in a name, email, company, lead source, budget signal, and message. That's it.
- **Classifies and scores the lead** in seconds: tier (hot / warm / cold / disqualified), numeric score (0–100), fit rating, urgency level, and opportunity type.
- **Drafts a first reply** in the right tone for that tier — direct and proactive for hot leads, polite and brief for cold ones.
- **Recommends an internal next step** — a short action item for the rep or founder (e.g., "Book a discovery call this week. Refer to the onboarding case study.").
- **Flags leads for human review** using both AI judgment and deterministic hard-coded rules — hot leads, acquisition inquiries, RFPs, and high-intent keywords always require a human read before anything goes out.

---

## Architecture

```
Browser (index.html)
      │
      │  POST /webhook/lead-triage-copilot
      │  { leadname, company, email, leadsource,
      │    businessType, budgetSignal, message }
      ▼
n8n Workflow (10 nodes)
  ├── Normalize Input
  ├── AI Lead Scoring  ──► OpenRouter / LLM
  ├── Parse Lead Scoring
  ├── Merge Context
  ├── AI Draft Reply   ──► OpenRouter / LLM
  ├── Parse Draft Reply
  ├── Human Review Override (deterministic rules)
  ├── Final Response
  └── Respond to Webhook
      │
      │  200 OK
      │  { tier, score, fit, urgency, opportunityType,
      │    reason, draftreply, nextstep, needshumanreview }
      ▼
Browser renders results
```

---

## Screenshots

> 📸 _Screenshots coming soon. Drop your own here after setup._

| State | Description |
|-------|-------------|
| `[input-panel.png]` | Two-column layout — lead form on the left |
| `[loading-state.png]` | Animated scanner bar with step labels |
| `[results-hot.png]` | Hot lead result with amber Human Review banner |
| `[results-warm.png]` | Warm lead result — no banner, draft ready to copy |
| `[mobile-view.png]` | Single-column mobile layout |

---

## Tech Stack

| Layer | Technology | Why |
|-------|-----------|-----|
| Frontend | HTML + Vanilla CSS + Vanilla JS | Zero build step. Opens as a static file or deploys anywhere. |
| Workflow | n8n (self-hosted or cloud) | Visual automation with HTTP nodes, code nodes, and webhook trigger. |
| LLM | OpenRouter (any OpenAI-compatible API) | Swap models without changing the workflow. Defaults to `gpt-4o-mini`. |
| Fonts | IBM Plex Sans + IBM Plex Mono (Google Fonts) | Clean, professional, no setup. |
| Hosting | Netlify / Vercel / GitHub Pages / `file://` | Any static host. No server required. |

---

## Getting Started

**Estimated setup time: 30–60 minutes.**

### Prerequisites

- [ ] An **n8n** account — [n8n.io](https://n8n.io) (cloud) or self-hosted via Docker
- [ ] An **OpenRouter** API key — [openrouter.ai](https://openrouter.ai) (free tier available; pay-per-token)
- [ ] A text editor to edit `index.html`
- [ ] Optionally: a static host (Netlify, Vercel, GitHub Pages) for sharing with your team

> **Using a different LLM?** The workflow calls any OpenAI-compatible endpoint. Swap the URL in Nodes 3 and 6 to point to Groq, Together AI, Anthropic (via their OpenAI-compatible layer), or your own self-hosted model.

---

### Step 1 — Import the n8n Workflow

1. Open your n8n instance.
2. Click **Workflows** in the left sidebar → **Import from File**.
3. Select `n8n-workflow.json` from this project folder.
4. The 10-node workflow loads fully wired and ready to configure.

> If you see a "credentials missing" warning — that's expected. You'll connect them in Step 2.

---

### Step 2 — Configure the LLM Credential

1. In n8n, go to **Settings → Credentials → New Credential**.
2. Select type: **HTTP Header Auth**.
3. Name it exactly: `OpenRouter API Key` _(the workflow references this name)_.
4. **Header Name:** `Authorization`
5. **Header Value:** `Bearer sk-or-v1-YOUR_KEY_HERE`
6. Click **Save**.
7. Open the **AI Lead Scoring** node → Credentials → select `OpenRouter API Key`.
8. Repeat for the **AI Draft Reply** node.

> **OpenRouter free tier:** The default model (`openai/gpt-4o-mini`) is cheap — roughly $0.002 per lead processed. To use a better model for higher-quality drafts, change the `"model"` field in both HTTP Request nodes to `anthropic/claude-3.5-sonnet` or `openai/gpt-4o`.

---

### Step 3 — Paste the AI Prompts

The scoring and drafting prompts are stored in `prompts.md` — they're not baked into the workflow JSON to make them easy to edit.

1. Open `prompts.md` and copy the full content of **Prompt A** (the code block under "Lead Scoring System Message").
2. In n8n, open the **AI Lead Scoring** node.
3. Find the `messages` array in the request body → the first object with `"role": "system"`.
4. Replace the `"content"` value with the Prompt A text.
5. Repeat with **Prompt B** (Reply Drafting) → **AI Draft Reply** node.

> **Tip:** The prompts in `prompts.md` include a commented-out ICP block. Fill in your own Ideal Customer Profile before pasting — it's the single most impactful customization you can make. See [Configuration](#configuration) below.

---

### Step 4 — Get Your Production Webhook URL

1. In the **Webhook** node, click **Copy Production URL**.
2. The URL looks like: `https://your-n8n.app.n8n.cloud/webhook/lead-triage-copilot`
3. Keep this URL handy — you'll paste it in the next step.

> ⚠️ **Use the Production URL, not the Test URL.** The Test URL only works when you manually trigger a test run inside n8n. The Production URL works 24/7 once the workflow is Active.

---

### Step 5 — Set the Webhook URL in the Frontend

1. Open `index.html` in any text editor.
2. Near the top of the `<script>` block, find:

```js
// Replace WEBHOOK_URL with your n8n production webhook URL before deploying.
const CONFIG = {
  WEBHOOK_URL: "YOUR_N8N_WEBHOOK_URL_HERE",
  REQUEST_TIMEOUT_MS: 30000
};
```

3. Replace `"YOUR_N8N_WEBHOOK_URL_HERE"` with the URL from Step 4.
4. Save the file.

---

### Step 6 — Activate the Workflow

1. In the n8n workflow editor, click the **Active** toggle in the top-right corner.
2. The toggle turns blue. The workflow is now live.
3. The webhook is now accepting POST requests.

> If you forget this step, every request from the frontend will return a 404. It's the most common setup mistake.

---

### Step 7 — Open or Deploy the Frontend

**Local (quickest):**
Double-click `index.html` or open it in your browser via `file://`. It works immediately.

> Note: clipboard copy requires HTTPS or `localhost`. On `file://`, the `execCommand` fallback is used — still works, just slightly less elegant.

**Netlify (recommended for sharing with your team):**

```bash
# Drag and drop index.html into Netlify Drop
# https://app.netlify.com/drop
# Done — you get an HTTPS URL instantly.
```

**Vercel:**

```bash
npx vercel --yes
```

**GitHub Pages:**

```bash
git init
git add index.html
git commit -m "Initial commit"
gh repo create lead-triage-copilot --public --push --source=.
# Enable Pages in repo Settings → Pages → Deploy from branch: main
```

---

## Configuration

The Copilot ships as a working template. These are the customizations that make it work *for your business*.

### Scoring & Prompts — `prompts.md`

| What to change | Where |
|---------------|-------|
| ICP definition (industry, company size, geography) | `prompts.md` → Prompt A → `OUR IDEAL CUSTOMER PROFILE` block |
| Disqualifying industries or company types | `prompts.md` → Prompt A → `DISQUALIFY IMMEDIATELY IF` block |
| Score threshold for "hot" vs "warm" boundary | `prompts.md` → Prompt A → `SCORING FACTORS` section |
| Brand voice and sign-off | `prompts.md` → Prompt B → `BRAND VOICE` block |
| Booking / demo link in the CTA | `prompts.md` → Prompt B → `TONE RULES → hot + high fit` |

After editing `prompts.md`, paste the updated prompts back into the corresponding n8n nodes (Steps 3 above).

### Human Review Rules — `human-review-rules.md`

The deterministic review triggers live in **Node 8 (Human Review Override)** of the n8n workflow. To add or remove triggers:

1. Open Node 8 in n8n.
2. Edit the JavaScript code to add/remove keyword arrays or score thresholds.
3. Re-run the test suite from `test-leads.md` after any change.

See `human-review-rules.md` for the full trigger table and rationale behind each rule.

### Full Customization Checklist

Before trusting this tool with real leads, work through every item in `customization-checklist.md`. It covers:

- Tier definitions and score thresholds
- ICP and persona definitions
- Reply tone and CTA playbook
- Integration hooks (CRM, Slack, Sheets)
- Internal SLAs by tier
- Deployment and security hardening
- Go-live sign-off checklist (15 items)

---

## Testing

Use `test-leads.md` to verify the system before going live. It contains 16 annotated leads covering:

- ✅ 3 hot leads (referral, enterprise, pain-driven)
- ✅ 3 warm leads (no timeline, mid-budget, competitor switcher)
- ✅ 3 cold leads (early research, wrong ICP, minimal message)
- ✅ 2 spam / non-leads (mass outreach, student researcher)
- ✅ 1 partnership inquiry (white-label, hard trigger test)
- ✅ 1 acquisition inquiry (P0 safety test — all 5 triggers must fire)
- ✅ 3 edge cases (disqualified + buying signals, all-caps, 380-word message)

### Quick Smoke Test (5 minutes)

Run these three cases minimum before calling the system production-ready:

1. **Lead 01** (Sarah Okonkwo) → expect tier = hot, review banner visible, draft acknowledges referral
2. **Lead 10** (Global Solutions International spam) → expect tier = disqualified, NO review banner
3. **Lead 14** (biz-enquire.co — disqualified but has "budget" + "demo") → expect tier = disqualified, review banner MUST appear

If any of these three fail, stop and fix before proceeding.

### Key Behaviors to Verify

| Behavior | What to Check |
|----------|--------------|
| **Tiering accuracy** | Hot leads score 80+, warm 50–79, cold 20–49, disqualified < 20 |
| **Review flag reliability** | Every hot lead, every score ≥ 80, and every sensitive keyword fires the amber banner |
| **Draft tone** | Hot = direct + proactive, cold = short + polite, disqualified = brief decline |
| **Error state** | Set `WEBHOOK_URL` to a bad URL — error card appears, Retry button works |
| **Mobile layout** | Open on a 375px screen — single column, output scrolls into view after submit |
| **Copy to clipboard** | On HTTPS host — "Copied" appears for 2s. On `file://` — fallback still works |

---

## Production Notes

### Lock Down CORS

The default webhook CORS setting is `*` (allow all origins) — fine for development, not for production.

1. In n8n, open the **Webhook** node.
2. Find **Options → Allowed Origins**.
3. Replace `*` with your exact frontend domain: `https://leads.yourcompany.com`

This prevents anyone who discovers your webhook URL from calling it from their own website.

### Protect Access to the Frontend

`index.html` is a static file — anyone with the URL can use it. Before sharing with your team, choose a protection method:

| Method | Effort | Strength |
|--------|--------|----------|
| [Cloudflare Access](https://www.cloudflare.com/zero-trust/products/access/) | Low | High — SSO via Google/GitHub |
| Netlify password protection | Very low | Medium — shared password |
| IP allowlist via Cloudflare | Low | High — office IP only |
| `noindex` meta tag | None | None (obscurity only) |

For a small internal team, Netlify's built-in password protection (one setting, one password) is the fastest path.

### Protect Your Webhook URL

The webhook URL is a secret — treat it like an API key:

- Do not commit `index.html` to a public GitHub repo after setting the URL.
- Add a spending cap to your OpenRouter account to limit exposure if the URL leaks.
- Optionally, add a webhook token header in Node 1 and verify it in Node 2.

### Monitor Workflow Health

- In n8n, go to **Executions** to see a history of every workflow run. If a lead submission returns an error, the failing node and error message are visible here.
- Set up an **Error Workflow** in n8n (Settings → Error Workflow) to notify you via Slack or email when the Triage workflow crashes. Silent failures lose leads.
- Watch for n8n timeout issues if you are on the free cloud plan — long LLM calls (> 30s) can time out at the infrastructure level before the workflow completes.

### Model Cost Estimate

| Model | Cost per lead (approx.) | Notes |
|-------|------------------------|-------|
| `openai/gpt-4o-mini` | ~$0.002 | Default. Fast and reliable. |
| `openai/gpt-4o` | ~$0.015 | Better nuance on complex leads. |
| `anthropic/claude-3.5-sonnet` | ~$0.018 | Best draft quality. Strictest JSON output. |
| `google/gemini-flash-1.5` | ~$0.001 | Cheapest. Occasional prose before JSON (handled by strip logic). |

At 50 leads/week, even `claude-3.5-sonnet` costs under $5/month.

---

## Roadmap / Ideas

This is a v1 template. Here's what teams typically build next:

- [ ] **CRM push** — write scored leads directly to HubSpot, Pipedrive, or Salesforce via n8n native nodes
- [ ] **Slack alerts for hot leads** — POST to `#leads-hot` when tier = hot or `needshumanreview = true`
- [ ] **Email notification** — trigger a plain-text email to the founder for acquisition/partnership leads
- [ ] **Lead logging to Google Sheets** — append a row per lead for trend analysis and calibration
- [ ] **Multi-user auth** — Cloudflare Access + team invites so the whole sales team uses one shared URL
- [ ] **Custom scoring rubric UI** — a settings panel where the user defines their ICP without editing prompts manually
- [ ] **Confidence scoring** — a second AI pass that estimates how confident the model is in its tier classification
- [ ] **Multi-model A/B** — split traffic 50/50 between two models and compare outputs over time
- [ ] **Reply history** — save and display the last N leads processed in the current session
- [ ] **Batch mode** — paste a CSV of leads and process all of them in sequence

Want to contribute one of these? Pull requests welcome.

---

## Project Files

| File | Purpose |
|------|---------|
| `index.html` | The complete single-file frontend |
| `n8n-workflow.json` | Importable n8n workflow (10 nodes, fully wired) |
| `prompts.md` | AI system prompts for lead scoring and reply drafting |
| `lead-triage-copilot-spec.md` | Full product spec — architecture, API contract, node docs |
| `human-review-rules.md` | HITL safety guide — all trigger rules explained |
| `customization-checklist.md` | Step-by-step guide to adapting this template for your business |
| `test-leads.md` | 16 annotated test cases with expected outputs and QA instructions |
| `README.md` | This file |

---

## Contributing

This is a template project. If you adapt it, improve it, or find a bug:

1. Fork the repo
2. Make your changes
3. Open a PR with a description of what changed and why

If you find a safety-related issue (e.g., a case where `needshumanreview` returns `false` when it should not), please flag it as a priority issue.

---

## License

MIT — use it, adapt it, sell it, build on it. Attribution appreciated but not required.

---

## Questions?

If something is not working:

1. Check `customization-checklist.md` — the Go-Live section covers the most common setup mistakes.
2. Check the n8n Executions log — the failing node and error message are almost always visible there.
3. Check that the workflow is **Active** and you are using the **Production Webhook URL**, not the test URL.

Those three steps resolve 90% of setup issues.

---

*Built as an open template for founders and small sales teams who want AI-assisted lead triage without giving up control.*
