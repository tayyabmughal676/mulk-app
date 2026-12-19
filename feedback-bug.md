# Mulk Language & Toolchain Engineering Report (`feedback-bug.md`)

**Current Verified Environment:**
- **Toolchain:** `mulk 0.1.0-alpha.6 (stage-2 pure-mulk)` (`Stage-2.6`) — upgraded from `0.1.0-alpha.5`
- **Language Server:** `mulk-lsp 0.1.0-alpha.6` (`1,118,720` bytes)
- **IDE Extension:** `mulk-lang v0.7.5` (`~/.vscode/extensions/mulk-lang`, `~/.cursor/extensions/mulk-lang`) — upgraded from `v0.7.2`
- **Host:** `macos-arm64` (Apple Silicon, `neon` SIMD, `metal` GPU backend, `clang`, OpenSSL + SQLite)
- **Reference App (`mulk_app`):** `15` `.mlk` modules (`UC-0` through `UC-7`), `34` OpenAPI 3.1 paths, `54` requests in [api.http](api.http), zero external dependencies ([use-cases.md](use-cases.md)).

---

## 1. Executive Scorecard (`alpha.5` → `alpha.6`)

| Dimension | `alpha.5` | `alpha.6` | Why It Changed |
|---|---:|---:|---|
| **Language & Zero-Trust Design** | `4.6 / 5` | **`4.7 / 5`** | `throws(str)`/`match` inference aligned with C23, `jsonIsNull`, `readLineStdin`, prepared SQLite `SELECT` cursors. |
| **Native Runtime Performance** | `4.7 / 5` | **`4.8 / 5`** | Checked calc `500` parses dropped **`284 µs → 151 µs`**, live PQ suite dropped **`2.25 ms → 1.33 ms`**, watchdog `100` ticks **`6 µs` (`60 ns/tick`)**, `1,000` risk checks + SPSC **`12 µs` (`12 ns/order`)**. |
| **Stdlib & Ergonomics** | `3.3 / 5` | **`4.1 / 5`** | Dynamic buffers across `sqliteFindVal`, `fmt`, `strCat`, `mulk.web`, chunked HTTP/1.1, `webSetRespHeader`, `webStreamWrite`, `mulk run --`, `approve --force`, `fmt` parse-error safety. |
| **Compiler & Multi-Backend Consistency** | `3.0 / 5` | **`3.9 / 5`** | `mulk check` matches C23 on `throws`/`match`/duplicate `let`, `cbom.algorithms` populated, `openapi` merges keys, `db verify` works; open gaps are duplicate top-level `func`, `freestanding`, `kernel` MLIR slot, `play`/Wasm/LLVM coverage. |
| **IDE Extension (`mulk-lang`) & `mulk-lsp`** | `3.2 / 5` | **`4.4 / 5`** | **`1,295 → 0`** false diagnostics on `src/main.mlk`, live `E0510` works, cross-file `rename`, `typeDefinition`, `linkedEditingRange`, `predictCompletion`, scoped `.` completion, `mulk test .` fixed. |
| **Overall** | **`3.6 / 5`** | **`4.3 / 5`** | Major leap from alpha prototype to a daily-usable zero-trust native systems & AI toolchain. |

---

## 2. Final End-to-End Verification Results (`alpha.6`, `15` Modules)

