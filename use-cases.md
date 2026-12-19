# Mulk Production & R&D Use Cases Roadmap (`use-cases.md`)

A practical engineering backlog of high-leverage systems built specifically around Mulk's verified primitives (`allow: [...]`, `secret` taint `[E0510]`, `memory: noHeap`, `requires:`/`ensures:`, lock-free `_Atomic` SPSC rings, ChaCha20-Poly1305 AEAD, NIST FIPS 202/203/204 Post-Quantum crypto, `std.data.sqlite` prepared `SELECT` cursors, Cosine VectorDB, Okapi BM25, NEON/INT8 SIMD, and `kqueue` HTTP serving).

> **Reference Baseline:** [feedback-bug.md](feedback-bug.md) · [api.http](api.http) · Toolchain `mulk 0.1.0-alpha.6 (Stage-2.6)` · Extension `mulk-lang v0.7.5`

---

## Development & Test Checklist

### Implemented & End-to-End Verified (`UC-0` through `UC-7`)
- [x] **UC-0: Strictly-Free OpenRouter AI Agent + Umrah Sales StateGraph** — [`src/agent.mlk`](src/agent.mlk), [`src/workflow.mlk`](src/workflow.mlk) (`/api/chat`, `/api/ensemble`, `/api/umrah/*`)
- [x] **UC-1: Zero-Trust AI Agent Firewall, Tool Sandbox & Prompt/SSRF Guard** — [`src/firewall.mlk`](src/firewall.mlk) (`/api/firewall/*`)
- [x] **UC-2: Post-Quantum Notarization, Escrow & Compliance Receipt Gateway (`ML-KEM-768` + `ML-DSA-65`)** — [`src/pqc_notary.mlk`](src/pqc_notary.mlk) (`/api/notary/*`)
- [x] **UC-3: Deterministic Pre-Trade Financial Risk Circuit Breaker (`noHeap`, `checkedMul`, SPSC Stream)** — [`src/risk_engine.mlk`](src/risk_engine.mlk) (`/api/risk/*`)
- [x] **UC-4: Hard Real-Time Robotics / Drone / Industrial Telemetry Watchdog (`noHeap`, bounded loops, `mulk sim`)** — [`src/rt_watchdog.mlk`](src/rt_watchdog.mlk) (`/api/watchdog/run`)
- [x] **UC-5: Zero-Dependency Edge Micro-RAG & Local Security Log Triage Engine (`alpha.6` Prepared SQLite + BM25 + `MVEC1`)** — [`src/edge_rag.mlk`](src/edge_rag.mlk) (`/api/triage/*`)
- [x] **UC-6: Constant-Time Zero-Trust Webhook Verifier & Encrypted Secret Broker (`[E0510]` + AEAD + Key Rotation)** — [`src/webhook_broker.mlk`](src/webhook_broker.mlk) (`/api/vault/rotate`, `/api/webhook/verify`)
- [x] **UC-7: Edge TinyML INT8/INT4 Anomaly Kernel & BF16/Quantization Pipeline (`std.tensor`, `mulk quant`)** — [`src/tinyml_kernel.mlk`](src/tinyml_kernel.mlk) (`/api/tinyml/score`)

### Next-Wave Backlog (`UC-8` through `UC-12` — Unlocked by `alpha.6`)
- [ ] **UC-8: Streaming LLM SSE Proxy & Token-Metering Gateway** *(uses new `alpha.6` `mulk.web.webStreamWrite` + `webSetRespHeader` + chunked HTTP/1.1)*
- [ ] **UC-9: Interactive Zero-Trust Terminal REPL Agent** *(uses new `alpha.6` `std.os.readLineStdin()` + `mulk run -- <args>`)*
- [ ] **UC-10: Multi-Tenant Relational Compliance Ledger & Invoice Engine** *(uses new `alpha.6` `sqlitePrepare` / `sqliteBind*` / `sqliteStep` / `sqliteCol*` + `@tenantScoped`)*
- [ ] **UC-11: Post-Quantum Supply-Chain Artifact Signer & SBOM/CBOM Gate** *(uses `mulk audit` CBOM + `ML-DSA-65` persistent public-key verification + `SCITT`)*
- [ ] **UC-12: Offline Healthcare / Field-Manual Kiosk Assistant** *(uses `mulk.web` + `std.db.vector` `MVEC1` + `std.net.websearch` BM25 + zero `net` capability)*

---

## Implemented Modules Summary (`UC-0` to `UC-7`)

