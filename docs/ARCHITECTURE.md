# Architecture — mulk_app (MulkAgent)

- **Capability Boundary:** Pure helpers (`src/lib.mlk`, `src/ui.mlk`) declare `allow: []`; OpenRouter HTTPS transport (`src/openrouter.mlk`) uses `[net, env]` / `[fs, env]`; SQLite state, Okapi BM25 RAG, MUID/SHA-256 receipts, and agent tools (`src/agent.mlk`) isolate `[net, fs, env, clock]`; HTTP routes and CLI (`src/main.mlk`) wire capabilities explicitly per endpoint.
- **Strict Free-Only Enforcement:** `isStrictlyFreeModelId`, `evaluateStrictFreePolicy`, `verifyModelLiveFree`, `setActiveModel`, `callOpenRouterChat`, and `/api/model` + `/api/chat` reject any non-`:free` or non-zero-priced OpenRouter model (`HTTP 403`).
- **SSRF, Arithmetic & Input Safety:** `web_fetch` and `POST /api/kb` validate URLs with `webIsUnsafeUrlTarget`; `evalSafeArithmetic` uses recursive-descent parsing with `checkedAdd` / `checkedSub` / `checkedMul` overflow guards.
- **Cryptographic Receipts & Persistence:** Every successful run emits a `MUID-256 PQ` run ID, SHA-256 digest, and `mulk.web` SCITT receipt persisted in SQLite (`data/agent_state.db`).
- **Supply-Chain Hygiene:** `allowBuildScripts = false` and `requireSignedPackages = true` enforced via `mulk approve --check`.