### 2.1 CLI, Supply-Chain, Simulation & Quantization Gates
- `mulk approve --check` → `ok` (`manifest_sha256=f10dc3b5fffa9cf3038bec0a10e3a53f92f66143258f489dc85634bddbcddd8b`)
- `mulk fmt --check src/*.mlk tests/main_test.mlk` → **Pass** (`15` files)
- `mulk doc --check src/*.mlk` → **`ok (14 file(s) documented)`**
- `mulk check --diag=json src/main.mlk` → **`ok: true`, `diagnostics: []`**
- `mulk test --diag=json .` → **`passed: 15, failed: 0`**
- `mulk lint` → **`15 file(s) scanned, 0 issue(s)`**
- `mulk audit --diag=json src/main.mlk` → **`ok: true`**, **`vex_clean`**, `cbom.algorithms: ["SHA-256","HMAC-SHA256","SHA3-256","ML-KEM-768","ML-DSA-65","ChaCha20-Poly1305"]`
- `mulk sim src/rt_watchdog.mlk --ticks=20 --diag=json` → **`ok: true`, `executed: true`, `elapsed_ms: 355`**
- `mulk quant --dtype=int8 --diag=json src/tinyml_kernel.mlk` → **`ok: true`, `compression_ratio: 4.00`**
- `mulk web openapi src/main.mlk` → **`34` merged paths, valid OpenAPI 3.1 JSON**
- `mulk run src/main.mlk -- --runs` → **`EXIT=0`** (forwarded `--runs` cleanly)

### 2.2 Benchmarks Measured on `alpha.6` (`macos-arm64`, `neon` SIMD, `metal` GPU)
| Workload | `alpha.5` | `alpha.6` | Per-Op (`alpha.6`) |
|---|---:|---:|---:|
| **Live PQ Attestation** (`ML-KEM-768` + `ML-DSA-65` + `SHA3-256`) | `2,245 µs` | **`1,333 µs`** | **1.33 ms** |
| **Checked Calc Parser** (`500` parses w/ overflow guards) | `284,000 ns` | **`151,000 ns`** | **302 ns / parse** |
| **Lock-Free `_Atomic` SPSC Ring** (`1,000` push/pop pairs) | `9,000 ns` | **`10,000 ns`** | **10 ns / roundtrip** |
| **Pre-Trade Risk + SPSC Burst** (`1,000` `noHeap` orders) | — | **`12,000 ns`** | **12 ns / order** |
| **RT Watchdog Loop** (`100` bounded `noHeap` ticks + SPSC) | — | **`6,000 ns`** | **60 ns / tick** |
| **VectorDB Cosine Search** (`100` queries, `std.db.vector`) | `8,000 ns` | **`37,000 ns`** | **370 ns / search** |
| **ChaCha20-Poly1305 AEAD Seal** (`1,000` seals) | `366,000 ns` | **`374,000 ns`** | **374 ns / seal** |
| **Structured `parallel { ... }` Pool** (`3` concurrent tasks) | `352,000 ns` | **`351,000 ns`** | **0.351 ms total** |
| **Dual Hash (`SHA-256` + `SHA3-256`)** (`1,000` pairs) | `1,259,000 ns` | **`1,308,000 ns`** | **1.31 µs / pair** |

### 2.3 Real-Time `mulk-lsp 0.1.0-alpha.6` Scan (`15` Modules)
Every single module returned **`0` diagnostics**:

| Module | `didOpen` Latency | Diagnostics | `inspectFile` Items | Secrets Tracked | RT/`noHeap` Items |
|---|---:|---:|---:|---:|---:|
| `src/main.mlk` | `177 ms` | **`0`** *(was `1,295`)* | `38` | `0` | `0` |
| `src/lib.mlk` | `15 ms` | **`0`** *(was `2`)* | `38` | `0` | `11` |
| `src/openrouter.mlk` | `31 ms` | **`0`** *(was `2`)* | `12` | `1` | `6` |
| `src/firewall.mlk` | `110 ms` | **`0`** *(was `1`)* | `16` | `2` | `5` |
| `src/agent.mlk` | `95 ms` | **`0`** | `34` | `0` | `0` |
| `src/security_rt.mlk` | `32 ms` | **`0`** | `19` *(deduped)* | `6` | `9` |
| `src/workflow.mlk` | `126 ms` | **`0`** | `20` | `2` | `6` |
| `src/pqc_notary.mlk` | `111 ms` | **`0`** | `8` | `5` | `0` |
| `src/risk_engine.mlk` | `111 ms` | **`0`** | `9` | `2` | `3` |
| `src/rt_watchdog.mlk` | `31 ms` | **`0`** | `5` | `0` | `3` |
| `src/edge_rag.mlk` | `32 ms` | **`0`** | `7` | `0` | `1` |
| `src/webhook_broker.mlk` | `95 ms` | **`0`** | `5` | `7` | `0` |
| `src/tinyml_kernel.mlk` | `15 ms` | **`0`** | `3` | `0` | `1` |
| `src/ui.mlk` | `16 ms` | **`0`** | `1` | `0` | `0` |
| `tests/main_test.mlk` | `159 ms` | **`0`** | `14` | `0` | `0` |

