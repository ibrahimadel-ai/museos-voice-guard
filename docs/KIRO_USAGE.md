# How AWS Kiro Was Used — MuseOS Frankenstein Voice HQ

This document provides a transparent, auditable breakdown of every `.kiro/` artifact inside this repository and how spec-driven development shaped the final Frankenstein system.

## 1. Spec-Driven Development (`.kiro/specs/`)
- **`requirements.md`**: Formalized 6 non-negotiable engineering invariants in EARS syntax (`<1.0ms` deterministic firewall latency, `0B` disk writes via `io.BytesIO`, `0% PII` leakage, `$500` spend-cap escalation, SHA-256 duplicate replay blocking, and 20-language zero-cost voice fallback).
- **`design.md`**: Mapped the 5-layer Frankenstein stitch connecting seemingly incompatible worlds: (1) deterministic Python RAM cryptography, (2) live PSTN/WebRTC executive voice calls via Telnyx, (3) open-weight self-hosted inference, (4) 20-language zero-API-key browser voice synthesis, and (5) global edge hosting on Cloudflare Pages.
- **`tasks.md`**: Tracked atomic build and verification milestones from volatile RAM ingestion through live `--verify` offline regression testing (`6/6 PASS` in `0.097ms`).

## 2. Automated Agent Hooks (`.kiro/hooks/`)
- **`pre-deploy-guard.json`**: Triggers `python3 main.py --verify` automatically whenever `main.py` is modified. Any regression exceeding `1.0ms`, attempting disk I/O, or leaking unredacted PII fails the hook immediately before deployment.

## 3. Steering Constitution (`.kiro/steering/`)
- **`museos-security.md`**: Enforces the core MuseOS architectural rule: *AI perceives and speaks, but deterministic Python math decides whether money moves.* Prohibits probabilistic LLM arithmetic for financial approvals and requires human spoken confirmation above `$500`.

## 4. Verification Command (Zero API Keys Required)
```bash
python3 main.py --verify
```
Expected result: `6/6 CHECKS PASSED` with max latency `< 1.0ms`, `0 bytes` written to disk, and `0% PII` exposed.
