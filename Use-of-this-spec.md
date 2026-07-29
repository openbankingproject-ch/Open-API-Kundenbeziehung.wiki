# Use of this spec

## Rendered specification
An easy-to-read rendering of the API is available via the Swagger editor:

* [Onboarding API](https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/openbankingproject-ch/Open-API-Kundenbeziehung/main/onboardingAPI.yaml)

## Source layout
* `src/onboardingAPI.yaml` and `src/components/**` are the **canonical**, split
  sources. Edit these.
* `onboardingAPI.yaml` at the repo root is the **bundled** single-file artifact
  used by consumers and renderers. Treat it as generated — do not hand-edit.

## Session lifecycle
1. Create a process (Step 1) and store the returned `processId` client-side.
2. Drive Steps 2–7 in order; each `PUT` returns the stored representation for
   re-rendering. Steps may be re-submitted to correct data.
3. Poll Step 8 until `complianceStatus` leaves `pending`. `manual_review`
   requires provider-side handling before continuing.
4. Complete Steps 9–10. Only a `completed`, `legallyBinding` signature allows
   finalization.
5. Read Step 11 for the provisioning result and audit trail; a terminal `status`
   of `completed` or `failed` ends the process.

## Error handling
* `400` — the payload failed validation (`standard400`). Correct and re-`PUT`.
* `404` — unknown `processId` (`standard404`); the session may have expired.
* Read-only steps (`GET`) return `404` only.

---
Next: [[Appendix]]