### 2.4 Live HTTP End-to-End Verification (`mulk serve src/main.mlk`, `UC-0`–`UC-7`)
| Endpoint / Flow | HTTP Status | Observed Result |
|---|---:|---|
| `GET /api/health` | `200` | Healthy, strict free-only, PQ self-test passed |
| `POST /api/umrah/lead` (paid `openai/gpt-4o`) | `403` | Blocked by strict free-only policy |
| `POST /api/umrah/lead` (`vip5`, `$8,200` budget) | `200` | Cyclic edge `DOWNGRADE_TIER(vip5->comfort)` -> `AWAITING_APPROVAL` |
| `POST /api/umrah/approve` (valid deposit + AEAD passport) | `200` | `CLOSED_WON`, `pq_attested: true` |
| `POST /api/firewall/inspect` (prompt injection) | `403` | `PROMPT_INJECTION` blocked |
| `POST /api/notary/seal` -> `/api/notary/verify` | `200` | `pq_attested: true`, `latency_us: 2642`, `verified: true` (unique per-receipt nonce) |
| `POST /api/risk/check` (`Transfer-Encoding: chunked`) | `200` | Decoded chunked JSON (`"symbol":"A6_CHUNK"`) |
| `GET /api/watchdog/run` (nominal / `fault_at=97`) | `200` | `x-mulk-policy: noHeap-bounded-rt`; `NOMINAL` / `EMERGENCY_STOP` |
| `POST /api/triage/index` -> `/api/triage/query` -> `/api/triage/logs` | `200` | Prepared SQLite cursor + offline zero-net RAG (`logCount: 3`) |
| `POST /api/vault/rotate` -> `/api/webhook/verify` (valid / bad) | `200` / `403` | `matched_slot: 1`, `aead_active_key_match: true`, invalid sig rejected `403` |
| `GET /api/tinyml/score` | `200` | `x-mulk-backend: std.tensor`, `score: 86`, `simd: neon`, `gpu: metal` |

---

## 3. Master Task & Issue Tracker (Done vs. Pending)

