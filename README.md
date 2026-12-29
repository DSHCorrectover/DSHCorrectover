# Correctover — independent verification of AI-agent & crypto behavior

Most control planes and gateways answer: *can this tool call run under current policy?* We answer a different question:

> **Did this specific tool call stay within the authorization that was actually granted — and can a third party re-verify that decision offline, without trusting our console?**

We deliver signed, offline-re-verifiable evidence: CCS receipts (Ed25519, RFC 8785 canonical JSON, hash-chained) + byte-level reproducible dossiers mapped to SOC 2 CC6-8 / EU AI Act Art.12/15 / ISO 42001.

**What you can do right now**
1. **Run the public vectors** — everything is pinned and replayable (assets below).
2. **Apply for the first-customer pilot** — limited seats this quarter; goal: the first publicly citable real-deployment dossier. → [Open an issue using the pilot template](https://github.com/DSHCorrectover/correctover-scan/issues/new?template=pilot-request.yml) · [Engagement details](https://dshcorrectover.github.io/correctover-recovery-admission/services.html)

We test claims about agent security and cryptography the only way that survives scrutiny: pin the inputs, build from public source, call public APIs only, and check in the replay scripts. Numbers we publish can be re-derived by anyone with a terminal.

**Running record of upstream verification work:** [correctover-api.pages.dev/battlefield](https://correctover-api.pages.dev/battlefield) — what we tested, what came back, where the artifacts live, and the one claim we retracted (kept on the wall on purpose).


### Third-party adoption record
[![](https://img.shields.io/badge/x402-verifier__absent%20field%20%2B%20corpus%20cited-3D5AFE)](https://github.com/x402-foundation/x402/issues/4127)
[![](https://img.shields.io/badge/AER--1-ledger%20rows%20pinned%20to%20our%20corpus-00B8A9)](https://github.com/zambodotdev/aer-1/blob/main/docs/implementer-rows.md)
[![](https://img.shields.io/badge/CoreGuard-FIRST__SEEN%20PR%20%23231%20merged-6C5CE7)](https://github.com/coreguard-global/CoreGuard/pull/231)
[![](https://img.shields.io/badge/openai--agents--python-fix%20%236179%20merged%20v0.26.0-10B981)](https://github.com/openai/openai-agents-python/pull/6179)
[![](https://img.shields.io/badge/SymCrypt-3003%2F3003%20ML--DSA%20agreement-F59E0B)](https://github.com/DSHCorrectover/pqc-verifier-divergence-corpus)

*Adoption records, not endorsements: each badge links the primary public artifact — upstream parties citing, pinning, or merging our fixed vectors and replay verdicts. Everything above is independently click-verifiable.*

### Paid — Independent verification & continuous conformance

Third-party evidence your own agents cannot establish against themselves.
Two pillars: **independent verification** (signed, offline-replayable evidence packs, dispute dossiers, execution-vs-report divergence evidence) and **continuous conformance** (a CI gate that re-runs with every release, backed by a DOI-registered cross-implementation vector corpus). Scoped quotes per pillar — no one-off audit engagements.

Start:
- [Open a scoping inquiry issue](https://github.com/DSHCorrectover/correctover-scan/issues/new?template=sprint-inquiry.yml), or
- Email wangguigui@correctover.com with the exact scope.

Prepayment required after scope confirmation. Asynchronous only. (A limited pilot — full dossier in exchange for a citable case — exists for teams who prefer that exchange: [pilot request](https://github.com/DSHCorrectover/correctover-scan/issues/new?template=pilot-request.yml) · [spec](https://github.com/DSHCorrectover/agent-audit/blob/main/PILOT.md))

### Core public assets

| Repository | Purpose |
|---|---|
| [correctover-scan](https://github.com/DSHCorrectover/correctover-scan) | MCP/agent scanner (`npx correctover-scan`) + pilot intake |
| [agent-runtime-guard](https://github.com/DSHCorrectover/agent-runtime-guard) | Fail-closed runtime interceptor issuing offline-verifiable receipts |
| [ccs-conformance-vectors](https://github.com/DSHCorrectover/ccs-conformance-vectors) | Signed conformance vectors (CC0) |
| [mcp-session-audit](https://github.com/DSHCorrectover/mcp-session-audit) | Session-as-Identity binding audit suite |
| [agent-audit](https://github.com/DSHCorrectover/agent-audit) | Verification service entry — [pilot spec](https://github.com/DSHCorrectover/agent-audit/blob/main/PILOT.md) |

## Selected work
- **microsoft/SymCrypt** — 3,003/3,003 ML-DSA cross-run agreement with OpenSSL baseline, zero divergence. Maintainer tagged it `enhancement`. → [pqc-verifier-divergence-corpus](https://github.com/DSHCorrectover/pqc-verifier-divergence-corpus)
- **Ed25519 small-order acceptance** — zero-key forgery accepted across every tested @noble/curves release. → [verifier-divergence-corpus](https://github.com/DSHCorrectover/verifier-divergence-corpus)
- **openai/openai-agents-python** — session-isolation defect; our tenant_id vector led to fix #6179, merged in 0.26.0.
- **MCP registry census** — 42,163 servers mapped with per-server exposure fields, weekly refresh. → [mcp-registry-census](https://github.com/DSHCorrectover/mcp-registry-census)
- **Self-verification case (2026-12-26)** — ECR/RA stack: 576/576 verifier agreement, negative branches exercised live, SHA-256 vector locks public. Independence-graded SELF-VERIFIED — closing that gap is what the pilot is for. → [SELF-VERIFICATION.md](https://github.com/DSHCorrectover/agent-audit/blob/main/SELF-VERIFICATION.md)
- **P-256 implementation defense census** — independent, replayable. → [p256-verdict-matrix](https://github.com/DSHCorrectover/p256-verdict-matrix)

## How we work
1. Fixed vectors, SHA-256-locked. 2. Public source builds only. 3. Harness carries a mutation self-test — a matrix that cannot fail proves nothing. 4. Retractions are public and stay published.

Guigui Wang, Correctover · [factory status](https://data.correctover.com/dashboard) · [free verdict API](https://data.correctover.com/register)
