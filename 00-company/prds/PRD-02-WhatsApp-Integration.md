# PRD-02 — WhatsApp Integration (Gateway, Meta Setup, Templates, Compliance)

| Field | Value |
|---|---|
| Document | PRD-02 v1.0 |
| Requirement IDs | WAP-01..11 |
| Priority | P0 — WhatsApp is the product's primary surface |
| Depends on | PRD-01 (infra, tenancy, events) |
| Blocks | PRD-03 (approval delivery), PRD-05 (embedded signup in wizard) |

---

## 1. Purpose

Build the **WhatsApp Gateway Service** — the single service that owns *all* WhatsApp I/O for all tenants — plus the one-time Meta platform setup, template lifecycle, session-window enforcement, owner command grammar, voice-note pipeline, escalation flow, and anti-ban compliance. Nothing else in the system ever talks to Meta.

## 2. The two WhatsApp roles (never mix them)

| Role | Number | Traffic | Notes |
|---|---|---|---|
| **Owner control channel** | Equator's own WABA number | Owner ↔ their AI team: approvals, commands, voice notes, reports | One Equator number serves all owners; tenant resolved by owner's phone |
| **Customer-facing channel** | The business's own WABA number | Business's customers ↔ Support agent | Each tenant's number onboarded under Equator's Meta app (Tech Provider) or BSP |

Routing key: `(phone_number_id)` on the inbound webhook tells us which number (and therefore which role + tenant) a message belongs to.

## 3. One-time Meta platform setup (WAP-01..02) — start Week 1

This has the longest external lead time in the whole MVP. Exact sequence:

1. **Meta Business Portfolio**: create at business.facebook.com under the company's legal entity. Submit **Business Verification** (docs: certificate of incorporation, GST registration, utility bill/bank statement matching legal name, website/domain with business email). Typical turnaround: days–weeks. Do this Day 1.
2. **Meta Developer App**: developers.facebook.com → Create App → type "Business" → add **WhatsApp** product. Note `App ID`, generate `App Secret` (→ Infisical `/platform/meta/app_secret`).
3. **Test number**: WhatsApp product gives a free test number + temporary token — use it to build the webhook + send/receive loop in Week 2 before verification completes.
4. **Owner-channel number**: buy a fresh Indian number (never used on WhatsApp), register it as a phone number on the WABA, complete display-name review ("Equator AI"). Generate a **System User** in Business Settings with `whatsapp_business_messaging` + `whatsapp_business_management` permissions; create a permanent token (→ Infisical).
5. **Tech Provider / Embedded Signup**: apply for Advanced Access to `whatsapp_business_messaging` + `whatsapp_business_management` and configure **Embedded Signup** (Facebook Login for Business) so design partners can onboard their numbers under our app from the dashboard wizard. Submit for App Review with screencasts.
6. **BSP fallback (decision Week 6)**: if Tech Provider review threatens the Week-9 milestone, onboard partner numbers via a BSP (Gupshup or Interakt). The Gateway's provider interface (§5.1) makes this swappable — **hard requirement**.
7. **Per-partner onboarding checklist** (runbook): partner brings number (must be removable from existing WhatsApp app — number gets migrated), business display name, category, description, profile photo, address; opt-in language added to their storefront/website; utility + marketing template starter set submitted.

## 4. Service architecture

`apps/wa-gateway` — TypeScript, Fastify (raw-body access needed for signature validation), stateless, horizontally scalable, backed by Redis (session windows, rate buckets) and Postgres (templates, opt-outs, message log) via core-api or direct with RLS.

```
INBOUND
Meta → POST /webhooks/meta
  1. verify X-Hub-Signature-256 (HMAC-SHA256 of raw body with App Secret)
  2. ACK 200 immediately (< 3s hard rule) — WAP-03
  3. enqueue raw payload → Redpanda msg.received (idempotency: wa_message_id dedupe in Redis SETNX, 7-day TTL)

CONSUMER (conversation-router worker)
  4. resolve phone_number_id → {tenant_id, channel_role}
  5. normalize → internal Message object (text | voice | button_reply | list_reply | media)
  6. channel_role = owner    → Command Parser (§7) / Approval handler
     channel_role = customer → open/refresh session window → POST core-api /v1/agent/inbound (Hermes, PRD-03)

OUTBOUND
caller (agent runtime / dashboard / scheduler) → POST /v1/wa/send
  1. policy check: inside 24h session? free-form OK : template required (WAP-04)
  2. marketing template? verify opt-in record exists (WAP-09) else reject
  3. rate limiter: token bucket per phone_number_id honoring Meta tier (§9)
  4. call Graph API POST /{phone_number_id}/messages
  5. store wa_message_id; delivery/read receipts via webhook → update messages.status → msg.sent event
```

