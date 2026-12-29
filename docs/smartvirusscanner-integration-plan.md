# SmartVirusScanner integration plan

Repository: `RKSTechForge/LinguaTale`

Application surface: Java backend and mobile application

## Objective
Integrate with the central SmartVirusScanner service for on-demand file inspection and, where applicable, website response inspection.

## Security requirements
- Keep scanner credentials on trusted server infrastructure only; never embed them in browser bundles, mobile binaries, desktop distributables, source control or logs.
- Configure the service URL through deployment configuration (for example, `SMARTVIRUSSCANNER_BASE_URL`); do not hard-code a production hostname.
- Use HTTPS outside local development, bounded timeouts, upload limits and per-user/tenant authorization.
- Do not treat a `clean` verdict as a guarantee of safety. Gate execution, opening, installation or distribution of untrusted content until the scan policy permits it.
- Do not fail open for protected upload/import workflows.

## Existing scanner API
`POST /api/v1/scans/file` currently accepts JSON containing `file_name` and standard-base64 `content_base64`, with a documented decoded-file limit of 10 MiB. It returns a tenant-scoped scan identifier and verdict (`clean`, `suspicious` or `malicious`). Website inspection is a bounded single-response request at `POST /api/v1/scans/website`, not a full crawler or vulnerability assessment.

## Status and prerequisite
**Runtime scanning is not wired by this documentation change.** The scanner currently requires tenant-user JWTs for scan requests; a dedicated machine-to-machine service-token contract is not yet available. Do not share a human user's token or embed a JWT in this application.

## Implementation sequence
1. Add a centrally managed service identity and short-lived scoped service-token flow to SmartVirusScanner.
2. Store each application's credential in SmartSecretStore and expose it only to its trusted backend/runtime.
3. Add a typed server-side client with configured base URL, timeouts and upload limits.
4. Integrate at the actual upload/download/import boundary and gate risky actions based on verdict.
5. Test clean, suspicious, malicious, timeout, service-unavailable, oversized and unauthorized cases.
6. Verify CI and deployment configuration before production enablement.

## Acceptance criteria
No client-side secrets; fail-closed handling for protected workflows; explicit timeout/unavailable behavior; tests for verdict and failure paths; server-side feature flag for rollback.
