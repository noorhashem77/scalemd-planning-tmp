---
title: "ScaleMD Platform Plan — Assumption Audit and Adversarial Review"
type: review
date: 2026-07-29
reviews: docs/plans/2026-07-29-001-feat-scalemd-healthcare-operations-platform-plan.md
method: 14 parallel review lanes (6 external verification with live sources, 8 adversarial critique)
---

# ScaleMD Platform Plan — Assumption Audit

Review of the original 1,231-line snapshot of `docs/plans/2026-07-29-001-feat-scalemd-healthcare-operations-platform-plan.md`. Every explicit version pin, vendor claim, and regulatory assertion was checked against current primary sources; every implicit assumption (team size, lead times, staffing, schema shape) was hunted for and named; every load-bearing design was attacked for edge cases and compared against alternatives. Resolution notes record later plan changes while preserving the original findings for traceability.

## Verdict

The plan is unusually strong on the things that are normally weak: tenant isolation, external-effect idempotency, evidence immutability, and refusal to promise autonomy. Its security posture is above the bar for a pre-seed healthcare build. Twenty-eight of its explicit technical claims were verified against primary sources and **all but two hold** (the exceptions are both fax-carrier claims, below).

Where it fails is in three specific places, and they are the same failure mode each time: **a control is named without naming its mechanism**, and the missing mechanism turns out to be the hard part.

1. **The fax ingestion design contains a contradiction that cannot be implemented as written** (Sinch no-storage mode vs. "fetch media only from the corroborated API response"). This is not a detail — it is the central security claim of the entire fax slice.
2. **The sanitizer, the one process that parses hostile bytes, is also the author of its own clean verdict and holds write access to the clean bucket.** A parser exploit self-attests. AE12's containment claim does not hold under the stated architecture.
3. **The fencing token that prevents duplicate SMS/claim sends is never given an enforcement point**, and U4 and U9 state opposite rules for what happens when a lease expires mid-dispatch.

A fourth item is smaller but should be fixed immediately because it is a factual error in the plan's own research section: **`docs/patient_recall.md` is an empty file (0 bytes)**, yet the plan describes its contents in detail and cites it as the research basis for the entire recapture product. See S1 below.

The original audit's biggest *unstated* assumption was headcount. On 2026-07-30, the founder confirmed that several engineers will execute in parallel with heavy AI assistance and accepted the six-week target. The plan now states that delivery model explicitly, so C5 is closed as a disclosed capacity assumption rather than treated as a blocker; its original estimate remains below for traceability.

The original billing design had four schema-shape gaps (COB/payer sequence, subscriber vs. dependent, diagnosis pointers/units, billing-provider identity) that were cheap before U7 and expensive afterward; H9 records the primary-claim V1 resolution accepted on 2026-07-30. The recapture domain is missing deceased-patient exclusion entirely, which is a pilot-terminating event class, and never says where a patient's time zone comes from despite TCPA quiet hours carrying per-message statutory damages.

The opposite critique also holds in places: several heavyweight commitments are staged before they protect anything, and each is already re-required by a gate the plan itself defines — so deferring them is free. Meanwhile the plan is genuinely *under*-specified on unglamorous operational controls: there is no AI spend cap, no API rate limit on the very document endpoint designed to centralize all PHI reads, and no local-development story for the S3/SQS core it bans LocalStack from emulating.

None of this is fatal. All of it is fixable in plan text before U1 starts.

---

## Section 1 — Critical: fix before implementation

### C1. The fax media path is self-contradictory and cannot be built as specified

**Technical Perspective.** Severity: critical. `KTD7` (plan:289), `API contracts` (plan:568), `U8 approach` (plan:936), `Live fax gate` (plan:1081), and the F5 sequence diagram (plan:476, `F-->>A: corroborated ... + fixed-origin media`) simultaneously require:

- Sinch **provider-side media no-storage mode**, and
- media retrieved **only** from the independently corroborated authenticated API response, never from the callback.

These are mutually exclusive on Sinch Fax v3. Sinch's HIPAA page instructs customers to uncheck both storage boxes, which "prevent[s] storage of any of your transmitted documents on our servers." `GET /faxes/{id}/file` returns media for 13 months **only if storage is enabled**. With storage disabled, inbound fax content arrives *in the callback body itself* — "Payloads are encoded as forms with a content type of JSON and the actual fax content as a 'file' application/pdf attachment."

So an implementer must choose:

- **(a) Enable Sinch storage** — parks 13 months of PHI at the carrier. That is a data class with a vendor-side purge obligation that `KTD14`/`R8` (plan:330, plan:1023) never models, and it directly enables finding C4 below.
- **(b) Accept callback-body bytes** — which is exactly the untrusted path the entire design forbids.

**Verification.** Sinch primary sources: `developers.sinch.com/docs/fax/hipaa` (uncheck both boxes → no document storage), `developers.sinch.com/docs/fax/api-reference/fax/tag/Faxes/` (`GET /faxes/{id}/file`; inbound delivered via callback as multipart PDF attachment or base64 JSON), `developers.sinch.com/docs/fax/v2-v3migration` (v3 does not support webhook signatures; basic auth only). Traced against plan lines 289, 476, 568, 936, 1081.

**Attack under (b).** With v3 having no webhook signatures, anyone who obtains the callback URL plus the per-service basic-auth credential POSTs a multipart body naming a real clinic destination number with attacker-chosen content. The fax-ID corroboration confirms *a* transmission exists, but **nothing binds the corroborated record to the bytes in the request**. Forged PHI or hostile media lands in a real tenant inbox carrying a genuine provenance record.

**Business Impact.** The fax slice's entire security argument — the thing that justifies U8 existing at all in week 4 — rests on a step that cannot be performed. Discovering this during implementation costs a carrier re-evaluation mid-build; discovering it after go-live is a forged-PHI incident with a clean audit trail attesting it was legitimate.

**Fix.** Resolve explicitly in KTD7 and U8. Either:
1. Keep storage enabled and add "carrier-held fax media" as a retention/purge data class with vendor deletion receipts in KTD14; or
2. Accept callback-body media but require **cryptographic binding**: fetch metadata by ID from the authenticated API and reject the body unless provider-reported size, page count, and content digest match the received bytes.

If Sinch cannot expose a content digest with storage disabled, record that as a **hard diligence failure that triggers the fallback carrier** — do not leave it to implementation. Regardless of choice, add Sinch's two published callback source IPs (34.232.249.173, 44.226.9.173) as a WAF allowlist layer.

### C2. The sanitizer authors its own clean verdict — a parser exploit self-attests

**Technical Perspective.** Severity: critical. `KTD10` (plan:306) gives the sanitizer read-quarantine + **write-promoted-clean**; the topology draws `SAN --> CLEAN` (plan:358); U8 (plan:937) has it validate structure and malware then "write only an approved derivative/result"; promotion "binds the successful result to that exact source version" (plan:545). The result-binding mechanism is **never stated** — and because the sanitizer has no DB and no queue access (plan:320, plan:357), the verdict must travel through S3, i.e. inside the compromised principal's own write scope.

Attack chain: hostile PDF/TIFF triggers a memory-corruption bug in the normalizer (Ghostscript/poppler/libtiff class) → attacker code runs as the sanitizer → writes `{version: X, result: NO_THREATS_FOUND}` plus an attacker-authored "derivative" → the promoter has no independent evidence to contradict it → hostile derivative is promoted, served to reviewers, and fed to extraction.

Every KTD12 containment control (no DB, no secrets, no internet, read-only fs, non-root) limits *exfiltration* and does nothing here, because **the sanitizer's legitimate output channel is the attack channel**. `AE12` (plan:160) claims that under a "parser exploit" the object "cannot be viewed/promoted/sent to AI." That claim does not hold.

**Verification.** Static trace of plan lines 160, 306, 320, 357–358, 545, 703, 937. The finding is the *absence* of any result-authentication mechanism: no signing key (the sanitizer has no secrets by design), no separate attestor, no re-scan of the derivative.

**Business Impact.** One parser CVE in a dependency converts into promoted hostile content reaching staff browsers and the AI extraction path, with the platform's own audit trail recording it as clean. Quarantine holds pre-review, unclassified PHI for every tenant (see C3), so the same exploit reads all of it.

**Fix.** The parsing process must not be the verdict authority.
- Make the **service-authored GuardDuty EventBridge scan result** (which carries `bucketName`, `objectKey`, `eTag`, `versionId`) the only malware-clearance authority.
- Treat the sanitizer purely as a producer of a **candidate** derivative written to a second quarantine bucket, re-scanned before promotion.
- **Remove sanitizer write access to the clean bucket entirely.** Promotion becomes a server-side copy by a separate promoter role.
- If a sanitizer-authored *structural* verdict is still wanted, have a supervisor process in a different task (one that never touches document bytes) sign it.

### C3. Sanitizer scoping to one object version is not expressible with a static ECS task role

**Technical Perspective.** Severity: high (blast-radius multiplier on C2). U2's test scenario asserts the sanitizer "cannot reach … another object/version, or another tenant prefix" (plan:703), echoed at plan:545 and plan:946. ECS `TaskOverride` supports only `containerOverrides`, `cpu`, `memory`, `ephemeralStorage`, `executionRoleArn`, `taskRoleArn` — **no session policy, no session tags**. A `RunTask` call cannot narrow the task role to one `versionId`. `s3:VersionId` exists as a condition key but only in statically authored policies. So a shared sanitizer task role is necessarily scoped to the whole quarantine bucket, and **the U2 assertion as written is untestable** — it will be quietly dropped or asserted falsely.

Compounding: "Random quarantine keys" (plan:544) is load-bearing only if the sanitizer is also denied `s3:ListBucket`. The plan never says so.

**Verification.** `docs.aws.amazon.com/AmazonECS/latest/APIReference/API_TaskOverride.html` — field list confirmed, no session policy. Plan lines 320, 544–545, 703, 946.

**Business Impact.** Quarantine is the one store holding every tenant's unreviewed PHI. Under C2 + C3, a single parser exploit reads all of it, and the U2 test that was supposed to catch this cannot exist.

**Fix.** Specify the mechanism: the orchestrating worker calls `sts:AssumeRole` with an **inline session policy pinned to the exact key + `s3:VersionId`**, passing short-lived credentials via `containerOverrides[].environment` at RunTask; the sanitizer's base identity gets nothing. Explicitly deny `s3:ListBucket` on quarantine. Rewrite the U2 assertion to test the scoped-session behavior.

### C4. Fencing-token enforcement point is never specified; U4 and U9 state opposite lease-expiry rules

**Technical Perspective.** Severity: critical. The plan grants a fencing token at dispatch authorization (`R23` plan:110, `KTD11` plan:310, `U9` plan:983) but **never says where the token is checked**. The vendor does not check fencing tokens, so the token can only guard local DB writes *after* the external call returns — it cannot stop a zombie worker whose lease expired mid-network-call from having its Twilio/Stedi request land.

The only thing that prevents a second real send is a rule that an attempt in `dispatching` whose lease expires is **never re-dispatched**. The plan states this for recapture only — U9 test: "expired dispatch leases become `unknown`, never pending" (plan:991) — while the generic U4 protocol says "Lease expiry allows another worker to continue without creating a new intent" (plan:784). "Continue" is undefined; read as "take over and dispatch a new attempt," it guarantees duplicate SMS/claims, because "without creating a new intent" dedupes at *intent* level, not *attempt* level. The lifecycle diagram (plan:421–433) has no takeover transition, and `dispatch_authorized` (R23/U9) vs `dispatching` (diagram) are never reconciled as the same state.

**Verification.** Traced plan lines 110, 310, 421–435, 771, 784, 983, 991, 1089. The word "fencing" appears five times; no occurrence says what validates the token or when. U4 line 784 and U9 line 991 directly conflict.

**Business Impact.** Duplicate live claim submission (payer duplicate-claim denials, potential false-claims exposure) or duplicate patient SMS. Both are exactly the failure the plan's entire reliability chapter exists to prevent, and the contradiction sits in the shared protocol every domain inherits.

**Fix.** Specify in `KTD5`/`U4` — not only U9:
1. A single CAS `pending → dispatching` creates the attempt row and fencing epoch.
2. Lease expiry while `dispatching` transitions the attempt to `unknown`; a new worker may only **reconcile, never re-dispatch**.
3. Every post-dispatch DB write (attempt result, provider-event application, lease renewal) validates the fencing epoch and rejects stale writers.
4. State plainly that vendor-side duplicate prevention exists only where the adapter has a vendor idempotency key, and record that in each adapter's capability declaration.

### C5. Scope arithmetic vs. unstated team size

**Status (2026-07-30): Closed by founder-provided capacity context.** The six-week target is intentional and assumes several engineers working in parallel with heavy AI-assisted implementation and review. The plan now records that assumption, requires a directly responsible engineer for each active unit, and keeps all integration and verification gates. The original analysis below is retained as historical planning context, not as a current blocker or instruction to extend the schedule.

**Technical Perspective.** Severity: critical (schedule). The plan never states headcount — no "team", "engineer", or "FTE" in 1231 lines; the appendix (plan:1134) says only "founder and engineering checklist."

Counted commitments: 62 test-scenario bullets across U1–U10, many compound (U8 bullet 1 at plan:945 lists ~12 distinct callback/SSRF cases; U9 bullet 3 at plan:991 lists ~11 STOP/appointment timings; AE12 at plan:160 lists 7 hostile-file classes) — realistically **180–250 distinct automated test cases**. Plus 13 verification-gate commands, 9 CDK stacks, 9 migrations, 5 vendor adapters + a fixture EHR adapter, 2 eval harnesses with gold sets, ~8 authenticated web surfaces, 5 runbooks, 8 compliance docs.

