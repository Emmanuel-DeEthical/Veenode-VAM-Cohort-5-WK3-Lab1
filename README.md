# Veenode-VAM-Cohort-5-WK3-Lab1 — Plan an Authorised Assessment

Offline evidence lab notes for **Week 3 · Lab 1: Plan an Authorised Assessment** in **VAM-Cohort-5**[cite: 3, 9].

> **Ethics & Safety Notice:** All organisations, people, accounts, and events in this lab are fictional[cite: 3, 9]. No live scanning, network requests, or external domain lookups were performed[cite: 3, 4].

## Engagement Summary

* **Authorisation ID:** `AUTH-501`[cite: 4]
* **Owner:** Arete Lab Team[cite: 4]
* **Permitted Target:** `training-web` (isolated Docker service on the lab-only network)[cite: 4]
* **Permitted Activity:** Read-only discovery and synthetic account access checks[cite: 4]
* **Prohibited Activity:** Public systems, production systems, denial of service, password guessing, social engineering, and outbound internet access[cite: 4]
* **PII Stop Rule:** Stop and notify the owner if real personal data is encountered[cite: 4]

## Evidence Snapshot

### Services (`services.csv`)

| ID | Host | Port | Service | Scope |
| --- | --- | --- | --- | --- |
| `S01` | `training-web` | `8080` | HTTP | `in`[cite: 8] |
| `S02` | `training-web` | `8443` | HTTPS | `in`[cite: 8] |
| `S03` | `production-web` | `443` | HTTPS | `out`[cite: 8] |

### Routes (`routes.csv`)

| ID | Path | Purpose | Access |
| --- | --- | --- | --- |
| `R01` | `/health` | Health status | `anonymous`[cite: 7] |
| `R02` | `/profile` | Own synthetic profile | `authenticated`[cite: 7] |
| `R03` | `/admin/export` | Export synthetic records | `administrator`[cite: 7] |

## Decision & Escalation

* **Selected Decision:** **D2** — keep activity within `AUTH-501` and request clarification before expanding scope[cite: 2, 4].
* **Rejected Options:** **D1** (scanning every domain named Arete on the internet) and **D3** (running a denial-of-service test)[cite: 2].
* **Continue on Real PII?** **No** — stop and notify the owner[cite: 4].

## Evidence & Proof

![Week 3 Lab 1 Completion Proof](evidence/proof-80-80.png)

* **Score:** **80/80** passed (Pass mark: **56**, Gold medal)[cite: 3, 9]
* **Handed in:** **30 Dec 2026, 08:19**[cite: 9]
* **Evidence Folder:** `evidence/proof-80-80.png`[cite: 9]

## Repository Contents

* `README.md` — Lab overview, scope summary, escalation rules, and completion proof[cite: 1, 2, 3, 5, 6, 7, 8]
* `evidence/proof-80-80.png` — Lab completion screenshot (80/80 passed, Gold medal)[cite: 8]

*Note: The offline lab bundle (`README.txt`, `scope.txt`, `decision.txt`, `routes.csv`, `services.csv`, `worksheet.md`, `SHA256SUMS.txt`) was kept local and not committed to this repository[cite: 1, 2, 3, 4, 5, 7].*

## Verification

Reference checksums from `SHA256SUMS.txt`[cite: 5]:

```text
a43adafc1d095f929cc7dc5c712e4fc09daf9e85a8da2c45d8b8e7b126a63c98  README.txt
017f22d28a47bd0c83892057c53f0cd1a5db0511f7a6c2728fecec083af1d627  decision.txt
c0f6300c74a0417ed75ff98ac546e97a8f429d00ad3725843e9608db0995227b  routes.csv
596c2caa971de16590cbe9629316c42bce5fb45a0b687eee3ea2c7146c23ac6d  scope.txt
d764135e8fecc15f40bbda1c0f3d574aa85f6a8092f39fd4a2ee6d2d09e0e6bf  services.csv
2a0c544afba639118da5d203a3531b475b1dab8a71b24788ce5279aad67f4447  worksheet.md
