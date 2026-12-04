# Implementation & Verification Tasks — MuseOS Frankenstein Voice HQ

## Phase 1 — Core Deterministic Zero-Disk Firewall (`main.py`)
- [x] **T1.1 Volatile RAM Ingestion (`io.BytesIO`)**: Implement strictly in-memory invoice parsing with 0 bytes written to disk and automatic buffer disposal.
- [x] **T1.2 SHA-256 Duplicate Replay Detection**: Hash normalized vendor + amount + invoice fingerprint to block replay fraud (e.g., `$4,850` duplicate invoice) in `<1ms`.
- [x] **T1.3 Spend-Cap & Escalation Gate (`$500` Threshold)**: Require live spoken executive confirmation for any payout exceeding `$500` or flagged as high-risk.
- [x] **T1.4 Domain & PII Safe-Harbor Redaction**: Mask IBANs, SSNs, card numbers, phone numbers, and emails in RAM before any telemetry or audit log is emitted (`0% PII`).
- [x] **T1.5 Zero-API-Key Self-Verification CLI (`--verify`)**: Implement `python3 main.py --verify` executing 6 deterministic assertions offline in `<1.0ms` (verified `6/6 PASS` at `0.097ms` max latency).

## Phase 2 — Frankenstein Multi-Layer Stitch & Voice Operations
- [x] **T2.1 Live Voice Executive Alert Layer**: Connect sub-millisecond Python firewall verdict to real-time Telnyx Voice AI executive phone call (`MuseOS_Voice_Guard_Demo`, `~600ms` latency, self-hosted open-weight LLM).
- [x] **T2.2 20-Language Zero-Cost Web Voice Console (`index.html`)**: Build responsive zero-API-key dark interactive console for `https://museosvoice.cfd` featuring 1-click `$4,850` Fraud Simulator + 20-language localized browser voice confirmation (`$0/min`).
- [x] **T2.3 Commercial Readiness Separation**: Keep UI 100% production-clean (zero competition boilerplate) for direct enterprise deployment and B2B hospitality/fleet rollout (`Travel Tours Egypt`).

## Phase 3 — Kiro Governance, Hooks & Steering
- [x] **T3.1 EARS Requirements Specification**: Author `.kiro/specs/requirements.md` using formal EARS syntax (`WHEN / THE SYSTEM SHALL`).
- [x] **T3.2 System Design Specification**: Author `.kiro/specs/design.md` documenting the 5-layer Frankenstein architecture and Iceberg 20%/80% UX split.
- [x] **T3.3 Automated Pre-Deploy Guard Hook**: Configure `.kiro/hooks/pre-deploy-guard.json` to run `python3 main.py --verify` on save and block any build violating `<1ms`, `0B` disk, or `0% PII`.
- [x] **T3.4 Security Steering Constitution**: Author `.kiro/steering/museos-security.md` enforcing deterministic Python verification over probabilistic LLM guessing.
- [x] **T3.5 Documentation & Transparency**: Author `docs/KIRO_USAGE.md`, `docs/SOURCE_LINEAGE.md`, MIT `LICENSE`, and clean `.gitignore` (explicitly preserving `.kiro/`).
