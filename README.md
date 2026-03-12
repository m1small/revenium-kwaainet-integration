# Revenium + KwaaiNet Economic Ledger Integration

A two-sided credit/debit ledger for [KwaaiNet](https://github.com/Kwaai-AI-Lab/KwaaiNet) decentralized AI inference, powered by [Revenium](https://revenium.ai).

## What This Is

KwaaiNet is a decentralized AI inference platform where nodes contribute GPU compute and consumers request completions via an OpenAI-compatible API. Today there is no economic layer -- nodes participate on reputation alone.

This repository contains the integration proposal and implementation plan to add Revenium as KwaaiNet's economic ledger:

- **Consumers** get debited for tokens consumed
- **Node operators** get credited for compute contributed
- **The network** gets settlement reconciliation between the two sides

## Partnership

Revenium is donating the Revenium.ai platform to Kwaai to operate the network-wide ledger. Individual node operators and consumers can also use [Revenium's free tier](https://revenium.ai) for personal economic tracing.

## Documents

| Document | Purpose |
|----------|---------|
| [docs/REVENIUM_INTEGRATION.md](docs/REVENIUM_INTEGRATION.md) | Full integration spec -- architecture, data model mapping, code-level integration points, configuration, phased implementation |
| [DISCUSSION.md](DISCUSSION.md) | Draft proposal post for [KwaaiNet GitHub Discussions](https://github.com/Kwaai-AI-Lab/KwaaiNet/discussions) |

## Implementation Phases

| Phase | Scope | Key Integration Point |
|-------|-------|-----------------------|
| 1 | Consumer metering | Axum middleware on `/v1/chat/completions` |
| 2 | Node operator credits | Inference engine trait wrapper + DHT economic metadata |
| 3 | Settlement | Paired trace analysis via Revenium analytics API |

## Contributing

This is a staging repo. The intended destination is the [KwaaiNet repository](https://github.com/Kwaai-AI-Lab/KwaaiNet) as `docs/REVENIUM_INTEGRATION.md`, following their contribution process (Discussion first, then PR).

## License

MIT
