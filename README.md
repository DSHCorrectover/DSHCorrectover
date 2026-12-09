# Correctover — independent verification of AI-agent & crypto behavior

We test claims about agent security and cryptography the only way that survives scrutiny: pin the inputs, build from public source, call public APIs only, and check in the replay scripts. Numbers we publish can be re-derived by anyone with a terminal.

**Running record of upstream verification work:** [correctover-api.pages.dev/battlefield](https://correctover-api.pages.dev/battlefield) — what we tested, what came back, where the artifacts live, and the one claim we retracted (kept on the wall on purpose).

## Selected work
- **microsoft/SymCrypt** — 3,003/3,003 ML-DSA cross-run agreement with OpenSSL baseline, zero divergence. Maintainer tagged it `enhancement`. → [pqc-verifier-divergence-corpus](https://github.com/DSHCorrectover/pqc-verifier-divergence-corpus)
- **Ed25519 small-order acceptance** — zero-key forgery accepted across every tested @noble/curves release. → [verifier-divergence-corpus](https://github.com/DSHCorrectover/verifier-divergence-corpus)
- **openai/openai-agents-python** — session-isolation defect; our tenant_id vector led to fix #6179, merged in 0.26.0.
- **MCP registry census** — 42,163 servers mapped with per-server exposure fields, weekly refresh. → [mcp-registry-census](https://github.com/DSHCorrectover/mcp-registry-census)
- **P-256 implementation defense census** — independent, replayable. → [p256-verdict-matrix](https://github.com/DSHCorrectover/p256-verdict-matrix)

## How we work
1. Fixed vectors, SHA-256-locked. 2. Public source builds only. 3. Harness carries a mutation self-test — a matrix that cannot fail proves nothing. 4. Retractions are public and stay published.

Guigui Wang, Correctover · [factory status](https://correctover-api.pages.dev/dashboard) · [free verdict API](https://correctover-api.pages.dev/register)
