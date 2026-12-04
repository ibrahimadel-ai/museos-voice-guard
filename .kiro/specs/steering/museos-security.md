# MuseOS Labs — Kiro Steering Constitution

1. **Deterministic Math Over Probabilistic Guessing:** LLMs perceive, converse, and summarize; Python deterministic gates MUST verify all financial amounts, spend caps, duplicate hashes, and PII redaction.
2. **Zero-Disk RAM Mandate:** Never write raw customer invoices, phone numbers, or sensitive files to disk. Always use `io.BytesIO` in volatile RAM and discard buffers immediately after inspection.
3. **Human-in-the-Loop Voice Lock (`Waiting for Me`):** Never execute payouts above `$500` or publish external communications without explicit spoken confirmation from the authorized executive.
4. **Zero-Leak Observability:** Scrub all emails, phone numbers, and card digits before emitting any LangSmith trace or Cloudflare D1 audit event.
5. **Enterprise Compliance Alignment:** Architecture aligns with EU/US zero-retention inference standards (SOC 2 Type II, ISO 27001, HIPAA Safe-Harbor).
