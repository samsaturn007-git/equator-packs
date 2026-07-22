# PRD-05 — Owner Dashboard & Admin Console: UI/UX Specification

| Field | Value |
|---|---|
| Document | PRD-05 v1.0 |
| Requirement IDs | DSH-01..04 |
| Priority | P0 (owner dashboard core screens + admin console); P1 (analytics, self-serve billing, staff roles) |
| Depends on | PRD-01 (auth, APIs), PRD-02 (OTP template, embedded signup), PRD-03 (approvals/settings APIs) |

---

## 1. Product principles (govern every design decision)

1. **WhatsApp-first, dashboard-second.** Anything an owner must do daily works from WhatsApp alone; the dashboard adds depth (history, configuration, analytics), never a prerequisite.
2. **Non-technical users.** Plain language with a Hinglish toggle; no jargon — never "tokens", always "usage" in ₹; never "RAG/agent runtime", always "aapki AI team".
3. **Mobile-responsive web** (390px-first). No native apps in MVP.
4. **Trust through transparency.** The owner should always be able to answer: *what did my AI team do, why, and what did it cost me?*
5. **One-tap over typing.** Big touch targets (min 44px), buttons over inputs, sensible defaults everywhere.

## 2. Stack (DSH-01..02)

- React 18 + Vite + TypeScript; Tailwind CSS + **shadcn/ui**; TanStack Query (server state) + Zustand (light client state); React Router.
- i18n from day one: `react-i18next` with `en`, `hi`, `hinglish` string catalogs (hinglish is a first-class locale, not a fallback). All strings externalized; CI lints hardcoded strings.
- Auth: phone number → WhatsApp OTP (authentication-category template via PRD-02) → JWT (15-min access + refresh). Roles: **Owner** (MVP), **Staff** (P1), **Equator-Admin** (separate app).
- Realtime (DSH-02): SSE channel `/v1/stream` for approvals queue + activity feed (SSE over WebSocket for simplicity behind proxies; upgrade later if needed).
- Design tooling: Figma file with tokens → Tailwind config (colors, spacing, type scale). Fonts: Inter + Noto Sans Devanagari (Hindi/Marathi rendering — test on low-end Android).

### 2.1 Design tokens (starting point)

- Primary: deep teal `#0F766E` (trustworthy, not corporate-blue clone); Accent: warm amber `#F59E0B` (pending states); Success `#16A34A`; Danger `#DC2626`; Surface `#FAFAF9`.
- Status color language used consistently everywhere: 🟡 pending approval · 🟢 done/auto · 🔴 failed/blocked · ⏸ paused.
- Type scale: 16px base (never smaller for body on mobile), 20/24/30 headings.

## 3. Information architecture

```
Owner dashboard (app.equator.ai)
├── Home (today summary)               P0
├── Approvals                          P0   ← the daily heartbeat
├── Activity                           P0
├── Conversations                      P0
├── Analytics                          P1
├── Usage & Billing (usage view P0, self-serve pay P1)
├── Settings
│   ├── Autonomy                       P0
│   ├── Business profile & channels    P0
│   ├── Quiet hours & escalation       P0
│   └── Staff users                    P1
└── Onboarding wizard (first-run)      P0

Admin console (admin.equator.internal — separate app, VPN/IP-allowlisted)  P0
```

## 4. Screen specifications

### 4.1 Onboarding wizard (P0) — target: connected in < 30 min, assisted

Stepper, resumable, progress persisted server-side:

1. **Welcome & language** — pick en/hi/hinglish (sets locale everywhere incl. WhatsApp messages).
2. **Verify phone** — WhatsApp OTP; this phone becomes the owner control channel.
3. **Business basics** — name, industry pack (card picker with icons: Restaurant 🍽 / Retail 🛍), address, hours (visual weekly grid), Google Business connect (OAuth).
4. **WhatsApp for customers** — embedded signup flow (Meta iframe) or "our team will help" assisted path (books a call — concierge). Shows number status (pending review / live).
5. **Menu / catalogue** — three paths: CSV template download+upload, photo-of-menu upload (vision extraction, editable table result), or WhatsApp catalogue import.
6. **Tone of voice** — picker with live preview bubbles: *Friendly Hinglish* / *Professional English* / *Warm Hindi*; sample reply regenerates per selection.
7. **Connect more (skippable)** — Instagram, Zoho, Tally ("download bridge" instructions) — all optional in MVP.
8. **Ingestion progress + coverage report** (KNW-10) — live progress ("Menu: 42 items ✓ · Prices missing for 12 ⚠"), each gap has a fix-now inline action.
9. **Done** — "Your AI team is learning your business. First drafts arrive on WhatsApp within 48 hours." + demo card of what an approval looks like.