Honest per-unit estimate (senior TS/AWS engineers, no onboarding):

| Unit | Engineer-weeks | Driver |
|---|---|---|
| U1 | 1.5–2 | workspace, CI, OpenAPI codegen, boundary lint |
| U2 | 3–4 | cross-account audit + backup with separately administered keys |
| U3 | 4–5 | per-org runtime roles, RLS matrix, break-glass, 7-bullet security suite |
| U4 | 3–4 | outbox, leases, reducers, fault injection |
| U5 | 3–4 | sync, merge/split, amendment, freshness |
| U6 | 2–3 | eligibility vertical |
| U7 | 4–6 | coding + claim lineage + eval harness |
| U8 | 5–6 | sanitizer isolation + extraction benchmark |
| U9 | 3–4 | campaign, consent, dispatch races |
| U10 | 3–4 | security matrix, restore, runbooks |
| **Total** | **~32–42** | excludes certified-coder, counsel, compliance-doc time |

Six calendar weeks requires **5–7 sustained senior engineers**. A 2-person team supplies ~12 engineer-weeks — about a third of need — implying a real calendar of **11–16 weeks**. The strictly serial week table (one unit per week in weeks 3–6) reads like a 1–2 track plan, which contradicts the parallelism the total would require.

**Worse, weeks 1–2 cannot be compressed by headcount at all.** Week 1 runs U1→U2→U3 (strict chain); week 2 runs U4→U5→U6 (strict chain). That is ~1.7 working days per unit on the critical path, while U3 alone carries a 7-bullet security matrix verified against real PostgreSQL through restricted runtime roles — realistically 2+ weeks by itself.

**Business Impact.** A schedule that is wrong by 2–3x at the top of a fundraising or design-partner conversation is a credibility event, and the compression pressure lands on exactly the security work that cannot be safely rushed.

**Fix.** State the assumed team size and per-unit owner. Then either staff 5–7 engineers, re-cut to 11–16 weeks for 2–3 engineers, or explicitly descope (defer the U8 extraction benchmark and U9 entirely to phase 2). Re-plan weeks 1–2 as overlapping partial deliveries — e.g. U3 minimal RLS in week 1, full break-glass/document-revocation matrix in week 3.

---

## Section 2 — High severity

### H1. Rebuildable-projection invariant contradicts the purge design

Reducers must "produce rebuildable projections" (plan:417) and U4 tests that "rolling back a reducer rebuilds without deleting receipts" (plan:781) — full journal retention is a correctness precondition. `KTD14`/`R8` (plan:86, 328–330) require two-phase purge with tombstones, and U10 purges "PostgreSQL, every S3 version/derivative" (plan:1034). **Nowhere are these reconciled.** Purging a patient must tombstone or excise their `provider_events` and evidence-vault objects, after which a reducer rebuild either fails on dangling evidence pointers or **silently resurrects purged data into projections**. Tombstone replay is specified only for restored environments (AE20, plan:1032), never for journal rebuilds. `provider_events` and the evidence vault are also absent as classes from the KTD14 retention matrix.

**Fix.** Add purge tombstone events to the journal; require versioned reducers to consume them (skip/blank purged subjects deterministically); add `provider_events`, `webhook_receipts`, and evidence-vault objects as explicit retention-matrix rows; extend the U10 purge test with "reducer rebuild after purge converges, does not fail, and re-materializes no purged data."

### H2. Replay of a legitimate fax ID re-ingests purged PHI

`AE10` (plan:158) dedupes exact provider-event repeats and plan:1028 explicitly supports operators replaying a stored callback. Purge (plan:330, 1023, 1034) removes tenant document data, keeping only a PHI-minimized tombstone ledger. **Nothing states that fax provider-event identities / ingestion dedupe keys survive as refuse-re-ingest tombstones.**

Attack: after a patient purge or customer termination, replay a callback naming the original Sinch fax ID. Media is retrievable from Sinch for 13 months when storage is enabled (see C1). Corroboration succeeds — the transmission genuinely exists on the correct account/service/destination. The dedupe row was purged. Media is re-fetched and promoted into a tenant inbox. **Purged PHI silently returns and the deletion attestation to the customer is false.** This defeats AE20's "deleted data stays inaccessible and cannot trigger downstream work" (plan:168) for the fax path; U10's purge test (plan:1034) checks S3/vendor/backup surfaces but not re-ingestion via the carrier.

**Fix.** Extend `purge_tombstones` to carry provider-event identity for fax ingestions with a terminal `refused_reingest` outcome outliving the carrier's retention window; have the ingestion path consult it *before* corroboration. Bound operator replay to the reconciliation role plus a time window. Add "replay after purge is refused and audited" to U10.

### H3. Corroboration lookups have no rate limit — unauthenticated amplification DoS on the PHI intake path

Every inbound callback triggers an outbound authenticated Sinch API call (plan:475, 568, 936). The plan specifies body limits before buffering and bounded fingerprints for failed auth, but **no per-source rate limit, no dedupe by provider-event identity before the outbound lookup, no corroboration budget or circuit breaker, no Sinch source-IP allowlist**. "Rate limit" appears only as an input fixture the pipeline must survive (plan:945, 1072), never as a control.

Attack: spray the public `/webhooks/*` route (plan:692) with fabricated transmission IDs. Each request costs one receipt row plus one Sinch API call. Sinch throttles the account; legitimate inbound faxes then fail corroboration and — by the plan's own rule — are never mapped to a tenant. Result: a cheap, remote, unauthenticated denial of fax intake **for every tenant simultaneously**, on documents (referrals, orders, results) clinics are obligated to receive, plus cost amplification and unbounded receipt-table growth.

Note this DoS is *caused by* the security control, which is why it needs an explicit budget rather than being assumed away.

**Fix.** WAF IP allowlist to Sinch's two published callback IPs plus the per-service credential; dedupe on provider-event identity **before** any outbound lookup; token-bucket corroboration quota per vendor account with an alarm; an operator-visible "corroboration budget exhausted" state that holds callbacks for retry rather than dropping them. Add the amplification case to `tests/security/file-ingestion`.

### H4. Scan-completion is never serialized before sanitizer read, and an offline sanitizer cannot do malware detection

Two malware mechanisms are specified and neither is sequenced. plan:544 lists GuardDuty Malware Protection for S3; plan:937 says the no-internet sanitizer itself validates "malware." GuardDuty scanning is **asynchronous** — it listens to S3 object-created events, scans in an isolated VPC, then publishes a result and optionally tags. The plan's own F5 sequence (plan:478–480) goes quarantine → sanitizer with **no scan gate at all**, so the sanitizer routinely parses bytes GuardDuty has not yet cleared.

Meanwhile a no-internet sanitizer implies a signature database baked into the image with no `freshclam` path — by week 6 the shipped signatures are weeks stale, with no stated refresh cadence or staleness alarm.

Also: GuardDuty tagging is best-effort (fails with `ACCESS_DENIED` or `MAX_TAG_LIMIT_EXCEEDED`, emitting a separate "Post Scan Action Failed" event), and EventBridge delivery is explicitly at-least-once. So a tag-presence check is not a safe gate and duplicate results must be idempotent. GuardDuty also publishes **no scan-latency SLA**, so "wait for the scan" is an unbounded wait.

**Fix.** Persist the GuardDuty EventBridge result keyed on `(bucket, key, versionId, eTag)` as the authoritative scan record. Apply the documented tag-based access control (Deny `s3:GetObject`/`s3:GetObjectVersion` unless `s3:ExistingObjectTag/GuardDutyMalwareScanStatus == NO_THREATS_FOUND`, with only GuardDuty allowed to write that tag key) so ordering is enforced by IAM, not application discipline. Either delete the sanitizer's malware-detection claim or specify offline signature refresh via image rebuild plus a signature-age alarm. Add an operator-visible stuck-in-quarantine timeout since AWS publishes no latency bound.

### H5. Per-org role/pool scaling ceiling — and the RLS rewrite trap

`KTD4` (plan:267–269), the security section (plan:536), and U3 (plan:731) make the RLS tenant mapping "derive from `session_user`" with a per-organization non-owner role and per-organization pool, deferring scaling with "revisit this mechanism before tenant-count/pool overhead becomes material."

Total connections = orgs × (API pool + worker pool + scheduler/reconciliation). RDS `max_connections = LEAST(DBInstanceClassMemory/9531392, 5000)`: ~900 on 8 GiB, ~1700–1800 on 16 GiB. **~100 orgs at 10 connections each already consumes most of a db.r6g.large.** RDS Proxy cannot rescue it: 200 Secrets Manager secrets per proxy hard-caps distinct DB users at 200, and per-user pools erode multiplexing.

The deferral is only acceptable if the mechanism is swappable. As written, the `session_user`-derived mapping is baked into every RLS policy across all nine migrations; switching later to single-role + `SET LOCAL` means rewriting every policy on every tenant table, changing pool selection at every call site, and re-running the entire U3/U10 tenant matrix. **That is a rewrite, not a config change.**

**Verdict on the mechanism itself: keep per-org roles for the pilot, conditionally.** The honest comparison favors them on one concrete axis: with single-role + `SET LOCAL app.current_org`, anyone achieving arbitrary SQL execution (injection, compromised dependency in the query path) can issue `set_config` to jump tenants — PostgreSQL cannot restrict who sets a custom GUC, so RLS on `current_setting()` is forgeable from inside a session. `session_user` cannot be forged without credentials. Given HIPAA breach stakes and two pilot orgs, that defense-in-depth is a defensible buy.

**Explicitly ban the hybrid**: one shared pool with `SET ROLE` per checkout. RLS-dependent cached plans are keyed to the executing role (per the CVE-2024-10976 fix), causing per-switch plan invalidation, and `SET` statements cause RDS Proxy session pinning.

**Fix.** Mandate that every RLS policy references exactly one stable SQL function (e.g. `app_current_organization_id()`) rather than inlining the `session_user` → org lookup, so a later swap changes one function plus the pool layer. Replace "before overhead becomes material" with a numeric trigger (e.g. 25 organizations or 40% of `max_connections`) recorded in `docs/adr/0002-tenant-database-roles.md`, and name single-role + transaction-local setting as the designated successor.

### H6. Org onboarding/offboarding needs a DDL and credential-provisioning path that does not exist

F1 (plan:117) has an invited org admin creating tenant configuration at runtime, but per-org roles require `CREATE ROLE`, table `GRANT`s, a login credential, and pool registration per organization. `KTD12` (plan:320) makes migration credentials unavailable to web/API/worker/sanitizer/support tasks, and KTD4's role list (plan:269) contains **no provisioner**. So either onboarding silently requires a human deployment action per org, or a `CREATEROLE` + Secrets-Manager-write capability must be reachable from the app path — contradicting the stated isolation. Offboarding (`DROP ROLE`, `REASSIGN`/`REVOKE`, pool teardown, secret deletion) and per-migration `GRANT` fan-out to N org roles are likewise unaddressed. Fine for two seeded pilot orgs; unstated for the F1 flow the plan itself describes.

**Fix.** Grant all table privileges once to a group role (`tenant_runtime`); each org role is `CREATE ROLE … IN ROLE tenant_runtime WITH SET FALSE` so migrations never enumerate org roles. Define an explicit deployment-path provisioning job (constrained `CREATEROLE`) for org create/destroy. State in F1 that org activation completes asynchronously after provisioning. Also specify how org-role credentials are minted, stored, injected, and rotated — currently `KTD12`'s Secrets Manager coverage is silent on N tenant DB credentials.

### H7. No database role exists for the operator/cross-org read path

F8 (plan:145) and U10 (plan:1020–1021) require operator views spanning organizations: provider health, stale syncs, DLQ depth, unknown actions, quarantine. KTD4 defines only migrations, tenant API/worker, dispatch, and ingress roles; plan:522 rejects "a broad BYPASSRLS worker"; support is metadata-only (plan:734). **No role can lawfully read control-plane rows across orgs.** Under per-org roles the only compliant implementation is iterating every org pool per dashboard render — O(orgs) transactions per page. The same hole applies to the PHI-minimized audit export (plan:361) and to scheduled due-scanners that must find work across orgs before opening a tenant transaction (plan:269 gives the scheduler only "narrow organization-directory access," which does not cover reading due intents).

**Fix.** Add a fifth named role to KTD4: a metadata/reporting role with column-level `SELECT` grants restricted to control-plane tables (`outbox_events`, `webhook_receipts` metadata, `provider_events` identifiers, `operator_work_items`, health projections) and **zero grants** on clinical/billing/document/recapture tables, with tests proving it cannot read PHI columns.

### H8. Proven-absence retry has a race, and AE4 is unimplementable for Twilio

`KTD5` (plan:275) allows automatic retry "only when the provider can prove the original action absent"; `AE4` (plan:152) says recovery "queries by the precommitted provider correlation." Two problems:

**(a) Race.** Absence proven at time T does not preclude a zombie's still-in-flight HTTP request landing at T+ε. Retry after "proven absence" can still yield two real sends unless the retry reuses a vendor idempotency key or waits out a bounded maximum request lifetime. The plan defines no quiet period and no hard client-side request deadline tied to reconciliation timing.

**(b) Vendor reality.** Twilio's Message create API accepts **no idempotency key**, and messages can only be listed by To/From/DateSent — there is no precommitted provider correlation to query, so **absence can never be proven for SMS**. Per the plan's own rule, every ambiguous SMS outcome is therefore permanently manual — a consequence the plan never states. Stedi claims *do* support `Idempotency-Key`, but only for **24 hours**, so an `unknown` claim submission resolved by an operator after 24h cannot rely on same-key retry and must reconcile via 276/277CA correlation — also unstated.

