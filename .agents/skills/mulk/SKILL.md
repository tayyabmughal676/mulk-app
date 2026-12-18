---
name: mulk
description: Write, fix, review and test Mulk (.mlk) programs with the mulk toolchain, capabilities (allow:), secrets, SI units, and Mulk.toml.
---

# SKILLS.md: Mulk AI Coding Agent Guide

## 1. Authoritative Verification Loop

```bash
mulk fmt src/main.mlk src/lib.mlk tests/main_test.mlk
mulk check --diag=json src/main.mlk
mulk doc --check src/main.mlk src/lib.mlk
mulk test --diag=json .
mulk audit --diag=json src/main.mlk
```

## 2. Hard Rules
1. Never widen `allow: [...]` to silence `E0501`; grant only the minimal capability needed.
2. Never add `declassify(...)` unless values are genuinely safe to leave `secret` taint (`E0510`), and document why.
3. Never name user modules under reserved `std.*` or `mulk.*` namespaces (`E0290`/`E0510`).
4. Do not replace trapping arithmetic with `wrappingAdd` unless modular wrap-around is intended (`checkedAdd`/`saturatingAdd` otherwise).
5. Keep `memory: noHeap`, bounded loops, and `@wcet(ns: N)` on real-time `every:` tasks and `forbidHeapAlloc = true` packages.
6. Never enable `allowBuildScripts = true` or `requireSignedPackages = false` in `Mulk.toml` without explicit human review.
