# Mulk Language & Toolchain Engineering Report (`feedback-bug.md`)

**Environment Tested:**
- **Toolchain:** `mulk 0.1.0-alpha.5 (stage-2 pure-mulk)` (`Stage-2.6`)
- **Host:** `macos-arm64` (Apple Silicon, `clang`, OpenSSL `libssl.dylib` + `libsqlite3.dylib`)
- **Application Built:** End-to-end Zero-Trust AI Agent Platform (`mulk_app`) with strictly free-only OpenRouter live model discovery/routing, multi-step tool loop, Hybrid RAG (Okapi BM25 + Cosine VectorDB), ChaCha20-Poly1305 AEAD secret vault, lock-free SPSC telemetry, structured `parallel` multi-model ensemble, and NIST Post-Quantum (`FIPS 202 / 203 / 204`) cryptographic receipts.

---

## 1. End-to-End Mulk Capabilities Exercised

| Domain | Mulk Feature / Stdlib Module | How Used in `mulk_app` |
|---|---|---|
| **Capability Security** | `allow: [net, fs, env, clock, console]` | Every function and `route` enforces least-privilege permissions (`src/lib.mlk` & `src/ui.mlk` stay `allow: []`). |
| **Information-Flow Taint** | `secret` + `[E0510]` + `std.crypto.hmacSha256Hex` | `OPENROUTER_API_KEY` is bound as `secret str` in `getOpenRouterKeyFingerprint`; `[E0510]` verified no branching/leaks. |
| **Constant-Time Crypto** | `ctSelectU64`, `ctDiffU64`, `pqBytesCtEq` | Branchless policy selection and ML-KEM shared-secret comparison. |
| **Post-Quantum Crypto** | `std.crypto.pq` (`SHA3-256`, `ML-KEM-768`, `ML-DSA-65`) | Live FIPS 202/203/204 self-tests + real KeyGen/Encaps/Decaps/Sign/Verify receipts on every AI agent turn. |
| **AEAD Encrypted Vault** | `std.crypto.aead` (`chachaSealStr`, `chachaOpenVerifyStr`) | RFC 8439 ChaCha20-Poly1305 secret sealing & constant-time verification in SQLite (`vault`). |
| **Zero-Heap Determinism** | `memory: noHeap`, `requires:`, `ensures:`, `checkedAdd/Sub/Mul` | SLA scoring, strict free-model guards, and recursive-descent calculator (`evalSafeArithmetic`). |
| **Lock-Free Concurrency** | `std.sync` (`ringOpen`, `ringPush`, `ringPop`) + `parallel { ... }` | `_Atomic` SPSC latency ring + concurrent multi-free-model OpenRouter HTTPS ensemble (`runParallelFreeEnsemble`). |
| **Hybrid RAG & VectorDB** | `std.net.websearch` (BM25) + `std.db.vector` (`cosine`, `MVEC1`) | Combined lexical BM25 + 4D cosine similarity search with `data/agent_vectors.mvec1` snapshots. |
| **SIMD / Tensor** | `std.tensor` (`simdBackend`, `dotInt8Quad`) | Verified Apple Silicon `neon` SIMD backend & INT8 dot-product kernels. |
| **Web Server & SSRF** | `mulk.web` (`route GET/POST`, `webServeLive`, `webIsUnsafeUrlTarget`, `webScittReceipt`) | `kqueue`-backed HTTP/1.1 server with strict security headers, SSRF blocking, and SCITT transparency receipts. |
| **Supply Chain & Audit** | `Mulk.toml`, `Mulk.lock`, `mulk approve --check`, `mulk audit --diag=json` | SHA-256 lockfile verification and static security audit across 97 callables and 22 FFI headers. |

---

## 2. Observed Performance & Benchmarks

Measured directly on `macos-arm64` via `AGENT_MODE=bench ~/.mulk/bin/mulk run src/main.mlk`, `mulk bench src/main.mlk`, `mulk profile src/main.mlk`, and live OpenRouter API runs:

### Micro & Cryptographic Benchmarks (Native `clang`-lowered C23)
| Workload | Measured Time | Per-Operation |
|---|---|---|
| **Lock-Free `_Atomic` SPSC Ring** (`1,000` push+pop pairs, `memory: noHeap`) | `9,000 ns` | **9 ns / roundtrip** |
| **Zero-Heap VectorDB Cosine Search** (`100` queries, `std.db.vector`) | `8,000 ns` | **80 ns / search** |
| **Checked Recursive-Descent Arithmetic** (`500` parses w/ parentheses & overflow checks) | `284,000 ns` | **568 ns / parse** |
| **ChaCha20-Poly1305 AEAD Seal** (`1,000` seals, `std.crypto`) | `366,000 ns` | **366 ns / seal** |
| **Structured `parallel { ... }` Pool** (`3` concurrent tasks: FIPS 202 KAT + ML-KEM-768 KAT + INT8 dot) | `352,000 ns` | **0.352 ms total** |
| **Dual Hash (`SHA-256` + `SHA3-256`)** (`1,000` pairs) | `1,259,000 ns` | **1.26 µs / pair** |
| **Live Post-Quantum Attestation** (`ML-KEM-768` KeyGen/Encaps/Decaps + `ML-DSA-65` KeyGen/Sign/Verify + `SHA3-256`) | `2,245 µs` | **2.25 ms full PQ suite** |
| **SIMD Backend Detected** (`std.tensor.simdBackend()`) | `neon` | Apple Silicon NEON |

### Toolchain CLI Profiling (`mulk bench` / `mulk profile` on `src/main.mlk`)
- **`mulk bench src/main.mlk`**: 20 iterations, avg **`22,606 µs/run`** (includes process spawn + `.env` load + SQLite open/init/read/close).
- **`mulk profile src/main.mlk`**: `runs=20 | min=5,956 µs | avg=21,251 µs | P95=306,313 µs | max=306,313 µs` (cold first-run spike from disk/SQLite init vs ~6 ms warm process runs).

### End-to-End Live OpenRouter Runs
- **Live `/models` Discovery & Filtering:** Fetched all **441** OpenRouter models over TLS 1.3 and filtered strictly free (`$0`) models in single-pass linear scan in milliseconds.
- **Parallel Free Ensemble (`AGENT_MODE=ensemble`):** Ran two live OpenRouter models concurrently (`openrouter/free` + `~recursive/flint-latest:free`) inside `parallel { ... }` plus `ML-KEM-768` / `ML-DSA-65` attestation in **`16,554 ms`** total (bound strictly by remote LLM API latency).
- **Multi-Tool Agent Turn (`TOOL:time` + `TOOL:memory_save`):** Executed both local tools on Step 1 + synthesized final answer + signed PQ receipt in **`4,899 ms`** (`971` total tokens, `sla_score: 100`).

