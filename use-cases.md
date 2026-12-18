# Mulk Production & R&D Use Cases Roadmap (`use-cases.md`)

A practical engineering backlog of high-leverage systems built specifically around Mulk's strongest verified primitives (`allow: [...]`, `secret` taint `[E0510]`, `memory: noHeap`, `requires:`/`ensures:`, lock-free `_Atomic` SPSC rings, ChaCha20-Poly1305 AEAD, NIST FIPS 202/203/204 Post-Quantum crypto, Cosine VectorDB, Okapi BM25, NEON/INT8 SIMD, and `kqueue` HTTP serving) — ordered so each use case can be developed and tested incrementally.

> **Reference Baseline:** [feedback-bug.md](feedback-bug.md) · [api.http](api.http) · Toolchain `mulk 0.1.0-alpha.5 (Stage-2.6)`

---

## Development & Test Checklist

- [x] **UC-0: Strictly-Free OpenRouter AI Agent + Umrah Sales StateGraph** *(Implemented & Verified in [`src/agent.mlk`](src/agent.mlk) & [`src/workflow.mlk`](src/workflow.mlk))*
- [x] **UC-1: Zero-Trust AI Agent Firewall, Tool Sandbox & Prompt/SSRF Guard** *(Implemented & Verified in [`src/firewall.mlk`](src/firewall.mlk) & `/api/firewall/*`)*
- [x] **UC-2: Post-Quantum Notarization, Escrow & Compliance Receipt Gateway (`ML-KEM-768` + `ML-DSA-65`)** *(Implemented & Verified in [`src/pqc_notary.mlk`](src/pqc_notary.mlk) & `/api/notary/*`)*
- [x] **UC-3: Deterministic Pre-Trade Financial Risk Circuit Breaker (`noHeap`, `checkedMul`, SPSC Stream)** *(Implemented & Verified in [`src/risk_engine.mlk`](src/risk_engine.mlk) & `/api/risk/*`)*
- [ ] **UC-4: Hard Real-Time Robotics / Drone / Industrial Telemetry Watchdog (`every:`, `@wcet`, `mulk sim`)**
- [ ] **UC-5: Zero-Dependency Edge Micro-RAG & Local Security Log Triage Engine (BM25 + `MVEC1` + NEON INT8)**
- [ ] **UC-6: Constant-Time Zero-Trust Webhook Verifier & Encrypted Secret Broker (`[E0510]` + AEAD)**
- [ ] **UC-7 *(Experimental)*: Edge TinyML INT8 Anomaly Kernel & MLIR/Quantization Pipeline (`std.tensor`, `mulk quant`)**

---

## Detailed Specifications & Test Plans

### UC-1: Zero-Trust AI Agent Firewall, Tool Sandbox & Prompt/SSRF Guard
- **Status:** `[x] Complete` (`src/firewall.mlk`, `/api/firewall/inspect`, `/api/firewall/egress`, `/api/firewall/events`)
- **Problem:** Enterprise LLM agents often execute prompt-injected tool calls (data exfiltration, internal metadata SSRF, secret leakage in logs, or unapproved paid model routing).
- **Mulk Capabilities Used:** `allow: []` pure policy parser, `secret` taint (`[E0510]`) on credentials, `webIsUnsafeUrlTarget`, `isStrictlyFreeModelId`, `mulk.web`, `std.crypto.hmacSha256Hex`.
- **Implementation Plan (`src/firewall.mlk` + `/api/firewall/inspect`):**
  1. Pure `memory: noHeap`, `allow: []` rule engine checking prompt injection markers, secret pattern matches, max token/budget caps, and domain allowlists.
  2. Strict URL egress validator blocking `127.0.0.1`, `169.254.169.254`, private CIDRs, and non-HTTPS schemes before outbound `httpRequest`.
  3. Redacted policy verdict (`ALLOW` / `BLOCK`) plus SHA3-256 + SCITT audit log per blocked attempt.
- **Verification Criteria:**
  - `mulk test` confirms SSRF URLs, secret echo attempts, and paid model IDs fail deterministically with zero heap allocations on policy hot path.
  - `mulk audit --diag=json` verifies zero unapproved capability leaks on policy functions.

---

