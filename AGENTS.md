# AGENTS.md

Before editing `.mlk` files, read [`SKILLS.md`](SKILLS.md) and [`.agents/skills/mulk/SKILL.md`](.agents/skills/mulk/SKILL.md).
Always finish edits by running:
- `mulk fmt src/main.mlk src/lib.mlk src/openrouter.mlk src/agent.mlk src/security_rt.mlk src/ui.mlk tests/main_test.mlk`
- `mulk check --diag=json src/main.mlk`
- `mulk test --diag=json .`
- `mulk audit --diag=json src/main.mlk`