### 4.2 Approvals queue (P0) — the daily heartbeat

- Card list, newest first, filter chips (All / Replies / Posts / Invoices).
- Each card: context header (who asked what, channel icon, time ago), the draft (rendered as a WhatsApp bubble preview), and actions: **✅ Approve** · **✏️ Edit** (inline textarea pre-filled, diff-style highlight of owner changes on save) · **❌ Reject** (reason chips: wrong info / wrong tone / not now).
- Bulk approve (multi-select) for low-risk classes only.
- Autonomy-upgrade prompt (HRM-12): after 25 clean approvals a banner card appears — "Aapne pichhle 25 replies bina badle approve kiye. Is kaam ko auto par daalna chahenge?" [Haan, auto karo] [Nahi, poochte raho].
- Race-safety (DSH-03): every approval action calls the same Approvals API as WhatsApp; if already decided elsewhere the card flips to "Already handled via WhatsApp ✓" (SSE-pushed) — first decision wins, tested with concurrent decisions.
- Empty state: "Sab clear! 🎉 Aapki AI team kaam par hai."

### 4.3 Home (P0)

Today at a glance: messages handled, avg response time, pending approvals (deep-link), escalations needing you (red), today's usage in ₹ vs daily typical, agent status pill (🟢 Active / ⏸ Paused) with PAUSE ALL button (two-tap confirm — HRM-13 surface).

### 4.4 Activity feed (P0)

Reverse-chron list of every agent action with outcome + links to external objects ("Replied to +91-98xxx ✓ delivered", "Scheduled review request for 6 pm"). Filters: agent (future-proof), channel, status. Every row expands to full audit detail (what was proposed, who decided, when) — the trust surface.

### 4.5 Conversations (P0)

Read-only thread list of the customer channel; thread view renders like WhatsApp; **Escalations inbox** tab (WAP-08) pinned on top with context + suggested reply + [Send suggested] [Type my own] [Resume bot]; **Take over thread** button mutes the agent on that thread (state visible: "Bot paused on this chat — Resume").

### 4.6 Settings → Autonomy (P0)

Per task-type rows (Reply to customer questions / Send offers / Create invoice drafts …): toggle **Ask me first ⇄ Auto**, with Auto disabled+lock icon until eligibility (HRM-12) — tooltip explains "25 approvals without edits unlock this". Quiet hours (time range picker — agent queues non-urgent drafts outside). Escalation sensitivity (Low/Medium/High). **PAUSE ALL** switch with scary-red confirm. Language toggle. Every change writes to the policy table via core-api and is audited.

### 4.7 Usage & Billing (P0 usage view / P1 payments)

Plan card (Starter/Growth), included allowance, live month usage in ₹ with daily bar chart, projected month-end, per-category split in plain words ("AI replies ₹840 · WhatsApp messages ₹310 · Voice samajhna ₹95"). Budget alert banners (HRM-08 soft limit). P1: Razorpay saved methods, invoices, self-serve upgrade.

### 4.8 Analytics (P1)

Response time trend, conversations handled, approval rate, review rating trend, revenue-linked outcomes where connectors allow. Results, not activity.

### 4.9 Admin console (DSH-04, P0 — this runs the concierge phase)

Separate Vite app, Equator staff only (IP allowlist + admin auth + per-engineer audit trail SEC-09):