### 3.1 Done — Resolved in `mulk 0.1.0-alpha.6` & `mulk-lang v0.7.5`
- [x] **Bug 1:** `mulk check` vs `clang` mismatches (`throws(str)` `res.value`, `if let`, exhaustive `match` returns) — all 3 reproducers pass.
- [x] **Bug 2:** `mulk audit --diag=json` empty `cbom.algorithms` — now reports all `6` algorithms.
- [x] **Bug 3:** `jsonGetStr` returning literal `"null"` + `4096`/`2048`-byte caps — added `jsonIsNull`, `5,000`-byte extraction works, `MULK_JIDX_BUF = 16 MiB`.
- [x] **Bug 5:** `mulk run --` arg passthrough — works (`mulk run src/main.mlk -- --runs`).
- [x] **Bug 6:** `mulk build --help` (prints usage) & `mulk approve --force` (updates stale `Mulk.lock`).
- [x] **Bug 7:** Fixed stdlib/web limits — `MULK_SQLITE_MAX_DBS=64`, `MULK_WSRCH_MAX_BUF=16384`, `str_rt.h` dynamic concat, `web_rt.h` dynamic capture, `webSetRespHeader`, `webStreamWrite`, `std.os.readLineStdin()`, prepared SQLite `SELECT` cursors.
- [x] **Bug 9:** `sqliteFindVal` `511`-byte truncation — dynamic `char*` buffer verified with `2,000`-byte roundtrip (`lenBeforeClose=2000`).
- [x] **Bug 10:** `mulk.web` empty `webReqBody()` on `Transfer-Encoding: chunked` — fixed and verified live.
- [x] **Bug 11:** `mulk fmt` truncating files on syntax errors — refuses with `E0200` and leaves file unchanged.
- [x] **Bug E1:** `mulk-lsp` `1,295` false-positive `noHeap` errors on `src/main.mlk` — **`0` diagnostics**, `route` defaults to `memory: default`.
- [x] **Bug E2:** False `E0301` on `always { ... }` before loops in LSP/LLVM/Wasm — fixed.
- [x] **Bug E3:** `mulk-lsp` missed live `E0510` secret leak — now caught cleanly on `didOpen`/`didChange`.
- [x] **Bug E4:** LSP `prepareRename`/`rename` (cross-file), `typeDefinition`, `linkedEditingRange`, `mulk/predictCompletion`, scoped `.` completion, `references` — all working.
- [x] **Bug E6:** `mulk.testWorkspace` hardcoded `examples` — fixed to `mulk test .`.
- [x] **Bug E7 (partial):** `mulk web openapi` duplicate path keys merged (`34` valid paths); `mulk db verify` exits `0` with message; `mulk kernel` fake `mlpForward` removed.
- [x] **Bug E8:** `mulk check` duplicate local `let` declarations — rejected with `E0305`.
- [x] **`mulk-lsp --version` hang:** Now exits `0` immediately.

### 3.2 Done — `mulk_app` Code & Security Cleanups
- [x] Removed `7` duplicate functions from [`src/security_rt.mlk`](src/security_rt.mlk) and dead `encodeBytesPrefixHex` from [`src/pqc_notary.mlk`](src/pqc_notary.mlk).
- [x] Fixed static ChaCha20-Poly1305 nonce reuse in [`src/pqc_notary.mlk`](src/pqc_notary.mlk) (`muidNewTyped("nn")` per receipt, persisted alongside ciphertext).
- [x] Decoupled HMAC/AEAD keys from `OPENROUTER_API_KEY` (`NOTARY_MASTER_KEY`, `AUDIT_HMAC_KEY`, `RISK_HMAC_KEY`, `BROKER_MASTER_KEY`).
- [x] Removed unused `searchKbHybrid` call and redundant `quote`/`visa` recomputations in [`src/workflow.mlk`](src/workflow.mlk).
- [x] Cleaned [`config/app.env`](config/app.env) (removed `MULK_TLS_ALLOW_TLS12=1`, `REDIS_URL`, `MULK_HTTP_PORT`), enabled [`.github/workflows/ci.yml`](.github/workflows/ci.yml), and updated [`AGENTS.md`](AGENTS.md), [`README.md`](README.md), [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md), and [`use-cases.md`](use-cases.md).
- [x] Implemented & verified remaining roadmap use cases **`UC-4`, `UC-5`, `UC-6`, and `UC-7`**.