**Fix.** In U4: automatic retry after proven absence additionally requires either reuse of the vendor idempotency key, or elapsed time > lease expiry + hard client request deadline (set a mandatory total HTTP timeout per adapter). Document per-adapter reality in KTD7: Stedi = idempotency key, 24h window, 276/277-based reconciliation beyond it; Twilio = no key, no query, all ambiguous outcomes manual; verify Sinch outbound the same way during diligence. Rewrite AE4 to admit the no-correlation vendor class.

### H9. Four billing schema-shape gaps that are expensive to retrofit

**Status (2026-07-30): Addressed in the platform plan.** The accepted V1 is primary professional claims only. The plan now distinguishes patient from subscriber/dependent; checks multiple policies independently; freezes claim-specific primary-payer responsibility rather than storing one permanent coverage order; adds organization-owned billing-profile versions with one default and optional clinic overrides, an explicit eligibility-requester role/identifier, clinic service locations/place of service, ordered diagnoses, line pointers, units, charges and provenance, balanced totals, and exact adapter evidence; and adds configuration, self-subscriber/dependent, and completeness tests across U5-U7. Stedi remains an adapter rather than the domain model. Secondary/tertiary submission, automated coordination of benefits, normalized prior-payer adjustments, fee-schedule/contract pricing, payment posting, and patient statements are explicitly deferred. The original finding is retained below for traceability.

These are not deferrable features — they change the shape of tables that U7's immutable-revision model freezes.

**(a) Coordination of benefits / payer sequence is absent entirely.** "COB", "coordination of benefits", "payer sequence", and "secondary/tertiary" (payer sense) never appear. `R13` (plan:94) freezes a singular coverage per claim revision; the eligibility intent freezes a singular "selected coverage" (plan:851); `coverages` (plan:517) has no responsibility-sequence attribute. U6 (plan:855) and AE6 (plan:154) reframe two active coverages as a *conflict requiring biller choice*, but dual active coverage (Medicare+Medigap, commercial+spouse plan) is the **normal COB case, not an anomaly**. Even a primary-only 837P requires SBR01 payer responsibility sequence; a later secondary 837P requires the primary payer's claim/line CAS adjustments and paid amounts (Loops 2320/2330).

**(b) Subscriber vs. dependent is never modeled.** The word "subscriber" appears nowhere in 1231 lines. A 270 is structured differently for a dependent (Loop 2100D under subscriber 2100C), and an 837P requires SBR02 relationship code plus Loop 2000C/PAT when patient ≠ subscriber. Family/spousal/pediatric coverage is routine in any outpatient specialty — **this is hit in Stedi test mode during U6/U7, not just at go-live.**

**(c) Diagnosis pointers and units are absent from the suggestion, review, and claim-line model.** `coding_suggestions`, `coding_reviews`, `claim_lines`, R11/R12, and the U7 review workflow never mention diagnosis-to-procedure linkage (837P SV107, max 4 pointers/line, 12 diagnoses/claim) or service units (SV104). Consequences: an 837P line cannot be generated, so U7's "validated sandbox 837P" milestone fails; KTD9's MUE edits are per-unit edits and cannot run without a units field; and medical-necessity linkage — a top denial driver and a core certified-coder decision — has **no review step and cannot be scored by the eval harness**.

**(d) Billing-provider identity, place of service, and service facility are absent.** "NPI", "taxonomy", "EIN", "tax ID", "place of service", "rendering", "billing provider", "service facility" never appear. `providers` are EHR-synced rendering clinicians; nothing holds ScaleMD-side billing identity per org/clinic: group NPI (type 2), EIN, taxonomy, billing/pay-to addresses, POS, service facility (837P Loops 2010AA, 2310B, 2310C, CLM05). F1 onboarding configures clinics, users, and integrations but no billing identity. **This blocks the sandbox milestone itself**: Stedi's test 835 identifies the payee by the billing provider's tax ID, so U7's 837P→835 correlation requires billing tax ID configuration to exist.

**(e) Related: charge amounts have no source.** "Charge", "fee schedule", "billed amount" never appear. 837P requires CLM02 total and SV102 line charges, and Stedi's test 835 echoes submitted charge amounts. `R9`'s source contract (plan:90) enumerates patient/encounter/note/provider/coverage/amendment/pagination/deletion/merge/completion — but not charges. Whether charges come from an EHR charge export or a ScaleMD fee schedule is an unowned product decision.

**Fix.** Add payer responsibility ordering to the coverage model and freeze an ordered coverage set + billed payer sequence position on claim revisions; capture 271 other-payer/COB segments; retain line-level CAS/AMT on `remittance_events`. Add subscriber member ID, relationship code, and subscriber demographics to `coverages`, frozen in eligibility intents and claim revisions, with dependent-inquiry fixtures in U6. Have the suggestion model propose units and diagnosis linkage per candidate with evidence; add pointer/unit strata to the gold set and eval report. Add a billing-configuration entity (org/clinic billing NPI-2, EIN, taxonomy, addresses, POS defaults) to F1/U7 and to the Week-0 partner checklist. Add charge/fee source to R9.

### H10. Deceased patients are never excluded from campaigns

**No text anywhere excludes deceased, discharged, or inactive patients.** Grep for deceased/death/died/discharge across 1231 lines returns zero hits. The damage is structural, not a missing checklist item: U5 (plan:814) limits recapture sync fields to "approved contacts, consent facts, appointment/visit status, provider, appointment type, and approved code groups" — **patient living/active status is not in the minimum sync set**, so the rule AST (plan:979) cannot filter on it and the R23 dispatch recheck (plan:110) cannot enforce it. U9 tests and the live-recapture gate cover every race except this one.

Texting a deceased patient's phone ("time to schedule your visit") reaches a grieving family. It is a pilot-terminating, press-worthy event that Brevium-class competitors treat as a baseline exclusion.

**Fix.** Add deceased/inactive status to the R19 minimum sync set; make it a hard suppression in the R23 recheck (same class as STOP); add an acceptance example for "patient marked deceased in EHR after enrollment cancels pending intents and blocks future sends"; add to U9 tests and the live-recapture gate.

### H11. Quiet-hours time zone source is never defined

The plan checks "quiet hours/time zone" at dispatch (plan:110), snapshots quiet hours at activation (plan:979), tests "DST boundary, unknown time zone, quiet hours" (plan:993), and gates on it (plan:1088) — but **never says where a patient's time zone comes from**: clinic location, patient address, phone area code, or an org default. The "unknown time zone" test proves the authors know it can be missing, yet neither derivation nor fallback policy (hold vs. clinic TZ) is specified. Area-code derivation is wrong for ported/relocated numbers; clinic TZ is wrong for traveling patients. TCPA quiet-hour violations carry per-message statutory damages.

**Fix.** Name the derivation order explicitly (e.g. patient address ZIP → clinic TZ fallback; never area code alone), define unknown-TZ policy as hold-and-most-conservative-window, and record the chosen TZ source in the frozen message intent so the historical send decision is reproducible.

### H12. Quiet hours are modeled as config, not as a state-law floor

R20/R23, KTD11, and U9 treat quiet hours as a staff-set campaign field. But **Florida's FTSA restricts to 8am–8pm local (not the federal 9pm), bans Sunday solicitation, and caps contacts at 3/24hr; Oklahoma cuts off at 8pm with a 3-call cap; Washington's CTSA adds a private right of action with a broad "commercial solicitation" definition.** As of 2026 the industry petition to let prior express written consent override the federal 8am–9pm window remains unresolved at the FCC, so **consent does not currently unlock later sends**. A single staff-configured 8am–9pm window violates FL/OK law for those states' residents.

**Fix.** Add a jurisdiction-aware quiet-hours/frequency floor keyed to **recipient state**, not just time zone, that staff configuration cannot loosen. Name FL/OK/WA in the live-recapture gate rather than a generic "quiet hours/time zone" line.

### H13. Shared phone numbers: consent is not patient-bound

`R22` (plan:109) keys consent/suppression by phone, channel, purpose, source, disclosure version, timestamp, revocation — **no patient dimension**. `R21` enforces exclusivity per organization+patient. When two patients share one phone (spouses, parent+children — routine in family practice and pediatrics):

- Both may hold simultaneous active enrollments, sending **two interleaved cadences to one number** with nothing deduplicating or frequency-capping per phone. R23's "duplicate intent under a shared patient/recipient lock" reads as per-(patient, recipient), so two patients' intents take different locks and never see each other.
- A phone-keyed consent record captured for patient A **silently authorizes messages about patient B**, misrepresenting who consented.
- STOP's org-wide phone suppression correctly fails safe for both, so only over-messaging and consent misattribution remain — but those are exactly the "duplicate outreach" failure the plan's own problem frame (plan:58) promises to avoid.

Consent-ledger key shape is hard to retrofit after U9's migration ships.