### UC-2: Post-Quantum Notarization, Escrow & Compliance Receipt Gateway
- **Status:** `[x] Complete` (`src/pqc_notary.mlk`, `/api/notary/seal`, `/api/notary/verify`, `/api/notary/receipts`)
- **Problem:** Long-lived contracts, healthcare consents, and financial records need harvest-now-decrypt-later protection without C++/Python OpenSSL dependency headaches.
- **Mulk Capabilities Used:** `std.crypto.pq` (`sha3Digest256Hex`, `mlkem768KeyGen/Encaps/Decaps`, `mldsa65KeyGen/Sign/Verify`, `pqBytesCtEq`), `std.crypto` (`chachaSealStr`), `std.id.muidNewTyped`, `mulk.web.webScittReceipt`.
- **Implementation Plan (`src/pqc_notary.mlk` + `/api/notary/seal`, `/api/notary/verify`):**
  1. Compute dual digest (`SHA-256` + FIPS 202 `SHA3-256`), encapsulate a sealing envelope (`ML-KEM-768`), and sign attestation metadata (`ML-DSA-65`, `3,309`-byte signature).
  2. Emit compact signed receipt tokens (`MUID-256` + `SHA3-256` + signature fingerprint + SCITT receipt) under `511` bytes for SQLite persistence.
  3. Provide stateless verification endpoint returning constant-time validity & latency (`~2.25 ms` benchmark target).
- **Verification Criteria:**
  - Tampering with any 1 byte of payload fails `mldsa65Verify`.
  - `mulk profile` verifies consistent sub-5 ms notarization latency across 20 runs.

---

### UC-3: Deterministic Pre-Trade Financial Risk Circuit Breaker
- **Status:** `[x] Complete` (`src/risk_engine.mlk`, `/api/risk/check`, `/api/risk/events`, `/api/risk/bench`)
- **Problem:** Trading gateways need microsecond order validation where integer overflow, negative prices, or GC pauses can cause catastrophic fills.
- **Mulk Capabilities Used:** `memory: noHeap`, `requires:` / `ensures:` design-by-contract, `checkedMul` / `checkedAdd` / `checkedSub`, `ctSelectU64`, `std.sync` lock-free `_Atomic` SPSC ring, `std.time.clock.monotonicNs`.
- **Implementation Plan (`src/risk_engine.mlk` + `/api/risk/check`):**
  1. Stateless `noHeap` order validator enforcing notional cap (`qty * price_cents` via `checkedMul`), max leverage, concentration limits, and fat-finger price bands (`ensures: result.approved || result.rejectCode > 0`).
  2. Push every tick decision into a lock-free SPSC telemetry ring (`9 ns` target per roundtrip) for asynchronous audit logging without blocking the order check path.
- **Verification Criteria:**
  - Unit tests inject `i64` overflow quantities (`checkedMul` trap prevention), negative notionals, and price-band breaches.
  - Benchmark proves zero heap allocations and sub-microsecond per-order check time.

---

### UC-4: Hard Real-Time Robotics / Drone / Industrial Telemetry Watchdog
- **Status:** `[ ] Planned`
- **Problem:** Embedded control loops and factory PLC aggregators require bounded loop iteration, predictable timing, and zero allocator stalls.
- **Mulk Capabilities Used:** `task ... every: 500.us`, `@wcet(ns: ...)`, `memory: noHeap`, `std.sync` SPSC ring, `std.units`, `mulk sim`, `mulk monitor`, `mulk probe --diag=json`.
- **Implementation Plan (`src/rt_watchdog.mlk`):**
  1. Bounded-loop (`for i in 0..N`, never unbounded `while`) telemetry sampler reading sensor frames into a lock-free SPSC ring with SLA deadline checking (`computeSlaScore`).
  2. Deterministic fault injection scenarios tested via `mulk sim --ticks=50 --diag=json` and `mulk monitor --ticks=10`.
- **Verification Criteria:**
  - `mulk-lsp` AND `mulk check` report **0** `E0401`/`E0402`/`E0403`/`E0404` real-time violations on the entire module.
  - `mulk sim` and `mulk monitor` complete all ticks within target jitter SLA.

---