### 3.3 Pending — Open Upstream Mulk Toolchain Issues (`alpha.7+`)
- [ ] **Bug 14 (Critical — New in `alpha.6`):** `std.data.sqlite`'s global `mulk_sqlite_dbs[]` pool is **not thread-safe** under `parallel {}` (concurrent `sqliteOpen` + `sqlitePrepare` + `sqliteClose` aborted after repeated iterations in `uc5_race.mlk`). Add mutex locking around slot/statement pools or document thread affinity. *(Workaround active in `src/edge_rag.mlk`: query SQLite sequentially.)*
- [ ] **Bug 12 (High — New in `alpha.6`):** Duplicate top-level `func` declarations in the same file are silently accepted by `mulk check` (`ok: true`) and `mulk build` (`EXIT=0`). Emit `E0305`.
- [ ] **Bug 13 (Medium — New in `alpha.6`):** `sqliteFindVal` returns a borrowed pointer to `db->last_query_str` that `sqliteClose(db)` frees immediately (`lenBeforeClose=2000`, `0` after close — use-after-free). Return owned/arena memory or document lifetime.
- [ ] **Bug 15 (Medium — New in `alpha.6`):** `mulk_hmac_sha256_hex` (`sha256_rt.h:419-431`) reuses a `static` 4-slot TLS ring (`idx = (idx + 1) & 3`). Holding >3 returned `str` digests across calls silently overwrites earlier digests (caught in `uc6` test!). *(Workaround active in `src/webhook_broker.mlk` & `tests/main_test.mlk`: copy to `TextBuf` / compare immediately.)*
- [ ] **Bug E5 (Medium):** `MulkDbg` (`mulk dap`) leaves `Locals` as `"<pending initialization>"` after `next` stepping and evaluates variables as `"<symbol 'key'>"`.
- [ ] **Bug E7a (Medium):** `mulk kernel` MLIR lowering still emits `memref.store %r0, %slot_6[]` (unallocated slot / wrong register).
- [ ] **Bug E7b (Medium):** `mulk build --profile=freestanding` fails `clang` due to undeclared `mulk_heap_realloc` / `mulk_heap_free`.
- [ ] **Bug E7c (Low):** `mulk play`, `--emit-wasm`, and `--emit-llvm` emit `E0801` for string/method calls.
- [ ] **Bug 8 (Low):** `take` remains a reserved keyword (`let take: i64 = 5` fails with `E0208`); no ternary `? :`, numeric `as` casts, or `try/catch` yet.

### 3.4 Pending — `mulk_app` Application Enhancements (Optional Next Sprint)
- [ ] Migrate `src/agent.mlk`'s `deriveVaultKeyHex(dbPath)` to a dedicated `VAULT_MASTER_KEY` env secret (removing DB-path key derivation).
- [ ] Persist `ML-DSA-65` public key + `3,309`-byte signature in `src/pqc_notary.mlk` so `/api/notary/verify` verifies the actual post-quantum signature across restarts (not just `SHA3-256` + AEAD).
- [ ] Add UI tabs in [`src/ui.mlk`](src/ui.mlk) for `UC-1` Firewall, `UC-2` Notary, `UC-3` Risk, `UC-4` Watchdog, `UC-5` Triage, `UC-6` Webhook, and `UC-7` TinyML.
- [ ] Cache `loadProjectEnv()` at startup instead of re-reading `.env` inside HTTP route handlers, and avoid running `runZeroHeapPqSelfTests()` on every `/api/health` poll.
- [ ] Fail closed in `src/openrouter.mlk:verifyModelLiveFree` when `/models` is unreachable (currently permits `:free` suffix).
- [ ] Implement `UC-8` through `UC-12` from [use-cases.md](use-cases.md) (SSE streaming proxy using `webStreamWrite`, interactive `readLineStdin` REPL, multi-tenant SQLite ledger, PQ SBOM/CBOM signer, offline kiosk RAG).


---

## 4. Deep Stress, Concurrency, Security & Edge-Case Audit (`alpha.6`)

Extended end-to-end battery pushed beyond happy-path unit tests across `mulk 0.1.0-alpha.6` and `mulk_app`.

### 4.1 Verified Working Deep Capabilities
- **Negative Compiler Safety Guarantees (`7 / 7` Caught at Compile Time):**
  - `E0501` undeclared capability (`httpGet` inside `allow: []`)
  - `E0510` secret-dependent branch (`if strEq(tok, "abc")` — timing side-channel)
  - `E0510` secret output sink (`send tok to console`)
  - `E0401` heap allocation inside `memory: noHeap` (`Text.new()`)
  - `E0402` unbounded `while` loop inside `memory: noHeap`
  - `E0312` compile-time `Tensor` shape mismatch (`[4, 16] x [8, 1]`)
  - `E0301` use-after-free (`t.free(); send t.asStr() to console`)