### 4.1 Internal API (consumed by PRD-03/05/06)

```
POST /v1/wa/send                 {tenant_id, to, kind: session|template, body|template_ref, buttons?, idempotency_key}
POST /v1/wa/send-approval        {tenant_id, approval_id}   → renders draft card with Approve/Edit/Reject buttons
POST /v1/wa/templates            CRUD + submit to Meta, track approval status
GET  /v1/wa/session/{thread}     → {open: bool, expires_at}
POST /v1/wa/optout               {tenant_id, customer_phone} (also auto on STOP)
```

## 5. Provider abstraction (WAP-01 fallback requirement)

```ts
interface WaProvider {
  sendMessage(req: SendReq): Promise<{providerMsgId: string}>;
  submitTemplate(t: TemplateDef): Promise<TemplateStatus>;
  onboardNumber(flow: EmbeddedSignupResult | BspOnboardReq): Promise<PhoneNumberRef>;
  parseWebhook(raw: Buffer, headers: Headers): NormalizedEvent[];
}
// implementations: MetaCloudProvider (default), GupshupProvider (fallback)
```

Everything above the interface (session logic, opt-ins, rate limits, metering, approvals) is provider-agnostic.

## 6. Session-window & template logic (WAP-04..05)

- **24-hour customer-service window**: opens/refreshes on every inbound customer message. Store `session_expires_at` in Redis (`tenant:{id}:session:{phone_hash}`) + Postgres. Gateway rejects free-form sends outside the window with a structured error the agent can reason about ("window closed — use template `we_miss_you_v2` or wait").
- **Template Manager**: Postgres table `templates` (tenant_id, name, category utility|marketing|authentication, language, body with variables, status draft|submitted|approved|rejected|paused, meta_template_id). Dashboard + admin CRUD; submission via Graph API; webhook `message_template_status_update` updates status.
- **Per-pack starter sets** (shipped from pack bundles, PRD-04): order update, we-miss-you offer, review request, invoice notification, OTP (authentication category for dashboard login), appointment reminder (clinic pack later).
- Marketing templates require an **opt-in record** (source, timestamp, wording) before first send — enforced in the send path, not by convention.

## 7. Owner command grammar (WAP-06) — vernacular-first

Owner-channel messages parse in this priority order:

1. **Button/list replies** (preferred): every approval card carries buttons `✅ Approve` `✏️ Edit` `❌ Reject`; every daily digest carries list menus. Payloads encode `{approval_id, action}`.
2. **Keywords** (case/locale-insensitive, Hindi + Hinglish synonyms): `APPROVE/OK/हाँ`, `REJECT/NO/नहीं`, `PAUSE/RUKO`, `RESUME/CHALU`, `STATUS`, `HELP`.
3. **EDIT flow**: owner taps Edit → gateway replies "Send your version" → next message becomes `edit_final_text` on the approval → executes edited version → stored as labeled example (FBK-02, PRD-07).
4. **Free text / voice** (anything else): routed to the tenant's agent as an owner query (e.g. "Sharma ji ka kitna baaki hai?" → agent uses `crm.get_outstanding_balance` tool → answer). Voice notes go through §8 first.

Approval card format (session message, interactive buttons):

```
🟡 Draft reply to +91-98xxx (customer asked: "veg options hai?")

"Haan ji! 🌱 Paneer tikka sandwich, veg maggi aur 6 aur options
hain. Menu bhejun?"

[✅ Approve] [✏️ Edit] [❌ Reject]
```

## 8. Voice-note pipeline (WAP-07)

1. Webhook delivers media id → `GET /{media_id}` → download URL (short-lived) → fetch audio (OGG/Opus).
2. STT: **benchmark Sarvam AI (saarika) vs Whisper-large-v3** on 50 real partner voice notes in Week 5 (Hindi/Marathi/Hinglish); pick by WER + cost; record ADR-003. Meter seconds per tenant (`tokens.metered` event, kind=stt).
3. Confidence gate: below threshold → reply "Aapne yeh kaha? '<transcript>' — sahi hai?" with Yes/No buttons before acting.
4. Route confirmed transcript as text through §7.