---

## 3. Experience Report: As an AI vs. As a Human Developer

### As an AI Coding in Mulk
**Strengths:**
- **Zero-trust compiler feedback prevents unsafe AI shortcuts:** `[E0510]` stopped secret-dependent branching immediately (`if strLen(secretKey) == 0`); `[E0302]` stopped dangling string views after `.free()`; `mulk doc --check` refused to pass until `# Security` and `# Errors` docstrings were added.
- **Machine-readable toolchain (`--diag=json`):** `check`, `test`, and `audit` all emit clean JSON diagnostics with exact file/line/col/code.
- **Zero dependency hallucination:** All primitives (TLS 1.3, SQLite, BM25, VectorDB, PQ crypto, web server) live in `std.*` right on disk.

**Pain Points for AI:**
- **Two-stage failure gap (`mulk check` vs `clang`):** Several times `mulk check` returned `ok: true` with zero diagnostics, only for `clang` to fail later during `mulk test` (`E0900`).
- **Unintuitive type & keyword differences:** `Text.new()` yields `TextBuf` (not `Text`), `take` is a reserved keyword, `? :` ternary does not exist, and `as i64`/`as f64` casts do not exist.

### As a Human Developer Using Mulk
**Strengths:**
- **Auditable-by-reading signatures:** Seeing `memory: noHeap`, `allow: [net]`, `requires:`, `ensures:`, and `secret` on every signature makes security & performance reviews radically faster than C/C++/Go/Python.
- **Cohesive single-binary workflow:** Formatting, linting, docs, testing, auditing, profiling, and lockfile verification all live in one fast binary (`mulk`).
- **Extraordinary built-in security stack:** Having FIPS 203/204 Post-Quantum crypto, ChaCha20-Poly1305, SCITT receipts, SSRF URL checking, and lock-free SPSC rings out-of-the-box eliminates huge classes of C/Python supply-chain risk.

**Pain Points for Humans:**
- **Manual heap memory management feels rough:** Inside `memory: heap` functions, tracking `.free()` / `always { ... }` for `TextBuf`, `Bytes`, and `List` feels manual and verbose, especially around loops and early returns.
- **Leaked C compiler errors:** When codegen emits invalid C (`double` fallback on `MulkRes_*.value`), humans see raw `clang` C errors referencing generated `.mulk-cache/*.c` symbols instead of Mulk source semantics.
- **Fixed internal runtime buffer ceilings:** Several `std` C shims have silent truncation or hard slot limits (detailed below) that only become apparent by reading the C headers.

---

## 4. Pros & Cons Summary

### Pros
1. **Compile-time capability & secret-taint verification** (`allow: [...]`, `secret`, `[E0501]`, `[E0510]`).
2. **Genuine zero-heap real-time determinism** (`memory: noHeap`, checked/saturating math, `every:`/`@wcet`, atomic SPSC rings).
3. **Sub-microsecond native C23 performance** (9 ns atomic ring, 80 ns cosine vector search, 366 ns ChaCha20 seal, 2.25 ms full PQ ML-KEM-768 + ML-DSA-65).
4. **First-class Post-Quantum & modern security stdlib** (FIPS 202/203/204, AEAD, SCITT, SSRF protection, TLS 1.3 default).
5. **Single unified toolchain** (`fmt`, `lint`, `doc`, `check`, `test`, `audit`, `approve`, `bench`, `profile`, `serve`).

### Cons
1. **Alpha-stage `mulk check` vs `clang` mismatch:** Type errors and uninitialized/return-path issues slip past `mulk check` and fail in `clang`.
2. **Restrictive linear checker in loops:** Cannot easily allocate/free heap containers inside `while` loop bodies without extracting helper functions.
3. **No type-safe numeric cast operator (`as`), ternary (`? :`), or `try/catch` blocks** for `throws(str)`.
4. **Fixed internal C buffer caps** in `std.fmt.text`, `std.core.str`, `mulk.web`, `std.fs.file`, `std.net.websearch`, and `std.data.sqlite`.
5. **CLI ergonomics gaps** (`mulk run` eating flags, `mulk build --help` building instead of printing help, `mulk approve` failing when `Mulk.lock` is stale).

---

## 5. Observed Bugs, Compiler Quirks & Gaps (With Reproducers)

### Bug 1: `mulk check` Passes (`ok: true`) While C Lowering Fails in `clang` (`E0900`)
- **Observed in:** `src/lib.mlk` (`Text` vs `TextBuf` param types), `src/agent.mlk` (exhaustive `match` on enum `ToolKind`), `src/security_rt.mlk` (`let att = res.value` on `throws(str)` result).
- **Details:**
  1. Calling a `throws(str)` function (`attestPayloadPostQuantum`) without `or fail` produces a `MulkRes_<fn>` struct. Assigning `let att = res.value` passed `mulk check`, then emitted `MULK_UNUSED double att = res.value;` in C, failing `clang` with `initializing 'double' with incompatible type 'PqAttestation'`. Explicit annotation `let att: PqAttestation = res.value` is required.
  2. An exhaustive `match` over all variants of an `enum` where every arm `return`s passed `mulk check`, then failed `clang -Werror,-Wreturn-type` (`non-void function does not return a value in all control paths`), requiring a dead trailing `return out` after `match`.
  3. `if let att = res` on a `throws(str)` result passed `mulk check` and failed in `clang` looking for `.has_value` (`Option` lowering instead of `.ok` on `MulkRes_*`).
- **Expected:** `mulk check` should catch all type/return/unwrapping mismatches in Stage-2 sema rather than emitting invalid C23.

### Bug 2: `mulk audit --diag=json` Reports Empty `cbom.algorithms: []` Despite Heavy Crypto Usage
- **Observed in:** `mulk audit --diag=json src/main.mlk`
- **Details:** Even with `std.crypto` (`sha256Hex`, `hmacSha256Hex`, `chachaSealStr`) and `std.crypto.pq` (`sha3Digest256Hex`, `mlkem768KeyGen`, `mldsa65KeyGen`, `mldsa65Sign`, `mldsa65Verify`) actively imported, called, and verified in `callables`, `audit` emitted `"multi_bom":{"cbom":{"algorithms":[]}}`.
- **Expected:** CBOM scanner should populate detected algorithms (`SHA-256`, `HMAC-SHA256`, `ChaCha20-Poly1305`, `SHA3-256`, `ML-KEM-768`, `ML-DSA-65`).

