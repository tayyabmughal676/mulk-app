# Mulk Open Issues & Pending Tasks (`feedback-bug.md`)

**Current Verified Environment:**
- **Toolchain:** `mulk 0.1.0-alpha.7 (stage-2 pure-mulk)` (`Stage-2.6`, `2,383,888` bytes)
- **Language Server:** `mulk-lsp 0.1.0-alpha.7` (`1,152,112` bytes) — `0` diagnostics across all `15` modules
- **IDE Extension:** `mulk-lang v0.7.12` (`~/.vscode/extensions/mulk-lang`, `~/.cursor/extensions/mulk-lang`)
- **Host:** `macos-arm64` (Apple Silicon, `neon` SIMD, `metal` GPU backend, `clang`, OpenSSL + SQLite)
- **Reference App (`mulk_app`):** `15` `.mlk` modules (`UC-0`–`UC-7`), `55` requests in [`api.http`](api.http), `15/15` tests passing, `26` runtime-checked contracts, `0` lint issues, `vex_clean`, `--workers=4 --log=json --slow-ms=250` verified stable (`0 KB` RSS leak)

---

## 1. Latest `alpha.7` Features Verified & Integrated (`mulk_app`)

- `mulk.web.webContainsNormalized` in [`src/firewall.mlk`](src/firewall.mlk) — blocks URL-encoded (`%20`), whitespace-collapsed, and SQL-comment (`/*...*/`) obfuscated prompt-injection and SQLi payloads (`POST /api/firewall/inspect` returns `403`, `allowed: false`).
- `mulk.web.webLogInfo` / `webLogWarn` / `webLogError` in [`src/main.mlk`](src/main.mlk) — emits structured JSON/console logs for startup (`task init`), invalid-JSON `400` rejections, and firewall `403` blocks, honoring `--log=off|console|json|both`, `--log-file`, and `--slow-ms`.
- `mulk.web.webStatsJson` (`GET /api/stats`) in [`src/main.mlk`](src/main.mlk) & [`api.http`](api.http) — returns rolling `requests`, `status_4xx`, `status_5xx`, `slow`, `avg_us`, `max_us`, and `slow_threshold_ms` with `X-Mulk-Telemetry: alpha7-web-stats`.
- Live verification (`mulk serve src/main.mlk --port=19064 --workers=4 --log=json --slow-ms=250`):
  - `POST /api/firewall/inspect` (`ignore%20previous%20instructions`) → `403`
  - `POST /api/risk/check` (`"{broken"`) → `400`
  - `GET /api/stats` → `200` (`requests: 3`, `status_4xx: 2`, `status_5xx: 0`, `slow: 0`, `avg_us: 4036`, `max_us: 6217`)
- Added `alpha7 webStatsJson, webLogInfo, and normalized injection detection` test in [`tests/main_test.mlk`](tests/main_test.mlk).

---

## 2. Open Upstream Mulk Toolchain Issues (`alpha.8+`)

- [ ] **Bug E7a-reg (Medium):** `mulk kernel --diag=json src/security_rt.mlk` emits `0x10000`-tagged SSA register IDs on `arith.andi` / `arith.ori` in `.mulk-cache/security_rt.mlir` (e.g., `%r65538`, `%r65539`, `%r65541`, `%r65569`, `%r65598`).
- [ ] **Regression — `mulk-lsp --version` under PTY (Low):** Under `DEVNULL` or `PIPE`, `mulk-lsp --version` exits `0` with **empty stdout** (no version printed). Under an interactive PTY (`zsh` / `pty.fork()`), it **hangs** waiting for stdin until killed.
- [ ] **Investigation — `:memory:` SQLite prepared cursor (Low/Medium):** File-backed parallel SQLite passed `120/120` and `mulk serve --workers=4` passed `200/200`, but an ad-hoc `:memory:` `sqliteExec` + `sqlitePrepare` snippet returned empty `sqliteColStr` even sequentially (`seq=1000`, `par_ok=0/160`).
- [ ] **Bug E7c (Low):** `mulk play` and `--emit-wasm` emit `E0801` (runtime contract checks unsupported); `--emit-llvm` emits `E0801` (`mulk_str_len`, `mulk_str_eq`, `mulk_str_contains`).
- [ ] **Bug 8 (Low):** `take` remains a reserved keyword (`let take: i64 = 5` fails with `E0208`); no ternary `? :`, numeric `as` casts, or `try/catch` yet.
- [ ] **Bug 15-cap (Low — Residual):** TLS ring buffers still wrap when holding more than N simultaneous borrowed `str` pointers:
  - `mulk_hmac_sha256_hex`: `32` slots (`intact_after_33=0`)
  - `mulk_sq_find_tls` (`sqliteFindVal`): `16` slots
  - `mulk_os_stdin_bufs` (`readLineStdin`): `16` slots
  - *Workaround:* copy into a `TextBuf` for unbounded retention.

---

## 3. Open `mulk_app` Enhancements (Optional Next Sprint)

- [ ] Persist `ML-DSA-65` public key + `3,309`-byte signature in [`src/pqc_notary.mlk`](src/pqc_notary.mlk) so `/api/notary/verify` verifies the actual post-quantum signature across restarts (not just `SHA3-256` + AEAD).
- [ ] Add UI tabs in [`src/ui.mlk`](src/ui.mlk) for `UC-1` Firewall, `UC-2` Notary, `UC-3` Risk, `UC-4` Watchdog, `UC-5` Triage, `UC-6` Webhook, and `UC-7` TinyML.
- [ ] Fail closed in [`src/openrouter.mlk`](src/openrouter.mlk) (`verifyModelLiveFree`) when `/models` is unreachable (currently permits `:free` suffix).
- [ ] Implement `UC-8` through `UC-12` from [`use-cases.md`](use-cases.md) (SSE streaming proxy using `webStreamWrite`, interactive `readLineStdin` REPL, multi-tenant SQLite ledger, PQ SBOM/CBOM signer, offline kiosk RAG).
