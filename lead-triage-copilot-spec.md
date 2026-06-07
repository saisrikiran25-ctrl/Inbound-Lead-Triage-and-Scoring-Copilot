# Inbound Lead Triage Copilot — MVP Blueprint

> **Version:** 1.0 · **Status:** Ready for Build · **Last Updated:** June 2026

---

## Table of Contents

1. [Product Brief](#1-product-brief)
2. [UX Flow – State Machine](#2-ux-flow--state-machine)
3. [Frontend Spec](#3-frontend-spec)
4. [Frontend Code Overview](#4-frontend-code-overview)
5. [API / Webhook Contract](#5-api--webhook-contract)
6. [n8n Workflow Blueprint](#6-n8n-workflow-blueprint)
7. [AI Prompts (High Level)](#7-ai-prompts-high-level)
8. [Human-in-the-Loop Rules](#8-human-in-the-loop-rules)
9. [Error Handling & Fallback Logic](#9-error-handling--fallback-logic)
10. [Test Data](#10-test-data)
11. [QA Checklist](#11-qa-checklist)
12. [What You Still Need to Do Manually](#12-what-you-still-need-to-do-manually)

---

## 1. Product Brief

### Product Name
**Inbound Lead Triage Copilot**

### One-Line Positioning
Instantly classify, score, and draft a first response to any inbound lead — so your hottest prospects never sit in an inbox for 48 hours.

### Target Users

| User Type | Description |
|-----------|-------------|
| Solo founders | Receiving 10–50 inbound leads/week, no dedicated sales function |
| Small sales teams (1–3 people) | Need faster first-touch without a full CRM workflow |
| Freelance consultants & agencies | Qualifying project inquiries before spending time on discovery calls |
| Growth / RevOps operators | Testing an AI-assisted triage layer before committing to a full platform |

### Problem Statement

Manual lead triage is slow, inconsistent, and costly:

- **Hot leads go cold.** A 5-minute response window collapses to a multi-hour delay when founders are in meetings or context-switching.
- **Triage is gut-feel, not systematic.** Without a scoring framework, reps prioritize familiar-looking leads over genuinely high-fit ones.
- **First replies are templated or blank.** Generic replies signal low attention to enterprise buyers; no reply signals disorganization to everyone.
- **Disqualified leads waste time.** Spam, non-ICP contacts, and low-intent inquiries receive the same effort as enterprise RFPs.

The result: inconsistent follow-up speed, missed pipeline, and unnecessary time burned on poor-fit prospects.

### Core Use Case

A user receives an inbound inquiry — from a web form, CRM webhook, or email parser. They open the Copilot, paste or submit the lead's details, and within 10–20 seconds receive:

1. A **tier classification** (hot / warm / cold / disqualified)
2. A **lead score** (0–100)
3. A **fit rating** (high / medium / low / unknown)
4. An **urgency signal** (high / medium / low)
5. An **opportunity type** (new business / upsell / partnership / spam / other)
6. An **internal reason** — a 1–2 sentence scoring rationale for the rep
7. A **draft first reply** — email-style, tone-adjusted to the tier
8. A **next step** — a short internal action the rep should take
9. A **human-review flag** — a clear signal when the AI cannot or should not act alone

The user reviews the output, edits the draft if needed, and sends it manually. **Nothing is auto-sent.**

### MVP Scope

| In Scope (v1) | Out of Scope (v1) |
|---------------|-------------------|
| Single-page web app (index.html) | User authentication or accounts |
| n8n webhook workflow (10 nodes) | CRM integration (HubSpot, Salesforce, Pipedrive) |
| AI lead scoring via OpenRouter | Automated email sending |
| AI reply drafting via OpenRouter | Lead database or history |
| Deterministic human-review override rules | Multi-user / team features |
| Copy-to-clipboard draft | Webhook-to-email notifications |
| Mobile-responsive UI | Custom scoring model training |
| Error states and retry logic | Analytics dashboard |

### Non-Goals for v1

- **No auto-send.** The Copilot never sends an email. It drafts and presents; the human sends.
- **No persistence.** Results are not saved. Each session is ephemeral.
- **No authentication.** The tool is access-controlled only by knowing the URL.
- **No CRM sync.** Leads are not written to any external system in v1.
- **No lead deduplication.** The same lead can be submitted multiple times without detection.

---

## 2. UX Flow – State Machine

### Page States

The UI operates as a strict 4-state machine. Only one state renders in the output panel at any time.

```
empty ──────────────────────────────────────────────────┐
  │                                                      │
  │  [user fills form and submits]                       │
  ▼                                                      │
loading                                                  │ [reset]
  │                                                      │
  ├── [fetch succeeds, 200 OK, valid JSON] ──► results ──┘
  │
  └── [any error] ──► error ──── [retry] ──► loading
                            └─── [reset] ──► empty
```

### State Descriptions

| State | Trigger | Output Panel Content |
|-------|---------|---------------------|
| `empty` | Page load, or after reset | Centered placeholder with icon and prompt copy |
| `loading` | Form submitted (valid) | Animated scanner bar + 3 sequential step labels |
| `results` | Fetch succeeds, JSON parsed | Analysis strip + all result cards |
| `error` | Any fetch failure | Error card with message + Retry + Reset buttons |

### State Transitions (Detailed)

#### `empty → loading`
1. User completes the form and clicks **Analyze Lead & Draft Reply**.
2. Client runs full validation. If any required field fails, inline errors appear and the state remains `empty`. No fetch is made.
3. If validation passes:
   - Submit button is disabled.
   - Output panel transitions to `loading`.
   - `lastPayload` is stored in memory for retry.
   - Fetch is initiated with `AbortController` timeout.
   - Loading step labels begin their timed animation sequence.

#### `loading → results`
1. Fetch returns HTTP 200.
2. Response body is parsed as JSON.
3. Output panel transitions to `results` with a 300ms fade-in animation.
4. Submit button is re-enabled.
5. On mobile viewports (< 900px), the output panel scrolls into view automatically.

#### `loading → error`
Triggered by any of:
- `AbortController` fires (timeout exceeded)
- `fetch()` throws (network failure, DNS, CORS)
- HTTP status is not 200 (4xx, 5xx)
- Response body is not valid JSON

1. Output panel transitions to `error`.
2. An error message specific to the failure type is shown.
3. Submit button is re-enabled.

#### `error → loading` (Retry)
1. User clicks **Retry**.
2. `lastPayload` is replayed via `runFetch()` without clearing the form.
3. State transitions back to `loading`.

#### `any → empty` (Reset)
1. User clicks **Clear & Start Over** or manually clears the form.
2. Form is reset via `form.reset()`.
3. Char counter resets to `0 / 4000`.
4. All field error messages are cleared.
5. `lastPayload` is nulled.
6. State transitions to `empty`.

### Copy Action (Stateless)
- The **Copy reply** button inside the Draft Reply card does not change page state.
- On click: text is written to clipboard, button label changes to **Copied** for 2 seconds, then resets.
- If clipboard API fails, `execCommand('copy')` fallback is used.
- If both fail, button shows **Failed** briefly.

---

## 3. Frontend Spec

### Layout

| Breakpoint | Layout |
|------------|--------|
| Desktop (≥ 900px) | Two-column: left input panel (fixed 460px) + right output panel (flex-fill) |
| Mobile (< 900px) | Single column: input panel stacked above output panel |

- The **header** is sticky at 60px height with backdrop blur.
- The **input panel** is sticky on desktop (`position: sticky`, scrolls independently).
- The **output panel** fills remaining horizontal space and scrolls independently.

### Input Panel Fields

| Field | Type | Required | Constraints | Placeholder |
|-------|------|----------|-------------|-------------|
| Lead Name | text | Yes | max 100 chars | Jane Smith |
| Email | email | Yes | valid email pattern | jane@acme.com |
| Company | text | No | max 150 chars | Acme Corp |
| Lead Source | select | Yes | one of: website, email, referral, social, other | Select a source… |
| Business Type | text | No | max 100 chars | e.g. SaaS, Agency |
| Budget Signal | text | No | max 150 chars | e.g. enterprise, tight budget |
| Lead Message | textarea | Yes | min 10 chars, max 4000 chars | Paste or type the lead's inquiry… |

#### Validation Rules

- **Show all errors at once** — do not stop at the first invalid field.
- Inline error messages appear directly below the relevant field.
- Invalid fields receive a red border + red focus ring.
- Errors are cleared on the next submit attempt (not on keypress).
- Required field indicators are displayed as a red asterisk (`*`) in the label.

#### Validation Error Messages

| Field | Rule | Error Message |
|-------|------|---------------|
| Lead Name | Empty | "Lead name is required." |
| Lead Name | > 100 chars | "Max 100 characters." |
| Email | Empty | "Email address is required." |
| Email | Invalid pattern | "Enter a valid email address." |
| Lead Source | Not selected | "Please select a lead source." |
| Lead Message | < 10 chars | "Message must be at least 10 characters." |
| Lead Message | > 4000 chars | "Message must not exceed 4000 characters." |

#### Character Counter
- Visible below the Lead Message textarea.
- Format: `{current} / 4000`
- Turns amber when > 3500 characters.

### Output Panel Cards

#### 1. Analysis Strip

Top-row row of color-coded badges, rendered inside a card labeled **Lead Intelligence**.

| Badge | Field | Values |
|-------|-------|--------|
| Tier | `tier` | hot / warm / cold / disqualified |
| Score | `score` | Integer 0–100 |
| Fit | `fit` | high / medium / low / unknown |
| Urgency | `urgency` | high / medium / low |
| Opportunity Type | `opportunityType` | newbusiness / upsell / partnership / spam / other |

#### 2. Human Review Banner

- Rendered **above** all other cards when `needshumanreview === true`.
- Uses `role="alert"` for accessibility.
- **Title:** "Human Review Required"
- **Body:** "Do not send this draft without human approval. This lead has been flagged for manual review before any action is taken."
- Color: amber/orange — `rgba(245,158,11,0.12)` background, `rgba(245,158,11,0.35)` border.

#### 3. Internal Summary Card

- **Title:** "Internal Summary"
- **Tag:** "Internal Only" (small muted label in card header)
- **Body:** `reason` field — italic, muted text style.
- Purpose: the rep's quick rationale for the score, never shown to the lead.

#### 4. Draft Reply Card

- **Title:** "Draft Reply"
- **Body:** `draftreply` — rendered in `IBM Plex Mono` inside a `<pre>` element with `white-space: pre-wrap`.
- **Action:** "Copy reply" button in card header. On click: clipboard write → button shows "Copied" for 2s.

#### 5. Next Step Card

- **Title:** "Next Step"
- **Tag:** "Internal Action"
- **Body:** `nextstep` — short action-oriented text in normal weight sans-serif.

#### Meta Footer
Small centered text below all cards: _"AI drafts. Human decides. Nothing is sent automatically."_

### Color Coding System

#### Tier Badges

| Tier | Text Color | Background | Border |
|------|-----------|------------|--------|
| hot | `#ef4444` (red) | `#2d0a0a` | `#7f1d1d` |
| warm | `#f59e0b` (amber) | `#2d1a00` | `#78350f` |
| cold | `#60a5fa` (blue) | `#0a1a2d` | `#1e3a5f` |
| disqualified | `#6b7280` (grey) | `#111827` | `#374151` |

#### Fit Badges

| Fit | Color |
|-----|-------|
| high | `#22c55e` (green) |
| medium | `#f59e0b` (amber) |
| low | `#ef4444` (red) |
| unknown | `#6b7280` (grey) |

#### Urgency Badges

| Urgency | Color |
|---------|-------|
| high | `#ef4444` (red) |
| medium | `#f59e0b` (amber) |
| low | `#22c55e` (green) |

#### Opportunity Type Badges
All opportunity type badges use a unified purple-toned style: `#a78bfa` text on `rgba(167,139,250,0.08)` background.

### Visual Design System

| Property | Value |
|----------|-------|
| Background | `#080c14` (near-black navy) |
| Surface (input panel) | `#0d1220` |
| Card background | `#111827` |
| Input background | `#0a0f1c` |
| Default border | `#1e2d44` |
| Focused border | `#3b7cf4` |
| Primary text | `#e8edf5` |
| Secondary text | `#7a90ae` |
| Muted text | `#3f5170` |
| Primary accent (buttons, links) | `#3b7cf4` |
| Font (UI) | IBM Plex Sans (Google Fonts) |
| Font (draft reply, mono data) | IBM Plex Mono (Google Fonts) |
| Border radius (cards) | 12px |
| Border radius (inputs) | 8px |
| Border radius (badges) | 99px (pill) |
| Spacing grid | 8px base unit |
| Transition | 0.18s ease |

**Loading animation:** A horizontal scanner bar using an animated CSS linear-gradient — `background-position` slides from -100% to 200% over 1.4s, creating a sweeping blue glow effect. Step labels beneath animate through three states: pending (muted) → active (blue, pulsing dot) → done (green checkmark dot).

**Results fade-in:** `opacity: 0 → 1`, `transform: translateY(8px) → 0`, duration 300ms, triggered immediately on state switch.

---

## 4. Frontend Code Overview

### Architecture

- **Single file:** `index.html` — all HTML structure, `<style>` block, and `<script>` block.
- **No build tools, no bundler, no framework.**
- **External dependencies:** Google Fonts CDN only (IBM Plex Sans, IBM Plex Mono).
- **Works as:** a static file opened locally (`file://`) or deployed to any static host (Netlify, Vercel, GitHub Pages, S3).

### Configuration Object

Located at the top of the `<script>` block. The developer must replace `WEBHOOK_URL` before deploying.

```js
// Replace WEBHOOK_URL with your n8n production webhook URL before deploying.
const CONFIG = {
  WEBHOOK_URL: "YOUR_N8N_WEBHOOK_URL_HERE",
  REQUEST_TIMEOUT_MS: 30000
};
```

### State Object

```js
let appState = {
  status: "empty",      // "empty" | "loading" | "error" | "results"
  errorMessage: null,   // string | null
  data: null            // response JSON object | null
};
```

State mutations happen exclusively through `setState(newState)`, which merges the partial update and calls `renderState()`.

### Form Collection & Payload Construction

```js
const payload = {
  leadname:     fd.get("leadname")?.trim()     || "",
  company:      fd.get("company")?.trim()      || "",
  email:        fd.get("email")?.trim()        || "",
  leadsource:   fd.get("leadsource")           || "",
  businessType: fd.get("businessType")?.trim() || "",
  budgetSignal: fd.get("budgetSignal")?.trim() || "",
  message:      fd.get("message")?.trim()      || ""
};
```

### Network Call Behavior

```js
const controller = new AbortController();
const timeoutId  = setTimeout(() => controller.abort(), CONFIG.REQUEST_TIMEOUT_MS);

const res = await fetch(CONFIG.WEBHOOK_URL, {
  method:  "POST",
  headers: { "Content-Type": "application/json" },
  body:    JSON.stringify(payload),
  signal:  controller.signal
});
```

- Timeout: `AbortController` fires after `REQUEST_TIMEOUT_MS` (default 30s).
- On abort: `err.name === "AbortError"` triggers timeout-specific error message.
- On non-200: error message includes the HTTP status code.
- On invalid JSON: error message directs user to check the n8n Final Response node.

### Loading Step Animation

Three steps animate sequentially on fixed timers (independent of fetch progress):

| Step | Label | Activates at |
|------|-------|-------------|
| 1 | "Scoring lead…" | Immediately |
| 2 | "Drafting reply…" | +3 000ms |
| 3 | "Finalizing…" | +8 000ms |

Each step dot cycles: muted → active (blue pulse) → done (solid green). All timers are cleared immediately when fetch resolves or rejects.

### Defensive Response Rendering

All fields in the response are treated as potentially missing:

```js
function safeStr(val, fallback) { ... }  // returns fallback if undefined/null/empty
function safeNum(val, fallback) { ... }  // returns fallback if NaN/null/undefined
```

If `needshumanreview` is missing from the response, it defaults to `true` for safety.

### Clipboard Behavior

```js
// Primary: Clipboard API (requires HTTPS or localhost)
navigator.clipboard.writeText(text).then(setCopied).catch(fallback);

// Fallback: execCommand (works on file:// and older browsers)
function fallbackCopy(text) {
  const ta = document.createElement("textarea");
  ta.value = text;
  ta.style.cssText = "position:fixed;left:-9999px;opacity:0;";
  document.body.appendChild(ta);
  ta.select();
  document.execCommand("copy");
  document.body.removeChild(ta);
}
```

Button state sequence on success: **"Copy reply"** → **"Copied"** (2 000ms) → **"Copy reply"**. On failure: **"Failed"** (2 000ms) → **"Copy reply"**.

---

## 5. API / Webhook Contract

### Request

**Method:** `POST`  
**Content-Type:** `application/json`  
**Path:** `/webhook/lead-triage-copilot`

#### Request Body Schema

```json
{
  "leadname":     "string (required, max 100)",
  "company":      "string (optional, max 150, may be empty string)",
  "email":        "string (required, valid email format)",
  "leadsource":   "string (required, enum: website|email|referral|social|other)",
  "businessType": "string (optional, may be empty string)",
  "budgetSignal": "string (optional, may be empty string)",
  "message":      "string (required, min 10, max 4000)"
}
```

#### Example Request

```json
{
  "leadname":     "Marcus Reid",
  "company":      "CloudStack Inc.",
  "email":        "marcus@cloudstack.io",
  "leadsource":   "referral",
  "businessType": "B2B SaaS",
  "budgetSignal": "Series A funded, $2M ARR, evaluating vendors now",
  "message":      "Hi, we were referred by Acme Co. We're looking for a solution to automate our onboarding flow. We have a team of 12 and need to move fast — ideally ready for a pilot in Q3. What does your setup process look like and what's the pricing model?"
}
```

---

### Response

**Status:** `200 OK`  
**Content-Type:** `application/json`

#### Response Body Schema

```json
{
  "tier":             "string (enum: hot|warm|cold|disqualified)",
  "score":            "integer (0–100)",
  "fit":              "string (enum: high|medium|low|unknown)",
  "urgency":          "string (enum: high|medium|low)",
  "opportunityType":  "string (enum: newbusiness|upsell|partnership|spam|other)",
  "reason":           "string (internal scoring rationale, max ~60 words)",
  "draftreply":       "string (email-style first response to the lead)",
  "nextstep":         "string (internal action, max ~30 words)",
  "needshumanreview": "boolean",
  "reviewreason":     "string (optional, present when needshumanreview is true)"
}
```

#### Example Response — Hot Lead

```json
{
  "tier":             "hot",
  "score":            91,
  "fit":              "high",
  "urgency":          "high",
  "opportunityType":  "newbusiness",
  "reason":           "Series A funded, referred by existing customer, clear buying timeline (Q3), product-market fit with onboarding use case. Strong authority signal.",
  "draftreply":       "Hi Marcus,\n\nThanks for reaching out — great to hear you came via Acme Co.\n\nYour onboarding automation challenge is exactly what we specialize in, and a Q3 pilot timeline is very achievable. I'd love to walk you through our setup process and put together a tailored pricing overview for a team of 12.\n\nAre you free for a 30-minute call this week?\n\nBest,\n[Your Name]",
  "nextstep":         "Book a discovery call this week. High-priority — referred, funded, strong timeline.",
  "needshumanreview": true,
  "reviewreason":     "Tier is hot — high-value lead requires human review."
}
```

#### Example Response — Disqualified Lead

```json
{
  "tier":             "disqualified",
  "score":            8,
  "fit":              "low",
  "urgency":          "low",
  "opportunityType":  "spam",
  "reason":           "Generic mass outreach with no specific problem statement. No company context. High probability of spam or non-ICP contact.",
  "draftreply":       "Hi,\n\nThanks for getting in touch. We're not the right fit for your current needs, but we wish you the best.\n\n[Your Name]",
  "nextstep":         "No action required. Archive this lead.",
  "needshumanreview": false,
  "reviewreason":     ""
}
```

### Backend Validation & Defaults

The n8n workflow applies these defaults server-side to protect against missing or malformed frontend data:

| Field | Default if missing/invalid |
|-------|---------------------------|
| `leadname` | `"Unknown Lead"` |
| `company` | `""` (empty string) |
| `leadsource` | `"other"` |
| `businessType` | `""` |
| `budgetSignal` | `""` |
| `message` | Preserved as-is; `invalidMessage: true` flag set if < 10 chars |

If the AI scoring call fails entirely, the workflow returns a safe fallback response:

```json
{
  "tier":             "warm",
  "score":            60,
  "fit":              "unknown",
  "urgency":          "medium",
  "opportunityType":  "other",
  "reason":           "Lead scoring unavailable. Please review manually.",
  "draftreply":       "Thanks for reaching out. A member of our team will review your message and get back to you shortly.",
  "nextstep":         "Review this lead manually and decide whether to follow up.",
  "needshumanreview": true
}
```

---

## 6. n8n Workflow Blueprint

**Workflow name:** `Inbound Lead Triage Copilot`  
**Execution mode:** Webhook-triggered, synchronous response  
**AI provider:** OpenRouter (configurable to any OpenAI-compatible endpoint)  
**Model:** `openai/gpt-4o-mini` (default; swap to `anthropic/claude-3.5-sonnet` for higher quality)

---

### Node 1 — Webhook

| Property | Value |
|----------|-------|
| **Name** | Webhook |
| **Type** | `n8n-nodes-base.webhook` |
| **Method** | POST |
| **Path** | `lead-triage-copilot` |
| **Response Mode** | `responseNode` |
| **CORS** | Allow all origins (`*`) for development |

**Notes:**
- `responseNode` mode means the workflow must reach the **Respond to Webhook** node to return a response. If the workflow errors before reaching that node, the webhook will hang until timeout.
- In production, restrict `allowedOrigins` to your frontend domain.
- The full inbound JSON body is available as `{{ $json.body }}` in downstream nodes.

---

### Node 2 — Normalize Input

| Property | Value |
|----------|-------|
| **Name** | Normalize Input |
| **Type** | `n8n-nodes-base.code` |
| **Language** | JavaScript |

**Purpose:** Sanitize and default-fill all incoming fields before they reach the AI.

**Logic:**
- Reads from `items[0].json.body` (or `items[0].json` as fallback).
- Trims all string values.
- `leadname`: if empty after trim → `"Unknown Lead"`.
- `company`: if empty → `""`.
- `leadsource`: if not in `['website','email','referral','social','other']` → `"other"`.
- `message`: if length < 10 → sets `invalidMessage: true`.
- All other optional fields: if empty → `""`.

**Output fields:** `leadname`, `company`, `email`, `leadsource`, `businessType`, `budgetSignal`, `message`, `invalidMessage`.

---

### Node 3 — AI Lead Scoring

| Property | Value |
|----------|-------|
| **Name** | AI Lead Scoring |
| **Type** | `n8n-nodes-base.httpRequest` |
| **Method** | POST |
| **URL** | `https://openrouter.ai/api/v1/chat/completions` |
| **Auth** | HTTP Header Auth: `Authorization: Bearer {{credentials.openRouterApiKey}}` |
| **Timeout** | 30 000ms |
| **Model** | `openai/gpt-4o-mini` |
| **Temperature** | `0.2` |

**Request body structure:**
```json
{
  "model": "openai/gpt-4o-mini",
  "temperature": 0.2,
  "messages": [
    { "role": "system", "content": "{{Lead Scoring System Prompt}}" },
    { "role": "user",   "content": "{{All normalized fields from Node 2}}" }
  ]
}
```

**System prompt intent:** Force strict JSON-only output. Score the lead on tier, score (0–100), fit, urgency, reason, and opportunityType using rules that weight buying intent, budget signals, ICP fit, and message clarity. Full prompt lives in `prompts.md`.

**Notes:**
- The user message includes all six normalized lead fields formatted as labeled key-value pairs.
- Temperature 0.2 ensures consistent, deterministic classification across similar leads.

---

### Node 4 — Parse Lead Scoring

| Property | Value |
|----------|-------|
| **Name** | Parse Lead Scoring |
| **Type** | `n8n-nodes-base.code` |
| **Language** | JavaScript |

**Purpose:** Extract, clean, and validate the AI's scoring JSON response.

**Logic:**
1. Extract `choices[0].message.content` from the HTTP response.
2. Strip Markdown code fences (` ```json `, ` ``` `) if present.
3. `JSON.parse()` the cleaned string.
4. Validate each enum field against its allowed values.
5. Validate `score` is an integer between 0 and 100.
6. On any parse error or invalid value: return the full safe fallback object (see section 5).

**Output fields:** `tier`, `score`, `fit`, `urgency`, `opportunityType`, `reason`.

---

### Node 5 — Merge Context

| Property | Value |
|----------|-------|
| **Name** | Merge Context |
| **Type** | `n8n-nodes-base.code` |
| **Language** | JavaScript |

**Purpose:** Combine the normalized lead input (Node 2) with the scoring result (Node 4) into a single context object for the reply drafting step.

**Logic:**
- Uses `$('Normalize Input').first().json` to pull the normalized fields.
- Uses `$('Parse Lead Scoring').first().json` to pull the scoring fields.
- Merges both into one flat output object.

**Output:** All 14 fields — `leadname`, `company`, `email`, `leadsource`, `businessType`, `budgetSignal`, `message`, `invalidMessage`, `tier`, `score`, `fit`, `urgency`, `opportunityType`, `reason`.

**Notes:** This merge is necessary because n8n Code nodes only receive the output of their immediate predecessor. Without this explicit merge, the reply drafting node would only have access to scoring results, not the original lead data.

---

### Node 6 — AI Draft Reply

| Property | Value |
|----------|-------|
| **Name** | AI Draft Reply |
| **Type** | `n8n-nodes-base.httpRequest` |
| **Method** | POST |
| **URL** | `https://openrouter.ai/api/v1/chat/completions` |
| **Auth** | Same HTTP Header Auth credential as Node 3 |
| **Timeout** | 30 000ms |
| **Model** | `openai/gpt-4o-mini` |
| **Temperature** | `0.2` |

**Request body:** Same structure as Node 3, with a different system prompt and a user message that includes all 14 merged context fields.

**System prompt intent:** Generate a JSON object with `draftreply` (email-style first response), `nextstep` (30 words max internal action), and `needshumanreview` (boolean). Tone must match tier: hot leads get direct and proactive; cold leads get polite but brief; disqualified leads get a gracious decline. Full prompt in `prompts.md`.

**Notes:**
- Never promise discounts, custom terms, or implementation timelines unless the lead message explicitly contains that information.
- `needshumanreview` is the AI's recommendation only. Node 8 applies deterministic override rules on top of it.

---

### Node 7 — Parse Draft Reply

| Property | Value |
|----------|-------|
| **Name** | Parse Draft Reply |
| **Type** | `n8n-nodes-base.code` |
| **Language** | JavaScript |

**Purpose:** Extract and validate the AI's reply draft JSON.

**Logic:**
1. Extract `choices[0].message.content`.
2. Strip Markdown code fences.
3. `JSON.parse()`.
4. Validate `draftreply` is a non-empty string.
5. Validate `nextstep` is a non-empty string.
6. Validate `needshumanreview` is a boolean; default to `true` if missing or wrong type.
7. On any error: return the safe fallback reply object (see section 5).

**Output fields:** `draftreply`, `nextstep`, `needshumanreview`.

---

### Node 8 — Human Review Override

| Property | Value |
|----------|-------|
| **Name** | Human Review Override |
| **Type** | `n8n-nodes-base.code` |
| **Language** | JavaScript |

**Purpose:** Apply deterministic, rule-based overrides on top of the AI's `needshumanreview` recommendation. These rules always win.

**Input sources:**
- `$('Merge Context').first().json` → for `tier`, `score`, `message`.
- `$('Parse Draft Reply').first().json` → for `draftreply`, `nextstep`, `needshumanreview`.

**Override Rules (any match sets `needshumanreview = true`):**

| Rule | Condition | Review Reason Added |
|------|-----------|---------------------|
| Hot tier | `tier === "hot"` | "Tier is hot — high-value lead requires human review." |
| High score | `score >= 80` | "Score is {n} (>= 80) — high-scoring lead requires human review." |
| Intent keywords | message contains: investment, acquisition, rfp, proposal, partnership | "Message contains high-intent keyword(s): {list}." |
| Disqualified + buying signals | `tier === "disqualified"` AND message contains: budget, pricing, demo, subscription | "Lead is disqualified but message contains buying signal(s): {list} — manual review recommended." |

**Output fields:** `draftreply` (unchanged), `nextstep` (unchanged), `needshumanreview` (possibly overridden to `true`), `reviewreason` (concatenated string of triggered rule reasons, `""` if none).

---

### Node 9 — Final Response

| Property | Value |
|----------|-------|
| **Name** | Final Response |
| **Type** | `n8n-nodes-base.code` |
| **Language** | JavaScript |

**Purpose:** Assemble the clean, final JSON payload that will be returned to the frontend.

**Input sources:**
- `$('Merge Context').first().json` — scoring and lead fields.
- `$('Human Review Override').first().json` — draft, next step, review flag.

**Output object:**

```json
{
  "tier":             "...",
  "score":            0,
  "fit":              "...",
  "urgency":          "...",
  "opportunityType":  "...",
  "reason":           "...",
  "draftreply":       "...",
  "nextstep":         "...",
  "needshumanreview": true,
  "reviewreason":     "..."
}
```

**Notes:** This node deliberately re-shapes the data rather than passing it through, ensuring the response contract is stable regardless of upstream field naming changes.

---

### Node 10 — Respond to Webhook

| Property | Value |
|----------|-------|
| **Name** | Respond to Webhook |
| **Type** | `n8n-nodes-base.respondToWebhook` |
| **Response Code** | 200 |
| **Response Body** | `={{ JSON.stringify($json) }}` |
| **Content-Type header** | `application/json` |

**Purpose:** Close the `responseNode` loop opened by Node 1 and return the final JSON to the frontend.

**Notes:**
- This node must be the terminal node and it must execute for the webhook to return a response.
- If the workflow errors before reaching this node, the client will receive a timeout or network error, not a helpful error message. Keep all intermediate nodes wrapped in try/catch.

---

### Workflow Wiring Summary

```
Webhook
  └── Normalize Input
        └── AI Lead Scoring
              └── Parse Lead Scoring
                    └── Merge Context
                          └── AI Draft Reply
                                └── Parse Draft Reply
                                      └── Human Review Override
                                            └── Final Response
                                                  └── Respond to Webhook
```

---

## 7. AI Prompts (High Level)

Full, production-ready system prompts are maintained in `prompts.md` in this repository. The following summarizes intent only.

### Lead Scoring Prompt

**Goal:** Force the model to act as a deterministic scoring engine, outputting strict JSON with no prose, no markdown, no preamble.

**Key instructions:**
- Output one JSON object only. No code fences. No explanation.
- Score the lead on: `tier` (hot/warm/cold/disqualified), `score` (0–100), `fit` (high/medium/low/unknown), `urgency` (high/medium/low), `opportunityType` (newbusiness/upsell/partnership/spam/other), `reason` (max 40 words).
- Weight factors: clarity of problem statement, buying authority cues, budget signals, ICP fit, timeline, referral status.
- `hot` = high fit AND (clear buying intent OR strong budget signal).
- `disqualified` = spam, non-ICP industry, incoherent message, irrelevant geography.
- Temperature: 0.2. The model should be consistent, not creative.

### Reply Drafting Prompt

**Goal:** Generate a first-touch reply that a human would be proud to send, plus a concise internal next step.

**Key instructions:**
- Output one JSON object only: `draftreply`, `nextstep`, `needshumanreview`.
- Acknowledge the lead's specific problem or request. Never use generic openers.
- Tone ladder: hot = direct, proactive, specific CTA; warm = friendly, consultative; cold = polite, brief; disqualified = gracious decline.
- Keep `draftreply` under 200 words.
- Keep `nextstep` under 30 words — it is an action, not an explanation.
- Never promise pricing, discounts, or custom implementation unless explicitly stated in the lead data.
- Set `needshumanreview: true` when the lead is hot, when the situation is ambiguous, or when information is insufficient to draft confidently.

---

## 8. Human-in-the-Loop Rules

### Core Principle

> **AI drafts. Human decides. Nothing is sent automatically.**

The Copilot exists to accelerate human judgment, not to replace it. Every output — tier, score, draft, next step — is a recommendation. The human rep is always the decision-maker and the sender.

### Why This Matters

- AI scoring models can misread sarcasm, non-English idioms, or unusual business models.
- A draft sent prematurely to a $500k enterprise prospect can damage the relationship irreparably.
- Some leads require legal review before any response (M&A inquiries, regulated industries, partnership proposals).
- False positives in disqualification can lose legitimate business. Human review catches edge cases the model misses.

### Deterministic Review Triggers

These triggers are applied in **Node 8 — Human Review Override**, independent of the AI's own `needshumanreview` output. They cannot be overridden by the AI.

| Trigger | Logic | Why |
|---------|-------|-----|
| Hot tier | `tier === "hot"` | Highest-value leads always need human verification before outreach |
| High score | `score >= 80` | Numeric threshold ensures consistency regardless of tier classification |
| High-intent keywords | message contains: investment, acquisition, RFP, proposal, partnership | Legal/commercial complexity requires human judgment |
| Disqualified + buying signals | `tier === "disqualified"` AND message contains: budget, pricing, demo, subscription | Model may have mis-classified a real buyer; safety net |

### UX Treatment of Review Flags

When `needshumanreview === true`:

1. An **amber banner** renders above all output cards — impossible to miss.
2. Banner reads: *"Human Review Required — Do not send this draft without human approval."*
3. The draft reply is still shown in full — the rep reads it, edits it, and sends it manually.
4. No copy button is disabled. The human controls the workflow.
5. The `reviewreason` field (returned in the response) explains which rule triggered the flag.

When `needshumanreview === false`, no banner is shown. The rep may still choose to edit before sending.

---

## 9. Error Handling & Fallback Logic

### Frontend Error Handling

| Error Type | Detection | User Message Shown |
|------------|-----------|-------------------|
| Network failure | `fetch()` throws | "Could not reach the backend. Check your webhook URL and that the workflow is active." |
| Timeout | `AbortError` from `AbortController` | "Request timed out after 30s. Check your webhook URL and that the workflow is active." |
| Non-200 response | `res.ok === false` | "Server returned {status} {statusText}. Check that your n8n workflow is active and the webhook path is correct." |
| Invalid JSON body | `JSON.parse()` throws | "Response was not valid JSON. Check your n8n Final Response node returns proper JSON." |
| No internet | `!navigator.onLine` | "No internet connection detected. Please check your network and try again." |

All error states display a **Retry** button (replays `lastPayload`) and a **Clear & Start Over** button (resets form to `empty` state).

### Backend (n8n) Error Handling

#### AI Scoring Failure

If Node 3 (AI Lead Scoring) returns an error or Node 4 fails to parse valid JSON, the workflow does not crash. Node 4 catches all exceptions and returns the full safe fallback scoring object:

```json
{
  "tier": "warm",
  "score": 60,
  "fit": "unknown",
  "urgency": "medium",
  "opportunityType": "other",
  "reason": "Lead scoring unavailable. Please review manually."
}
```

The workflow then continues through Merge Context → AI Draft Reply as normal.

#### AI Draft Failure

If Node 6 (AI Draft Reply) returns an error or Node 7 fails to parse, the workflow returns the safe fallback reply object:

```json
{
  "draftreply":       "Thanks for reaching out. A member of our team will review your message and get back to you shortly.",
  "nextstep":         "Review this lead manually and decide whether to follow up.",
  "needshumanreview": true
}
```

`needshumanreview` is **always `true`** on a fallback draft — the system errs on the side of requiring human involvement when uncertain.

#### Workflow Crash Before Respond to Webhook

If an unhandled error terminates the workflow before Node 10 executes, the frontend will receive a network error (webhook hangs then aborts) or an n8n-generated 500 error response. Both are caught by frontend error handling and displayed in the error state.

#### Best Practice

Every `n8n-nodes-base.code` node in this workflow uses `try { ... } catch (err) { return [{ json: fallback }]; }` to prevent unhandled exceptions from crashing the flow before the Respond to Webhook node can fire.

---

## 10. Test Data

Detailed test lead scenarios are maintained in `test-leads.md` in this repository.

That file includes:

- **10+ lead profiles** spanning all tier classifications (hot, warm, cold, disqualified)
- **Edge cases:** very short messages, messages in non-English, bot-like messages, leads with high-intent keywords that should trigger human review, disqualified leads with budget signals
- **Expected outputs** for each lead (expected tier, score range, expected `needshumanreview` value)
- **Copy-paste-ready payloads** formatted for direct use in the n8n test panel or `curl`

Use `test-leads.md` during QA to verify scoring consistency and review rule correctness before shipping.

---

## 11. QA Checklist

Use this checklist before each release or after any change to the workflow or frontend.

### Input Validation

- [ ] Submitting with an empty Lead Name shows inline error "Lead name is required."
- [ ] Submitting with an invalid email (e.g., `notanemail`) shows "Enter a valid email address."
- [ ] Submitting without selecting a Lead Source shows "Please select a lead source."
- [ ] Submitting with a message shorter than 10 characters shows the min-length error.
- [ ] Submitting with a message longer than 4000 characters shows the max-length error.
- [ ] All validation errors show simultaneously (not one at a time).
- [ ] After errors appear, correcting the form and resubmitting clears the errors.
- [ ] Character counter increments correctly and turns amber at 3500+ characters.

### Loading State

- [ ] On valid submit, the button disables and output panel shows the loading scanner.
- [ ] All three step labels animate in sequence: "Scoring lead…" → "Drafting reply…" → "Finalizing…"
- [ ] Loading scanner bar animates continuously during the fetch.
- [ ] Loading timers stop cleanly when the response arrives (no lingering animation after results appear).

### Results — Scoring

- [ ] `tier` badge renders with the correct color for each value (hot=red, warm=amber, cold=blue, disqualified=grey).
- [ ] `score` badge shows the correct integer (0–100).
- [ ] `fit` badge renders with correct color (high=green, medium=amber, low=red, unknown=grey).
- [ ] `urgency` badge renders with correct color (high=red, medium=amber, low=green).
- [ ] `opportunityType` badge renders in purple for all valid values.
- [ ] Submitting a hot lead (score >= 80) produces the amber Human Review banner.
- [ ] Submitting a disqualified lead with "pricing" in the message produces the Human Review banner.
- [ ] Submitting a warm lead with score 65 and no intent keywords does NOT show the Human Review banner (if `needshumanreview === false` from AI).

### Results — Cards

- [ ] Internal Summary card shows the `reason` field in italic muted text.
- [ ] Draft Reply card shows `draftreply` in monospaced font with correct line breaks preserved.
- [ ] Next Step card shows `nextstep` in normal weight sans-serif.
- [ ] All three cards render even when AI fallbacks are used.

### Copy to Clipboard

- [ ] Clicking "Copy reply" on a secure origin (HTTPS or localhost) writes text to clipboard.
- [ ] Button label changes to "Copied" for 2 seconds then resets to "Copy reply".
- [ ] On `file://` (local file open), the `execCommand` fallback is used and "Copied" still appears.

### Error States

- [ ] Pointing `WEBHOOK_URL` at an invalid URL shows the network error state.
- [ ] Triggering timeout (set `REQUEST_TIMEOUT_MS` to 100ms temporarily) shows the timeout-specific error message.
- [ ] A non-200 response shows the HTTP status code in the error message.
- [ ] A malformed JSON response shows the "not valid JSON" error.
- [ ] Clicking **Retry** replays the last form payload without clearing the form.
- [ ] Clicking **Clear & Start Over** resets the form and returns to the empty state.

### Mobile / Responsive

- [ ] On a viewport < 900px, the layout is single-column (input above output).
- [ ] After successful results, the output panel scrolls into view automatically on mobile.
- [ ] All form fields, buttons, and badges are legible and tappable on a 375px wide screen.
- [ ] The sticky header remains visible during scroll on mobile.

### Visual / Design

- [ ] IBM Plex Sans loads correctly from Google Fonts CDN (verify in Network tab).
- [ ] IBM Plex Mono is applied to the Draft Reply body.
- [ ] Results fade in from below (opacity + translateY animation) when state switches from loading to results.
- [ ] Focus rings appear on all interactive elements when navigating via keyboard.

### End-to-End

- [ ] Run the "hot lead" test case from `test-leads.md` — verify tier = hot, score >= 80, banner shown.
- [ ] Run the "disqualified spam" test case — verify tier = disqualified, no banner (unless buying keywords present).
- [ ] Run the "warm referral" test case — verify tier = warm, reply tone is consultative, next step is relevant.
- [ ] Verify the full round-trip completes in under 20 seconds on a normal connection.
- [ ] Confirm `reviewreason` is populated in the response JSON when the Human Review banner appears.

---

## 12. What You Still Need to Do Manually

This blueprint, the `index.html`, and the `n8n-workflow.json` are generated and ready. The following steps require your manual action before the Copilot is live.

---

### Step 1 — Import the n8n Workflow

1. Open your n8n instance.
2. Go to **Workflows → Import from File**.
3. Select `n8n-workflow.json`.
4. The 10-node workflow appears fully wired and ready to configure.

---

### Step 2 — Configure the OpenRouter API Credential

1. In n8n, go to **Settings → Credentials → New Credential**.
2. Select type: **HTTP Header Auth**.
3. Name it exactly: `OpenRouter API Key`.
4. Set **Header Name:** `Authorization`.
5. Set **Header Value:** `Bearer sk-or-v1-YOUR_KEY_HERE`.
6. Save.
7. Open the **AI Lead Scoring** node → Credentials section → select `OpenRouter API Key`.
8. Repeat for the **AI Draft Reply** node.

> **Note:** You need an account at openrouter.ai and sufficient credits for the model you choose. `gpt-4o-mini` is the most cost-effective default; `claude-3.5-sonnet` produces higher-quality scoring and drafts at higher cost.

---

### Step 3 — Activate the Workflow

1. In the workflow editor, click the **Active** toggle (top-right of the editor).
2. The workflow status changes to **Active**.
3. The webhook is now live and accepting POST requests.

---

### Step 4 — Get Your Production Webhook URL

1. Open the **Webhook** node in the editor.
2. Copy the **Production URL** (not the test URL — the test URL only works during manual test executions).
3. The URL will follow the format: `https://your-n8n-instance.com/webhook/lead-triage-copilot`

---

### Step 5 — Paste the Webhook URL into the Frontend

1. Open `index.html` in a text editor.
2. Find the `CONFIG` block near the top of the `<script>` tag:
   ```js
   const CONFIG = {
     WEBHOOK_URL: "YOUR_N8N_WEBHOOK_URL_HERE",
     REQUEST_TIMEOUT_MS: 30000
   };
   ```
3. Replace `"YOUR_N8N_WEBHOOK_URL_HERE"` with your production webhook URL.
4. Save the file.

---

### Step 6 — Run Live End-to-End Tests

1. Open `index.html` in a browser (locally or via your static host).
2. Submit the **hot lead** test case from `test-leads.md`.
3. Verify: tier = hot, score >= 80, human review banner visible, draft reply is well-formed and appropriately toned.
4. Submit the **disqualified spam** test case.
5. Verify: tier = disqualified, score < 20, banner absent (unless buying keywords are present in the message).
6. Submit the **warm referral** test case.
7. Verify: tier = warm, reply tone is consultative, next step is actionable and relevant.

---

### Step 7 — Deploy the Frontend

- Drag `index.html` into **Netlify Drop**, or push to a GitHub repository and connect to **Vercel** or **GitHub Pages**.
- No build step is required — it is a single static file.
- Ensure your n8n instance is accessible from the public internet (not running on localhost) before sharing the URL with your team.
- Optionally, restrict access via Cloudflare Access or a basic password mechanism before wider distribution.

---

### Optional V2 Enhancements

Once the v1 MVP is validated with real leads, consider:

| Enhancement | Value |
|-------------|-------|
| CRM push (HubSpot/Pipedrive) | Log scored leads directly to your CRM pipeline with tier and score as contact properties |
| Email capture to auto-trigger | Parse incoming emails via n8n's Gmail/Outlook node to auto-feed the workflow without manual copy-paste |
| Slack notification for hot leads | Push hot and review-flagged leads to a `#leads-hot` Slack channel in real time |
| Lead history / session log | Store leads + scores in Airtable or Supabase for trend analysis and rep performance review |
| Confidence scoring | Add a second AI pass to estimate model confidence in the tier classification |
| Multi-model A/B | Route 50% of leads through Claude and 50% through GPT-4o, then compare scoring consistency |
| Auth / access control | Add Cloudflare Access, a simple password prompt, or IP allowlisting to protect the frontend |
| Custom scoring rubric | Allow the user to define their ICP, key industries, and budget thresholds via an in-app settings panel |

---

*This document is the single source of truth for the Inbound Lead Triage Copilot v1 MVP.*  
*For prompts: see `prompts.md`. For test leads: see `test-leads.md`. For the workflow: see `n8n-workflow.json`. For the frontend: see `index.html`.*