### Bug 3: `std.fmt.text.jsonGetStr` Returns Literal `"null"` for JSON `null` + Fixed Buffer Limits
- **Observed in:** Live OpenRouter response (`"choices[0].message.content": null` on a reasoning model).
- **Details:** `mulk_json_get_str` returns the 4-character string `"null"` rather than `""` when a JSON field's value is `null`. Additionally, `MULK_FMT_BUF = 4096` silently truncates extracted JSON strings > 4095 bytes, and `MULK_JIDX_BUF = 2048` skips indexing JSON payloads >= 2 KB (requiring manual linear splitting for OpenRouter's ~500 KB `/models` payload).
- **Workaround:** Explicitly checked `!strEq(content, "null")` and fell back to `choices[0].message.reasoning`; wrote a single-pass JSON object splitter in `filterOpenRouterModelsJson`.

### Bug 4: Linear Checker (`E0301`) Rejects Valid Cleanup Inside `while` Loops & Early-Return Branches
- **Observed in:** `src/lib.mlk` (`evalSafeArithmetic`, `filterOpenRouterModelsJson`) and `src/agent.mlk` (`runAgentTurn`).
- **Details:** Calling `buf.free()` in an early `if ... { buf.free(); return ... }` branch and again later, or freeing a loop-scoped `TextBuf` before `continue`, triggers `E0301: double free or use after free of moved binding` / `cannot free/move outer binding inside a loop`.
- **Workaround:** Always bind `always { buf.free() }` immediately after allocation and extract loop bodies into helper functions.

### Bug 5: `mulk run` Rejects Application CLI Flags (`--`)
- **Observed in:** `mulk run src/main.mlk -- --models --free` -> `error: unknown flag '--'` and `mulk run src/main.mlk --models` -> `error: unknown flag '--models'`.
- **Details:** `mulk run` parses all CLI flags as compiler flags and provides no `--` passthrough to the executed binary's `argv`.
- **Workaround:** Added environment-variable controls (`AGENT_MODE`, `AGENT_PROMPT`, `AGENT_MODEL`, `AGENT_QUERY`, `AGENT_MIN_CTX`) alongside `osArg` parsing (for compiled binaries).

### Bug 6: Undocumented CLI & Lockfile Quirks (`build --help`, `approve`)
- **Observed in:**
  1. `mulk build --help` silently ignored `--help` and compiled `.mulk-cache/mulk_s2_out` instead of showing build flags.
  2. `mulk approve` after editing `Mulk.toml` failed with `error[E0503]: Mulk.lock checksum does not match Mulk.toml; re-run mulk approve` — refusing to regenerate `Mulk.lock` until `rm -f Mulk.lock` was run manually.
  3. `mulk` has no `--help` per subcommand (`mulk <cmd> --help` treats `--help` inconsistently).

### Bug 7: Runtime Pool / Buffer Caps in `std` & `mulk.web`
- **`mulk.web`:** `mulk_route_capture_buf` is fixed at `65536` bytes; HTTP `Content-Type` cannot be set explicitly from a `route` handler (auto-detected only via `<!DOCTYPE` / `<html` prefix -> HTML vs JSON); dynamic streaming responses (`SSE` chunks from Mulk logic) are not exposed ergonomically inside `route` handlers.
- **`std.data.sqlite`:** `MULK_SQLITE_MAX_DBS = 8` open handles max; `:memory:` databases do not persist across `sqliteOpen`/`sqliteClose` (unlike shared-cache named in-memory DBs); `sqliteExec` only supports limited statement shapes rather than general `SELECT` row iteration.
- **`std.net.websearch`:** `MULK_WSRCH_MAX_IDXS = 4`, `MULK_WSRCH_MAX_DOCS = 64`, `MULK_WSRCH_MAX_BUF = 4096`.
- **`std.core.str`:** `strCat` uses an 8x8192-byte thread-local ring (cannot build >8 KB strings without `TextBuf`).

### Bug 8: Minor Syntax & Naming Surprises
- **`take` is a reserved keyword** (undocumented in `SKILLS.md`), producing `E0208` when used as a local variable name.
- **`Microseconds` collision:** `std.units.Microseconds` collides with the compiler's built-in dimensional `Microseconds` type when returning `Microseconds { value: us }`.
- **No `as` cast or ternary `? :`** and no `stdin` reader (`fgets`/`readLine`) in `std.os` / `std.fs` for interactive terminal REPLs.

---

## 6. Recommended Improvements & Feature Requests for Mulk

### P0 — Correctness & Developer Trust
1. **Unify Sema with C23 Codegen:** Eliminate `mulk check` -> `clang` mismatches (`MulkRes_*` type inference without `: Type`, exhaustive `match` return-path analysis, and `if let` support on `throws(...)` results).
2. **Fix `cbom.algorithms` in `mulk audit`:** Populate CBOM entries whenever `std.crypto` / `std.crypto.pq` primitives are linked.
3. **Differentiate JSON `null` vs `"null"` in `std.fmt.text`:** Add `jsonIsNull(json, path)` or return `""` / `Option<str>` for `null`, and support dynamic/larger extraction buffers (`> 4 KiB`) for LLM payloads.

### P1 — Ergonomics & CLI
4. **Add `--` passthrough to `mulk run`:** `mulk run src/main.mlk -- <app-args...>` should forward `<app-args...>` to `argv`.
5. **Add `mulk approve --force` / update-in-place** (instead of requiring `rm Mulk.lock`) and `--help` support across subcommands (`mulk build --help`, `mulk serve --help`).
6. **Improve `TextBuf` / `Bytes` ergonomics:** Add `toStrOwned()` or automatic scope-exit RAII drops in `memory: heap` functions so users don't fight `E0301` inside `while` loops.
7. **Add `readLineStdin()` to `std.os.os` or `std.core`:** Enables interactive CLI/REPL apps (like AI agents) in pure Mulk without custom C FFI.

### P2 — Web, SQLite & Language Features
8. **Richer `mulk.web` route APIs:** Allow explicit `webSetRespHeader(name, value)`, `webStreamWrite(chunk)` for real-time LLM SSE token streaming from `route` handlers, and configurable route response buffer size (`> 64 KiB`).
9. **General parameterized `SELECT` cursor in `std.data.sqlite`:** Allow iterating rows directly from SQLite tables in pure Mulk without packing index keys into `_mulk_kv`.
10. **Support `? :` ternary or `if expr { a } else { b }` expressions** and explicit numeric conversion helpers (`i64ToF64`, `f64ToI64`) in `std.core`.


