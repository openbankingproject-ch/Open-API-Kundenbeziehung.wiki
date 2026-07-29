# Central Design Decisions

## Stateful pipeline with a process resource
Onboarding is modelled as **one server-side process** rather than a single form
submission. Step 1 (`POST /onboarding/initialization`) creates the process and
returns an immutable `processId`. Every subsequent step addresses that process
at `/onboarding/{processId}/...`.

Rationale:
* Onboarding is long-running and interruptible — a customer may leave and
  resume, and several steps depend on asynchronous back-end work (video
  identification, sanction screening).
* A single correlation ID (`processId`) ties together consent, audit, and the
  final core-banking record for regulatory traceability.
* Each step is an independently addressable sub-resource, so the front end can
  submit, re-submit, and re-render one step without replaying the whole flow.

## PUT-per-step and idempotency
Steps 2–7, 9 and 10 use **`PUT`** on a named sub-resource and echo the stored
representation back in the `200` response. `PUT` is chosen deliberately: each
step is a *replace* of that step's data, which makes retries idempotent and lets
the customer revise an earlier step without side effects. Steps 8 (background
checks) and 11 (metadata) are read-only **`GET`**s — their content is produced
by back-end systems, not submitted by the client.

## Step ordering and gating
The eleven steps form a **linear pipeline**. Later steps depend on earlier ones:
* Data collection (2–7) may only proceed after `dataProcessingConsent` was
  granted at initialization.
* `signature` (10) requires accepted contracts (9); a `QES` signature further
  requires a `QEAA`-level `identification` (7).
* Finalization (core-banking provisioning, reported via `metadata`) requires
  `complianceStatus: approved` from background checks (8) and a `completed`
  signature (10).

The API models the *data contract* of each step; enforcement of the gating
rules is the provider's responsibility.

## Naming conventions
* `camelCase` for property names, `PascalCase` for schema/type names.
* Boolean fields are affirmative statements (`economicBeneficiary`,
  `legallyBinding`, `mfaCompleted`, `cookiesAccepted`).
* `*Id` denotes a technical identifier (`processId`, `consentId`, `contractId`,
  `signatureId`); `*Reference` / `*Number` denote functional identifiers that
  may be shown to a customer (`referenceNumber`, `accountNumber`).
* Collections are plural (`contracts`, `nationalities`, `auditTrail`); objects
  are singular (`identity`, `financialProfile`).

## Standardized formats
* Country codes: ISO 3166-1 alpha-2 (`^[A-Z]{2}$`).
* Currency codes: ISO 4217 (`^[A-Z]{3}$`).
* Timestamps: ISO 8601 `date-time`; dates: `YYYY-MM-DD`.
* Phone numbers: E.164. IBAN: ISO 13616. MRZ: ICAO 9303.

## Error model
Error responses use the shared `standard400` (invalid request payload) and
`standard404` (process not found) responses, both returning the `Error` schema
(`code`, `message`). Mutating steps expose `400` + `404`; read-only steps expose
`404` only.

---
Next: [[The Onboarding Pipeline]]
