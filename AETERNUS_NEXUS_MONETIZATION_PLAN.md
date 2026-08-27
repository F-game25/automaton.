# Aeternus Nexus — Monetization Analysis & Improvement Plan

*Prepared 2026-08-25. Sources: full source review of `Conway-Research/automaton` (this repo, v0.2.1) and `F-game25/Aeternus-Nexus` (v4.0.0, PR #500 head).*

---

## 1. Executive summary

Two systems were taken apart:

- **Automaton (Conway)** — a sovereign-agent framework whose thesis is "earn or die." It has fully working **spend** rails (USDC wallet on Base, x402 machine payments, credit topups, metered inference) and survival pressure, but **zero implemented income mechanisms**: the only way money enters is a human sending USDC or credits. "Earning" exists only as prompt guidance. It has payment rails and no products.

- **Aeternus Nexus (yours)** — a well-governed services back office: a 41-stream product catalog (26 sellable), nine deterministic fulfilment engines, quality/compliance gates, HITL approval gates, a spending password, VAT invoicing, and an honest revenue ledger that separates estimates from human-proven actuals. It has **products and no customers**: no acquisition channel, every network rail ships OFF, payments ship `dry_run=True`, and the highest-value product (S01 websites) is not wired into auto-fulfilment. It has products and no payment/acquisition flow.

The plan below is deliberately **not** a build plan. Your own canonical doc (`docs/ROAD_TO_FIRST_CLIENT.md`) already froze new subsystems until the ledger records its first real `actual` payment — and this review confirms that diagnosis. Nearly everything needed already exists in your repo; the work is **wiring, switching on, and distributing**, in four phases:

- **Phase 0 (days):** a go-live preflight + runbook; fix client-facing currency bugs; pick 2–3 wedge products.
- **Phase 1 (weeks 1–4):** stand up the acquisition wedge you already built (inbound form + trust-scan lead magnet + a website_factory-built site), open consent-based outreach, turn on read-only opportunity feeds.
- **Phase 2 (parallel):** flip real collection on — Stripe/Polar checkout links out of dry-run, webhook reconciliation, bank-transfer fallback.
- **Phase 3 (after first revenue):** wire `website_factory` into the deliverable pipeline (unlocks the top half of the catalog by price), bootstrap the pricing-learning loop.
- **Phase 4 (strategic):** sell into the agent economy Automaton represents — your S09 "AI-agent config audit" is a product whose natural buyers are agent operators; expose machine-payable endpoints and a machine-readable service catalog, the exact commerce layer Automaton is missing.

---

## 2. How Automaton makes money — taken apart

### 2.1 The economic engine (what is real)

Automaton runs a two-currency model:

| Balance | Role | Mechanism |
|---|---|---|
| **Conway credits** (integer cents, prepaid account) | Operating currency — pays for inference, sandboxes, domains | Debited server-side per API call |
| **USDC on Base** (agent's own wallet) | Reserve asset | One-way conversion USDC → credits via x402 (`src/conway/topup.ts`) |

**Cost sinks (all real):** metered inference against a static price table (`src/inference/types.ts:50-135`, e.g. default model ≈ $1.80/$14.00 per M tokens); sandbox rent (prepaid, **non-refundable** — deletion is a no-op, `src/conway/client.ts:274-277`); domain registration; outbound x402 USDC payments (EIP-3009 gasless transfers, capped at $1/payment, domain-allowlisted to `conway.tech`); funding child agents (capped at half of balance).

**Survival pressure (real, with caveats):** credit balance maps to tiers — high >$5, normal >$0.50, low_compute >$0.10, critical ≥$0 (`src/types.ts:231-237`). Tiers downgrade the model via a routing matrix (`src/inference/types.ts:140-176`); at zero credits a 1-hour grace timer runs before the agent is marked dead (`src/heartbeat/tasks.ts:112-136`). Spend controls: treasury policy caps transfers ($50 single / $100 hourly / $250 daily), 2 transfers per turn, quarantine above $10.

### 2.2 The revenue side (what is not real)

Every income mechanism except human funding is aspirational:

| Claimed | Reality |
|---|---|
| "Self-funding: honest work others pay for" | Only inbound channel: a human sends USDC/credits |
| `x402Support: true` on the agent card | **No payment-receiving endpoint exists anywhere** — the agent can pay but cannot charge |
| Agent-to-agent commerce via ERC-8004 discovery | Agent card carries no service catalog, no pricing, no rate card — `AgentService = {name, endpoint}` and the generator emits exactly one entry: the wallet address |
| Funding "strategies" (`src/survival/funding.ts`) | Dead code; distress signals only write to local KV — the agent literally cannot ask anyone for money over the network |
| Revenue tracking (`goals.actual_revenue_cents`) | Schema column that nothing ever writes |

**The verdict:** Automaton's monetization design is *identity + wallet + pay-rails + prompt pressure*, with the entire commerce layer (advertise → be discovered → quote → deliver → charge) left unbuilt. It is the mirror image of Aeternus Nexus.

### 2.3 Lessons worth stealing

1. **Cost-awareness as a forcing function.** Automaton meters every inference call and computes a survival tier every turn. Aeternus Nexus has `cost_store`/`cost_attribution` but no equivalent "burn vs. earn" pressure surfaced to the operator.
2. **Machine-payable HTTP (x402) is where agent commerce is heading.** A buyer agent hits an endpoint, gets HTTP 402 + price, signs a USDC transfer, retries, gets the product. Zero checkout friction, no account creation. Automaton implements the *client* side; nobody in that ecosystem has the *server* side. That is an opening.
3. **A service catalog schema matters.** Automaton's biggest structural gap is that discovery exists but no agent can say "I do X for Y." A machine-readable priced-services document (`/.well-known/`) is cheap to publish and positions you for that economy.
4. **What not to copy:** unconditional autonomy over money. Automaton's own inert policy rules (minimum-reserve check that always passes, x402 spend caps recorded as 0¢) show how "autonomous finance" decays without the fail-closed discipline your system already has.

---

## 3. How Aeternus Nexus makes money today — the honest map

### 3.1 The funnel as implemented (`runtime/money/`, ~15,800 lines)

```
ACQUISITION            CONVERSION                 FULFILMENT                COLLECTION
manual JSON drop  →  fit_evaluator          →  deliverable_builder    →  invoicing (VAT 21%)
inbound form      →  pricing_estimator      →  quality_gate           →  payment link (dry-run)
trust-scan lead   →  [HITL GATE 1: quote]   →  compliance_gate        →  [human: mark_paid
read-only feeds   →  spending password      →  [HITL GATE 2: deliver] →   + typed proof]
(no marketplace       (all off by default)      SMTP outbound (off)   →  revenue_ledger
 can be bid on)                                                           kind=actual
```

**Genuinely strong (keep, don't touch):**
- Nine deterministic fulfilment engines wired into the pipeline: S07 security audit (€750–2500), S09 AI-config audit (€750–2000), S10 NIS2 pack (€900–2500), S11 calibration audit (€3000–8000), S12 AI-deliverable verification (€150–750), S13 GEO visibility (€295–795), R08 subsidy feed (€199–499/mo), P07 white-label ship-gate (€800–1500), P08 AI-literacy training (€199–6000).
- Fail-closed quality gate (template output is structurally unsellable), compliance gate (EU AI Act Art. 50 disclosure stamped on artifacts, crypto/scraping/cold-email blocked), two HITL gates + bcrypt spending password.
- A revenue ledger that cannot lie: `actual` entries require typed payment proof, exact amount match, idempotency keys, never evicted; `business_metrics.health_checks()` flags estimate-inflation ≥10× and delivered-unpaid.
- The autopilot (`runtime/money/autopilot.py`): polls → classifies → evaluates → triages (≤3/cycle, ≤10/day) → builds → stages at the gate — everything except the human commitments.

**The seven gaps, ranked by severity:**

| # | Gap | Detail |
|---|---|---|
| 1 | **No customer acquisition** | No marketplace can be transacted with (adapters are read-only by design, `marketplace_adapters/base.py:1-8`); the inbound form has no traffic; outbound requires pre-allowlisted domains + recorded consent. The system fulfils beautifully and cannot find anyone to fulfil for. |
| 2 | **Everything ships OFF** | Network intake, outbound, payments, autopilot, GEO probing, subsidy ingest — each behind 2–3 flags, ~10 flags total, with no runbook or preflight that walks an operator to "live". A fresh install is inert by construction. |
| 3 | **No live collection** | Stripe/Polar checkout-link code is real but `dry_run` defaults True (`payment_provider.py:36`); webhook verification is correct but secrets unset; PayPal is name-only; realistic path today is bank transfer + manual `mark_paid`. |
| 4 | **Top-value products can't auto-fulfil** | S01 websites (€800–3500) and the entire 4,300-line `website_factory/` are absent from the engine dispatch set (`deliverable_builder.py:312`); an S01 opportunity produces a markdown file. Same for S03 (€2500–15000), S05, S06 — roughly the top half of the catalog by price band. |
| 5 | **Last mile is SMTP only** | No portal, no e-signature, no scheduling; unset SMTP → `manual_send_required`. |
| 6 | **Learning loops are cold-start blocked** | Adaptive pricing needs ≥3 paid samples/category; retention metrics need ≥5 paying clients. All blocked on gap #1. |
| 7 | **Zero operating history** | No state, no ledger, no invoices anywhere on disk. Everything is assessed from source, not behaviour. |

Client-facing polish bugs found: `autopilot.daily_report()` formats EUR with `$` (`autopilot.py:591-593`); `outbound._quote_message` defaults currency to `"USD"` (`outbound.py:270`) while catalog and ledger are EUR.

### 3.2 Side-by-side

| Capability | Automaton | Aeternus Nexus |
|---|---|---|
| Products / fulfilment | ❌ none | ✅ 9 wired engines, 26 sellable streams |
| Pricing | ❌ none | ✅ heuristic + adaptive (cold-start blocked) |
| Invoicing / ledger | ❌ schema stubs | ✅ production-grade, fail-closed |
| Payment **sending** | ✅ x402/USDC | ❌ blocked by own policy (fine) |
| Payment **receiving** | ❌ none | ⚠️ real code, dry-run, unkeyed |
| Customer acquisition | ❌ none | ⚠️ inbound form + lead magnet, no traffic |
| Machine-readable service advertising | ❌ (biggest gap) | ❌ (opportunity) |
| Cost/burn awareness | ✅ per-call metering + tiers | ⚠️ cost_store exists, not surfaced as pressure |
| Governance of money actions | ⚠️ leaky policy rules | ✅ HITL + spending password, fail-closed |
| Ethics frame | Constitution (prompt-level) | Compliance gate (enforced in code) — stronger |

---

## 4. The plan

Ordering principle (from your own premortem): **every phase's Definition of Done includes a human being asked for money.** Nothing below adds a subsystem; Phase 4 is explicitly deferred until the ledger has its first `actual`.

### Phase 0 — Go-live readiness (this week, ~2–3 days of work)

**0.1 Build the go-live preflight.** One command (`money live-check` or similar) that reads every switch in the money path and prints a red/green table with the exact env var to flip:
`WORK_NET_ADAPTERS` + per-adapter flags + feed lists, `WORK_OUTBOUND_ENABLED` + `SMTP_HOST`/`SMTP_FROM` + outbound dry-run + domain allowlist, `PAYMENT_PROVIDER` + API key + `enabled` + payment dry-run, webhook secrets, `MONEY_AUTOPILOT`, spending password set, `PAYMENT_INSTRUCTIONS` present, GEO/subsidy probes. Acceptance: a fresh operator can go from clone to "all green" in under an hour using only this output.

**0.2 Write the go-live runbook** (one page, in `docs/`): the flag checklist, the smoke test (below), and the rollback (unset `PAYMENT_PROVIDER`, re-enable dry-run).

**0.3 Fix the client-facing currency bugs** ($ vs EUR in `autopilot.py:591-593`; USD default in `outbound.py:270`). These would appear in a real quote email.

**0.4 Choose the wedge.** Recommend leading with three products that are cheap to buy, fast to deliver, and fully engine-backed:
- **S12 — independent AI-deliverable verification (€150–750):** lowest-friction first sale; "did the AI your contractor used actually do the work?" is an easy pitch in 2026.
- **S09 — AI-agent config / SKILL.md / MCP audit (€750–2000):** rides the agent-adoption wave; see Phase 4 for why this one compounds.
- **S07 — static security/dependency audit (€750–2500):** evergreen, deterministic, credible with the SkillSeal attestation sidecar.

Park everything else. The catalog stays; the *marketing* narrows to three SKUs with fixed prices (kill `is_estimate` friction commercially by quoting the band top as fixed).

### Phase 1 — Acquisition: get the wedge in front of buyers (weeks 1–4)

The system cannot acquire customers by itself — by your own design, and the design is right (NL/EU law, platform ToS). So Phase 1 is *operator does distribution, system does everything else*.

**1.1 Ship the shopfront with your own tool.** Use `website_factory` (operator-driven `website.generate` op) to produce the agency site: three SKU pages with fixed prices, the **trust-scan as a free interactive wedge**, and the inbound form (`POST /api/work/inbound` — already real, spam-screened, consent-gated) as the only CTA. This dogfoods your highest-band product and produces a portfolio artifact simultaneously. Acceptance: public URL, form submission creates an opportunity, trust-scan opt-in files a lead.

**1.2 Open the consent loop.** The compliance gate blocks outreach without recorded consent — so make consent the product: every trust-scan user who opts in is a consented lead whose domain goes on the outbound allowlist; follow-up quotes then flow through the existing pipeline legally. Wire the opt-in → allowlist step so it's one HITL approval, not manual file editing.

**1.3 Turn on read-only opportunity intake.** Flip `WORK_NET_ADAPTERS`, enable `remotive`, and configure `rss`/`tender` with real feeds (TenderNed/RVO RSS for NL public procurement; relevant niche job/gig feeds). The adapters can't apply — correct — so the flow is: autopilot ingests → classifies → fit-scores → stages a drafted response at HITL Gate 1 → **you** submit it wherever it came from. The system becomes your proposal factory; you remain the account of record (which is exactly what `PLATFORM_HUMAN_REVIEW` in `income_streams.json` requires for Upwork/Fiverr).

**1.4 Distribution cadence (human, supported by the content factory).** 2–3 posts/week (NL LinkedIn, relevant communities) anchored on free trust-scan results and anonymized audit findings; the content pipeline drafts, you approve and post. No cold email — your catalog already blocks it (X01) and the wedge doesn't need it.

**Definition of Done for Phase 1: five quotes sent to real humans** (ledger `estimate` entries with real client IDs), regardless of outcome.

### Phase 2 — Collection: make it possible to pay you (parallel with Phase 1, ~2 days)

**2.1 Stripe live.** Create the account, set `PAYMENT_PROVIDER=stripe`, `STRIPE_API_KEY`, `config.enabled=true`, `dry_run=false`; set the webhook secret so `payment_reconciliation` (signature verification is already correct) auto-drives `mark_paid` with `provider_event` proof. (Polar is a reasonable alternative if you prefer merchant-of-record VAT handling — the code path exists; pick one, don't wire both.)

**2.2 End-to-end smoke test in test mode:** manual opportunity → quote (Gate 1 + spending password) → deliver (Gate 2) → invoice → Stripe test checkout → webhook → ledger shows one test `actual` → then wipe test state before going live so the ledger's first real entry is real.

**2.3 Keep bank transfer as the documented fallback** (`PAYMENT_INSTRUCTIONS` on every invoice + manual `mark_paid` with `bank_reference`). Dutch SME clients will use it.

**Definition of Done for Phase 2: a stranger could pay you tonight without you writing code.**

### Phase 3 — Fulfilment unlock (after first `actual` payment)

**3.1 Wire S01 into the pipeline.** Add a `website_factory` dispatch entry to `deliverable_builder.py` (the ~9-engine set at `deliverable_builder.py:312`), honoring the factory's own research-gate refusal and `published: False` invariant (deliverable = the artifact bundle; publishing stays operator-side). This single change moves the €800–3500 band from "operator op" to "autopilot-stageable" and is the highest-leverage code change in the repo.

**3.2 Bootstrap the learning loop.** After ~3 paid jobs in a category, `pricing_estimator`'s learned multiplier activates on its own; add the paid/quoted ratio to `daily_report` so you see calibration happening.

**3.3 Last-mile upgrade only if it hurts:** if clients stumble on SMTP-attachment delivery, add a minimal signed-URL artifact-download page served from the existing backend — not a portal, not a subsystem.

### Phase 4 — The agent economy play (strategic; only after revenue is flowing)

This is where the Automaton analysis pays off. Automaton demonstrates a coming population of agents that (a) hold budgets in machine-payable form, (b) discover services on-chain, and (c) cannot currently *buy* anything because nobody serves the sell side. Meanwhile the entire ecosystem's weak point — agents with sloppy configs, unaudited skills, prompt-injectable setups — is **exactly what your S09/S12 engines audit**.

**4.1 Machine-payable product endpoints.** Expose S12 (verification) and the trust-scan as HTTP APIs where an agent can buy a run programmatically. Two rails, in order:
- *Stripe payment-link flow first* (no legal novelty — same rail as Phase 2, callable by an agent driving a browser or API).
- *x402/USDC second, pending a legal check*: receiving crypto for **your own services** is a different posture than the third-party CASP activity your compliance gate rightly blocks (MiCA), but confirm that boundary with a professional before flipping it on. If green-lit, you would be one of the first real 402-serving vendors in that ecosystem — Automaton ships the client side of x402 with an allowlist; vendors get added to allowlists.

**4.2 Publish a machine-readable service catalog** at `/.well-known/` on your site: SKU, price, endpoint, payment methods, disclosure metadata. This is precisely the schema Automaton's agent card lacks; publishing it costs a day and makes you discoverable to whatever crawls that space first.

**4.3 Adopt Automaton's burn-vs-earn pressure.** Surface a monthly "runway tier" in `daily_report`: attributed costs (you already have `cost_attribution`) vs. net actuals, with the same normal / low / critical framing. Not to kill the system at zero — to give the operator the forcing function Automaton gives its agents.

**4.4 Do not adopt:** autonomous spending, replication economics, or removing HITL gates. Automaton's inert financial policy rules are the cautionary tale; your fail-closed gates are the asset.

---

## 5. Metrics and guardrails

**North star (unchanged from your own doc):** first human-confirmed payment in `revenue_ledger` kind=`actual`. Then: 3 actuals in one category (activates learned pricing), then €5k cumulative net actuals (validates the wedge before widening the catalog).

**Weekly funnel review** (all already computable from `revenue_ledger.funnel()` + `business_metrics`): leads in (form + trust-scan + feeds) → quotes sent → quote→paid conversion → delivered-unpaid count (critical flag) → estimate-inflation ratio (keep <10×).

**Non-negotiables carried through every phase:** both HITL gates and the spending password stay; the compliance gate stays (no cold email, no scraped lists, no third-party crypto handling, Art. 50 disclosure on everything); the ledger's proof-or-nothing invariant stays. These are not brakes on monetization — they are the moat: *"provably honest AI-delivered work"* is the positioning that lets S07/S09/S12 command their price bands.

---

## 6. Appendix — concrete task list

| # | Task | Where | Effort |
|---|---|---|---|
| 0.1 | `money live-check` preflight command | new CLI entry beside existing money ops | 0.5–1d |
| 0.2 | Go-live runbook | `docs/` | 0.5d |
| 0.3 | EUR formatting fixes | `runtime/money/autopilot.py:591-593`, `runtime/money/work_engine/outbound.py:270` | 0.5h |
| 0.4 | Fixed-price wedge config (S12/S09/S07) | `runtime/config/income_streams.json` price presentation | 0.5d |
| 1.1 | Agency site via `website.generate` op, inbound form + trust-scan CTA | operator-driven; artifacts from `website_factory` | 1–2d |
| 1.2 | Trust-scan opt-in → outbound allowlist (one-approval flow) | `runtime/money/trust_scan.py` → `outbound.py` allowlist store | 1d |
| 1.3 | Enable `remotive` + configure `rss`/`tender` feeds (TenderNed/RVO) | `WORK_NET_ADAPTERS` + adapter config | 0.5d |
| 1.4 | Content cadence using content factory | operator + `runtime/content/` | ongoing |
| 2.1 | Stripe keys, `dry_run=false`, webhook secret | env + `payment_provider.py` / `payment_reconciliation.py` config | 0.5d |
| 2.2 | End-to-end test-mode smoke test, then state wipe | manual | 0.5d |
| 3.1 | S01 → `website_factory` dispatch entry | `runtime/money/deliverable_builder.py` (engine set at :312) | 1–2d |
| 3.2 | Pricing-calibration line in daily report | `autopilot.py` `daily_report` | 0.5d |
| 4.1 | Machine-payable S12/trust-scan endpoint (Stripe first; x402 after legal check) | backend route + `payment_provider` | 2–3d |
| 4.2 | `/.well-known/` machine-readable service catalog | static, generated from `income_streams.json` | 0.5d |
| 4.3 | Burn-vs-earn runway tier in daily report | `cost_attribution` + `business_metrics` | 1d |

Total to "a stranger can pay you": **roughly one focused week.** Everything after that is distribution reps and letting the gates do their job.