---

## 7. Real-Time Mulk IDE Extension (`mulk-lang` v0.7.2), `mulk-lsp` & `MulkDbg` Test Report

Tested live against the installed Mulk extension (`/Users/mac/.vscode/extensions/mulk-lang`, `/Users/mac/.cursor/extensions/mulk-lang`, bundled source `/Users/mac/.mulk/share/mulk/editors/vscode-mulk`, `package.json` v0.7.2) and `/Users/mac/.mulk/bin/mulk-lsp` (`0.1.0-alpha.5`, `1,102,016` bytes) + `/Users/mac/.mulk/bin/mulk dap` over JSON-RPC stdio against all files in `mulk_app`.

> **Environment Note:** `mulk-lang` is installed in `~/.vscode/extensions/mulk-lang` and `~/.cursor/extensions/mulk-lang` (byte-for-byte identical `extension.js`), while `/Users/mac/.antigravity` and `/Users/mac/.gemini/extensions` were absent on this host. `/Users/mac/.mulk/bin/mulk-lang` does not exist; `/Users/mac/.mulk/bin/mulk-lsp` is stdio-only (invoking `mulk-lsp --version` blocks waiting on stdin instead of exiting).

### 7.1 Real-Time `mulk-lsp` Benchmarks & Feature Matrix

Measured directly over `Content-Length` JSON-RPC 2.0 stdio frames across `src/main.mlk`, `src/agent.mlk`, `src/security_rt.mlk`, `src/lib.mlk`, `src/openrouter.mlk`, and `tests/main_test.mlk`:

| Feature / Request | Latency | Observed Real-Time Behavior | Status |
|---|---|---|---|
| `initialize` | `3 ms` | Advertises 20+ LSP capabilities (`serverInfo: mulk-lsp 0.1.0-alpha.5`) | Working |
| `didOpen` -> `publishDiagnostics` | `25–130 ms` | `sec/lib`: `25 ms`, `openrouter`: `52 ms`, `main_test`: `104 ms`, `agent`: `105 ms`, `main`: `130 ms` | Buggy on `main/lib/openrouter` |
| `didChange` -> `publishDiagnostics` | `20–26 ms` | Live `E0200`, `E0202`, `E0305`, `E0307`, `E0308`, `E0401`, `E0501` detected on keystroke | Works (except `E0510` miss) |
| `mulk/inspectFile` | `0–1 ms` | Extracts `capabilities`, `imports`, `items`, `secrets` (6 in `security_rt.mlk`), `rtItems` (11 in `security_rt.mlk`) | Working (marks `route` as `noHeap`) |
| `textDocument/hover` | `0 ms` | Rich Markdown signature + `memory` + `allow: [...]` + docstring (`runAgentTurn`) | Working |
| `textDocument/definition` | `0 ms` | Cross-file jump works (`src/main.mlk` -> `src/agent.mlk:1308`) | Working |
| `textDocument/signatureHelp` | `0 ms` | Full parameter list & docstring for multi-arg functions (`runAgentTurn`) | Working |
| `textDocument/documentSymbol` | `0 ms` | Hierarchical symbols (`19` in `main.mlk`, `26` in `security_rt.mlk` incl. record fields) | Working |
| `workspace/symbol` | `3 ms` | Found `7` matching symbols across files for `"Agent"` | Working |
| `textDocument/documentHighlight` | `1 ms` | Highlighted `3` occurrences of `runAgentTurn` in `src/main.mlk` | Working |
| `textDocument/inlayHint` | `2 ms` | Emitted `84` inferred static type hints (`u64`, `bool`, etc.) on `src/security_rt.mlk` | Working |
| `textDocument/codeLens` | `0 ms` | Emitted runnable `Run Test` (`mulk.testFile`) CodeLens above `test "..."` blocks | Working |
| `textDocument/foldingRange` | `0 ms` | Returned `123` folding regions in `src/main.mlk` | Working |
| `textDocument/semanticTokens/full` | `1 ms` | Returned `445` encoded token integers with custom `secret` / `unit` modifiers | Working |
| `textDocument/formatting` | `1 ms` | Formatted `src/security_rt.mlk` (`19,675` chars) cleanly in `1 ms` | Working |
| `textDocument/selectionRange` | `1 ms` | Nested AST selection expansion (`identifier -> expr -> file`) | Working |
| `textDocument/codeAction` | `0 ms` | Generated working `QuickFix` edits for `E0501` (inserts `net` into `allow: []`) & `E0401` (`memory: heap`) | Working (partial coverage) |
| `textDocument/references` | `0–8 ms` | Found `5` cross-file refs for `computeSlaScore`, but `0` for `isAllowedFreeModel` | Inconsistent |
| `textDocument/completion` (`.` trigger) | `3 ms` | Ignored `http.` qualifier; dumped all `660` global symbols (`loadDotEnv`, `envString`, ...) | Buggy (unscoped) |
| `mulk/predictCompletion` | `0–1 ms` | Returned `{"items":[]}` on partial tokens (`ret`), annotations (`let att:`), and empty lines | Non-functional / Stubbed |
| `prepareRename` / `rename` | `0 ms` | Returned `null` on both `pushSpscMetric` and `computeSlaScore` | Non-functional |
| `textDocument/typeDefinition` | `0 ms` | Returned `null` on `PqAttestation` param/variable | Non-functional |
| `textDocument/linkedEditingRange` | `0 ms` | Returned `null` | Non-functional |
| `prepareCallHierarchy` / `TypeHierarchy` | `0 ms` | Returned `1` item on local `computeSlaScore` / `PqAttestation`, `0` on `runHybridRag` / `SecurityRingState` | Partial |