**Fix.** Add patient/consenting-party identity to the consent-event record; add a per-phone cross-patient dispatch check (frequency cap or hold-for-review when a second patient's intent targets a phone with an active cadence); clarify that the R23 lock is per recipient phone; add a shared-phone acceptance example.

### H14. Twilio message redaction disables all Twilio-side STOP handling

The messaging boundary (plan:556–561) and KTD11 (plan:981) treat redaction and Advanced Opt-Out as two features to sequence. Twilio's own error dictionary shows **Phone Number Redaction is flatly incompatible with (a) Advanced Opt-Out and (b) Twilio's baseline default STOP/STOPALL/UNSUBSCRIBE/CANCEL/END/QUIT keyword filtering** for both Long Code and Short Code. Twilio requires you to fully self-manage opt-out keyword handling and then contact Support to disable all Twilio keyword handling account-wide.

The plan never states that enabling phone-number redaction makes **ScaleMD's own webhook handler the sole carrier-mandated STOP-compliance mechanism with zero Twilio-side backstop**. (Body-only redaction, `ContentRetention=discard`, is a separate setting and does not appear to conflict.)

**Fix.** Decide and document redaction scope (body-only vs. phone-number) before enabling either. If phone-number redaction is adopted, require Twilio Support confirmation that default/Advanced Opt-Out handling is disabled, and release-gate coverage proving ScaleMD's own STOP/HELP/START handling covers every carrier-required keyword with no fallback.

### H15. 10DLC registration is a recurring per-clinic SLA, not a Week-0 task

The Week-0 checklist (plan:1143) and risk row (plan:607) frame 10DLC registration as a single kickoff action. Twilio's current onboarding docs state: **"Due to an increase in campaign submissions, campaign reviews take 10-15 days"**; brand approval is near-instant for straightforward businesses, but ISV-registered secondary/end-customer brands requiring manual review take **7+ days**. This is a **recurring per-clinic cost** — each new design-partner clinic needs its own brand + campaign cycle — and resubmission after rejection resets the clock.

**Fix.** Reframe as a per-tenant onboarding SLA (~2–4+ weeks, longer with resubmission) in U9, the release gates, and the partner-onboarding runbook. Budget lead time for every future clinic.

### H16. U10 runs before U9, silently excluding recapture from the go/no-go pack

The unit index (plan:630) says U10 depends on "U2-U7 plus each selected pilot-capability unit from U8-U9"; the U10 body (plan:1007) says "U2-U9" — two different dependency statements. The week table runs **U10 in week 5** ("Production go/no-go evidence assembled") **before U9 in week 6**. U10 commits to "a go/no-go checklist per live capability… recapture can activate independently," and the live-recapture gate requires U9 test evidence (dispatch fencing, merge, template safety). So either the week-5 claim silently excludes recapture (never stated) or U10 reopens in week 6+ (never stated). **The plan never says who assembles the recapture pack or when.**

**Fix.** Reconcile the two dependency statements and state explicitly: week-5 U10 assembles billing + fax evidence only; the recapture go/no-go pack is a distinct deliverable after U9.

### H17. CPT license vs. week-3 U7 scope — E/M and modifiers *are* CPT content

**Status (2026-07-30): Deferred by founder direction; not a current blocker.** CPT licensing is no longer a customer-zero or U7 scheduling dependency. The platform plan keeps one replaceable terminology boundary and defers the commercial/product and AI-terms decision until before CPT is enabled for a design partner or production. The original finding and recommended fallback remain below as historical context, but no licensing work or U7 split is planned now.

Stop condition (plan:39): "Do not develop, test, retrieve, or display CPT content until ScaleMD has the appropriate product/distributor license." Yet R11 (plan:92) promises CPT, modifier, and E/M suggestions; U7 (week 3) depends on "CPT license before any CPT content" (plan:875); its eval report includes "modifier/E/M behavior" (plan:896).

**E/M codes (99202–99215) and CPT modifiers are AMA CPT content.** So week-3 shadow coding is effectively ICD-10-CM + HCPCS Level II only unless the AMA license closes within ~3 weeks of week 0 — an unstated lead-time assumption, and AMA distributor + AI licensing is typically a multi-week-to-month negotiation. Likewise F3's "validated sandbox 837P" and the customer-zero Stedi 837P demonstration require procedure codes on service lines; an HCPCS-only synthetic-claim workaround is possible but never stated. The stated fallback (plan:891, empty license-gated CPT provider) covers data import but not the E/M eval metric or 837P line coding.

**Fix.** State the CPT-license lead-time assumption explicitly. Define the licensed-CPT-absent variant of U7: ICD-10-CM + HCPCS-only suggestions, HCPCS-coded synthetic 837P fixtures, modifier/E/M eval strata deferred to a license-gated addendum.

### H18. The 200-encounter gold set has no source, no expert, and a deferred prerequisite

Customer-zero criteria (plan:178) require "at least 200 specialty-representative, certified-coder-adjudicated encounters before pilot accuracy is assessed," with R14 making a certified coding expert own it. But:

- **No certified coder exists** in the actor list or any staffing statement — who hires and pays this person is never stated.
- Adjudicating 200 encounters is realistically **2–4 weeks of credentialed-coder work**, unbudgeted.
- Encounters must be "specialty-representative" while the first specialty is a **deferred decision** (plan:218) resolved only with the first design partner — yet plan:214 claims deferred items "do not block the customer-zero implementation."
- With synthetic data only, someone must **author 200 realistic specialty encounters** worth adjudicating — a large unbudgeted content effort.
- Most outpatient encounters carry E/M codes, colliding with H17.

Separately, **200 encounters cannot support the per-code-family accuracy claims the eval report promises.** A single specialty's code mix is heavily concentrated: n≈50–150 for dominant families (95% CI width roughly ±7–14 points) and n<10 for tail families, where per-family precision/recall is statistically meaningless. Mitigating: the plan correctly refuses to gate autonomy on aggregate accuracy (R14, plan:224), so exposure is misleading pilot reporting rather than unsafe automation.

**Fix.** Add an explicit workstream: recruit/contract a certified coder in week 0; name the synthetic-encounter authoring effort and hours; either move the 200-encounter bar out of customer-zero or acknowledge that specialty selection *is* a customer-zero blocker. In the eval report, enforce a minimum per-stratum n (≥30) with Wilson intervals, label under-threshold families "insufficient data," and state that 200 encounters supports aggregate and top-family metrics only.

### H19. Separation-of-duties controls require 3–4 distinct privileged humans

KTD12 requires separately administered keys where key administrators cannot decrypt and production administrators cannot delete protected copies; break-glass (plan:539, 734) requires separate operator and approver identities with no self-grant; the Week-0 checklist requires account boundaries "with separated administrators"; human validation (plan:1097) requires a security/compliance owner reviewing deployed configuration. That is **at least 3–4 distinct privileged people** (app admin, key/backup admin, break-glass approver, security reviewer). Combined with C5's unstated team size, a 1–2 person build **cannot honestly pass its own U10 gates** ("Break-glass self-grant… are proven," plan:1030) without role-separation theater.

**Fix.** Enumerate the named privileged roles and the distinct humans or contracted parties filling each, as a Week-0 checklist item. If the team is smaller than the role count, state the compensating-control plan.

---

## Section 3 — Medium severity

### Reliability and operations

- **M1. Control-plane tables have no pruning policy, and `idempotency_records` TTL collides with unbounded redrive.** `outbox_events`, `idempotency_records`, `processing_leases`, `webhook_receipts`, `provider_events` are named (plan:516) with no TTL/archival anywhere; KTD14 is framed around PHI classes. Critically, SQS retention is bounded (≤14 days) but operator DLQ replay/redrive (plan:785, 1028) is **unbounded in time**, so pruning idempotency records on a fixed TTL reopens duplicate execution on a late redrive. Multi-instance outbox-relay coordination (`FOR UPDATE SKIP LOCKED` or leader lease) is also unspecified for when the worker scales past one replica. *Fix:* delete/archive outbox rows N days after confirmed publish; key idempotency to intent/attempt identity that lives as long as the intent (redrive-safe) rather than a standalone TTL table, or bound redrive age explicitly; specify `SKIP LOCKED` batch claim.

- **M2. "Unknown never times out back to pending" has no operational bound.** Safe but unbounded. Since Twilio-class adapters can never prove absence (H8), every crashed/timed-out SMS dispatch is a **permanent** manual item, and a vendor outage during a campaign wave converts an entire dispatch burst into unknowns at once. U10 alarms include "unknown outcomes" — a count, not an age. No unknown-age SLA, no escalation loop, no bulk-resolution tooling, no automatic vendor circuit breaker (kill switches at plan:775/1029 are manual). *Fix:* oldest-unknown-age metric and SLA alarm per domain; automatic reconciliation cadence per queryable adapter; automatic vendor-health circuit breaker pausing new dispatch; operator bulk-resolution for outage cohorts.

- **M3. A silently stopped EventBridge Scheduler is undetectable by the planned alarms.** The Scheduler-wakes-DB-scanner pattern is correctly duplicate-tolerant and self-healing on a missed fire. But if the schedule is disabled or misconfigured, queues drain and go quiet — and **queue-age alarms read empty queues as healthy**. Due recapture sends, eligibility pre-checks, and reconciliation runs stall silently. *Fix:* a DB-derived "oldest past-due unsatisfied intent / overdue reconciliation-run age" gauge per domain, plus a scheduler heartbeat canary.

- **M4. SQS visibility timeout vs. PostgreSQL lease interplay is unspecified.** Two overlapping in-flight mechanisms with no stated coupling: when SQS redelivers while a valid DB lease is held, the second consumer's required behavior (back off and re-queue vs. fail toward DLQ) is undefined; so are lease heartbeat/extension for long tasks and the rule that a message is deleted only after commit. Wrong defaults inflate DLQs with healthy work or strand messages. *Fix:* delete only after commit; lease-race loser releases with delay, not an error; lease heartbeat for long work; receive-count DLQ thresholds sized so lease contention alone cannot dead-letter.

- **M5. AE2 conflates transient tenant-resolution failure with a security failure.** AE2 (plan:150) sends any missing/forged organization envelope to "a non-retryable security failure." But resolution can fail *transiently* (org-bound pool briefly unavailable or still provisioning per H6, DB timeout during ownership verification) — dead-lettering legitimate work. Also unaddressed: an envelope whose organization was terminated mid-flight, and the fact that `operator_work_items` appear org-scoped so an unresolvable-org DLQ item has **no owner**. (The DLQ PHI question itself is fine: envelopes are metadata-only.) *Fix:* classify three ways — ownership mismatch/forged = non-retryable security event; infrastructure/transient = retryable with backoff; unknown/terminated org = platform-scoped operator queue.

### Document and web security

- **M6. Sanitizer output lands in the clean bucket before promotion, so bucket membership is not a trust boundary.** The sanitizer writes promoted clean objects (plan:306, 358) while promotion is a *database* state gate (plan:306, 545). Therefore the clean bucket **physically contains objects that have not passed the gate**, and "extraction/AI can read promoted objects only" is enforced only by each reader remembering to resolve through the DB-recorded version rather than by key. Any path that resolves by key — an extraction retry, an operator tool, a thumbnail backfill, a future conversion worker — reads unpromoted output. *Fix:* a third bucket (derived-pending); sanitizer writes only there; the promoter role server-side-copies into clean after the version-bound record exists. Then "in the clean bucket" becomes a true invariant. (Subsumed by C2's fix if adopted.)

- **M7. The cookieless viewer origin contradicts the cookie-authenticated document endpoint.** plan:537 routes all document reads through an authenticated endpoint rechecking membership per preview/range/export, with presigned URLs prohibited and no PHI in the URL, authenticated by the `SameSite` HTTP-only session cookie. plan:538 then requires rendering "on an isolated cookieless origin or sandboxed viewer." **A genuinely cookieless origin sends no session cookie**, so its range reads cannot authenticate, and no alternative credential is named. Implementers will resolve this either by dropping the isolated origin (putting attacker-supplied document content in the same origin as the session cookie) or by inventing a URL token — reintroducing exactly the bearer credential the presigned-URL ban exists to prevent. *Fix:* specify a short-TTL capability token bound to (session id, document version, action), delivered via `postMessage` or POST body — never a query string — validated server-side against live membership on every range read. State which of "isolated origin" vs. "sandboxed iframe" is chosen; they have different threat models.

- **M8. PDF.js renders attacker-supplied faxes with no version pin, no eval posture, and no defined normalization output.** KTD3 selects PDF.js/react-pdf for "sanitized read-only derivatives." The input is attacker-controlled — anyone who knows a clinic fax number can send arbitrary bytes. The plan never states that preview rendering uses a *rasterized* derivative rather than the normalized PDF, and PDF→PDF normalization commonly preserves embedded font programs. **CVE-2024-4367** (fixed in 4.2.67) is arbitrary JS execution in the hosting origin from a malicious font, exploitable because `isEvalSupported` defaults true — no PDF-scripting feature involved, so "we stripped JavaScript actions" does not cover it. Combined with M7, that JS may run on the authenticated origin. *Fix:* define the preview derivative as rasterized page images (PNG/WebP), reserving PDF strictly for forced original download; if a normalized PDF must be previewed, enumerate exactly what normalization strips. Set `isEvalSupported: false`, pin `pdfjs-dist` with a CI advisory gate, and serve the viewer under a CSP without `unsafe-eval`.

- **M9. Input-format defenses are PDF-only; fax is natively TIFF.** Every file-safety control names PDF and only PDF (plan:479, 544, 937). But R16 covers "every fax or upload," Sinch exposes a `fileFormat` variant, and fax is natively CCITT G3/G4 raster. libtiff has a continuous stream of memory-safety CVEs (CVE-2025-9900 heap overflow, CVE-2025-8176 use-after-free through 4.7.0, CVE-2024-7006 null deref). The "bounded CPU/memory/disk/pages/time" envelope bounds resource exhaustion, not memory-corruption RCE — and **"pages" is not knowable for a raw TIFF until you have parsed the IFD chain**, i.e. the bound is enforced by the code you are trying to protect. The U8 hostile-file list has no TIFF case at all. *Fix:* enumerate the exact accepted MIME/magic set and reject everything else before any decoder runs; enforce pre-parse byte caps and structural caps (IFD chain length, strip/tile count, declared pixel dimensions) before full decode; prefer a memory-safe decoder or a separate lower-privilege decode pass for raster. Add TIFF fixtures: deep IFD chains, IFD loops, huge strip counts, G4/JBIG2 decompression bombs, dimension overflow.

- **M10. Outbound fax has no send-time recheck, unlike SMS.** R23/KTD11 give SMS a mandatory short locked recheck immediately before each send. Outbound fax gets none: F6 freezes the recipient snapshot at confirmation and U8 freezes it in the intent, but **nothing revalidates the recipient at dispatch and no TTL bounds intent age**. If an intent is held by backoff, an operator pause, or a vendor outage while staff correct a wrong recipient number — or the number is reassigned at the carrier — the frozen snapshot still sends a full patient chart to the superseded number. The plan acknowledges the aftermath ("the UI does not imply recall is possible," plan:951) but has no preventive control. **A misfaxed chart is a reportable disclosure; a mis-sent neutral SMS is not** — the asymmetry runs the wrong way. *Fix:* mirror R23 for outbound fax — a short locked recheck of recipient record version and validity before dispatch authorization, plus an explicit intent TTL beyond which re-confirmation is required. Add "recipient corrected between confirmation and dispatch" and "intent exceeds TTL" to U8 tests.

- **M11. Content-Disposition and filename handling are entirely unspecified.** plan:537 requires "originals force download" and plan:538 requires `nosniff`, but the strings "Content-Disposition" and "filename" appear nowhere in 1231 lines. Inbound fax and upload filenames are fully attacker-controlled. Concrete attacks: CR/LF in a filename echoed into `Content-Disposition` yields header/body injection on an authenticated PHI endpoint; a file named `referral.pdf` whose bytes are HTML/SVG is safe only if `Content-Type` comes from sanitizer-verified magic bytes rather than the claimed type (never stated); RTL-override (U+202E) and homoglyph filenames disguise the real extension from a records clerk. `nosniff` only helps once the declared type is trustworthy. *Fix:* never echo the source filename; serve a server-generated name from document id + version + verified extension; set `Content-Type` exclusively from verified magic bytes; always `Content-Disposition: attachment` with RFC 6266 encoding; strip control characters and bidi overrides; keep the original filename as escaped display metadata only.

- **M12. Cross-org users: active-org transport and client cache isolation on switch are unspecified.** Server side is well covered. Two gaps remain: (a) the plan never says **where the active organization lives per request** — if it is a server-side session attribute or cookie rather than the URL path, a forged same-site navigation can flip a multi-org user's ambient context so subsequent legitimate requests act in the wrong org, which CSRF tokens on mutations do not prevent; (b) the mandated TanStack Query cache is **client state** — without org-scoped query keys and a cache reset on switch, org A responses render inside org B's UI in the same browser session. AE1/AE2 and the U3 matrix test server denial paths only. *Fix:* put the organization id in the URL path for every authenticated route, revalidated per request, with no ambient active-org cookie; namespace all query keys by org id and clear the cache on switch; add an e2e test asserting no stale cross-org data renders after a switch.

### Domain and vendor

- **M13. Phone validity omits line-type lookup.** R23 and the live gate check "phone validity" and U9 tests "invalid phone," but validity is never defined to include line-type intelligence (mobile vs. landline vs. VoIP), and Twilio Lookup is never mentioned. EHR contact fields are frequently home landlines; SMS to a landline fails post-acceptance (Twilio 30006) or converts to a voice readout on some carriers — **delivering a robotic clinic message with no STOP mechanism**. Format-only E.164 validation passes these. *Fix:* define validity to include a line-type lookup at enrollment or first-intent creation, cached with a recheck interval; route landline/VoIP-only patients to a visible exclusion bucket in campaign preview.

- **M14. Scheduling-link security properties are unspecified.** R22 requires "opaque short-lived links" and U9 repeats it; template lint rejects PHI in link/query data. Unstated: token entropy, expiry, single-use vs. reusable, enumeration rate-limiting, and — most important — **what the landing page reveals to whoever holds the phone**. If it opens a booking context showing patient name, clinic, and appointment type, then after phone reassignment (a case the plan itself tests) or on a shared phone, the link discloses PHI-adjacent data to a third party with no authentication. Contrast with document access, where the plan prohibits presigned URLs and specifies revocation in detail; the SMS link — sent to an *unauthenticated* recipient — gets one adjective. *Fix:* ≥128-bit token, defined expiry, revocation on STOP/suppression/merge/reassignment, landing page reveals only clinic identity until an identity challenge (e.g. DOB) passes; add link-enumeration and post-reassignment-link-open tests.

- **M15. Minors and guardians are never mentioned.** Zero mentions of minors, guardians, parental consent, or age transitions. The messaging boundary covers phone reassignment and merge-consent but not who may consent for a patient under 18, guardian-phone vs. patient-phone, or what happens to guardian-granted consent when the patient turns 18 (it should not silently carry over). If the design partner is pediatrics or family practice this is a launch blocker; even adult specialties see minors. Compounds H13: a guardian's phone+purpose consent record has no way to express "on behalf of patient X." *Fix:* add a consenting-party/relationship field to consent events; add DOB/age to the R19 minimum sync set with an age-of-majority rule; add an age-transition test.

- **M16. Language preference and non-English opt-out keywords are absent.** The only "language" in the plan is "neutral clinic language." Campaign versions freeze one template with no per-patient language preference in the R19 sync set and no multilingual support. Two consequences: Spanish-only patients receive English outreach (depressing the funnel the product is sold on); and under FCC revocation rules opt-out by **any reasonable means** must be honored, while U9 tests "alternative opt-out wording" without naming non-English keywords (ALTO, PARAR) and Twilio's default keyword set is English-only. *Fix:* add language preference to the R19 sync set, support per-language template variants within one campaign version, extend the alternative-opt-out test to Spanish keywords with ledger suppression recorded.

- **M17. Carrier filtering and campaign suspension have no operator visibility.** The generic attempt lifecycle handles terminal failure and U9 tests "vendor timeout," but there is no SMS-specific failure taxonomy: carrier content filtering (30007), landline unreachable (30006), or TCR/carrier suspension of the 10DLC campaign — which **kills every send silently** while each attempt reads "failed." The U10 alarm list has no delivery-failure-rate or filtering-rate metric and no auto-pause threshold. Elevated 30007 rates are the leading indicator carriers use before suspending a campaign, so invisibility here risks losing the registered campaign itself. *Fix:* add an SMS error-code taxonomy to the Twilio adapter contract, a delivery-failure-rate alarm with campaign-level auto-pause, and an operator view distinguishing "carrier filtered" from ordinary failure.

- **M18. Re-enrollment policy after completed or canceled enrollment is undefined.** The lifecycle terminates `completed_visit`, `canceled`, and `ineligible` at `[*]`, and uniqueness is a *partial* index on active/paused, so re-enrollment is structurally possible — needed for the legitimate "lapsed again next year" case. But no re-entry policy exists: no minimum interval, no annual per-patient contact cap, and **nothing prevents the next evaluation cycle from immediately re-enrolling a patient whose enrollment staff just canceled**. Staff cancellation without STOP expresses "stop texting this patient," yet texting resumes on the next cycle. *Fix:* staff cancellation creates a patient-level campaign exclusion (distinct from suppression) until explicitly lifted; completed enrollments impose a configurable cooldown; add cancel-then-reevaluate tests.

- **M19. Carrier throughput ceilings can push an authorized send outside the quiet-hours window.** U9 rechecks quiet hours immediately before authorizing, then hands to Twilio. But Twilio's **T-Mobile daily cap is applied at the EIN level and shared across all brands/campaigns under that EIN** (so multiple clinics under one ISV structure throttle each other), and Twilio queues outbound messages per sender for up to ~10 hours before failing (21611/30001), dropping messages whose ValidityPeriod expires (30036). **A message authorized just inside the window can be transmitted well outside it**, which the pre-send recheck cannot detect after authorization. *Fix:* make sender/EIN-level queue depth and throughput an input to dispatch authorization (hold rather than authorize when backlog risks a post-window send); treat as a distinct disqualifier class.

- **M20. Recapture message classification has state-law stakes not surfaced in the gate.** KTD7 correctly defers purpose classification to counsel, but the plan doesn't flag that **FTSA (FL) requires prior express *written* consent with no established-business-relationship exception** for anything classified as telephone solicitation, versus the lower federal "prior express consent" bar for non-solicitation healthcare messages. Campaigns encouraging booking billable visits are a plausible solicitation-classification target, requiring written-consent evidence the generic consent ledger doesn't explicitly guarantee. *Fix:* add a release-gate line requiring the consent-capture flow to support a **written**-consent evidence chain before enabling campaigns to FL/OK/WA residents.

- **M21. Phone-reassignment policy doesn't name the FCC Reassigned Numbers Database.** The messaging boundary says "maintain a phone-reassignment/validity policy." The actual TCPA safe harbor requires querying the **FCC's RND (reassigned.us)** within 30 days and receiving a "No" — the safe harbor applies only to that database, **not to generic third-party validity services**. The plan's generic phrasing specifies neither RND nor a recurring re-query cadence for phones in active enrollments. *Fix:* name RND explicitly and define a ≤30-day re-query cadence as part of the R23 dispatch recheck.

- **M22. Payer enrollment lead time is unquantified.** The plan correctly treats enrollment as deferred and gated, but never quantifies it. Stedi's own blog: "After the enrollment is submitted, it's a black box; days or weeks go by with no status updates," with no per-payer-type breakdown. Government payer EDI enrollment commonly runs weeks. Structurally fine; understated for founder and design-partner expectation-setting. *Fix:* quantify in the risk table, and start enrollment for the partner's **actual** top payers in week 0 rather than only "discussions."

- **M23. X12/WPC implementation-guide licensing is never addressed** — unlike CPT, which gets a first-class gate. X12 TR3 guides are proprietary, ~$600+ per transaction set via store.x12.org. Because ScaleMD builds entirely on Stedi's JSON representation rather than authoring/parsing raw X12, it **most likely does not need to purchase WPC guides** — Stedi has performed that translation and exposes machine-readable JSON Schema artifacts. That materially de-risks it, but **the reasoning appears nowhere in the plan**. *Fix:* add one sentence to KTD7 stating that ScaleMD builds against Stedi's JSON representation specifically to avoid direct X12/WPC licensing exposure, and that raw X12 is stored only as pass-through evidence received under Stedi's covered clearinghouse role, not authored or redistributed. Confirm against Stedi's API Terms before U6/U7.

- **M24. Stedi test 835s always pay in full — denial/adjustment tests need local fixtures.** U7 requires "partial/adjusted remittance" and late-rejection tests, but Stedi's test payer cannot produce them: "Test 835 ERAs always indicate that all service lines are paid, with the same charge amounts you submitted"; only the Stedi Test Payer generates test ERAs; and a 277CA rejection suppresses the 835. The test-claims doc also doesn't mention 999s, which R13/U7 model. *Fix:* add a local 835/999 fixture corpus to `tests/contract/stedi/claims/` — partial pay, CO/PR CAS adjustments, reversal-and-correction pairs, denial 835s — so reducer and lineage tests don't depend on test-payer output. Also add "submit Stedi Test Payer 835 enrollment" to the week-0/week-2 checklist; it's a small unstated lead-time item.

- **M25. Documo does not solve the stated fallback trigger.** KTD7 names Documo as the fallback "if webhook security… fail[s] diligence." But Documo/mFax webhooks, like Sinch v3's, are protected only by **HTTP Basic authentication** — not HMAC or cryptographic signing. If Sinch fails diligence *specifically* on unsigned callbacks, switching to Documo does not resolve that criterion. **Telnyx Programmable Fax** signs webhooks with **Ed25519** (Standard Webhooks-compatible) and has a BAA path — it would let the platform layer signature verification **on top of**, not instead of, the corroboration design. *Fix:* either reword the fallback trigger to drop "webhook security" as a Documo differentiator, or add Telnyx to the week-0 fax diligence list as a genuine alternative first choice. (Telnyx's fax-*specific* Ed25519 coverage should be confirmed with Telnyx directly — the fax product page 404s and the evidence is from adjacent v2 webhook docs.)

- **M26. Fax number porting has no week-0 urgency, unlike 10DLC.** R15 requires provisioning or porting a fax number and the live-fax gate lists porting as a gate item, but **nothing tells the team to initiate the partner's port early** — unlike 10DLC, which gets explicit week-0 urgency. Fax porting runs 7–15 business days standard, 4–6 weeks for complex/toll-free; Sinch's own migration guide cites **1–60 calendar days**; losing carriers can take ~6 weeks to release. If the pilot needs the clinic's existing (referrer-known) number for continuity, this is a multi-week critical-path item that can slip live-fax go-live independent of code readiness, and cutover downtime/parallel-run risk is unaddressed. *Fix:* add an explicit week-0 instruction to initiate the port (or decide on new-number provisioning) with 10DLC-level urgency, and note cutover risk in the live-fax gate.

- **M27. Git/CI: U1's Done criterion requires a push the Definition of Done forbids.** plan:31 states there is no Git repository. U1 delivers `.github/workflows/ci.yml` with Done = "CI passes from the frozen lockfile"; U2 uses GitHub Actions OIDC. GitHub Actions only runs on a **pushed** GitHub repository, but plan:1111 says "No push is performed without explicit user authorization." As written U1 cannot be Done. GitHub org creation, repo provisioning, and AWS OIDC trust setup are also unlisted week-0/1 tasks. *Fix:* add them to the week-0 checklist and reword plan:1111 to permit pushes to the private repo while restricting only external publication.

- **M28. Week-2 "live eligibility if gates already pass" is unreachable dead text.** Live eligibility processes real PHI, so the stop condition (plan:38) plus the shared-platform gates (plan:1060–1065) require the written risk analysis, vendor register, and tombstone-aware restoration test — **all U10 deliverables scheduled week 5**. By the plan's own gate structure, live eligibility cannot activate before week 5 at the earliest. Scope boundary plan:197 compounds this by listing only "BAA and payer/provider readiness" as the gate. *Fix:* change week 2 to "Stedi test mode only" and align plan:197 with the full gate list.

- **M29. Pilot operator staffing (A7) is never assigned.** Actor A7 and the entire F8/U10 operator surface presuppose a human on call. Human validation requires "Support can resolve an unknown action from metadata." The plan never says **who staffs these queues, their hours, or how break-glass approval (which needs a second person) is reachable during an incident**. For a pilot handling live PHI, unstaffed queues mean "unknown" external actions — which the plan correctly refuses to auto-retry — sit unresolved. *Fix:* name the operator role assignment, coverage hours, and escalation path in U10's go/no-go checklist.

- **M30. GuardDuty publishes no scan-latency SLA.** KTD10/KTD12/AE12 require promotion to wait for a persisted successful scan bound to the exact object version. AWS documents result values and at-least-once delivery but **no scan-duration bound** — confirmed absent, including in AWS's own re:Post answers. *Fix:* add an operator-visible stuck-in-quarantine timeout and a defined max-wait-then-escalate policy, since F5 currently assumes completion within an implicit window AWS does not guarantee.

- **M31. Next.js 16 requires a React *canary* build, not `react@latest`.** The Next 16 upgrade guide: "The App Router in Next.js 16 uses the latest React Canary release, which includes the newly released React 19.2 features." U1's generic "pin versions in the lockfile" instruction invites an engineer to pin `react`/`react-dom` to the npm stable tag, diverging from what Next 16 expects and producing hard-to-diagnose RSC/App Router breakage. *Fix:* require react/react-dom pinned to the exact version Next 16 declares as its peer, with a CI check that fails on drift.

- **M32. Fastify OpenTelemetry instrumentation moved packages.** KTD13/U1 say "use OpenTelemetry" without naming a Fastify instrumentation package. Fastify's OTel auto-instrumentation was transferred out of `opentelemetry-js-contrib` (where `@opentelemetry/instrumentation-fastify` is now archived) into the Fastify-owned **`@fastify/otel`**, and current `auto-instrumentations-node` bundles no longer include Fastify. A team wiring up generic auto-instrumentation **silently gets no Fastify spans**. *Fix:* name `@fastify/otel` in U1/U4, registered before route/plugin registration, with a test asserting spans reach the collector.

### Smaller items worth one line each

- **Clinic-level isolation has no database backstop.** RLS and runtime roles are organization-bound throughout; composite FKs guarantee a clinic belongs to its org, but nothing at the DB level restricts a clinic-scoped user to their clinic — clinic scope is **application policy only**. Consistent with R1 naming the organization as the tenant boundary and a reasonable pilot tradeoff, but the asymmetry is never stated: two independent controls at org level, one at clinic level. *Fix:* state it in KTD4 and add clinic-substitution-within-org cases to the security matrix so the single control is exhaustively tested.
- **Dispatch locks: advisory locks are not tenant-scoped.** R23/KTD11/U9 require a "short shared patient/recipient lock" without naming the mechanism. `pg_advisory` locks keyed by hashed patient id use a **database-global** 64-bit keyspace — cross-tenant hash collisions cause false contention (availability coupling, not disclosure) — and session-level advisory locks survive transaction end, leaking across pooled checkouts unless reset issues `DISCARD ALL`. RLS does not scope advisory locks. *Fix:* specify `SELECT … FOR UPDATE` row locks on the enrollment/patient row (inherently org-scoped); if advisory locks are ever used, require transaction-scoped variants with an org discriminator.
- **Pool lifecycle has no global connection budget.** Per-org pools genuinely isolate noisy-neighbor exhaustion, but no governor ensures `sum(per-org pool max)` across API + worker replicas stays under `max_connections` — adding orgs or scaling ECS replicas can push the cluster into connection refusal **for every tenant at once**. RDS failover reconnect storms (orgs × pools, no jitter guidance) and dormant-org pool eviction are also unaddressed. *Fix:* per-org pool min=0 with idle eviction, small per-org max, a fleet-level connection budget validated at deploy time.
- **KTD4's "transaction-local context" vs. `session_user`-derived mapping is ambiguous.** Two different mechanisms with different forgeability and different migration cost; the plan never says which one RLS policies consult, so a U3 implementer can build either — including the weaker one — while satisfying the text. *Fix:* state that RLS predicates consult only the `session_user`-derived mapping via the single indirection function, and that transaction-local settings carry non-authorizing context only.
- **Quarantine lacks an incomplete-multipart-abort lifecycle rule.** GuardDuty scans on `CompleteMultipartUpload`, so an **initiated-but-never-completed** MPU is never scanned, never listable, and invisible to the purge sweep — while its parts are stored and billed. The plan mentions multipart once, as a purge *test* target, not a lifecycle rule, and not on quarantine specifically. There is also no expiration for quarantine objects that never promote (AE11's unowned-destination files are retained indefinitely by design). *Fix:* `AbortIncompleteMultipartUpload` (1 day) on quarantine and clean buckets, a bounded retention/escalation policy for never-promoted quarantine objects, and incomplete MPUs in the U10 purge evidence.
- **`pg_dump`, logical replication, and future CDC bypass the tenant-role regime.** Backups are physical so RLS is irrelevant there, but customer termination/patient export **cannot use `pg_dump`** — under a restricted org role its `row_security` handling fails or silently omits rows. Any future CDC/DMS/warehouse replication consumes WAL under a REPLICATION-privileged role entirely outside the per-org regime, and the "PHI-minimized audit export" arrow has no stated mechanism. *Fix:* state that exports and audit export run as application-level jobs through tenant roles, and add a standing rule that no replication-slot consumer may be attached without a security review.
- **Twilio's signature scheme is not raw-body HMAC.** plan:568 mandates "signed providers authenticate against raw bytes." Twilio's `X-Twilio-Signature` for form-encoded posts is HMAC over **URL + alphabetically sorted POST parameters**, not raw body bytes — a literal raw-bytes implementation fails validation or gets bypassed. Also, U9's inbound tests cover only duplicate callback and re-opt-in; unlike U8 fax, there is **no forged-inbound-SMS scenario**. A forged STOP is a fail-safe suppression DoS, but a forged START that lifts suppression is a real compliance hole. *Fix:* note the Twilio-specific scheme in the adapter's declared callback-auth capability and add forged-signature and forged-START tests.
- **HELP and START-after-STOP semantics are undefined.** HELP is never mentioned; it is implicitly delegated to Advanced Opt-Out, which the plan hedges on — leaving **no committed HELP behavior**, a CTIA/carrier requirement for 10DLC. "Re-opt-in" appears once as an untitled test with no semantics: STOP creates org-wide suppression across purposes while consent is per phone+purpose, so the plan never says whether START lifts suppression for all purposes, one purpose, or requires fresh disclosure-versioned consent. Given ScaleMD's ledger is authoritative over Twilio's, undefined START semantics guarantee the two disagree after a resubscribe. *Fix:* specify HELP content and ownership, and define START as clearing transport suppression while campaign re-entry requires a fresh consent event at the current disclosure version.
- **Advanced Opt-Out's "irreversible/default behavior" should be stated concretely.** The plan hedges without saying what the behavior is. Concretely: Twilio applies baseline STOP/HELP/START handling by default on every Long Code/Toll-Free number regardless of Advanced Opt-Out; within Advanced Opt-Out, **HELP and the START/UNSTOP opt-in keywords are reserved and cannot be removed**; and **Toll-Free numbers cannot have STOP/UNSTOP replies disabled** even with it enabled. *Fix:* replace the vague phrase with these constraints.
- **Cognito "Plus" is justified by the wrong features.** KTD7 cites MFA and token revocation as reasons, then says "use Plus for PHI production." MFA, managed login, and refresh-token rotation/revocation ship in the **Essentials** tier; Plus's incremental value is **risk-based adaptive authentication and compromised-credentials detection**. *Fix:* reword to justify Plus by threat protection, not by features Essentials already provides.
- **AWS Backup logically air-gapped vault was not considered.** KTD12 specifies a plain cross-account vault with separately administered keys. AWS Backup's **logically air-gapped vault** (GA since Aug 2024, expanded through 2026) offers built-in isolation, **Multi-party approval** for vault-access changes, and direct-to-vault backup — matching the plan's insider/ransomware threat model more directly than a plain copy. *Fix:* have U2/U10 evaluate it as the recovery-account target.
- **Claim-draft staleness triggers are limited to note amendment and merge.** U6 stales eligibility interpretations on demographic/coverage/provider/appointment change or merge, and U5 holds unsubmitted claims on merge — but **no trigger stales an approved unsubmitted claim draft when coverage changes** (day-of-visit payer change, retro termination discovered by a later eligibility run). R12/AE7 name only note amendment. The version-freeze model supports adding triggers later, so this is workflow completeness, not schema damage. *Fix:* extend the staleness protocol so any change to a source record referenced by a frozen unsubmitted revision stales the draft.
- **Timely filing limits are never mentioned.** Payer deadlines (90 days to 1 year) are a core workbench worklist concern and a denial category (CO-29) once live. Irrelevant to the test-mode pilot, so deferral is safe, but it is absent from the live-claims gate and operator queues where it belongs.
- **PLB / provider-level 835 segments have no home.** File/claim/line correlation structurally handles claim-level reversals, but **PLB provider-level adjustments** (cross-claim takebacks, forwarding balances, interest) have no claim anchor and are never mentioned. Raw 835s are preserved as evidence so nothing is lost, but `remittance_events` should reserve a file-scoped event kind now so PLB isn't forced into claim correlation later.
- **Softening the PostgreSQL pin.** RDS minor-version availability lags community releases. Pin "PostgreSQL 18, latest RDS-available minor" rather than hard-coding 18.4.
- **React Hook Form has no explicit major pin.** Current stable is v7 (7.83); v8 is in beta. U1's exact-pin instruction should name 7.x so the beta isn't picked up accidentally.
- **TypeScript 7.0 is already GA (2026-07-08), 21 days before this plan's date.** The plan's TS6 pin and "wait for 7.1" rule remain correct — 7.0 ships **without** a stable compiler API, so Vue/Angular/Svelte/Astro/typescript-eslint cannot adopt it — but the wording should reflect that 7.0 already shipped rather than implying it is pending.
- **U2's AE20 claim.** U2 claims to cover AE20 but the restore-replay test lives in U10; U2 only builds the infrastructure. Reword to "enables AE20 (proven in U10)."

---

## Section 3b — Code-set and IP licensing

**Status (2026-07-30): Deferred by founder direction.** L1-L3 are not customer-zero blockers and should be reconsidered together with H17 before customer-facing or production CPT functionality. They are retained below for later diligence, not current implementation work.

The original plan gave CPT a first-class Week-0 gate and got its AI posture exactly right. Three adjacent licensing dependencies were missing.

### L1. NCCI PTP/MUE edit files are AMA-copyright-gated, not simply "public CMS files"

Severity: high. U7's approach (plan:891) says to "use public/versioned ICD-10-CM and CMS rule fixtures where permitted," grouping NCCI PTP/MUE edits with plainly-public ICD-10-CM. But **NCCI PTP/MUE files encode CPT/HCPCS code-pair edit logic, and CMS gates their download behind an AMA copyright click-through.** The standard CMS/AMA click-through is limited to internal/administrative use by "yourself, employees, and agents" — it is **not** a commercial product-redistribution grant. Ingesting NCCI/MUE edit-pair data into a product used by ScaleMD's customers plausibly requires the same distributor license and AI-rights gate as raw CPT content.

The plan's Stop Condition #2 and KTD9 name only "CPT content" explicitly. NCCI/MUE is never called out — creating a real risk that engineers treat it as freely usable during exactly the pre-license period when U7 (week 3) needs deterministic edit rules.

*Fix:* extend Stop Condition #2 and KTD9's license gate to cover NCCI PTP/MUE edit-pair data and any other CMS file embedding CPT/HCPCS codes. Resolve "CMS rule fixtures where permitted" to a concrete yes/no per file before U7 builds.

### L2. The AMA CPT Developer Program is not referenced anywhere — and it likely unblocks the 6-week build

Severity: medium, but this is the single most useful *positive* finding in the licensing lane. The plan's only week-0 CPT action is "start AMA CPT product/distributor and AI licensing before building the coding corpus," implying the full negotiation must land before any CPT development work — which H17 shows is the constraint squeezing U7 in week 3.

The AMA now runs a **CPT Developer Program** offering a royalty-free, 12-month (annually renewable) "CPT Development License… to build and test innovations during the product development stage," via a self-service developer portal. That is a much closer fit for a 6-week, synthetic-data, non-production customer-zero build than assuming a full commercial license must close first. **It appears nowhere in KTD9, the risk table, the gates table, or the week-0 checklist.**

*Fix:* add the CPT Developer Program as an explicit week-0 action pursued **in parallel with** (not instead of) the full distributor + AI-rights track, and clarify in KTD9 that the developer license may unblock synthetic build/test work while live customer-facing distribution still waits on the full license. This is the cheapest available relief for H17.

### L3. E/M documentation-guideline ownership is split, and the plan treats it as uniform

Severity: medium. The plan bundles E/M generically into the CPT-gated pipeline — a safe default, but it never notes that ownership is genuinely split: the **1995/1997 HCFA/CMS Documentation Guidelines** (still used for non-office E/M categories) are CMS-published, while the **2021 MDM/time-based criteria for office/outpatient E/M (99202–99215)** were authored by the AMA CPT Editorial Panel and are AMA copyrighted content. A team could either wrongly assume all E/M guidelines are free pre-license, or **miss a legitimate pre-license build opportunity** for non-office E/M categories using the CMS guidelines.

*Fix:* in KTD9/U7, explicitly distinguish CMS-owned 1995/1997 E/M logic (buildable pre-license if the pilot specialty needs it) from AMA-owned 2021+ office/outpatient MDM criteria (license-gated like all CPT content).

### L4. NUCC provider taxonomy code set needs a signed permission form

Severity: low but untracked. 837P claims require the provider taxonomy code set (NUCC-maintained) alongside NPI. It is royalty-free but **not public domain**: a commercial vendor must submit a signed permission form and agree to no-modification, attribution, no-endorsement, and 3-year-renewal terms before using or distributing it in a product. Neither the week-0 checklist nor KTD9/U7 mentions it. Low cost, low risk, currently invisible — and it pairs naturally with H9(d)'s missing billing-provider identity work.

*Fix:* add NUCC taxonomy permission to the week-0 checklist and vendor/license register.

**Confirmed clean:** ICD-10-CM is free from CDC/CMS with no license · HCPCS Level II is free from CMS with no click-through · NPPES NPI registry data is FOIA-disclosed at no charge · DRG is an institutional-claim (837I) construct with no place in 837P, so its absence is correct, not an oversight · KTD9's AI posture matches the AMA FAQ verbatim, including that "AI rights" is a genuinely separate addendum beyond a standard distributor license, exactly as Stop Condition #2 assumes.

**Unverifiable:** distributor royalty rates and end-to-end approval duration. The AMA's "Standard CPT Distribution Pricing Schedule 2026" returns HTTP 403 to automated fetch. The only public figures found are for a *different* license category (internal end-user: ~$82.50 per provider entity plus $18.50/user/year for 2026–27) plus a 10-business-day initial-contact SLA. **Treat CPT licensing as a schedule risk of unknown duration, not a week-0 checkbox** — it cannot be estimated from public sources and must be confirmed directly with AMA licensing.

---

## Section 3c — Right-sizing: what to cut, defer, and keep

The plan is unusually rigorous for a pre-PHI build with synthetic data. A dedicated devil's-advocate pass judged each heavyweight commitment as needed-now (retrofit is a rewrite), deferrable to the pre-production gate (additive later), or over-engineered.

**The three highest-leverage simplifications**, each protected by a gate the plan already has, so none creates PHI-era risk:

1. **Scope the provider-event journal, versioned reducers, and rebuildable projections to claims only (U7).** This machinery is genuinely justified for exactly one domain: 999/277CA/276-277/835 events are inherently plural, late, and re-attributable, and "a late remittance adjustment is never discarded" is a real requirement. It is over-built for eligibility (one request, one response), for fax status (the plan **already independently corroborates current status via the carrier's authenticated API**, making event reduction redundant), and for SMS delivery (a status column suffices). Critically, **the plan's own design removes the retrofit argument**: raw payloads are already preserved as encrypted evidence with digest pointers, so a journal can be rebuilt later for any domain by re-ingesting evidence. Ship U4 with intent/attempt/unknown lifecycle, outbox, idempotent consumers, metadata receipts, evidence pointers, and per-domain status columns. Cut "rolling back a reducer rebuilds without deleting receipts" from the week-2 test matrix. *Highest leverage because it shrinks the week-2 core that every downstream unit sits on.* (Consistent with M-tier finding on reducer scope.)

2. **Cut U9 from the default six weeks.** U9 is arguably the most concurrency-intense unit in the plan — rule-AST compiler, exclusive-enrollment arbitration, fenced dispatch, the full merge/STOP/appointment race matrix — and every one of its live gates is external and slow (counsel classification, Twilio BAA, per-clinic 10DLC, real-partner EHR freshness). With no signed partner, week-6 recapture delivers **zero demonstrable customer value** while the billing wedge — the actually sellable product — gets no polish week. The plan already contains the correct trigger, inverted: it says a signed customer's paid recapture prerequisite *may move U9 ahead of U8*. The same logic says U9 should not be in the default six weeks at all. The only retrofit-sensitive pieces are the consent/suppression ledger schema and the minimal-fields sync contract, and **both already live in U5**. Recovers ~17% of the calendar.

3. **Replace per-organization DB roles/pools with a single restricted role + transaction-local context**, keeping forced RLS, composite FKs, and the entire AE1/AE2 isolation matrix unchanged.

> **Reviewer disagreement — flagging rather than resolving.** Two independent lanes reached opposite conclusions here, and the user should decide.
>
> The **simplification** view: the plan itself admits the mechanism is temporary ("revisit before tenant-count/pool overhead becomes material"), so building something you plan to replace inverts the plan's own retrofit logic. The real isolation load-bearers — composite FKs, forced RLS, single-code-path context setting, checkout reset, forged-envelope tests — are independent of the mechanism. The costs are concrete: dynamic role DDL per tenant, N pools per process eating RDS connection limits, Kysely plumbing, N credential sets to rotate. Switching later is an RLS-policy and pool-config change.
>
> The **security** view (H5): per-org roles defend one concrete attack the standard pattern cannot — with `SET LOCAL app.current_org`, anyone achieving arbitrary SQL execution can `set_config` to jump tenants, because PostgreSQL cannot restrict who sets a custom GUC. `session_user` is unforgeable without credentials. Given HIPAA breach stakes, that is a defensible buy at two-tenant scale.
>
> **Both agree on the mitigation that makes the decision reversible:** route every RLS policy through one stable SQL function (`app_current_organization_id()`) so the mechanism swap changes one function plus the pool layer, not every policy on every table. **If you adopt only one thing from this finding, adopt the indirection function** — it converts H5's "rewrite trap" into a config change and lets you defer the decision honestly. Both lanes also independently reject the shared-pool-with-`SET ROLE` hybrid.

**Runner-up deferrals** (each already re-required by an existing pre-PHI gate, so deferring loses nothing):

- **Cross-account protected-copy mechanics, week 1 → pre-PHI gate.** Split verdict: the *account skeleton* (Organizations, empty prod/log-archive/recovery accounts, SCPs, region/service allowlists, OIDC deploy roles) is needed now — re-homing workloads across accounts later is real rework and accounts are nearly free. The *protected-copy mechanics* (vault immutability, delivery-gap reconciliation automation, admin-cannot-delete assertions, the U2 test scenarios) are additive CDK on top of existing accounts, and pre-PHI gate line 1064 already independently blocks production on exactly these controls. Pre-PHI, with synthetic data, **the protected copies protect nothing**. Also: drop "separately administered keys" until there *are* separate administrators (see H19) and record the gap in the risk register rather than staging compliance theater.
- **Break-glass: ship the posture in U3, defer the workflow.** Needed now: `break_glass_grants` in the schema, support paths designed metadata-first with no standing PHI access, deny-by-default on PHI reads — retrofitting a support tool built on direct DB access into a grant-gated model *is* real rework. Deferrable: approver-separation enforcement, customer-approval flow, notification wiring, post-use review. With a 1–3 person team there is no second identity to approve and no customer to notify.
- **200-encounter gold set → live-claims gate.** The plan's own gating language is already correct ("before pilot accuracy is assessed"); it is the *milestone placement* that contradicts it. Shadow-mode coding requires human approval on every claim regardless of measured accuracy, so the gold set is not load-bearing for anything shipped in six weeks. Customer-zero should require the eval **harness** plus a 20–30 encounter synthetic seed set proving the report format.
- **Tombstone-aware restore drill → pre-PHI gate.** In the six-week window there are zero patients, zero purges, zero legal holds, zero terminated customers — the machinery exercises against nothing. Keep the `purge_manifests`/`purge_tombstones` tables (cheap schema carriage, per KTD14's own "carry metadata now" logic) and a plain isolated snapshot-restore measuring RPO/RTO, which genuinely validates backup config. Defer the tombstone/hold replay choreography, which is additive job logic and is re-required at the gate anyway — especially since retention terms are still contractually open.
- **Sanitizer: keep, but trim the test matrix.** The architectural load-bearer is the *interface* — quarantine → exact-version in → bound result out, promotion tied to persisted scan state, no DB/secrets/internet. Retrofitting that after building validation as an in-worker library would be real rework, and the marginal cost of the isolated task definition is roughly one CDK task definition plus an IAM role since the image is shared. Keep role-isolation assertions, promotion binding, EICAR, and oversized cases in week 4; move the exhaustive hostile-file matrix to the live-fax gate, which already re-requires containment.
- **Evidence vault: keep the bucket/key/IAM (small CDK, load-bearing for R4 unknown-reconciliation replay); defer the purpose-bound replay ceremony to U10, where it already lives.**

**Under-engineering — things that are too thin, not too thick:**

- **No AI cost controls at all.** The plan records per-run cost as evidence but never enforces a limit: no AWS Budgets or cost alarms (U10's alarm list has no spend dimension), no per-tenant or per-day AI-call quota, no cap on cumulative retry cost, no mention of Bedrock service quotas. The sanitizer bounds per-*document* cost but **nothing bounds document count** — a fax bomb, a retry loop, or a bad redrive produces unbounded Textract/Bedrock spend. For a self-funded build this is the most likely way to convert a bug into a four-figure overnight bill. Notably, the prior system documented in `docs/ai_extraction.md` had an explicit AI concurrency limiter; the plan has no equivalent. *Fix:* AWS Budgets alarms per account in U2; per-organization daily AI-call quota enforced at the dispatch consumer, a hard concurrency cap, and a cost-rate circuit breaker reusing the existing org/provider kill-switch model in U8.
- **No API rate limiting.** WAF appears as a component and webhooks get pre-buffer body limits, but **no per-identity or per-organization API rate limit exists anywhere** — the only "rate limit" mentions are vendors throttling ScaleMD. The most sensitive surface is the authenticated document endpoint, which deliberately centralizes every preview, range read, and download: it has audit but no throttle, so a compromised authenticated account can **bulk-exfiltrate at line speed with each read dutifully audited after the fact**. RLS-denial alarms exist; read-rate anomaly alarms do not. *Fix:* Fastify per-identity and per-organization limits with tight tiers on document reads and exports (U3), WAF rate-based rules on auth and webhook paths (U2), and a read-rate anomaly alarm.
- **No local development story for S3/SQS.** U1 explicitly bans LocalStack, and the entire U4/U8 core is S3/SQS-shaped. The only stated strategies are PostgreSQL Testcontainers and `smoke:aws` in an isolated account — **a CI gate, not an inner loop.** Nothing says how an engineer iterates on the outbox relay or quarantine promotion locally. For a 6-week sprint, every S3/SQS iteration requiring a real AWS deploy or shared-resource coordination is a large hidden velocity tax on exactly the weeks with the most queue and object work. *Fix:* decide explicitly in U1 — either permit ElasticMQ + MinIO (or LocalStack) for inner loop only with `smoke:aws` remaining the authority on real semantics, or define per-developer prefix-namespaced queues and buckets in the dev account. Either is fine; silence is not.
- **13 CI gates with no PR-vs-nightly tiering.** If all 13 run per-PR, wall time and AWS smoke costs throttle the sprint; if the split is improvised, the expensive gates silently rot. Two gates are genuinely needed from day one because their absence is retrofit-catastrophic — **dependency-boundary lint** (vendor imports leaking into domain packages is the classic modular-monolith failure) and **composite-FK/RLS schema lint** (retrofitting composite tenant keys is a full-schema rewrite) — and they are also the cheapest. *Fix:* state the tiering in the Verification Contract: PR-blocking = install, lint/typecheck including both lints, unit, integration, migrate-check; nightly/on-demand = e2e, contract, security, infra, smoke:aws, evals, scan:phi, each required as a unit-completion artifact.
- **No per-tenant worker fairness trigger.** Acceptable now — queue separation by workload class covers the dominant starvation axis (a bulk EHR sync cannot starve interactive eligibility), and at 1–2 tenants intra-queue fairness is a non-problem. The gap is only that **no trigger is written down** for when it becomes one. *Fix:* one line in the performance section — "introduce per-organization in-flight caps per queue when tenant #2 goes live."

**Survived scrutiny — correctly placed early, because late adoption touches everything:** composite `(organization_id, id)` keys and forced RLS from U3 · dependency-boundary lint from U1 · the domain-owned intent/attempt/frozen-payload/unknown-outcome protocol before any external action exists (bolting idempotency onto live external effects is the canonical healthcare-integration disaster) · treating unsigned Sinch callbacks as untrusted wake-ups (minimum safe design, not gold-plating) · Fastify response-schema allowlisting on PHI endpoints · the no-presigned-URL document endpoint.

---

## Section 3d — Cross-check against the plan's own research inputs

The plan cites four local documents as research context. All four were read in full and compared against the plan's characterization of them (plan:230–236).

### S1. `docs/patient_recall.md` is an empty file — but the plan describes its contents in detail

**Severity: high (factual error in the plan).** Plan line 234 states:

> "`docs/patient_recall.md` describes full and incremental EHR sync, prioritized campaign membership, cadence, send-time rechecks, booking pause, cancellation resume, and completed-visit outcomes. Its Kubernetes and three-service topology is not adopted."

**The file is 0 bytes.** It contains nothing — no sync description, no campaign membership, no Kubernetes topology to reject.

This matters beyond a broken citation. The recapture product (R19–R24, KTD11, U9) is the one slice whose requirements are stated as *derived from prior-system experience*, and that provenance does not exist in the repository. Either the content was lost, or the citation was written from memory and never verified. Under either reading, **the recapture requirements currently have no documented basis**, and the plan's rejection of a "Kubernetes and three-service topology" is a rejection of something not present in evidence.

This compounds two other findings: the recapture domain is missing deceased-patient exclusion (H10), shared-phone consent binding (H13), and TZ derivation (H11) — exactly the kind of hard-won operational detail a real prior-system document would have supplied — and the right-sizing lane independently recommends cutting U9 from the six weeks.

*Fix:* recover the file or delete the citation. If recapture requirements were derived from a real prior system, restore that document before U9 is planned, because the gaps above suggest the derivation was incomplete. If they were not, say so plainly — R19–R24 are then first-principles design, which is fine but should not be presented as synthesized research.

### S2. The plan's characterization of the other three documents is accurate

Verified line by line — this is worth stating because it means the plan's research section is trustworthy where it has source material:

- **`ai_extraction.md`** — the plan says it describes a Rails/Sidekiq + stateless FastAPI/Vertex system whose useful pattern is app-owned workflow state plus a stateless extraction boundary, and that its Redis checkpoints, Cloud Run sizing, polymorphic parent links, and duplicated result fields are not adopted. **All four rejections check out against the source**: the Redis checkpoint cache with a 6-hour TTL, the Cloud Run concurrency and scaling configuration, `parent_type`/`parent_id` pointing at either `ReceivedFax` or `EmailAttachment`, and patient fields duplicated across both `ai_results` and `records` — a duplication the source document's own author flags as confusing in its open questions.
- **`faxing_document_management.md`** — the plan says it exposes the distinction between an immutable file, a source envelope, and mutable workflow state, and rejects its department-as-location shortcut, polymorphic ownership, provider sprawl, and broad feature catalog. **Accurate, and the plan's central insight is quoted almost verbatim from the source**, which states that the UI makes everything look like a document row while "backend reality is usually: Document file + source envelope + workflow state." Polymorphic fax-number ownership (organization, department, user, or developer), department-as-location, and three simultaneous carriers are all present as described.
- **`referral_managment.md`** — "navigation context only," accurate; it is 21 lines of workflow sketch.

### S3. Valuable requirements silently dropped from the source documents

The plan rejects the prior system's *architecture* well. It is less explicit about the prior system's *workflows*, several of which are things clinic staff do daily. Distinguishing correctly-deferred from silently-risky:

**Silently risky — staff will hit these in the pilot:**

- **Multi-patient document splitting.** The prior system has first-class support: multi-patient detection, split-suggest, `is_multipatient`, `unique_patients_json`, `parts_json`, and a split action in the viewer. The plan handles the *detection* half — AE13 correctly blocks auto-attach for a multi-patient document — but provides **no split capability at all**, so a fax containing three patients' records reaches a dead end: the action is blocked and no resolution path exists. A single inbound fax carrying several patients' records is routine, not exotic. This is the most consequential workflow gap of the set. *Fix:* either add document splitting to U8 or state explicitly that multi-patient faxes are worked manually outside the platform in the pilot, so the limitation is a decision rather than a surprise.
- **No feature-entitlement model anywhere.** The prior system gates every capability per organization (`organization.feature_enabled?`) with features attached to org subscriptions. The plan repeatedly references a "production feature gate" (plan:905) and org-level kill switches, but **defines no per-organization feature or entitlement table** in the core data model. Kill switches are named; the entitlement substrate they imply is not. *Fix:* add an organization feature/entitlement record to the platform data model in U3 — it is small now and threads through every route later.
- **Labels with keyword auto-application.** Staff use labels to organize, filter, and route inbox work, with keyword rules applying them automatically on arrival. The plan has AI classification into categories but no label/tagging/routing-rule concept. Dropped without mention.
- **Document category → EMR category mapping.** The prior system maps each org's categories to the EMR's own category dropdown values, which is what makes a chart upload land in the right place. The plan's chart action is human-approved (so the *auto*-upload gate is correctly moot), but any chart action still needs this mapping, and it is unmentioned.

**Correctly deferred, and the plan says so:** internal app-to-app fax fast path, user- and developer-owned fax numbers, email transport, the external referral portal, and advanced PDF annotation are all explicitly listed in the plan's deferred-scope section. Referral management as a whole is deferred deliberately.

**Deferred without mention, but defensibly:** merge, archive/unarchive, auto-reply, SFTP auto-upload, fax-to-email forwarding, task templates and the EMR assignee/provider list, and secure-link (access-code cover sheet) sending. Worth one line each in the deferred-scope list so the pilot conversation with a design partner doesn't discover them live. The secure-link send mode is the most interesting of these: the prior system's default outbound path sends an **access-code cover sheet rather than the document body**, which is arguably safer than the plan's rendition-fax and is a real product decision, not an omission to make silently.

### S4. The extraction pipeline may be modeled on the architecture the prior system moved away from

**Severity: medium.** `KTD10` (plan:306) specifies a strict sequence: "normalization → OCR/layout → classification/schema selection → structured extraction," implying OCR output feeds classification and extraction downstream.

The source document's most valuable operational lesson is the opposite. It states explicitly that for the current path, **OCR is *not* the main input to unified extraction** — the unified call sends the original PDF to the vision model directly, while OCR text is retained separately for auto-labelling, legacy classification branches, and worker sequencing. The document goes out of its way to flag this as an "important distinction," which reads like a lesson learned the hard way.

If that is right, OCR and direct-vision extraction are **parallel inputs serving different purposes**, not sequential pipeline stages. This also affects the U8 benchmark design: the plan benchmarks "Textract plus Bedrock structured output" against "Bedrock Data Automation," but does **not** include the arm the prior system actually settled on — a vision model reading the raw PDF directly, with OCR retained only for the auxiliary uses that need text.

*Fix:* restate KTD10's pipeline so OCR/layout and direct-vision extraction are parallel inputs rather than strict stages, and add "vision model on the raw rendition, OCR retained for auxiliary text uses" as a third arm of the U8 extraction benchmark.

---

## Section 4 — Verified assumptions (checked, and they hold)

These were independently confirmed against primary sources. Listing them so the plan's reviewers know what was checked rather than assumed.

**Stack pins — all current as of 2026-07-29.** Node.js 24 Active LTS (through April 2028) · pnpm 11.0 (2026-04-28, requires Node 22+) · TypeScript 6.0 GA (2026-03-23), correctly chosen over the API-less 7.0 · PostgreSQL 18.4 (community 2026-05-14) · Kysely 0.29.4 current line · Fastify 5 + `@fastify/type-provider-typebox` 5.x + `@fastify/swagger` 9.x compatible · Tailwind CSS 4.3.1 · TanStack Query 5 active · **TanStack Table 8 correctly chosen over the v9 beta** · React Hook Form v7 correctly chosen over v8 beta · Vitest 4 GA · Playwright 1.61 stable · CDK v2 current, **AWS SDK v2 end-of-support since 2025-09-08 as claimed**.

**AWS.** RDS for PostgreSQL (not just Aurora) supports 18.4 as GA — the load-bearing pin holds · Every service the plan puts in a PHI path is on the current HIPAA Eligible Services Reference, with Fargate scoped to ECS/EKS engines and Bedrock scoped to exclude Fable and Mythos models, both consistent with the plan's usage · The plan's naming "Security Hub CSPM" matches AWS's 2026 rebrand · EventBridge Scheduler and Bedrock Data Automation aren't separately listed but are covered by AWS's blanket "all features of HIPAA Eligible services are also eligible" clause (worth citing explicitly in the service register) · X-Ray SDK/daemon entered maintenance 2026-02-25 with end-of-support 2027-02-25 and OTel is the recommended path, exactly as KTD13 says · Bedrock does not silently fall back cross-region; cross-region inference requires explicitly selecting an inference-profile ARN · GuardDuty's max scannable object size is 100 GB (raised from 5 GB in Sept 2025), so fax PDFs/TIFFs are unconstrained · GuardDuty's `OBJECT_E_TAG_CHANGED` → `ACCESS_DENIED` behavior means AE12's "object replacement after scanning" case is genuinely defensible provided the persisted result keys on `(versionId, eTag)` · Cognito Plus exists at $0.020/MAU · Cross-account vault copy with separated key administration is buildable with current AWS Backup + KMS + IAM primitives.

**Stedi.** The capability set in KTD7/KTD8 accurately describes the real product: real-time 270/271 in JSON and raw X12, 837P/I/D, 276/277, 835, 277CA, webhooks, published OpenAPI · The non-PHI test mode is real: claims flagged `usageIndicator='T'` (or ISA15='T') to the Stedi Test Payer return a synthetic 277CA and a correlated synthetic 835, matching U7's file/claim/line correlation design · A BAA exists and is published · **Pricing is startup-accessible**: pay-as-you-go, no monthly minimums, no setup or per-provider/per-payer fees — ~$0.30 per eligibility check, $0.30 per 837P, $0.30 per status check, $0.20 per ERA at tier 1, falling to $0.08–$0.12 at volume, with sandbox free · Payer network is 3,400+ medical and dental payers including Medicare and state Medicaids · Stedi-first is a reasonable choice for an API-first startup versus Availity (widest connectivity but portal/EDI-centric), Claim.MD (cheapest but not API-first), Waystar (RCM platform with monthly fees), and Optum (enterprise onboarding). *Small suggestion:* name one explicit clearinghouse fallback in KTD7 as is done for fax and SMS, so a diligence failure has a pre-identified next step.

**Sinch.** The load-bearing claim is accurate — **v3 removed webhook signatures** ("removed due to low usage"), leaving basic auth only, which correctly motivates the untrusted-wake-up design · The authenticated API does return the corroboration fields the design requires (`id`, `direction`, `from`, `to`, `status`, `projectId`, `serviceId`, `createTime`) · OAuth 2.0 is supported for the outbound API as claimed · The BAA is free via DocuSign and no-storage mode is real (though see C1 for what it costs you). *Worth confirming in diligence:* whether "not stored" means true zero-persistence or deletion-after-transmission with a transient window — it changes KTD14's retention language.

**Other carriers.** Twilio Programmable Fax was sunset (~Dec 2021) and is correctly absent · HumbleFax has no BAA and is correctly absent · WestFax includes a BAA on all accounts and could be a third week-0 quote, though its webhook-signing posture is unconfirmed.

**Twilio / TCPA.** HIPAA BAA is limited to Security or Enterprise Edition with sales-negotiated pricing, exactly as KTD7 states · **Local scheduling is not merely defensive — it is required**: Twilio's docs state scheduled messaging is incompatible with body or phone-number redaction · The FCC's cross-channel "revoke-all" rule was pushed to **2027-01-31**, and the baseline "honor revocation by any reasonable means within 10 business days" has applied since 2025-04-11 — AE16's org-wide suppression at dispatch-time recheck already exceeds the current floor · The Eleventh Circuit vacated the one-to-one consent rule (Jan 2025, no FCC appeal), and it targeted lead-generation bundling, so it does not implicate ScaleMD's direct-clinic-consent model.

**CPT / AI.** KTD9's posture matches current AMA terms verbatim: retrieval of licensed CPT at point of use, and **"using the CPT Standard Data File to train, fine-tune, or improve AI models is prohibited."** Retrieval-based reference at point of use is the permitted pattern, which is exactly what the plan specifies.

**Internal consistency.** The full cross-reference map was built and checks out: **every R1–R24 is claimed by at least one flow and at least one unit — no orphans.** Every AE1–AE20 maps to a concrete unit test scenario. All KTD references from units resolve; no circular references. KTD1 is cited by no unit, which is fine (it is a sequencing decision).

**Design decisions that were attacked and survived.** SQS FIFO was evaluated and correctly rejected — per-patient serialization is already enforced authoritatively by the dispatch lock and duplicate-intent check, FIFO's 5-minute dedup window is far shorter than the redelivery horizons that matter, and group-serialized redrive complicates DLQ handling. Record the rationale in the U4 ADR so it isn't relitigated. · SQS Standard reordering tolerance holds: no flow was found where delivery order is load-bearing. · Outbox crash-window duplicate publish is explicitly tested and absorbed by idempotent consumers. · DLQ bodies are PHI-free **by construction** because envelopes are metadata-only. · Composite FK discipline is sound — PostgreSQL confirms "referential integrity checks always bypass row security," so composite FKs keep validating under restricted roles and the two controls compose correctly. Two residual cautions: `MATCH SIMPLE` means a NULL `clinic_id` passes the composite FK (add a lint rule forcing `NOT NULL organization_id`), and globally unique resources (fax numbers, user emails) leak cross-tenant existence via unique violations — the covert channel PostgreSQL's own docs warn about. · Owner-bypass, `FORCE ROW LEVEL SECURITY`, and pooled-connection reset are all handled correctly. · Keeping no tenant claim in Cognito is the right call for multi-org users. · Callback-driven SSRF is genuinely closed — the corroboration lookup uses ScaleMD's own credentials against a provider-issued ID, so an attacker-supplied ID cannot cause a cross-account fetch, and never fetching callback-supplied URLs closes the classic vector. Residual risk on that path is quota exhaustion (H3) and replay (H2), not SSRF. · STOP/appointment dispatch races, exclusive enrollment, patient-merge consent semantics, and stale-sync/cancellation-resume are fully specified and tested.

---

## Section 5 — What to change, in priority order

**Before writing any code:**

1. Resolve the Sinch storage-vs-corroboration contradiction (C1) — this may change the carrier choice, so it gates U8's design.
2. Rewrite the sanitizer trust model (C2, C3, M6): GuardDuty result is the clearance authority; sanitizer produces candidates into a second quarantine bucket; a promoter role does the server-side copy; scoping via `sts:AssumeRole` session policy at RunTask.
3. Specify the fencing protocol in KTD5/U4 and delete the U4/U9 contradiction (C4).
4. **Resolved (C5):** retain the six-week schedule under the founder-confirmed multi-engineer, AI-assisted delivery model; assign a directly responsible engineer to every active unit and keep the stated integration and verification gates.
5. Add the four billing schema fields before the U7 migration is authored (H9): payer sequence, subscriber/relationship, diagnosis pointers + units, billing-provider identity. Plus charge source in R9.
6. Add deceased/inactive status to the R19 minimum sync set and the R23 recheck (H10).
7. Recover or delete the `docs/patient_recall.md` citation (S1), and decide the multi-patient-split question (S3) — both change what U8/U9 owe.

**Before U3's migration is authored:**

8. Single-function RLS indirection + numeric consolidation trigger + provisioning path + metadata/reporting role (H5, H6, H7). The indirection function is the one item both reviewer lanes agree on regardless of which tenancy mechanism you pick.
9. Add the consenting-party dimension to the consent-event key (H13, M15), and add an organization feature/entitlement record (S3).

**Before the week-0 checklist is executed:**

10. Add: apply to the **AMA CPT Developer Program** in parallel with the full license track (L2 — cheapest relief for the week-3 CPT collision); recruit a certified coder; initiate the fax number port; start per-clinic 10DLC as a recurring SLA; name the privileged-role holders; engage counsel with a stated turnaround; create the GitHub org and authorize the initial push; submit the Stedi Test Payer 835 enrollment; sign the NUCC taxonomy permission form (H15, H18, H19, L2, L4, M26, M27).
11. Resolve NCCI/MUE licensing to a concrete yes/no per file before U7 builds, and extend the CPT stop condition to cover it (L1).

**Before the live-recapture gate is written:**

12. Jurisdiction-aware quiet-hours floor keyed to recipient state; TZ derivation order; RND query cadence; written-consent evidence chain; redaction-scope decision (H11, H12, H14, M20, M21).

**Cheap and worth doing whenever U1/U2 are touched:**

13. AWS Budgets alarms and a per-org AI-call quota; per-identity and per-org API rate limits with a read-rate anomaly alarm; a decision on the local S3/SQS inner loop; PR-vs-nightly tiering of the 13 CI gates (§3c under-engineering).

---

## Open questions

1. **Answered 2026-07-30:** several engineers will work in parallel with heavy AI assistance; the founder accepts the six-week target under that delivery model. Name the individual unit owners at kickoff when the roster is assigned.
2. **Is a design partner actually close to signing?** The gold set, live-eligibility semantics, and specialty selection all hang on it, and the plan currently claims deferred decisions don't block customer zero while three of them do.
3. **Sinch storage: on or off?** The answer determines whether C1 is resolved by a retention data class or by a carrier switch. If unsigned callbacks are a hard blocker, Telnyx (Ed25519-signed) deserves a week-0 quote.
4. **Does the AMA license timeline realistically land before week 3** — and does the CPT Developer Program (L2) change that answer? If neither closes, U7 needs its ICD/HCPCS-only variant written now.
5. **Who operates the pilot?** Break-glass needs two humans; unknown-outcome queues need an on-call.
6. **Is the recapture slice worth building in week 6** given live SMS is blocked for months by 10DLC and counsel? Two independent lanes say no. Deferring it is the single biggest available schedule relief.
7. **What happened to `docs/patient_recall.md`?** If a real prior-system document exists, restoring it should precede planning U9 — the recapture gaps found here (deceased patients, shared phones, time zone source) are exactly what such a document would have covered.
8. **Per-org DB roles or single role + `SET LOCAL`?** The two reviewer lanes disagree (§3c). Adopting the RLS indirection function lets you defer this decision without paying for it later.

---

## Method note

Fourteen review lanes: six external-verification lanes that checked every version pin, vendor capability, and regulatory claim against live primary sources (official docs, release notes, pricing pages, regulator sites), and eight adversarial-critique lanes covering tenancy/database design, async reliability, the billing domain, document security, recapture, internal consistency and feasibility, right-sizing, and cross-checking the plan against its own cited research documents. Roughly 175 findings were produced; this document keeps those defensible with concrete evidence and drops the rest. Two lanes were re-run after infrastructure failures; the source-document cross-check (§3d) was performed directly rather than delegated, after that lane failed twice.

Findings marked *confirmed* cite the primary source consulted. Findings marked *gap* or *risk* are traced to specific plan lines. Where a claim could not be verified from public sources — CPT distributor pricing, Telnyx fax-specific webhook signing — that is stated rather than guessed.
