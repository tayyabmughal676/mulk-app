# mulk_app (Zero-Trust Mulk Reference Suite · `UC-0` to `UC-7`)

End-to-end showcase application written in **Mulk Edition `2027`** (`mulk 0.1.0-alpha.7`, zero external dependencies) demonstrating strictly-free OpenRouter AI agents, multi-agent StateGraph orchestration, AI firewalls (with `webContainsNormalized`), Post-Quantum notarization, deterministic pre-trade risk engines, hard real-time watchdogs, offline Edge Micro-RAG, constant-time webhook verification, quantized TinyML anomaly kernels, and `alpha.7` structured HTTP logging/metrics (`webLog*`, `webStatsJson`).

## Modules & Use Cases (`15` `.mlk` Files, `34` OpenAPI Paths)
- **UC-0 (AI Agent & Umrah StateGraph):** [`src/agent.mlk`](src/agent.mlk), [`src/openrouter.mlk`](src/openrouter.mlk), [`src/workflow.mlk`](src/workflow.mlk), [`src/ui.mlk`](src/ui.mlk) — Strict `:free`-only OpenRouter routing, 10 local tools, Hybrid RAG, cyclic CrewAI/LangGraph Umrah sales workflow, HITL approval, and Post-Quantum booking receipts.
- **UC-1 (AI Agent Firewall & SSRF Guard):** [`src/firewall.mlk`](src/firewall.mlk) — Pure `noHeap` prompt-injection/exfil/tool-sandbox rules + anti-spoof URL egress guard + HMAC/SCITT audit log.
- **UC-2 (Post-Quantum Notary & Escrow):** [`src/pqc_notary.mlk`](src/pqc_notary.mlk) — Live `ML-KEM-768` + `ML-DSA-65` + `SHA3-256` + inline 1-byte tamper self-check + per-receipt nonce ChaCha20-Poly1305 AEAD envelopes.
- **UC-3 (Pre-Trade Risk Circuit Breaker):** [`src/risk_engine.mlk`](src/risk_engine.mlk) — `noHeap` `checkedMul`/`checkedAdd` order validation, fat-finger bands, concentration caps, and lock-free SPSC telemetry (`12 ns`/order burst).
- **UC-4 (Real-Time Telemetry Watchdog):** [`src/rt_watchdog.mlk`](src/rt_watchdog.mlk) — Bounded `for` loops, `noHeap` fault escalation, SPSC packing, `webSetRespHeader`, verified via `mulk sim`.
- **UC-5 (Offline Edge Micro-RAG & Log Triage):** [`src/edge_rag.mlk`](src/edge_rag.mlk) — `alpha.6` prepared SQLite `SELECT` cursors (`triage_logs`), Okapi BM25, Cosine VectorDB (`MVEC1`), zero network capability.
- **UC-6 (Constant-Time Webhook Broker):** [`src/webhook_broker.mlk`](src/webhook_broker.mlk) — `secret` taint (`[E0510]`), `pqBytesCtEq`, branchless `ctSelectU64` slot selection, unique-nonce AEAD key rotation.
- **UC-7 (TinyML INT8/INT4 Anomaly Kernel):** [`src/tinyml_kernel.mlk`](src/tinyml_kernel.mlk) — `std.tensor` quantized INT8/INT4 dot products, BF16 roundtrip, `neon` SIMD & `metal` GPU detection, `mulk quant`.
- **Core Pure Helpers, Crypto & Server:** [`src/lib.mlk`](src/lib.mlk), [`src/security_rt.mlk`](src/security_rt.mlk), [`src/main.mlk`](src/main.mlk), [`tests/main_test.mlk`](tests/main_test.mlk).

## Quick Start
```bash
export OPENROUTER_API_KEY="sk-or-v1-..."   # optional for offline UC-1..UC-7
# Multi-worker SQLite serve with alpha.7 structured JSON logging & slow-request tracking:
~/.mulk/bin/mulk serve src/main.mlk --port=8080 --workers=4 --log=json --slow-ms=250
# Live hot-reload dev mode:
~/.mulk/bin/mulk serve src/main.mlk --port=8080 --watch --log=console
# Rolling HTTP metrics endpoint: GET /api/stats
# or CLI passthrough:
~/.mulk/bin/mulk run src/main.mlk -- --runs
AGENT_MODE=bench ~/.mulk/bin/mulk run src/main.mlk
```
All `55` HTTP requests are ready in [`api.http`](api.http). See [`use-cases.md`](use-cases.md) for the roadmap/examples and [`feedback-bug.md`](feedback-bug.md) for open upstream/app items.

## Verification Pipeline
```bash
~/.mulk/bin/mulk approve --check
~/.mulk/bin/mulk fmt --check src/*.mlk tests/main_test.mlk
~/.mulk/bin/mulk doc --check src/*.mlk
~/.mulk/bin/mulk check --diag=json src/main.mlk
~/.mulk/bin/mulk test --diag=json .
~/.mulk/bin/mulk lint
~/.mulk/bin/mulk audit --diag=json src/main.mlk
```