### 7.2 Extension UI, Grammar, Snippets & `MulkDbg` DAP Evaluation
- **Extension Inventory (`package.json`):** Registers `48` commands, `3` Explorer TreeViews (`Project`, `Security`, `Real-Time & Targets`), Webview Architecture Inspector, inline editor badges (`🔒 secret`, `⚡ deterministic`), VS Code TestController (`mulkTests`), `mulkdbg` DAP debugger, and `505` lines of Mulk snippets (`snippets/mulk.code-snippets`). Contributes `0` default keybindings.
- **TextMate Grammar (`syntaxes/mulk.tmLanguage.json`):** Covers all 21 core Mulk keywords checked (`task`, `func`, `route`, `record`, `enum`, `table`, `test`, `secret`, `declassify`, `allow`, `memory`, `noHeap`, `parallel`, `requires`, `ensures`, `every`, `var`, `let`, `while`, `for`, `match`).
- **`MulkDbg` DAP (`~/.mulk/bin/mulk dap`):** Responds cleanly to DAP `initialize`, `launch`, `setBreakpoints` (`verified: true`), `configurationDone`, `stopped` (`entry` on thread `1`: `mulk-rt-main`), `stackTrace`, `scopes` (includes custom `Security & Capabilities` scope reporting `memory`, `allow: [clock]`, `allowSecrets: false (zero-trust redacted)`), `evaluate` (`computeSlaScore(2500000, 5000000)` -> `"100"`), and `disconnect`.

---

### 7.3 Real-Time Bugs & Tooling Gaps Found in Extension + LSP + CLI

#### Bug E1 (Critical): `mulk-lsp` Floods `src/main.mlk` With **831** False-Positive `noHeap` Diagnostics
- **Observed:** `mulk check --diag=json src/main.mlk` and `mulk test --diag=json .` both pass cleanly (`diagnostics: []`, `7/7` tests passed). Yet on `didOpen`, `mulk-lsp` emitted **831 diagnostics** (`E0401`: 477, `E0402`: 335, `E0403`: 16, `E0404`: 3; **178** unique) on `src/main.mlk`!
- **Root Cause Observed:**
  1. `mulk-lsp` (`mulk/inspectFile`) classifies `route GET ...` / `route POST ...` handlers in `src/main.mlk` as `memory: "noHeap"`.
  2. It transitively checks callees across imported modules (`src/agent.mlk`, `src/lib.mlk`, `src/openrouter.mlk`, `src/ui.mlk`) for `Text.new`, `Bytes.new`, and `while` loops, and **flattens those imported-file line numbers onto `src/main.mlk`'s URI** (emitting diagnostics at lines like `L739`, `L747`, `L829` even though `src/main.mlk` is only `658` lines long!), duplicating them multiple times per call path.
- **Impact:** Opening an HTTP-server entry point in VS Code / Cursor immediately fills the Problems panel with hundreds of bogus red squiggles and turns the status bar red (`$(error) Mulk: 831 issue(s)`).

#### Bug E2 (Critical): `mulk-lsp` & `--emit-llvm`/`--emit-wasm` False-Positive `E0301` on `always { ... }` Before Loops
- **Observed:** `mulk-lsp` reported false-positive `E0301: cannot free/move outer binding ... inside a loop` on `src/lib.mlk` (`L410` `bs.free()`, `L416` `tb.free()`) and `src/openrouter.mlk` (`L142`, `L180` `catalog.free()`), and `mulk build --emit-llvm` / `--emit-wasm` failed with the exact same error on `src/lib.mlk:416`.
- **Root Cause:** Those `.free()` calls live inside an `always { ... }` RAII block declared *before* a `while` loop, not inside the loop body—yet the LSP and LLVM/Wasm checkers conflate `always` cleanup inside a function containing a loop with freeing inside the loop itself. Standard `mulk check` and `mulk test` pass all of them cleanly.

#### Bug E3 (High): `mulk-lsp` Missed Injected `E0510` Secret Leak (`return tok`)
- **Observed:** Injecting `func badSecret() -> str { let secret tok: str = "sk-or-123"; return tok }` via `textDocument/didChange` yielded **`diags: []`** from `mulk-lsp`, whereas `E0501` (`undeclared capability net`), `E0307`, `E0308`, and `E0401` were caught in `20–21 ms`. Real-time secret taint checking in `mulk-lsp` lags behind `mulkc`.

#### Bug E4 (High): Advertised LSP Capabilities (`rename`, `typeDefinition`, `predictCompletion`, Scoped `.` Completion) Are Stubbed or Incomplete
- `renameProvider` (`prepareProvider: true`) is advertised in `initialize`, and `.vscode/settings.json` enables `mulk.lsp.inlinePredictions: true`, yet:
  - `textDocument/prepareRename` and `textDocument/rename` returned `null` on both local and imported symbols.
  - `mulk/predictCompletion` returned `{"items":[]}` in all tested contexts.
  - `textDocument/typeDefinition` and `textDocument/linkedEditingRange` returned `null`.
  - Dot-completion (`http.`) ignored the module prefix and dumped all `660` global symbols.

#### Bug E5 (Medium): `MulkDbg` (`mulk dap`) Evaluates Symbolically Without Live Variable State After Stepping
- **Observed:** After `launch` + `configurationDone` + `next` (`success: true`), every local variable in `Locals` (`fp`, `sealed`, `ringNs`, `vecNs`, `parNs`, `res`, `att`) remained `"<pending initialization>"`, and `evaluate("key")` returned `"<symbol \`key\`>"` rather than a masked runtime binding, while `evaluate("computeSlaScore(2500000, 5000000)")` returned `"100"`. `mulk --help` also omits `dap` (along with `db`, `probe`, `md`).

#### Bug E6 (High): `mulk.testWorkspace` Command Hardcodes `examples`
- **Observed:** In `extension.js:1792`, `mulk.testWorkspace` executes `mulk test examples`. Running that in a real user project (`mulk_app`) outputs `test result: ok. 0 passed; 0 failed` and exits with code **`1`** instead of running `mulk test .`.

#### Bug E7 (Medium/High): Extension-Triggered CLI Subcommands (`openapi`, `db verify`, `freestanding`, `mlir`/`kernel`) Have Rough Edges
- **`mulk web openapi src/main.mlk`:** Produces invalid OpenAPI 3.1 JSON containing **duplicate `"paths"` keys** (`"/api/memory"` emitted twice for `get`/`post`, and `"/api/kb"` emitted twice for `get`/`post`) instead of grouping HTTP methods under one path object.
- **`mulk db verify src/main.mlk`:** Fails silently with **exit code `1`** and empty stdout/stderr (while `db diff` and `db migrate --diag=json` succeed with exit `0`).
- **`mulk build --profile=freestanding src/lib.mlk`:** Emitted C fails `clang` compilation because `mulk_bytes_add_byte` still references `fprintf(stderr, ...)` without `<stdio.h>`.
- **`mulk play src/lib.mlk` / `src/security_rt.mlk` & `--emit-standalone-elf`:** Exit `1` with `[E0801]` backend unsupported construct diagnostics.
- **`mulk kernel --diag=json src/security_rt.mlk`:** Succeeded (exit `0`) and lowered real MLIR (`func.func @computeSlaScore`), but lowered `return 100` inaccurately as `arith.constant 11 : i64` storing to unallocated `%slot_6[]`, and reported placeholder JSON metadata (`"kernels":[{"name":"mlpForward",...}]`) not defined in `src/security_rt.mlk`.
- **Working CLI Extension Targets:** `mulk probe --diag=json`, `mulk md check ... --verify-snippets`, `mulk doc --test`, `mulk sim`, `mulk monitor`, `mulk quant`, `mulk bindgen`, `mulk flash --dry-run`, `mulk bench`, and `mulk profile` (`20` iterations on `src/security_rt.mlk`: `min=5,776 µs | avg=19,060 µs | P95=251,158 µs`) all executed cleanly (`exit 0`).