| ID | Module | Core Mulk Primitives | HTTP / CLI Entry Points |
|---|---|---|---|
| **UC-0** | [`src/agent.mlk`](src/agent.mlk), [`src/workflow.mlk`](src/workflow.mlk) | `allow: [net, fs, env, clock]`, `parallel {}`, cyclic StateGraph, strict `:free` policy, AEAD vault, PQ receipts | `POST /api/chat`, `POST /api/ensemble`, `POST /api/umrah/lead`, `POST /api/umrah/approve`, `GET /api/umrah/leads`, `AGENT_MODE=umrah` |
| **UC-1** | [`src/firewall.mlk`](src/firewall.mlk) | `memory: noHeap`, `allow: []`, `webIsUnsafeUrlTarget`, `secret` HMAC (`[E0510]`), SCITT receipts | `POST /api/firewall/inspect`, `POST /api/firewall/egress`, `GET /api/firewall/events`, `AGENT_MODE=firewall` |
| **UC-2** | [`src/pqc_notary.mlk`](src/pqc_notary.mlk) | `ML-KEM-768`, `ML-DSA-65`, `SHA3-256`, 1-byte tamper self-check, per-receipt nonce ChaCha20-Poly1305 AEAD | `POST /api/notary/seal`, `POST /api/notary/verify`, `GET /api/notary/receipts`, `AGENT_MODE=notary` |
| **UC-3** | [`src/risk_engine.mlk`](src/risk_engine.mlk) | `memory: noHeap`, `checkedMul`/`checkedAdd`, `ensures:`, lock-free SPSC ring (`12 ns`/order burst) | `POST /api/risk/check`, `GET /api/risk/events`, `GET /api/risk/bench`, `AGENT_MODE=risk` |
| **UC-4** | [`src/rt_watchdog.mlk`](src/rt_watchdog.mlk) | Bounded `for` loops, `memory: noHeap`, SPSC fault packing, `computeSlaScore`, `webSetRespHeader`, `mulk sim` | `GET /api/watchdog/run?ticks=100&fault_at=-1&budget_us=500`, `AGENT_MODE=watchdog` |
| **UC-5** | [`src/edge_rag.mlk`](src/edge_rag.mlk) | `alpha.6` `sqlitePrepare`/`sqliteStep` relational table, Okapi BM25, Cosine VectorDB (`MVEC1`), zero `net` | `POST /api/triage/index`, `GET /api/triage/query`, `GET /api/triage/logs` |
| **UC-6** | [`src/webhook_broker.mlk`](src/webhook_broker.mlk) | `secret` taint (`[E0510]`), `pqBytesCtEq`, `ctSelectU64` branchless slot select, unique-nonce AEAD rotation | `POST /api/vault/rotate`, `POST /api/webhook/verify` |
| **UC-7** | [`src/tinyml_kernel.mlk`](src/tinyml_kernel.mlk) | `std.tensor` (`dotInt8Quad`, `dotInt4Packed`, `quantizeBf16Bits`, `neon` SIMD, `metal` GPU), `mulk quant` | `GET /api/tinyml/score`, `AGENT_MODE=tinyml` |

---

## Runnable Examples (`mulk 0.1.0-alpha.6`)

### Example 1: CLI Argument Passthrough (`--`) & Env Modes
```bash
# Forward app flags directly to src/main.mlk
~/.mulk/bin/mulk run src/main.mlk -- --runs
~/.mulk/bin/mulk run src/main.mlk -- --models qwen

# Run individual use-case CLIs
AGENT_MODE=bench ~/.mulk/bin/mulk run src/main.mlk
AGENT_MODE=watchdog ~/.mulk/bin/mulk run src/main.mlk
AGENT_MODE=tinyml ~/.mulk/bin/mulk run src/main.mlk
AGENT_MODE=umrah UMRAH_CUSTOMER="Bilal Siddiqui" UMRAH_TIER="vip5" ~/.mulk/bin/mulk run src/main.mlk
```

### Example 2: Simulation, Quantization, Profiling & OpenAPI
```bash
~/.mulk/bin/mulk sim src/rt_watchdog.mlk --ticks=20 --diag=json
~/.mulk/bin/mulk quant --dtype=int8 --diag=json src/tinyml_kernel.mlk
~/.mulk/bin/mulk profile src/risk_engine.mlk
~/.mulk/bin/mulk web openapi src/main.mlk
```

### Example 3: Interactive `stdin` CLI Loop (`alpha.6` `std.os.readLineStdin`)
```mulk
module examples.repl_echo
import std.os.os.{readLineStdin}

task main
    memory: heap
    allow: [console]
{
    let line = readLineStdin()
    send line to console
}
```

### Example 4: Relational SQLite Cursor + `jsonIsNull` (`alpha.6`)
```mulk
module examples.sqlite_json
import std.data.sqlite.{sqliteOpen, sqliteExec, sqlitePrepare, sqliteStep, sqliteColStr, sqliteFinalize, sqliteClose}
import std.fmt.text.{jsonIsNull}

func hasNullField(payload: str) -> bool
    memory: noHeap
    allow: []
{
    return jsonIsNull(payload, "error")
}
```

---

## `alpha.6` Design Guardrails (Remaining Open Items)
1. **Do NOT share `mulk_sqlite_dbs` across `parallel {}` blocks** — `sqlite_rt.h`'s global pool is non-thread-safe under concurrent `sqliteOpen`/`sqlitePrepare`/`sqliteClose` (logged as Bug 14 in [feedback-bug.md](feedback-bug.md)).
2. **Copy `str` returned by `sqliteFindVal` / `sqliteColStr` / `hmacSha256Hex` into a `TextBuf` before closing the DB or making >3 subsequent HMAC calls** — `sqliteClose` frees `last_query_str` (Bug 13), and `mulk_hmac_sha256_hex` reuses a 4-slot static TLS ring (Bug 15).
3. **Avoid `let take = ...`** (`take` is reserved; Bug 8) and avoid duplicate top-level `func` names (compiler silently accepts them; Bug 12).
4. **Stay on Stage-2 C23 backend** (`--profile=freestanding`, `--emit-llvm`, `--emit-wasm`, and `mulk play` still hit missing symbols / `E0801` for string-heavy modules).
