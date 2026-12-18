# mulk_app (MulkAgent · Strict Free-Only OpenRouter)

End-to-end zero-trust AI agent application written in Mulk (Edition `2027`) using the OpenRouter API with **strict free-models-only enforcement**, live model discovery & switching, SQLite persistence, Okapi BM25 RAG, MUID-256 PQ + SHA-256/SCITT audit receipts, and a multi-tab Web Console.

## Key Features
- **Strict Free-Only Policy ($0.00):** Only `"openrouter/free"` or `":free"` models with `"0"` prompt/completion pricing are permitted — enforced across model validation ([`src/lib.mlk`](src/lib.mlk)), live OpenRouter catalog verification ([`src/openrouter.mlk`](src/openrouter.mlk)), HTTP routes (`403` on paid models), and the HTTPS transport call boundary.
- **Live Model Selection & Auto-Fallback:** Fetches OpenRouter's live catalog (`GET /api/v1/models`), filters to free models by keyword and context length, persists selection in SQLite, and automatically falls back to another `:free` model on upstream step-0 failures.
- **10 Local Agent Tools (`ToolKind` + `match`):** `calc` (checked multi-term arithmetic with parentheses), `time`, `memory_save`, `memory_get`, `memory_list`, `kb_add`, `kb_search` (Okapi BM25), `web_fetch` (SSRF-guarded + auto-indexed into KB), `models`, and `hash` (SHA-256).
- **Multi-Turn Sessions & Crypto Receipts:** Bounded SQLite session history + per-run `MUID-256 PQ` ID, SHA-256 digest, and `SCITT` receipt.

## Quick Start
1. Set `OPENROUTER_API_KEY` in `.env` or export it in your shell:
   ```bash
   export OPENROUTER_API_KEY="sk-or-v1-..."
   ```
2. Start the live Web Console & API on `http://127.0.0.1:8080`:
   ```bash
   AGENT_MODE=serve mulk run src/main.mlk
   # or:
   MULK_HTTP_PORT=8080 mulk run src/main.mlk
   ```
3. Run CLI actions directly with `mulk run src/main.mlk`:
   ```bash
   AGENT_MODE=models AGENT_QUERY=qwen AGENT_MIN_CTX=131072 mulk run src/main.mlk
   AGENT_MODE=select AGENT_MODEL=openrouter/free mulk run src/main.mlk
   AGENT_PROMPT="Calculate (4829 + 171) * 19 using calc" mulk run src/main.mlk
   AGENT_MODE=kb_search AGENT_QUERY="mulk" mulk run src/main.mlk
   AGENT_MODE=runs mulk run src/main.mlk
   ```

## Verification Commands
```bash
mulk approve --check
mulk fmt --check src/main.mlk src/lib.mlk src/openrouter.mlk src/agent.mlk src/ui.mlk tests/main_test.mlk
mulk doc --check src/main.mlk src/lib.mlk src/openrouter.mlk src/agent.mlk src/ui.mlk
mulk check --diag=json src/main.mlk
mulk test --diag=json .
mulk audit --diag=json src/main.mlk
```