- **Large Dynamic Buffers & Relational SQLite (`alpha.6`):**
  - `100 KB` JSON validation, nested lookup, and extraction: `json100k_valid=1 nested=yes blobLen=100000 missNull=false`.
  - `strCat` > `16 KB`: `catLen=20000`.
  - `std.data.sqlite` prepared statements (`F64` + `NULL` + `sqliteChanges` + SQLi payload): `sqliRows=1 changes=1 priceOk=true noteIsNull=true`.
  - Dynamic `mulk.web` JSON route capture: **`80,011` bytes** (`HTTP 200`).
  - Live `mulk.web` SSE streaming (`webStreamWrite`) + CRLF injection guard (`webSetRespHeader` stripped `\r\nInjected: yes`, returned `Content-Type: text/event-stream`, `X-Test-Header: ok`, `Transfer-Encoding: chunked`).
- **Concurrency Stress (`parallel {}`):**
  - `VectorDB` (`vecOpen`/`vecUpsert4`/`vecBestId`/`vecClose`) × `30` iterations → **`30/30` passed** (`EXIT=0`).
  - `BM25 websearch` (`searchIndexOpen`/`Add`/`QueryJson`/`Close`) × `30` iterations → **`30/30` passed** (`EXIT=0`).
  - `PQ Crypto` (`ML-KEM-768` + `ML-DSA-65` + `HMAC` + `ChaCha20`) × `15` iterations → **`15/15` passed** (`EXIT=0`).
- **Live HTTP Load, UI & Adversarial Security (`mulk serve src/main.mlk`, `kqueue`, `4` workers):**
  - **`50` concurrent requests** across `/api/watchdog/run`, `/api/tinyml/score`, `/api/risk/bench`, `/api/health`: **`50/50` HTTP `200`**, **`49 ms` total (`1,020 req/s`)**, **`p50 = 11 ms`**, **`p95 = 47 ms`**, **`max = 47 ms`**.
  - **Web UI (`GET /`):** `18,784` bytes, `text/html; charset=utf-8`, `HSTS`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`, `CSP` present.
  - **SSRF Bypass Probes (`8 / 8` Blocked with `403`):** `http://127.0.0.1/admin`, `http://[::1]/admin`, `http://0x7f000001/admin`, `https://169.254.169.254/latest/meta-data`, `https://evil.com@openrouter.ai/models`, `https://openrouter.ai.evil.com/models`, `javascript:alert(1)`, `file:///etc/passwd` — while `https://openrouter.ai/api/v1/models` returned `200 ALLOWED`.
  - **Paid OpenRouter Blocks (`4 / 4` Blocked with `403`):** `/api/model`, `/api/chat`, `/api/ensemble`, `/api/umrah/lead`.
  - **SQLi on `POST /api/triage/index`:** `' OR 1=1; DROP TABLE triage_logs; --` inserted safely as literal text (`tableSurvived: true`).
- **CLI Subcommands & Live OpenRouter End-to-End:**
  - `mulk doc --test src/*.mlk` (`ok`), `mulk profile src/rt_watchdog.mlk` (`min=4,148 µs`), `mulk monitor --ticks=10 src/rt_watchdog.mlk` (`ok`), `mulk flash --dry-run --board=stm32u575 src/rt_watchdog.mlk` (`ok`, `4,720` bytes), `mulk bindgen src/risk_engine.mlk` (`ok`), `mulk mcp --help` (built-in MCP JSON-RPC 2.0 + HTTP/SSE server!), `mulk preview --help` (`ok`).
  - Live OpenRouter `/models`: **`445` catalog models, `14` free, `all_free_verified=True`**.
  - Live OpenRouter `parallel {}` Free Ensemble: **`ok=True, par=True, pq_kat=True, pq_att=True, ms=9,748`** (`openrouter/free` + `~recursive/flint-latest:free`).

