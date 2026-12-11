# CLAUDE.md — TestInbox repository guidance

TestInbox is an automation-first email testing platform (ephemeral inboxes,
real SMTP ingestion, deterministic wait-for-message). Read this before
changing anything.

## Where authority lives

- **Accepted ADRs in `docs/adr/` are authoritative.** `docs/architecture/`,
  `docs/api/`, `docs/sdk/`, `docs/security/`, `docs/quality/` are the
  normative elaboration. Code serves the ADRs, not the other way around.
- `Proposed` ADRs (currently 0016, 0017, 0018) require a human
  decision before implementation may rely on them. **Never silently promote
  a Proposed ADR to Accepted.**
- If an Accepted ADR appears impossible/contradictory during implementation:
  stop that piece of work, explain the contradiction, identify the affected
  document, propose the smallest correction — do not silently bypass or
  reinterpret it. Supersede ADRs with new ADRs; never rewrite history.
- The REST contract is **contract-first**: `backend/api/contract/openapi.yaml`
  is hand-authored and committed (ADR-022). Never generate the public
  contract from Spring controllers. API changes start as a spec diff in the
  same PR as the implementation.

## Dependency rule (ADR-024, enforced by ArchUnit in `backend/architecture`)

```
domain  ←  application  ←  adapters (api, ingestion, persistence, storage, notification)
```

- `domain`: framework-free. No Spring, no JPA, no SQL, no provider or
  storage types. Java/Kotlin stdlib only.
- `application`: use cases + outbound ports. Depends only on `domain`.
  **Every invariant-bearing write goes through exactly one use case** —
  the ingestion gateway and the API both call the same use cases.
- Adapters depend inward and implement application ports. `ingestion` never
  writes to Postgres/MinIO directly — it invokes `ReceiveInboundDelivery`
  **once per inbound event** (ADR-026), never once per recipient.

## Non-negotiable invariants (each is tested; keep the tests honest)

1. **No content-based dedup (ADR-019).** Two SMTP `DATA` transactions with
   identical bytes ⇒ two `Message` rows. Dedup only on
   `(provider, providerMessageId, envelope recipient)` for reprocessed
   provider events (ADR-026: one provider event may fan out to several
   recipients, and all of its rows commit in ONE transaction).
   Fingerprint is annotation metadata, never a suppression key.
2. **Visibility+notify atomicity (ADR-020).** Message insert and
   `pg_notify()` happen in the same Postgres transaction. Never
   commit-then-notify from application code.
3. **LISTEN recovery (ADR-020).** Session-scoped LISTEN connection (never
   through transaction-mode pooling); on reconnect every parked waiter
   re-queries once; bounded degraded re-query while LISTEN is down; health
   surfaced. Waiters must never sleep past a persisted match.
4. **Wait semantics (ADR-012/020).** check → subscribe → recheck → park.
   Server wait-window expiry is `200 {status: TIMEOUT}` with diagnostics,
   never `408`. Non-active inbox ⇒ `410`. Waits are non-consuming reads.
5. **Unknown recipients (ADR-025).** Uniform SMTP `250` after `DATA`;
   content discarded in-process, never persisted anywhere; metadata-only
   logging. SMTP must not leak recipient existence.
6. **Raw-first storage (ADR-005).** Raw MIME written to object storage
   before the DB row; per-message object keys, never content-addressed;
   parse failure never loses raw bytes (`parseStatus=FAILED`, `/raw` works).
7. **Exact reservations (ADR-021).** Concurrency decided solely by the
   Postgres unique index; loser gets `409`. Cooldown is modeled as explicit
   state (`ACTIVE`/`COOLDOWN`/`RELEASED` + `available_at` with guarded
   transactional reclaim) — **never a `now()`-dependent index predicate**.
   Generated tokens are never reused. Cooldown is config-driven.