#### Bug E8 (High): `mulk check` Allows Duplicate Local `let` Declarations That Fail C Compilation (`E0900`)
- **Observed During Testing:** Duplicate `let vecNs = ...` / `let parNs = ...` statements in `src/security_rt.mlk` passed `mulk check --diag=json src/security_rt.mlk` (`ok: true, diagnostics: []`), while `mulk build` / `mulk test` / `mulk profile` failed in `clang` with `error: redefinition of 'vecNs'` (`E0900`). Removed the duplicate lines and re-verified `mulk fmt`, `mulk check`, `mulk test` (`7/7` passed), and `mulk audit` (`0` errors).

---

### 7.4 Extension DX Verdict (AI vs. Human) & Prioritized Fixes
- **As a Human Developer:** `mulk-lsp`'s sub-3 ms `hover`, `inlayHint`, `semanticTokens`, `inspectFile` Security/RT sidebars, inline `🔒`/`⚡` badges, and working `E0501`/`E0401` Quick Fixes feel genuinely futuristic when editing standalone `noHeap` modules like `src/security_rt.mlk`—but opening a web entry point (`src/main.mlk`) is immediately overwhelmed by 831 false `noHeap` diagnostics from imported modules, and `F2` rename does nothing.
- **As an AI Coding Assistant:** Machine-fast (`0–3 ms`) `mulk/inspectFile`, `hover`, `signatureHelp`, and `documentSymbol` make structured introspection trivial, and `E0501` QuickFix JSON edits are exact—however, the divergence between `mulk check` (`0` errors) and `mulk-lsp` (`831` errors on `main.mlk`, `2` `E0301` on `lib.mlk`, missed `E0510` in `didChange`) creates noisy false signals if an AI agent trusts IDE diagnostics blindly over CLI `mulk check` + `mulk test`.

**Recommended Extension / LSP Fixes:**
1. **P0 — Fix `mulk-lsp` `route` Memory Default & Cross-File Diagnostic Filtering:** Do not treat `route` handlers as `noHeap` unless explicitly annotated `memory: noHeap`, filter `publishDiagnostics` by each diagnostic's actual source URI (never flatten imported-file line numbers onto the caller's file), and share one unified frontend pass across `mulk check`, `mulk-lsp`, `--emit-llvm`, and `--emit-wasm` so `always { ... }` before loops and `E0510` secret returns behave identically.
2. **P0 — Fix `mulk.testWorkspace` (`'.'` instead of `'examples'`)** in `extension.js:1792`.
3. **P1 — Fix Scoped `.` Completion, `rename`, and `mulk web openapi` Duplicate Keys:** Scope completion after `<alias>.` to exported module members, implement `prepareRename`/`rename` + `typeDefinition` (or stop advertising them until ready), and merge multiple HTTP methods per OpenAPI path.
4. **P1 — Fix `mulk db verify` Silent Exit `1`, `--profile=freestanding` `<stdio.h>`, and `MulkDbg` Live Stepping Values.**


---

## 8. Overall Scorecard & Verdict (`3.6 / 5`)

**Overall Rating for Mulk (`0.1.0-alpha.5`):** **`3.6 / 5`** — a **`4.5+ / 5`** systems & zero-trust security architecture held back today by **`3.0 / 5`** alpha-stage compiler, LSP, and stdlib rough edges.

| Dimension | Score | Evidence Observed in `mulk_app` |
|---|---|---|
| **Language & Zero-Trust Design** | **4.6 / 5** | Compile-time `allow: [...]`, `secret` taint (`[E0510]`), constant-time ops, `memory: noHeap`, `requires:`/`ensures:`, structured `parallel { ... }`, and built-in FIPS 202/203/204 Post-Quantum crypto + ChaCha20-Poly1305 prevent whole classes of C/Python bugs by construction. |
| **Native Runtime Performance** | **4.7 / 5** | Directly measured in C23 on `macos-arm64` (`neon`): **`9 ns`** lock-free SPSC ring roundtrip, **`80 ns`** VectorDB cosine search, **`366 ns`** ChaCha20-Poly1305 seal, **`0.352 ms`** 3-task `parallel` pool, and **`2.25 ms`** live `ML-KEM-768` + `ML-DSA-65` + `SHA3-256` attestation. |
| **Stdlib & Ergonomics** | **3.3 / 5** | Broad out-of-the-box stack (HTTP/TLS 1.3, SQLite, BM25, VectorDB, SCITT, SSRF protection), constrained by tight fixed internal C buffer ceilings (`4096` bytes in `jsonGetStr`, `"null"` string return on JSON `null`, `64 KiB` route response cap), manual `.free()`/`always` loop friction, no `stdin` line reader, and no `mulk run --` arg forwarding. |
| **Compiler & Multi-Backend Consistency** | **3.0 / 5** | `mulk fmt`, `mulk check`, `mulk test`, `mulk audit`, and `mulk profile` work well on clean code, but `mulk check` still misses bugs that fail later in `clang` (`E0900` duplicate `let` bindings, `MulkRes_*` type inference, exhaustive `match` returns), `--profile=freestanding` breaks on `fprintf`, and `--emit-llvm` / `--emit-wasm` / `play` reject valid Stage-2 C programs. |
| **IDE Extension (`mulk-lang` v0.7.2) & `mulk-lsp`** | **3.2 / 5** | `0–3 ms` `hover`, cross-file `definition`, `inlayHint` (`84` hints), `codeLens`, `mulk/inspectFile`, and `E0501`/`E0401` Quick Fixes shine on standalone `noHeap` modules (`src/security_rt.mlk`), but `mulk-lsp` floods `src/main.mlk` with **`831` false-positive `noHeap` errors**, misses live `E0510` secret leaks on `didChange`, stubs `rename`/`predictCompletion`, dumps `660` global symbols on `.` completion, and hardcodes `mulk test examples` in `extension.js`. |

