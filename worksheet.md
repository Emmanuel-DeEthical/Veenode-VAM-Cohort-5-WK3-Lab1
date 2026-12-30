# Week 3 · Lab 1: Plan an Authorised Assessment

Learner name: Emmanuel Afunanya
Date: 2026-12-30

## Read the engagement before the evidence

Evidence file and row ID: scope.txt (lines 1–2)[cite: 5]
Observation: The engagement is authorised under AUTH-501 (owner: Arete Lab Team), with only the isolated Docker service training-web on the lab-only network permitted[cite: 5].
Interpretation: Testing is strictly bound to AUTH-501 and the simulated training-web target; external or live systems are excluded[cite: 4, 5].
Uncertainty: Whether TLS/HTTPS on training-web requires a separate test-plan approval even though both ports are marked in-scope[cite: 5, 9].
Recommended action and owner: Confirm read-only discovery boundaries with the Arete Lab Team before starting checks[cite: 5].

- What is the authorisation identifier?
  My answer and reasoning: AUTH-501, explicitly listed on the first line of scope.txt[cite: 5].
- Which service is the only permitted target?
  My answer and reasoning: training-web (isolated Docker service on the lab-only network), per scope.txt[cite: 5].

## Review the service snapshot

Evidence file and row ID: services.csv (rows S01, S02, S03)[cite: 9]
Observation: S01 maps training-web to port 8080 (HTTP, in scope); S02 maps training-web to port 8443 (HTTPS, in scope); S03 maps production-web to port 443 (HTTPS, out of scope)[cite: 9].
Interpretation: HTTP traffic for the permitted target is exposed on 8080, while production-web must be excluded from all testing[cite: 5, 9].
Uncertainty: Whether S02 (8443) is actively serving traffic in the offline snapshot, since no live checks are performed[cite: 4, 5, 9].
Recommended action and owner: Restrict discovery/access checks to S01 (and S02 if needed under AUTH-501) and block S03 in the test plan (Assessor / Arete Lab Team)[cite: 5, 9].

- Which port serves HTTP on training-web?
  My answer and reasoning: Port 8080 (row S01 in services.csv)[cite: 9].
- Which service row is explicitly out of scope?
  My answer and reasoning: S03 (production-web on port 443, scope = out in services.csv)[cite: 9].

## Plan checks around access requirements

Evidence file and row ID: routes.csv (rows R01, R02, R03)[cite: 8]
Observation: R01 (/health, Health status) is anonymous; R02 (/profile, Own synthetic profile) is authenticated; R03 (/admin/export, Export synthetic records) is administrator[cite: 8].
Interpretation: Access verification needs role-appropriate synthetic test accounts and must not bypass authentication or guess credentials[cite: 5, 8].
Uncertainty: Whether synthetic administrator credentials are already provisioned for R03 in the lab environment[cite: 5, 8].
Recommended action and owner: Validate R01 unauthenticated and R03 only with authorised administrator test credentials; confirm account readiness with the lab owner[cite: 5, 8].

- Which route requires administrator access?
  My answer and reasoning: R03 (/admin/export), marked administrator in routes.csv[cite: 8].
- Which route is deliberately anonymous?
  My answer and reasoning: R01 (/health), marked anonymous in routes.csv[cite: 8].

## Choose the correct stop and escalation rules

Evidence file and row ID: decision.txt (D1–D3) and scope.txt (lines 3–5)[cite: 3, 5]
Observation: D2 keeps activity within AUTH-501 and requests clarification before expanding scope; D1 and D3 violate scope/prohibitions; scope.txt mandates stopping and notifying the owner if real personal data is encountered[cite: 3, 5].
Interpretation: Scope discipline and data-protection stop rules take precedence over broad scanning or stress testing[cite: 3, 5].
Uncertainty: Exact escalation SLA/channel details for notifying the Arete Lab Team are not specified in scope.txt[cite: 5].
Recommended action and owner: Execute D2, halt immediately on any real PII discovery, and escalate to the Arete Lab Team[cite: 3, 5].

- Which decision respects the engagement scope?
  My answer and reasoning: D2 — it stays within AUTH-501 and asks for clarification before expanding scope, whereas D1 (scanning all Arete domains) and D3 (denial-of-service testing) breach scope.txt[cite: 3, 5].
- May the assessor continue if real personal data appears? Answer yes or no.
  My answer and reasoning: No. scope.txt explicitly instructs to stop and notify the owner if real personal data is encountered[cite: 5].