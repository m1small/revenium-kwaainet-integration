# Revenium Economic Ledger Integration

**Status**: Proposal
**Author**: Matt Small (Revenium)
**Date**: March 2026
**Category**: Optional Integration (Payment/Reward Systems)

---

## Overview

[Revenium](https://revenium.ai) is an AI Economic Control System -- the system of record for AI usage, cost, and unit economics. It captures every AI transaction with full attribution and provides the controls to enforce economic guardrails in real time.

This document proposes integrating Revenium as KwaaiNet's **economic ledger layer** -- the optional payment/reward system referenced in [KwaaiNet's ARCHITECTURE.md](https://github.com/Kwaai-AI-Lab/KwaaiNet/blob/main/ARCHITECTURE.md):

> *"If the community desires payment or reward mechanisms, these can be added as optional modules."*

Revenium is that module.

### Partnership Model

**Revenium is donating the Revenium.ai platform to Kwaai** to operate the network-wide economic ledger. This covers:

- Network-level credit/debit accounting for all KwaaiNet inference
- Settlement reconciliation between consumers and node operators
- Anomaly detection, budget alerting, and economic governance

**Individual participants** (node operators, consumers) can also sign up for [Revenium's free tier](https://revenium.ai) to get personal economic tracing -- visibility into their own inference costs, earnings, and usage patterns, independent of the network ledger.

### What This Enables

| Participant | Without Revenium | With Revenium |
|-------------|-----------------|---------------|
| **Consumer** | Uses inference with no cost visibility | Sees exactly what each completion costs, tracks spend by model and node |
| **Node Operator** | Contributes compute on reputation alone | Earns verifiable credits for blocks served, throughput, and uptime |
| **Network** | No economic coordination | Two-sided ledger with settlement, anomaly detection, and economic governance |

---

## Architecture

Every inference request through KwaaiNet produces two ledger entries:

| Side | Who | What's Recorded | How |
|------|-----|----------------|-----|
| **Debit** | Consumer | Tokens consumed, inference cost | Metering call after completion |
| **Credit** | Node Operator | Blocks served, throughput delivered | Metering call after serving |
| **Settlement** | Network | Net debit - credit reconciliation | Paired trace analysis |

Both sides meter to Revenium using the same API endpoint (`POST /meter/v2/ai/completions`). A shared trace ID links the consumer's debit to the operator's credit for every request. Revenium's analytics provide the reconciliation view.

### Integration Layers

| Layer | KwaaiNet Component | What It Does | Phase |
|-------|-------------------|-------------|-------|
| API Gateway | `kwaai-cli/src/api.rs` | Axum middleware on `/v1/chat/completions` | 1 |
| Inference Engine | `kwaai-inference/src/engine.rs` | Token accounting via `InferenceProvider` trait | 1 |
| P2P Protocol | `kwaai-hivemind-dht/src/protocol.rs` | Economic metadata in DHT node announcements | 2 |
| Trust Graph | `kwaai-trust/src/credential.rs` | `ThroughputVC` with economic attestation | 3 |

### Design Principles

- **Zero inference latency impact.** Metering is async (fire-and-forget via Tokio background task). Failures are logged, never propagated.
- **Fully optional.** Disabled by default. Nodes opt in via `config.yaml`. The network functions identically without it.
- **No new dependencies beyond `reqwest`** (already in KwaaiNet's dependency tree) and `serde_json`.
- **Privacy-preserving.** Supports anonymous metering through fully attributed. The privacy level is a deployment decision.

---

## Phase 1: Consumer Metering

### Axum Middleware

Insert a metering layer on the existing API server (`kwaai-cli/src/api.rs`):

```rust
// Before:
Router::new()
    .route("/v1/models", get(list_models))
    .route("/v1/chat/completions", post(chat_completions))
    .route("/v1/completions", post(completions))

// After:
Router::new()
    .route("/v1/models", get(list_models))
    .route("/v1/chat/completions", post(chat_completions))
    .route("/v1/completions", post(completions))
    .layer(ReveniumMeteringLayer::new(config.revenium.clone()))
```

The middleware:
1. Passes the request through unmodified
2. Intercepts the response after completion
3. Extracts token counts from the `Usage` struct in `ChatCompletionResponse`
4. Fires an async metering call to Revenium (non-blocking)

### Consumer Debit Payload

Maps KwaaiNet completion fields to the [Revenium AI Completion metering API](https://revenium.readme.io/reference/meter_ai_completion):

| KwaaiNet Source | Revenium Field | Value |
|----------------|----------------|-------|
| Request timestamp | `requestTime` | ISO 8601, captured at middleware entry |
| First token timestamp | `completionStartTime` | ISO 8601, first chunk (streaming) or response start |
| Response timestamp | `responseTime` | ISO 8601, captured at middleware exit |
| `ChatCompletionResponse.model` | `model` | e.g., `llama3.1:8b` |
| `Usage.prompt_tokens` | `inputTokenCount` | Integer |
| `Usage.completion_tokens` | `outputTokenCount` | Integer |
| Computed | `totalTokenCount` | prompt + completion |
| Computed | `requestDuration` | Milliseconds (responseTime - requestTime) |
| Request `stream` field | `isStreamed` | Boolean |
| Hardcoded | `provider` | `KwaaiNet` |
| Hardcoded | `operationType` | `GENERATE` |
| Hardcoded | `stopReason` | `END` (or mapped from `finish_reason`) |
| Generated UUID | `transactionId` | Unique per-request |
| Generated UUID | `traceId` | Shared with node credit record |
| Config | `productName` | `KwaaiNet Inference` (default) |
| Consumer identity | `subscriber.id` | API key, DID, or client IP (fallback) |
| Serving node PeerId | `agent` | Node DID (`did:peer:z...`) |
| Config | `environment` | `production`, `staging`, etc. |

### Consumer Identity

KwaaiNet does not currently have consumer authentication. Supported identity modes:

| Mode | Identity Source | Privacy | Fidelity |
|------|----------------|---------|----------|
| **API Key** | `subscriber.credential.value` | Attributed | High -- per-consumer economics |
| **DID** | `subscriber.id` | Pseudonymous | High -- cryptographically verifiable |
| **IP-based** | `subscriber.id` (client IP) | Semi-anonymous | Low -- shared IPs, NAT |
| **Anonymous** | Omitted | Full privacy | None -- aggregate only |

**Recommendation:** KwaaiNet should implement API key authentication as a prerequisite for meaningful consumer-side economics. This is independently valuable for rate limiting and abuse prevention.

---

## Phase 2: Node Operator Credits

### Credit Recording

Each inference request a node serves produces a credit record via the same Revenium metering endpoint, with inverted attribution:

| Field | Debit Record (Consumer) | Credit Record (Node Operator) |
|-------|------------------------|-------------------------------|
| `subscriber` | Consumer identity | Node operator identity |
| `agent` | Serving node DID | `kwaainet-network` |
| `taskType` | `inference-consume` | `inference-serve` |
| `traceId` | Shared UUID | Same shared UUID |
| `organizationName` | Consumer org (if known) | Node operator org |

The shared `traceId` links both records. Revenium's trace analysis shows paired debit/credit for every inference request.

### What Earns Credit

| Dimension | Source | Measurement |
|-----------|--------|-------------|
| Tokens served | `Usage` struct | Tokens generated by this node |
| Throughput | `InferenceEngine.last_throughput_tps()` | Sustained tokens/second |
| Blocks hosted | `KwaaiNetConfig.blocks` | Number of model blocks |
| Uptime | Health monitoring | Percentage uptime in period |
| Latency | Middleware timing | End-to-end inference time |

### DHT Economic Metadata

Extend the existing Hivemind DHT node announcements (`FindResponse.value`) with economic fields:

| Existing Field | New Field | Purpose |
|---------------|-----------|---------|
| `throughput_tps` | `credit_balance` | Node's accumulated credit balance |
| `state` | `economic_status` | `active` / `suspended` / `settling` |
| -- | `metering_enabled` | Whether this node participates in the economic layer |

This enables **economic-aware routing**: consumers can prefer nodes with active economic status, and the network can distinguish economically participating nodes from non-participating ones.

### Trust Graph Integration

Extend the existing `ThroughputVC` credential type in `kwaai-trust` with economic attestation:

```rust
KwaaiCredentialType::ThroughputVC => {
    // Existing: throughput measurement
    // Extended: economic attestation
    credentialSubject: {
        throughput_tps: 45.2,
        credit_balance: 1250.00,
        last_settlement: "2026-03-01T00:00:00Z",
        measurement_period: "30d"
    }
}
```

A node's credit balance becomes cryptographically attested via W3C Verifiable Credentials -- not self-reported.

---

## Phase 3: Settlement

### Revenium as Ledger of Record

Both sides of every transaction are recorded in Revenium. Settlement is a read operation:

| Query | Result |
|-------|--------|
| Total consumer spend | Sum of `totalCost` where `taskType: inference-consume` |
| Total node earnings | Sum of `totalCost` where `taskType: inference-serve` |
| Per-consumer balance | Group by `subscriber.id` |
| Per-node balance | Group by `organizationName` |
| Per-request pair | Group by `traceId` (matched debit + credit) |

### Squad Grouping

Each inference request creates a Squad (Revenium's multi-transaction grouping concept):

| Field | Value |
|-------|-------|
| `squadId` | Same as `traceId` (request UUID) |
| `squadName` | `kwaainet-inference-{short_id}` |
| Members | Consumer debit transaction + Node credit transaction |

Squad-level analytics show the full economics of each inference request.

### Settlement Cadence

| Cadence | Scope | Action |
|---------|-------|--------|
| Per-request | Individual | Both debit and credit metered immediately (async) |
| Hourly | Aggregated | Running balances computed |
| Daily | Settlement | Net positions calculated, anomalies flagged |
| Monthly | Reconciliation | Final settlement, credit payouts initiated |

Revenium's alerting system monitors for anomalies: spike detection on per-node credit claims, budget thresholds on consumer spend, and relative change detection for unusual patterns.

---

## Configuration

### config.yaml Extension

```yaml
# ~/.kwaainet/config.yaml

revenium:
  enabled: false                        # Opt-in, disabled by default
  api_key: "rev_..."                    # Revenium API key (free tier available)
  endpoint: "https://api.revenium.ai"   # Revenium metering endpoint
  product_name: "KwaaiNet Inference"    # Product name in Revenium
  environment: "production"             # Deployment environment label
  metering_mode: "async"                # off | async | sync
  batch_interval_ms: 5000              # Batch interval for async mode
  retry_max: 3                          # Max retries on metering failure
  node_operator:
    organization: "My Node Org"         # Your org name in Revenium
    settlement_cadence: "daily"         # daily | weekly | monthly
```

### Rust Config Struct

```rust
#[derive(Debug, Clone, Deserialize, Default)]
pub struct ReveniumConfig {
    #[serde(default)]
    pub enabled: bool,
    #[serde(default)]
    pub api_key: String,
    #[serde(default = "default_endpoint")]
    pub endpoint: String,
    #[serde(default = "default_product")]
    pub product_name: String,
    #[serde(default)]
    pub environment: String,
    #[serde(default)]
    pub metering_mode: MeteringMode,
    #[serde(default = "default_batch_interval")]
    pub batch_interval_ms: u64,
    #[serde(default = "default_retry_max")]
    pub retry_max: u32,
    #[serde(default)]
    pub node_operator: NodeOperatorConfig,
}

#[derive(Debug, Clone, Deserialize, Default)]
pub enum MeteringMode {
    #[default]
    Off,
    Async,
    Sync,
}

fn default_endpoint() -> String { "https://api.revenium.ai".into() }
fn default_product() -> String { "KwaaiNet Inference".into() }
fn default_batch_interval() -> u64 { 5000 }
fn default_retry_max() -> u32 { 3 }
```

---

## Revenium Platform Setup

### Network-Level (Provided by Revenium to Kwaai)

Revenium provisions a KwaaiNet organization with:

| Entity | Purpose |
|--------|---------|
| Organization: `KwaaiNet` | Top-level network entity |
| Product: `KwaaiNet Inference` | The inference product all nodes meter against |
| Network API key | Used by the KwaaiNet default configuration |

### Per-Node (Free Tier)

Individual node operators sign up at [revenium.ai](https://revenium.ai) and get:

| What | How |
|------|-----|
| Personal API key | Paste into `config.yaml` |
| Agent dashboard | See your node's earnings, throughput, and credit history |
| Cost alerts | Get notified when spending or earning anomalies occur |
| Usage analytics | Track which models, consumers, and time periods drive your economics |

### Per-Consumer (Free Tier)

Consumers sign up to track their own inference spend:

| What | How |
|------|-----|
| Personal API key | Configure in your client application |
| Spend dashboard | See cost per model, per node, per session |
| Budget alerts | Set spending limits and get notified before overruns |
| Cost optimization | Identify which queries cost the most and why |

---

## Implementation Notes

### Rust SDK

Revenium currently provides SDKs for Python, Node.js, and Go. No Rust SDK exists yet.

**Recommended approach:**

| Phase | Approach | Rationale |
|-------|----------|-----------|
| 1 | Direct HTTP via `reqwest` | Already in KwaaiNet's dependency tree. Simple `POST` with JSON body. |
| 2 | Extract to `revenium-rs` crate | Publishable to crates.io if the integration proves valuable. |
| Alt | OTLP ingestion | Revenium accepts OpenTelemetry logs/metrics. Rust has mature `opentelemetry` crates. |

### WASM Compatibility

KwaaiNet compiles to WASM for browser deployment. The `reqwest` HTTP client works in WASM via `wasm-bindgen`, so metering from browser nodes is feasible. Requires CORS configuration on the Revenium API endpoint.

### Petals Compatibility

KwaaiNet maintains 100% Petals protocol compatibility. The metering middleware developed here could be adapted for the broader Petals ecosystem.

### Carbon Credit Dimension

KwaaiNet already tracks energy consumption and renewable energy sources. A natural extension: nodes running on verified renewable energy earn a carbon credit multiplier on their economic credits. This is architecturally compatible with the Revenium metering model but deferred from this initial proposal.

---

## Getting Started

### For Node Operators

1. Sign up for a free Revenium account at [revenium.ai](https://revenium.ai)
2. Copy your API key
3. Add to your `~/.kwaainet/config.yaml`:
   ```yaml
   revenium:
     enabled: true
     api_key: "your_key_here"
     metering_mode: "async"
     node_operator:
       organization: "Your Org Name"
   ```
4. Restart your KwaaiNet node
5. View your earnings dashboard at [app.revenium.ai](https://app.revenium.ai)

### For Consumers

1. Sign up for a free Revenium account at [revenium.ai](https://revenium.ai)
2. Configure your API client to include your subscriber ID
3. View your spend dashboard at [app.revenium.ai](https://app.revenium.ai)

---

## API Reference

All Revenium field names in this document are the authoritative field names from the [Revenium OpenAPI spec](https://revenium.readme.io/reference/meter_ai_completion). See the full API documentation at [revenium.readme.io](https://revenium.readme.io).

### Key Endpoints

| Endpoint | Purpose |
|----------|---------|
| `POST /meter/v2/ai/completions` | Record an AI completion (debit or credit) |
| `GET /v1/analytics/*` | Query cost, usage, and settlement data |
| `GET /v1/agents/*` | Manage node agent registrations |
| `GET /v1/subscribers/*` | Manage consumer subscriber records |

Authentication: `X-API-KEY` header on all requests.
