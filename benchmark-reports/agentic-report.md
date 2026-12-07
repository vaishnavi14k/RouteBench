# RouteBench Agentic Report (v0)

- Generated: 2026-12-07T07:07:13.362Z
- Models: `qwen2.5:3b`, `llama3.2:3b`
- Tasks: 4  | maxTurns: 5

Measures multi-turn repo repair: model gets failing tests, edits files, re-runs until green.

## Ranked Models

| Rank | Model | Solved | Avg Score | Avg Turns (solved) | Avg Latency | Out Tokens |
|---:|---|---:|---:|---:|---:|---:|
| 1 | qwen2.5:3b | 1/4 | 25 | 1.0 | 635274ms | 5866 |
| 2 | llama3.2:3b | 1/4 | 25 | 1.0 | 731035ms | 4117 |

## Per-Task Detail

| Model | Task | Result | Turns | Latency | Out Tokens | Note |
|---|---|---|---:|---:|---:|---|
| qwen2.5:3b | cart_repair_001 | PASS | 1/5 | 101649ms | 231 |  |
| qwen2.5:3b | schedule_repair_001 | FAIL | 5/5 | 603392ms | 719 | did not pass within 5 turns |
| qwen2.5:3b | lru_repair_001 | FAIL | 5/5 | 946377ms | 2042 | did not pass within 5 turns |
| qwen2.5:3b | expr_repair_001 | FAIL | 5/5 | 889679ms | 2874 | did not pass within 5 turns |
| llama3.2:3b | cart_repair_001 | PASS | 1/5 | 145849ms | 159 |  |
| llama3.2:3b | schedule_repair_001 | FAIL | 5/5 | 787605ms | 645 | did not pass within 5 turns |
| llama3.2:3b | lru_repair_001 | FAIL | 5/5 | 827185ms | 987 | did not pass within 5 turns |
| llama3.2:3b | expr_repair_001 | FAIL | 5/5 | 1163502ms | 2326 | did not pass within 5 turns |

## Turn-by-Turn

### qwen2.5:3b — cart_repair_001 (PASS)

- Turn 1: edited [src/tax.js, src/cart.js] -> tests green

### qwen2.5:3b — schedule_repair_001 (FAIL)

- Turn 1: edited [src/intervals.js] -> still failing
- Turn 2: edited [src/schedule.js] -> still failing
- Turn 3: edited [src/schedule.js] -> still failing
- Turn 4: edited [src/schedule.js] -> still failing
- Turn 5: edited [src/schedule.js] -> still failing

### qwen2.5:3b — lru_repair_001 (FAIL)

- Turn 1: edited [src/dll.js, src/cache.js] -> still failing
- Turn 2: edited [src/dll.js, src/cache.js] -> still failing
- Turn 3: edited [src/dll.js, src/cache.js] -> still failing
- Turn 4: edited [src/dll.js, src/cache.js] -> still failing
- Turn 5: edited [src/dll.js, src/cache.js] -> still failing

### qwen2.5:3b — expr_repair_001 (FAIL)

- Turn 1: edited [src/tokenize.js, src/evaluate.js] -> still failing
- Turn 2: edited [src/tokenize.js] -> still failing
- Turn 3: edited [src/tokenize.js, src/evaluate.js] -> still failing
- Turn 4: edited [src/tokenize.js, src/evaluate.js] -> still failing
- Turn 5: edited [src/tokenize.js, src/evaluate.js] -> still failing

### llama3.2:3b — cart_repair_001 (PASS)

- Turn 1: edited [src/tax.js, src/cart.js] -> tests green

### llama3.2:3b — schedule_repair_001 (FAIL)

- Turn 1: edited [src/intervals.js] -> still failing
- Turn 2: edited [src/intervals.js] -> still failing
- Turn 3: edited [src/intervals.js] -> still failing
- Turn 4: edited [src/intervals.js] -> still failing
- Turn 5: edited [src/intervals.js] -> still failing

### llama3.2:3b — lru_repair_001 (FAIL)

- Turn 1: edited [src/dll.js] -> still failing
- Turn 2: edited [src/dll.js] -> still failing
- Turn 3: edited [src/dll.js] -> still failing
- Turn 4: edited [src/dll.js] -> still failing
- Turn 5: edited [src/dll.js] -> still failing

### llama3.2:3b — expr_repair_001 (FAIL)

- Turn 1: edited [src/tokenize.js] -> still failing
- Turn 2: edited [src/tokenize.js] -> still failing
- Turn 3: edited [src/tokenize.js] -> still failing
- Turn 4: edited [src/tokenize.js] -> still failing
- Turn 5: edited [src/tokenize.js] -> still failing
