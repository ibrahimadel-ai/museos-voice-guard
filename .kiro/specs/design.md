# MuseOS Frankenstein Voice HQ — System Architecture & Design

## 1. Frankenstein Stitch Architecture
MuseOS Frankenstein Voice HQ unifies five distinct layers that traditionally never operate in one sub-millisecond loop:
1. **Deterministic Zero-Disk Firewall (`main.py`):** Pure Python (`io.BytesIO`, `hashlib.sha256`, regex PII scrubber, spend-cap gate) running in `<1ms` before any LLM or payment API is invoked.
2. **Real-Time PSTN & WebRTC Voice Escalation (`Telnyx Voice AI`):** Low-latency (~600ms) executive phone calls powered by self-hosted open-weight models (`NVIDIA-NemotronLabs-VoiceChat-11B` / `Google Gemma 4 31B-it`).
3. **Live Domain & Merchant Grounding (`Tavily Extract`):** Real-time verification of vendor domains and corporate legitimacy.
4. **20-Language Zero-Cost Client Voice (`Edge Neural / Web Speech TTS`):** Instant multilingual voice concierge on `https://museosvoice.cfd` supporting 20 markets at `$0/minute`.
5. **Verifiable Observability & Edge Hosting (`LangSmith 0% PII` + `Cloudflare Pages/Workers/D1`):** Auditable zero-leak traces paired with global edge deployment at `$0/month`.

## 2. Iceberg UX Principle (20% Surface / 80% Depth)
- **Surface (20%):** One-click live `$4,850` Fraudulent Invoice simulation + live executive voice alert + 20-language voice tester.
- **Depth (80%):** Full `.kiro/` spec-driven contracts, pre-deploy agent hooks, steering constitution, and `python3 main.py --verify` zero-key test suite.
