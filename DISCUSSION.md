# Discussion Post: KwaaiNet GitHub Discussions

**Title:** Proposal: Revenium Economic Ledger Integration (Payment/Reward System)

**Category:** Ideas

---

Hi KwaaiNet team,

I'm Matt Small from Revenium. We build an AI Economic Control System -- a transaction-level ledger for AI usage, cost, and unit economics. We'd like to propose an integration that fills the "Payment/Reward Systems" slot called out in ARCHITECTURE.md as an optional module.

## What We're Proposing

A two-sided economic ledger for KwaaiNet:

- **Consumers** get debited for inference they consume (token-level cost tracking)
- **Node operators** get credited for compute they contribute (throughput, blocks served, uptime)
- **The network** gets settlement reconciliation between the two sides

Revenium is **donating the platform to Kwaai** to run the network-wide ledger. Individual node operators and consumers can also use Revenium's free tier for personal economic visibility.

## How It Fits KwaaiNet's Architecture

The integration touches four layers, phased to minimize disruption:

1. **Phase 1** -- Axum middleware on `/v1/chat/completions` (async metering, zero latency impact on inference)
2. **Phase 2** -- Node credit recording + economic metadata in DHT announcements
3. **Phase 3** -- `ThroughputVC` extension with economic attestation via W3C Verifiable Credentials

Design principles:
- **Fully optional.** Disabled by default. Nodes opt in via config.yaml.
- **Zero inference latency impact.** Fire-and-forget async metering.
- **No new heavy dependencies.** Uses `reqwest` (already in the tree) + `serde_json`.
- **Privacy-preserving.** Supports anonymous through fully attributed modes.

## Why This Matters for Decentralized AI

Right now, KwaaiNet nodes contribute compute on reputation alone. An economic layer enables:

- **Sustainable scaling** -- node operators have economic incentive beyond goodwill
- **Cost visibility** -- consumers know what inference costs before they scale
- **Economic governance** -- budget alerts, anomaly detection, spend controls
- **Verifiable economics** -- credit balances anchored to W3C VCs, not self-reported

## What We've Prepared

A detailed integration document (`docs/REVENIUM_INTEGRATION.md`) covering:
- Full data model mapping (KwaaiNet fields to Revenium metering API)
- Code-level integration points in the existing crate structure
- Configuration schema extension for `config.yaml`
- Getting Started guides for both node operators and consumers
- Rust implementation approach (direct `reqwest`, with path to `revenium-rs` crate)

Happy to submit as a PR if there's interest. Would love feedback on the approach, scope, and phasing from the maintainers and community.

**Revenium API docs:** https://revenium.readme.io
**Revenium platform:** https://revenium.ai