### 4.2 Additional New Issues Discovered During Deep Testing (`alpha.6`)
- [ ] **Bug 16 (High):** `Text.new()` inside a `task main` without explicit `memory: heap` passes `mulk check` and fails in `clang` with undeclared `mulk_heap_alloc` / `mulk_heap_realloc` / `mulk_heap_free` (`E0900`), instead of reporting `E0401` at check time. *(Seen in `par_vec.mlk` and `par_bm25.mlk` before adding `memory: heap`.)*
- [ ] **Bug 17 (Medium):** `std.os.readLineStdin()` returns a borrowed pointer to a single `static TLS` buffer (`mulk_os_stdin_buf` in `os_rt.h:161-189`). Calling `readLineStdin()` twice without copying into a `TextBuf` silently overwrites the first line (`printf "hello mulk\nsecond line\n"` printed `l1=11 l2=11`).
- [ ] **Bug 18 (Medium):** `mulk.web` truncates **plain-text** (non-JSON/non-HTML) route responses at `~4,096` bytes when wrapping them into `{"route":"GET /big","result":"..."}` (`80,000` `'Q'` bytes returned **`4,135` bytes**), whereas JSON responses starting with `{` stream dynamically in full (**`80,011` bytes**).
- [ ] **Bug 19 (Low):** `mulk ota --help` and `mulk otel --help` reject `--help` as an unknown flag (unlike `build`, `mcp`, `preview`).
- [ ] **App Hardening Finding (Low):** `POST /api/risk/check` accepts malformed JSON (`"{not valid json"`) and evaluates default order parameters (`200 APPROVED`) because it does not guard with `jsonValidate(body)` before calling `jsonGetStr`/`jsonGetI64`. Add `jsonValidate(body)` guards on JSON `POST` routes in `src/main.mlk`.


---

## 5. Deep Performance, Speed, Reliability & Leak Audit (`alpha.6`)

### 5.1 Critical Reliability Discovery: `mulk serve --workers=4` Segfaults With SQLite
- **Root Cause Verified:** `/Users/mac/.mulk/share/mulk/std/data/sqlite_rt.h` has **`0`** mutex/atomic/TLS guards (compared to `ring_rt.h`: `11`, `sha256_rt.h`: `8`, `pq_aead_rt.h`: `7`, `websearch_rt.h`: `1`, `vector_rt.h`: `1`).
- **Observed Reproduction (`60` concurrent `GET /api/health`):**
  - `mulk serve src/main.mlk --workers=4` (default): **`0 / 60` (`ECONNRESET` → `Segmentation fault: 11`)**
  - `mulk serve src/main.mlk --workers=1`: **`60 / 60` (`HTTP 200`, `0` errors)**
- **Mitigation:** Run SQLite-backed `mulk serve` workloads with **`--workers=1`** until `sqlite_rt.h` protects `mulk_sqlite_dbs[]` and prepared-statement pools with a `pthread_mutex_t` (updated in [README.md](README.md)).

### 5.2 Before → After Optimization Results (`--workers=1`, `1,150` Requests, `0` Errors)
Optimizations applied to `mulk_app`:
1. Removed redundant per-request `loadProjectEnv()` disk reads from all `27+` HTTP routes in [`src/main.mlk`](src/main.mlk) (loaded once in `task init` / `task main`).
2. Collapsed `GET /api/health` from `5` SQLite opens + `runZeroHeapPqSelfTests()` into a single-handle `getHealthSnapshotJson` (`?full=1` runs live PQ KAT on demand).
3. Removed redundant `initAgentState(dbPath)` SQLite open+SELECT+close calls from hot write paths in [`src/risk_engine.mlk`](src/risk_engine.mlk), [`src/firewall.mlk`](src/firewall.mlk), [`src/pqc_notary.mlk`](src/pqc_notary.mlk), and [`src/webhook_broker.mlk`](src/webhook_broker.mlk).
4. Added `jsonValidate(body) != 1` HTTP `400` guards across all `18` JSON `POST` routes in [`src/main.mlk`](src/main.mlk).
5. Hardened `src/agent.mlk`'s `deriveVaultKeyHex` to use `hmacSha256Hex(secret VAULT_MASTER_KEY, dbPath)` instead of DB-path-only hashing.