**Path to `4.5 / 5`:**
- Unify a single semantic frontend across `mulk check`, C23 codegen, `--emit-llvm`/`--emit-wasm`, and `mulk-lsp` (fixing `route` `noHeap` inference, cross-file diagnostic URI filtering, `always`+loop `E0301`, and live `E0510`).
- Remove/raise hardcoded C runtime buffer caps (`std.fmt.text`, `mulk.web`) and add `mulk run --` CLI passthrough.
- Finish `rename`, scoped `.` completion, `mulk web openapi` method merging, `mulk db verify` diagnostics, and `mulk.testWorkspace` (`'.'`).


---

## 9. Multi-Agent CrewAI / LangGraph Workflow (`src/workflow.mlk`) Engineering Findings

Built and verified a full CrewAI / LangGraph-style **Umrah Lead-to-Close StateGraph** ([src/workflow.mlk](file:///Users/mac/Desktop/kmp_projects/mulk-app/src/workflow.mlk)) featuring:
- Directed StateGraph routing (`START -> QUALIFY -> PARALLEL_CREW -> COMPLIANCE_GATE -> AWAIT_CLOSE -> CLOSE_DEAL` or `NURTURE_DISQUALIFIED`), plus a **LangGraph cyclic downgrade edge** (`COMPLIANCE_GATE -> DOWNGRADE_TIER(vip5 -> comfort -> economy)`) when a quote exceeds `115%` of budget.
- Zero-heap checked-arithmetic package pricing (`computeUmrahQuote`, `checkedMul`, `requires:`, `ensures:`) and Saudi Nusuk visa SLA checks (`evaluateVisaCompliance`).
- Concurrent multi-agent fan-out inside `parallel { ... }` (`resolveQuoteWithCyclicBudgetEdge`, `evaluateVisaCompliance`, `searchKbHybrid`, `runZeroHeapPqSelfTests`), paired with strictly-free OpenRouter AI closer copywriting (`openrouter/free` / `:free` only).
- **Zero-Trust PII & Deposit Security:** Raw passport numbers are `secret`-tainted (`[E0510]`) for HMAC-SHA256 deposit signing and sealed in ChaCha20-Poly1305 AEAD SQLite storage (verified never to appear in JSON responses), and closed bookings (`CLOSED_WON`) mint a `MUID-256` PNR (`pnr_...`) attested with live `ML-KEM-768` + `ML-DSA-65` + `SHA3-256` + SCITT transparency receipts.

### New Toolchain Bug Exposed During StateGraph Checkpoint Persistence

#### Bug 9 (High): `std.data.sqlite` Silently Truncates `sqliteFindVal` Values at `511` Bytes
- **Observed in:** `/Users/mac/.mulk/share/mulk/std/data/sqlite_rt.h:31` (`char last_query_str[512];`) during `listUmrahLeadsJson` in `tests/main_test.mlk` line 254.
- **Details:** Storing workflow checkpoint JSON longer than `511` bytes via `sqliteInsert` succeeds without error, but reading it back via `sqliteFindVal` silently truncates the string at `511` bytes, corrupting persisted JSON payloads and index keys (`leads_index`) once rows exceed 511 bytes.
- **Workaround in `src/workflow.mlk`:** Split SQLite persistence into compact (`< 420` byte) `umrah_state` / `umrah_leads` rows while returning full verbose quotes and AI pitches directly in API/CLI responses.
- **Recommendation:** Back `mulk_sqlite_find_val` with dynamic or >= 16 KiB storage (or return `TextBuf` / length-checked error) rather than silently truncating at `512` bytes.

#### Bug 10 (Medium): `mulk.web` (`mulk serve`) Silently Returns Empty `webReqBody()` for HTTP/1.1 `Transfer-Encoding: chunked` Requests
- **Observed in:** Live HTTP test against `mulk serve src/main.mlk` when a Node `http.request` client omitted `Content-Length` (defaulting to `Transfer-Encoding: chunked`) vs sending explicit `Content-Length`.
- **Details:** Under `Transfer-Encoding: chunked`, `webReqBody()` returned `""` (empty string) rather than decoding HTTP/1.1 chunk frames or rejecting with `411 Length Required`, causing `POST` JSON handlers to see default/empty fields. With explicit `Content-Length`, all `/api/umrah/*` routes (`403` paid block, `AWAITING_APPROVAL`, `CLOSED_WON`) succeeded immediately.
- **Recommendation:** Support RFC 9112 `Transfer-Encoding: chunked` decoding in `mulk.web`'s HTTP parser or return `411 Length Required` when `Transfer-Encoding: chunked` arrives.


---

## 10. Executive Conclusion on Mulk (`0.1.0-alpha.5`)

**Architecture & Language Thesis: `4.6 / 5` | Current Alpha Execution: `3.0 / 5` | Overall: `3.6 / 5`**

### What Mulk Gets Right
1. **Security and Determinism in the Syntax:** Making `allow: [...]`, `secret` taint (`[E0510]`), `memory: noHeap`, `requires:` / `ensures:`, `always { ... }`, and `checkedMul` / `checkedAdd` part of function signatures prevents Humans and AI from quietly widening permissions, leaking secrets, or introducing hidden heap allocations.
2. **True Zero-Dependency Stdlib at C23 Speed:** Shipping TLS 1.3 HTTP, `kqueue` serving (`mulk.web`), SQLite, BM25, Cosine VectorDB, lock-free `_Atomic` SPSC rings, ChaCha20-Poly1305 AEAD, and **NIST FIPS 202/203/204 Post-Quantum crypto** in `std` — executing in nanoseconds/microseconds (`9 ns` SPSC, `80 ns` vector search, `366 ns` AEAD, `2.25 ms` full PQ suite) — removes massive third-party supply-chain risk.
3. **Structured `parallel { ... }`, Unified `--diag=json` CLI & `0–3 ms` LSP Core:** Single-binary tooling (`fmt`, `lint`, `doc --check`, `check`, `test`, `audit`, `approve`, `profile`, `serve`) plus sub-3 ms `hover` / `definition` / `inlayHint` / `inspectFile` / `codeAction` in `mulk-lsp` makes both human and automated AI workflows fast when code lowers cleanly.

### Where Mulk Breaks Down Today (`0.1.0-alpha.5`)
1. **Divergent Frontends (`mulk check` vs `clang` vs `mulk-lsp` / LLVM / Wasm):**
   - `mulk check` accepts bugs that fail later in `clang` (`E0900` duplicate local `let` declarations, `MulkRes_*` `double` fallback, exhaustive `match` missing trailing `return`).
   - Meanwhile `mulk-lsp`, `--emit-llvm`, and `--emit-wasm` reject valid Stage-2 code (`E0301` on `always { ... }` before loops), `mulk-lsp` floods `route` entry points with `831` false-positive cross-file `noHeap` diagnostics, and `mulk-lsp` misses injected `E0510` secret leaks on `didChange`.
2. **Hidden Fixed-Size C Runtime Ceilings:** Core `std` shims rely on small static/ring buffers that truncate or drop data silently rather than growing dynamically (`511`-byte `last_query_str[512]` in `sqliteFindVal`, `2048`/`4096`-byte limits and literal `"null"` string return in `std.fmt.text`, `64 KiB` route buffer & empty `webReqBody()` on chunked HTTP/1.1 in `mulk.web`).
3. **Ergonomic & Tooling Gaps:** Linear `E0301` friction around loops, missing `? :` ternary / numeric `as` casts / `try/catch` / `stdin` line reader, `mulk run` lacking `--` flag passthrough, `mulk web openapi` emitting duplicate JSON path keys, `--profile=freestanding` failing on `fprintf`, and stubbed LSP `rename` / `predictCompletion` / unscoped `.` completion (`extension.js` also hardcodes `mulk test examples`).

### Strategic Takeaway
Mulk already proves its core value proposition — **auditable, capability-confined, PQ-attested native C23 software without external package sprawl**. Unifying one canonical semantic checker across `mulk check`, C23 codegen, LLVM/Wasm, and `mulk-lsp`, and replacing fixed-size `std` C buffers with overflow-safe dynamic sizing, will move Mulk directly from an impressive `0.1.0-alpha` (`3.6 / 5`) into a `4.5+ / 5` production-ready systems and AI runtime language.

#### Bug 11 (Critical): `mulk fmt` Silently Drops Code After Syntax/Parse Errors Inside Function Bodies
- **Observed in:** `mulk fmt src/risk_engine.mlk` when an unsupported `? :` expression appeared inside `evaluatePreTradeRisk`.
- **Details:** Instead of aborting formatting with a syntax error, `mulk fmt` formatted lines `61-67` with broken tokens and silently truncated/deleted the remaining `40` lines of the function body down to the closing brace.
- **Recommendation:** `mulk fmt` must never overwrite a file when parsing produces any error diagnostic (`exit 1` and preserve input file untouched).


---

## 11. Final Full-Project Verification Watch (`11` Modules, `UC-0` through `UC-3`)

Final end-to-end watch across all `11` `.mlk` source/test modules (`src/main.mlk`, `src/lib.mlk`, `src/openrouter.mlk`, `src/agent.mlk`, `src/security_rt.mlk`, `src/workflow.mlk`, `src/firewall.mlk`, `src/pqc_notary.mlk`, `src/risk_engine.mlk`, `src/ui.mlk`, `tests/main_test.mlk`) plus `25+` HTTP routes in `api.http`:

### Final CLI & Security Gate Results
- `~/.mulk/bin/mulk approve --check` → `ok` (`manifest_sha256=f10dc3b5fffa9cf3038bec0a10e3a53f92f66143258f489dc85634bddbcddd8b`)
- `~/.mulk/bin/mulk fmt --check ...` → **Pass** across all `11` files
- `~/.mulk/bin/mulk doc --check ...` → **`ok (10 file(s) documented)`**
- `~/.mulk/bin/mulk check --diag=json src/main.mlk` → **`ok: true`, `diagnostics: []`**
- `~/.mulk/bin/mulk test --diag=json .` → **`passed: 11, failed: 0`**
- `~/.mulk/bin/mulk lint` → **`11 file(s) scanned, 0 issue(s)`**
- `~/.mulk/bin/mulk audit --diag=json src/main.mlk` → **`ok: true`, `vex_clean`**
- `~/.mulk/bin/mulk sim src/risk_engine.mlk --ticks=20 --diag=json` → **`ok: true`, `executed: true`, `elapsed_ms: 589`**
- `~/.mulk/bin/mulk profile src/risk_engine.mlk` → **`runs=20 | min=4,183 µs | avg=19,731 µs | P95=299,114 µs`**

### Final Real-Time `mulk-lsp` Scan Across Updated Codebase
| Module | Diagnostic Latency | `mulk-lsp` Diagnostics | `inspectFile` Items | Secrets Tracked | `noHeap` RT Items |
|---|---|---|---|---|---|
| `src/workflow.mlk` | `129 ms` | **`0`** | `20` | `2` | `6` |
| `src/pqc_notary.mlk` | `96 ms` | **`0`** | `9` | `5` | `0` |
| `src/risk_engine.mlk` | `94 ms` | **`0`** | `9` | `2` | `3` |
| `src/security_rt.mlk` | `32 ms` | **`0`** | `26` | `6` | `11` |
| `src/agent.mlk` | `96 ms` | **`0`** | `34` | `0` | `0` |
| `src/ui.mlk` | `17 ms` | **`0`** | `1` | `0` | `0` |
| `tests/main_test.mlk` | `143 ms` | **`0`** | `10` | `0` | `0` |
| `src/firewall.mlk` | `113 ms` | `1` (`E0301` false positive) | `16` | `2` | `5` |
| `src/lib.mlk` | `16 ms` | `2` (`E0301` false positive) | `38` | `0` | `11` |
| `src/openrouter.mlk` | `32 ms` | `2` (`E0301` false positive) | `12` | `1` | `6` |
| `src/main.mlk` | `160 ms` | **`1,295`** (`E0401`: 782, `E0402`: 494, `E0403`: 16, `E0404`: 3) | `31` | `0` | `0` |

> **Regression Confirmation (Bug E1 Scaling):** Adding `9` more HTTP `route` handlers (`umrah`, `firewall`, `notary`, `risk`) scaled `mulk-lsp`'s false-positive cross-file `noHeap` diagnostic flood on `src/main.mlk` from `831` up to **`1,295` diagnostics** — confirming Bug E1 compounds linearly as a web service grows, even while every new leaf module (`workflow.mlk`, `pqc_notary.mlk`, `risk_engine.mlk`) compiles cleanly with `0` diagnostics.