## 9. Compliance & anti-ban (WAP-09..10) — hard product rules

- **Rate limiter**: token bucket per phone_number_id sized to Meta messaging tier (Tier 1: 1k unique customers/24h → auto-detect tier from API); global send concurrency cap; queue + smooth bursts.
- **Opt-out**: `STOP/UNSUBSCRIBE/बंद` honored instantly → `optouts` table → all marketing sends blocked for that customer; owner notified.
- **Quality-rating monitor**: poll phone-number quality + messaging-tier via Graph API hourly; on drop to "Yellow" → auto-throttle marketing sends 50%, alert ops; "Red" → pause all marketing templates for that number, notify owner + ops.
- **No cold blasts**: marketing template sends require opt-in record (see §6) — code-enforced.
- **Conversation-cost metering (WAP-10)**: webhook `pricing`/conversation category per message logged per tenant into `metering_daily.wa_conversations` — it is a COGS line and billed as usage.

## 10. Escalation / human handoff (WAP-08)

Triggered when: retrieval confidence below threshold, complaint sentiment detected (cheap-model classify), customer is VIP-flagged, or agent explicitly calls `escalate.to_owner`. Behavior: owner gets context + suggested reply on owner channel; the agent **goes silent on that thread** (Redis mute flag) until the owner replies or taps "Resume bot". Escalation rules are pack config (thresholds per industry).

## 11. Development plan

| Week | Deliverables |
|---|---|
| 1 | Meta Business verification submitted; dev app created; test number live; Fastify skeleton + `/webhooks/meta` with verify-token handshake |
| 2 | Signature validation; <3s ACK + async queue; idempotent redelivery handling; send/receive text on test number end-to-end |
| 3 | Owner-channel number live (display name approved); conversation-router resolving tenant + role; messages persisted with RLS |
| 4 | Interactive buttons + list messages; Template Manager CRUD + Meta submission tracking |
| 5 | Voice-note download + STT benchmark harness (2 vendors, 50 clips); ADR-003 |
| 6 | Session-window enforcement in send path; structured window-closed errors |
| 7 | Rate limiter + opt-out registry + STOP handling; metering of conversation categories |
| 8 | **Phase-0 gate:** all 5 design partners' customer chats flowing through our Gateway, answered manually via admin console |
| 9 | Partner #1 customer number onboarded (embedded signup or BSP per Week-6 decision); provider abstraction proven |
| 10 | Approval cards + command grammar (buttons, keywords, EDIT flow) wired to Approvals API |
| 11 | Escalation/handoff flow + thread mute |
| 12 | Pack starter template sets submitted for all partners; quality-rating monitor + auto-throttle |
| 13–15 | Rollout: agent live on all partner numbers; load smoothing; receipts → status updates → events complete |
| 16 | **MVP gate:** <2 min first response measured from `msg.received`→`msg.sent` events across all tenants for 7 consecutive days |

## 12. Acceptance criteria (P0)

- [ ] Webhook: signature-validated, ACKs <3s at p99, idempotent on Meta redelivery (test with replayed payloads).
- [ ] Free-form send outside 24h window is impossible via any code path (unit + integration test).
- [ ] Marketing template send without opt-in record is rejected (test).
- [ ] STOP honored instantly; subsequent marketing send blocked (test).
- [ ] Approval decided on WhatsApp reflects in dashboard within 2s and vice-versa; double-decision shows "already handled" (race test — DSH-03).
- [ ] Voice note in Hinglish → confirmed transcript → correct agent routing, demoed on real partner audio.
- [ ] Provider swap: Gupshup stub passes the same integration test suite as MetaCloudProvider.
- [ ] Every send/receive/receipt emits schema-valid events with tenant_id.

## 13. Risks

| Risk | Mitigation |
|---|---|
| Business verification or Tech Provider review delays | Day-1 submission; BSP fallback behind provider interface; test number unblocks all dev work |
| Number quality degradation / ban | Opt-in enforcement, rate limits, quality monitor with auto-throttle; utility-first messaging |
| STT quality on Marathi/Hinglish | Two-vendor benchmark on real audio; confidence-gated confirmation; golden-set coverage (PRD-07) |
| Session-window edge cases (clock skew, redelivery) | Server-side window authority in Redis+Postgres; property-based tests around expiry |