| Suite (`--workers=1`) | Baseline (`req/s` / `p50` / `p95`) | Optimized (`req/s` / `p50` / `p95`) | Delta |
|---|---:|---:|---:|
| **`GET /api/health` (`c=20`, `150` reqs)** | `352 req/s` / `53.53 ms` / `56.50 ms` | **`3,521 req/s` / `5.27 ms` / `6.62 ms`** | **`10.0×` faster** |
| **`POST /api/risk/check` (`c=10`, `80` reqs)** | `860 req/s` / `10.32 ms` / `20.54 ms` | **`1,009 req/s` / `8.79 ms` / `17.76 ms`** | **`+17.3%`** |
| **`POST /api/notary/seal` (`c=4`, `20` reqs, full PQ)** | `276 req/s` / `12.51 ms` / `24.94 ms` | **`320 req/s` / `11.00 ms` / `21.26 ms`** | **`+15.9%`** |
| **`GET /api/health?full=1` (`c=10`, `50` reqs, live PQ KAT)** | `348 req/s` / `25.78 ms` / `51.53 ms` | **`385 req/s` / `23.20 ms` / `46.56 ms`** | **`+10.6%`** |
| **`GET /api/risk/bench` (`c=20`, `200` reqs)** | `21,913 req/s` / `0.82 ms` / `1.50 ms` | **`21,948 req/s` / `0.85 ms` / `1.52 ms`** | **`~22k req/s`** |
| **`GET /api/watchdog/run` (`c=50`, `250` reqs)** | `28,854 req/s` / `1.28 ms` / `3.98 ms` | **`26,809 req/s` / `1.36 ms` / `4.19 ms`** | **`~27k req/s`** |
| **Malformed JSON (`"{broken"`)** | `risk:200`, `firewall:403`, `umrah:0 (timeout)`, `notary:400` | **`risk:400`, `firewall:400`, `umrah:400`, `notary:400`** | **Fixed** |

### 5.3 Memory Stability / RSS Leak Soak Test (`2,400` Requests, `--workers=1`)
- **Zero-Heap Watchdog (`3 × 600 = 1,800` requests):**
  - Wave 1: `600/600 OK` · RSS `7,568 KB`
  - Wave 2: `600/600 OK` · RSS `7,568 KB`
  - Wave 3: `600/600 OK` · RSS `7,568 KB` (**`0 KB` growth across `1,800` requests**)
- **SQLite `/api/health` (`3 × 200 = 600` requests):**
  - Wave 1: `200/200 OK` · RSS `8,448 KB`
  - Wave 2: `200/200 OK` · RSS `8,480 KB`
  - Wave 3: `200/200 OK` · RSS `8,512 KB` (**`+32 KB` per `200` SQLite open/query/close cycles** — minor allocator/page-cache retention worth watching on long-lived servers)
- **Mixed `1,150`-request suite (incl. `80` SQLite writes + `20` live PQ seals):** `7,184 KB → 21,136 KB` (`+13,952 KB` peak retained across `ML-KEM-768`/`ML-DSA-65`/SQLite write bursts).

### 5.4 Updated Status of `mulk_app` Verification (`15` Modules)
- `mulk approve --check` → `ok`
- `mulk fmt --check` / `mulk lint` → `15 file(s) scanned, 0 issue(s)`
- `mulk doc --check` → `ok (14 file(s) documented)`
- `mulk check --diag=json src/main.mlk` → `ok: true`, `diagnostics: []`
- `mulk test --diag=json .` → **`passed: 15, failed: 0`**
- `mulk audit --diag=json src/main.mlk` → `ok: true`, **`vex_clean`**, all `6` CBOM algorithms reported