8. **Limits (ADR-027, amended by ADR-035).** Rate limits and quotas key on the **workspace**,
   derived from the authenticated key — never on an API key (rotation would
   reset them), a header, or a source IP. Enforcement lives in the
   application layer, never in an HTTP filter, or the ingestion gateway is
   unprotected. **No limit may change an SMTP reply**: a syntactically valid
   recipient always gets the uniform `250` of ADR-025, or the differing
   replies become a workspace-membership oracle. Rate refusals are `429` +
   `Retry-After`; quota exhaustion is `409` (waiting does not help). Inbox
   quota usage (`maxActiveInboxes`) is derived from real rows. **Storage
   usage** (ADR-035) is derived, or database-maintained (statement triggers
   into an append-only ledger) and **reconciled against the authoritative
   `message`/`attachment` rows**. It is **never** an application-maintained,
   unauditable counter: a cascade delete runs no application code to
   decrement one. The timing disclosure of ADR-035's write slots (not a limit)
   is a dated, bounded I9 exception for the beta of ≤ 30 accounts (ADR-035 note
   2026-11-06, #139); it does not relax this invariant for limits.
9. **Security.** API keys hashed at rest, never logged. Untrusted HTML is
   never rendered on the primary origin (sandboxed iframe, CSP, no remote
   loads — ADR-011). Never auto-fetch URLs from message content. Every
   query workspace-scoped; cross-tenant read is a security bug. Cross-tenant
   lookups return `404`, not `403`.

## Deployment (ADR-028/029/030/034 — staging is LIVE, production is an owner-only BETA with public inbound SMTP)

- **Build once, promote many.** Images are built only by
  `.github/workflows/build-images.yml`; the **digest** is the deployment
  identity. Never deploy by tag, never publish `latest`, never rebuild per
  environment. `scripts/validate-image-digest.sh` enforces it.
- **Exactly one migration executor**: the `migrator` deployable. Deployed
  applications set `spring.flyway.enabled: false` and refuse *readiness* until
  the schema matches what their own artifact bundles. A schema **ahead** of the
  artifact is healthy — that is a rolled-back artifact, and forbidding it would
  make rollback impossible after any migration.
- Migrations are **expand-only**. A migration that drops/renames/narrows makes
  artifact rollback unsafe and must say so in the PR (`docs/dev/rollback.md`).
- **The proxy read timeout must exceed `testinbox.wait-window-cap` by ≥30s**, or
  a legitimate `200 {status: TIMEOUT}` becomes a 504. nginx's default is exactly
  60s — the same as the cap. Both sides read one variable and `DeploymentSafety`
  refuses to start on a mismatch.
- LISTEN needs a **session-scoped** connection. A transaction-mode pooler
  accepts `LISTEN` and silently never delivers; the symptom is latency, not an
  error. Never put the database behind one.
- Edge limits (nginx) are infrastructure ceilings and are **not** the ADR-027
  tenant policy — that stays in the application layer where it also covers the
  ingestion gateway.
- A deployment is not successful because containers are running: the
  post-deployment synthetic suite (`deploy/synthetic/`) is the gate.
  `scripts/staging-rehearsal.sh` runs the whole thing locally.
- **GitHub does not deploy.** It builds, proves, and hands a digest set to
  GitLab `infinity/infinity-core`, which reconciles the host. The only
  cross-system secret GitHub holds is `GITLAB_TRIGGER_TOKEN`. Never reintroduce
  a host credential here, and never let a workflow claim a deployment
  succeeded because the trigger returned 2xx — the verdict lives in Ops.
- **The deployed edge is Cloudflare → Traefik, not our nginx.** The nginx
  topology in `deploy/staging/` is the self-hosted reference and the PR
  rehearsal; both are kept. Tests must assert the *invariant*, not one edge's
  mechanism (`deploy/synthetic/src/edge.mjs` is the worked example).
- **Cloudflare caps a request at ~100s**, so `TESTINBOX_WAIT_WINDOW_CAP` must
  not exceed 70s on staging. It is 60s. Raising it is an edge decision, not an
  environment variable.
- Migrations are gated by `scripts/check-migration-safety.sh` and owned in
  `.github/CODEOWNERS`; a destructive one must declare
  `-- testinbox:rollback-unsafe:` and then cannot be promoted silently.
- Metric labels come from closed enums only — never a workspace/inbox/message
  id, key, address or correlation id. Watch
  `testinbox_wait_listen_degraded_polling`: it is the only signal that
  LISTEN/NOTIFY has failed, because everything else stays green.
- **Production (ADR-034).** `staging` and `production` are profile GROUPS over
  one `deployed` layer; the production overrides are the **second document of
  `application-deployed.yaml`**, never a separate `application-production.yaml`
  — Spring orders the group as `[production, deployed]` and the LATER profile
  wins, so a separate file is silently shadowed (`DeployedProfileLayeringTest`
  proves the real files). `DeploymentSafety` — not the document — enforces the
  invariants (profile ↔ environment agreement, non-blank environment,
  `inbox.testinbox.email`, no loopback/staging/rehearsal hosts,
  `create-bucket=false`, a declared edge ceiling, session bound enforced).
  Never copy the deployed layer into a second profile.
- **A production candidate is a source SHA whose four digests each carry a
  provenance attestation for that SHA from `build-images.yml`** — never a
  merge commit's parent (squash/rebase are allowed), never a tag. `master`
  requires ONE context, `Production promotion gate`; production is reached
  only by the manual `Production handoff` on `master`, and green means Ops
  *accepted the request*. Rollback floors live in `deploy/rollback-floors.txt`.
- **Backups never contain tenant content**: `deploy/backup/scope.txt`
  classifies every table and `check-backup-scope.sh` refuses a dump that
  carries `message`/`inbox`/`attachment` rows — or that examines nothing.
- **Production receives Internet mail** since the 2026-10-28 owner-only beta
  launch: `inbox.testinbox.email MX 10 mx1.testinbox.email` and a public tcp/25
  listener on the Postfix edge. Inbox creation and message access stay
  authenticated; self-service sign-in, participant admission and storage
  enforcement stay closed under their own release authorizations. Keep the
  public delivery path operational: withdrawing the MX or closing public SMTP
  is an owner/Ops decision, never a side effect of a repository change. There
  is still no `master` auto-deploy.

  > **Correction, 2026-11-06.** This file previously said "production is
  > DARK-DEPLOYABLE", "No public MX record, no live production" and called the
  > edge "dormant". That was superseded on 2026-10-28 (public tcp/25 18:07:03Z,
  > MX 18:12:03Z, owner GO for the owner-only beta) and is corrected on the
  > owner's statement (#124, comment 6686330363) and Ops' launch and acceptance
  > records (#124, comment 6686375458). Dates and evidence:
  > `docs/architecture/mail-edge-contract.md` § Correction (2026-11-06).

## The Postfix mail edge (ADR-004, TI-005)

The inbound edge is a **dedicated, internet-facing** Postfix host Ops owns
(public tcp/25 and named by the public MX since 2026-10-28); treat it as
internet-facing in every security analysis. The
application repo owns its *behavioural contract* and proves it in the rehearsal;
Ops owns the host, nftables, systemd, WireGuard and the substitution values.
`deploy/mail-edge/contract.yaml` is the machine-readable invariant manifest, and
must never acquire a host IP, secret or deployment detail. Full rationale:
`docs/architecture/mail-edge-contract.md`.

- The rehearsal renders the **production relay form**, never the dormant
  `discard:` one. An unknown-recipient test against a discarding edge proves
  nothing: the message must actually reach ingestion for ingestion to discard it.
  `render.sh` refuses the dormant form in the `ci` profile.
- **`postfix check` is not a health check.** It validates syntax, not values, and
  passes configurations that leave smtpd answering nothing (a zero-length
  `*_notice_recipient` is the known one). The `220` banner gate is what makes the
  static gate trustworthy; both are blocking.
- `mynetworks` is **pinned to loopback**, never derived. `permit_mynetworks` is
  evaluated first, so a container-derived value makes the test sender trusted and
  the open-relay proof vacuous.
- CI may override **only** the keys under `ci_overridable`; `render.sh` refuses
  anything else and the production values are asserted separately in every
  profile. `message_size_limit` is deliberately NOT overridable.
- The edge and ingestion ceilings are both 15 MiB. The contract is the property —
  *everything the edge accepts must remain acceptable to ingestion after
  TestInbox-owned transport headers are added* — never a measured byte reserve.
- `scripts/check-mail-edge-contract.test.sh` is the mutation suite. It **fails**
  rather than skips when Docker is absent: a mutation suite that quietly skips is
  the failure it exists to prevent.
- `deploy.sh` does not know about the edge, and must not. It is the script an
  application host runs; the real edge is a separate host Ops reconciles from
  `infinity-core`, never from this script.

## Coding conventions

- Kotlin, 4-space indent, formatting enforced by Spotless/ktlint
  (`./gradlew spotlessCheck` / `spotlessApply`).
- Backend runtime Java 25, Spring Boot 4.x. JVM SDK (`sdk/kotlin`) is an
  independent build with **Java 17 bytecode baseline** (ADR-023) — do not
  raise it or leak backend deps into it. TS SDK targets Node ≥ 22
  (ADR-023 as amended; Node 20 is EOL). `@types/node` tracks that floor, not
  the newest tested line — `scripts/check-node-types-floor.sh` enforces it.
- Persistence is plain SQL via Spring `JdbcClient` + Flyway migrations in
  `backend/persistence/src/main/resources/db/migration`. Never edit an
  applied migration; add a new one.
- RFC 7807 for all API errors; problem types under
  `https://testinbox.email/problems/...`.
- Conventional Commits (`feat:`, `fix:`, `docs:`, ...).
- SDK public surfaces are hand-designed (ADR-014); transport is an internal
  implementation detail (`internal` packages) — never export it.

## Testing expectations (docs/quality/strategy.md)

- Domain/application logic: JUnit 5 unit tests (+ Kotest property tests
  where useful). Persistence/storage/notification/ingestion: Testcontainers
  (Postgres, MinIO) — no mocked-out database "integration" tests.
- Concurrency-sensitive code (wait, exact reservation, expiry race) gets
  deterministic concurrency tests using synchronization primitives, not
  sleeps.
- Hostile/malformed MIME corpus lives in
  `backend/ingestion/src/test/resources/mime-corpus/` and is a first-class,
  growing asset — add a corpus entry with every parser bug fix.
- CI must verify suites actually produced results:
  `VERIFY_SCOPE=backend|e2e|all scripts/verify-test-results.sh`. The scope is
  mandatory context — CI jobs run disjoint suites, so verifying "everything"
  from a job that ran a subset is a false failure. The verifier and the
  OpenAPI compatibility gate have their own tests (`scripts/*.test.sh`); keep
  them passing, a gate that cannot fail is not a gate.
- Which gates fail CI and which are informational is documented in
  `docs/quality/strategy.md` — do not silently promote or demote one.

## Commands

All backend commands run from `backend/` (Gradle wrapper committed there):

```
./gradlew build                  # compile + unit/integration tests + arch tests
./gradlew spotlessCheck          # formatting
./gradlew :architecture:test     # ArchUnit boundary tests only
./gradlew :e2e:test              # black-box acceptance (needs Docker)
./gradlew :api:bootRun           # run REST API      (needs compose deps up)
./gradlew :ingestion:bootRun     # run SMTP gateway  (needs compose deps up)
./gradlew detekt                 # static analysis — run Gradle on Java 21
```

Detekt is detached from `check` on purpose: its current stable line cannot run
on a Java 25 runtime, so it must be invoked with **Gradle itself** on a Java 21
JDK. `JAVA_HOME` alone is not enough on a machine whose default JVM is 25 — the
daemon keeps running on 25 and Detekt aborts with a bare `> 25.0.3`:

```
./gradlew detekt --no-daemon -Dorg.gradle.java.home=/path/to/jdk-21
```

CI gets this for free because its runner has only Java 21 installed. Everything
else builds and runs on Java 25.

Local dependencies: `docker compose up -d` from the repo root (Postgres 16 +
MinIO). **MinIO is pinned to a private GHCR mirror we own, by index digest** —
MinIO withdrew its public images, so `quay.io`/Docker Hub cannot be restored and
must never be pinned again; a GHCR login (`read:packages`) is required locally
and CI logs in with `GITHUB_TOKEN`. The mirror holds the *same* bytes as the
withdrawn release, per platform: changing to a newer MinIO is a separate
decision, not a mirroring change (`docs/dev/third-party-mirrors.md`). SDKs: `sdk/kotlin` has its own `./gradlew build`; `sdk/typescript`
and `web` use `npm ci && npm test` / `npm run build`. Full local setup:
`docs/dev/local-setup.md`.

## Specialist subagents

`.claude/agents/` defines reviewers (architecture-reviewer,
backend-engineer, quality-engineer, security-reviewer, email-mime-expert,
api-sdk-reviewer). They are reviewers/specialists — the ADRs remain the only
source of truth; an agent opinion never overrides an Accepted ADR.