- Tenant registry: provision (pack version picker), suspend, kill switch, runtime status, volume snapshot/restore buttons.
- **Concierge cockpit (Weeks 1–8 core):** all-tenant inbox of customer messages → staff type/pick replies sent via the Gateway → every manual reply logged in the same events/approvals shape the agent will later use ("fake the automation" with real pipes).
- Approvals log across tenants; model-routing overrides per pack; metering/COGS view per tenant vs ₹3–5k target; eval results (PRD-07); sync/ingestion health; global kill switch.

## 5. UX quality bar & accessibility

- Localization reviewed by a native Hindi/Marathi speaker before partner rollout; hinglish copy sounds like a helpful staffer, not a bank.
- Perf: LCP < 2.5s on a mid-range Android over 4G; bundle < 250KB gz initial (route-split).
- A11y: WCAG AA contrast, focus states, 44px targets; forms usable with screen readers.
- Error states never dead-end: every failure has a retry or a "WhatsApp us" escape hatch.

## 6. API contract summary (consumed from core-api)

`POST /v1/auth/otp` · `POST /v1/auth/verify` · `GET/PATCH /v1/tenant/profile` · `GET /v1/approvals?status=` · `POST /v1/approvals/{id}/decide {action, edit_text?}` · `GET /v1/activity` · `GET /v1/conversations`, `/v1/conversations/{id}/messages` · `POST /v1/conversations/{id}/takeover|resume` · `GET/PATCH /v1/settings/autonomy` · `POST /v1/tenant/pause|resume` · `GET /v1/usage/summary` · `GET /v1/stream` (SSE) · wizard: `POST /v1/onboarding/step`, `GET /v1/onboarding/coverage`.

## 7. Development plan

| Week | Deliverables |
|---|---|
| 2 | Figma wireframes all P0 screens; token sheet; copy deck v0 (en+hinglish) |
| 3 | Vite app scaffold, design tokens → Tailwind, shadcn setup, i18n wiring, router + layout shell |
| 4 | Admin console v0: tenant list, manual send (concierge starts here) |
| 5 | Admin: all-tenant inbox + conversation view + manual reply via Gateway |
| 6 | Admin: approvals log, ingestion health; OTP auth flow (owner app) |
| 7 | Owner app shell + Home v0 with real data |
| 8 | **Phase-0 gate:** concierge fully operated from admin console for 5 partners |
| 9 | Approvals queue UI + decide API + SSE updates |
| 10 | Activity feed; approval Edit flow with diff highlight |
| 11 | Conversations + escalations inbox + take-over |
| 12 | Settings/autonomy + PAUSE ALL + quiet hours |
| 13 | Usage view (₹, projections, alert banners) |
| 14 | Onboarding wizard v1 (steps 1–6, 8–9; embedded signup iframe or assisted path) |
| 15 | Race-safety hardening (DSH-03) + localization review + perf pass |
| 16 | **MVP gate:** an owner runs a full day (approve/edit/reject/escalation/pause) from phone browser + WhatsApp only |

## 8. Acceptance criteria (P0)

- [ ] New partner completes wizard steps 1–6 in < 30 min with an Equator human on a call.
- [ ] Approval decided on dashboard reflects on WhatsApp thread (and vice-versa) < 2s; concurrent double-decision handled gracefully (automated race test).
- [ ] Full owner flow usable one-handed on a 390px Android; LCP < 2.5s on throttled 4G.
- [ ] Hinglish locale complete for all P0 screens (CI string-coverage check) and human-reviewed.
- [ ] PAUSE ALL from Settings stops agent work < 10s and shows paused state everywhere.
- [ ] No occurrence of the words "token", "LLM", "agent runtime" anywhere in owner-facing copy (CI lint list).
- [ ] Concierge phase ran entirely on the admin console (evidence: weeks of manual replies in the events log shaped identically to agent replies).

## 9. Risks

| Risk | Mitigation |
|---|---|
| Embedded-signup UX breaks in wizard (Meta review pending) | Assisted path is a first-class wizard branch, not an error state |
| Hinglish copy feels machine-made | Copy deck human-written during concierge from real owner conversations; native review gate |
| Owners ignore dashboard entirely | Fine by design — WhatsApp parity (DSH-03) means the product still works; dashboard adoption tracked but not an MVP gate |