### UC-5: Zero-Dependency Edge Micro-RAG & Local Security Log Triage Engine
- **Status:** `[ ] Planned`
- **Problem:** Edge appliances and developer laptops need offline search + anomaly triage across docs/logs without deploying Python, PyTorch, or external vector DBs.
- **Mulk Capabilities Used:** `std.net.websearch` (Okapi BM25), `std.db.vector` (`vecOpen`, `vecUpsert4`, `vecHttpSearchJson`, `MVEC1` snapshot), `std.tensor` (`simdBackend` NEON + `dotInt8Quad`), `parallel { ... }`.
- **Implementation Plan (`src/edge_rag.mlk` + `/api/triage/index`, `/api/triage/query`):**
  1. Ingest compact structured log/doc alerts (`< 450` bytes per SQLite row), embed 4D/INT8 feature vectors, and persist `data/triage.mvec1`.
  2. Run BM25 lexical search + `80 ns` Cosine VectorDB search concurrently via `parallel { ... }` and fuse rankings deterministically (`clampScore`).
- **Verification Criteria:**
  - Sub-millisecond local hybrid search latency (`mulk bench`), zero network capability (`allow: [fs]`), and clean snapshot reload tests.

---

### UC-6: Constant-Time Zero-Trust Webhook Verifier & Encrypted Secret Broker
- **Status:** `[ ] Planned`
- **Problem:** SaaS backends validating Stripe/GitHub/WhatsApp webhooks frequently leak signing secrets via logs or timing side-channels.
- **Mulk Capabilities Used:** `secret` keyword + `[E0510]` info-flow verification, `hmacSha256Hex`, `ctSelectU64`, `pqBytesCtEq`, `std.crypto.chachaSealStr` / `chachaOpenVerifyStr`.
- **Implementation Plan (`src/webhook_broker.mlk` + `/api/webhook/verify`, `/api/vault/rotate`):**
  1. Bind webhook HMAC keys and API tokens exclusively as `secret str`, sealing encrypted blobs in SQLite under rotating AEAD keys.
  2. Verify incoming webhook signatures in constant time without any secret-dependent branches (`mulk check` verified `[E0510]`).
- **Verification Criteria:**
  - Negative compiler check proof (verified secret taint blocks plaintext logging or branching).
  - Constant-time pass/fail tests on valid, tampered, and rotated keys.

---

### UC-7 *(Experimental)*: Edge TinyML INT8 Anomaly Kernel & MLIR/Quantization Pipeline
- **Status:** `[ ] Experimental`
- **Problem:** Run lightweight INT8 neural scoring kernels locally on Apple Silicon / GPU targets directly from Mulk.
- **Mulk Capabilities Used:** `std.tensor` (`simdBackend`, `dotInt8Quad`, `vecQuantizeI8`), `mulk quant --dtype=int8`, `mulk kernel --diag=json`, `mulk build --emit-mlir` / `--emit-ptx` / `--emit-spirv`.
- **Implementation Plan (`src/tinyml_kernel.mlk`):**
  1. Write a clean `noHeap` 4x16 INT8 anomaly scoring function verified by `mulk test`.
  2. Track Stage-2 `mulk kernel` MLIR lowering accuracy against native C23 output (monitoring previously observed MLIR constant/slot codegen bugs in [feedback-bug.md](feedback-bug.md)).
- **Verification Criteria:**
  - Native C23 tests pass with `neon` SIMD; emitted `.mlir` / `.ptx` / `.spvasm` inspected for lowering parity.

---

## Alpha Constraints Checklist (Design Around While Building)

When implementing `UC-1`..`UC-7` on `mulk 0.1.0-alpha.5`:
1. **SQLite Row Ceiling (`511` bytes):** Keep persisted `_mulk_kv` values `< 450` bytes per row because `sqliteFindVal` uses `char last_query_str[512]`.
2. **JSON Indexing Ceiling (`2,048` / `4,096` bytes):** Keep parsed JSON payloads compact (`< 2 KiB`) or slice arrays iteratively as in [`src/lib.mlk`](src/lib.mlk), and explicitly guard `!strEq(val, "null")`.
3. **HTTP Request / Response Caps:** Send explicit `Content-Length` headers (avoid `Transfer-Encoding: chunked`) and keep single `route` HTML/JSON responses under `64 KiB` (`65,536` bytes).
4. **Always Verify Beyond `mulk check`:** Run `mulk fmt`, `mulk doc --check`, `mulk check`, `mulk test`, `mulk lint`, and `mulk audit` after every module (`mulk check` alone can miss C23 `clang` errors).
5. **Avoid Yet-Unsupported Targets Today:** Do not depend on `--profile=freestanding` (`fprintf` header bug) or HTTP SSE streaming until resolved upstream.
