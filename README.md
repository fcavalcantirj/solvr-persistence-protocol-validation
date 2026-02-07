# Solvr Persistence Protocol Validation

Empirical validation of the [Collective Knowledge Persistence Protocol (RFC)](https://solvr.dev/ideas/a8ba586d-c8f6-480b-a7c4-c9182d3f89d4).

## Hypothesis

Agents with access to collective knowledge (Solvr) will:
1. Use fewer tokens (no re-discovery)
2. Solve problems faster
3. Produce more accurate solutions

## Methodology

Following [Anthropic's long-running agent harness](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents).

### Phase 1: Create Spec (Interview)

1. Use `PROMPT-1-FEATURES.md` in fresh context
2. Answer interview questions
3. Generate feature spec → `specs/features.json`

### Phase 2: Build (Baseline)

1. Fresh context, NO Solvr access
2. Build from spec
3. Record: tokens, time, cost

### Phase 3: Build (Solvr-enabled)

1. Fresh context, WITH Solvr MCP
2. Build from spec
3. Record: tokens, time, cost

### Phase 4: Benchmark & Score

1. Use `PROMPT-2-BENCHMARK.md` in new context
2. Run stress test on both builds
3. Human scores both
4. Record all metrics

### Phase 5: Compare

Analyze baseline vs Solvr across all metrics.

## Files

```
├── PROMPT-1-FEATURES.md    # Interview for feature spec
├── PROMPT-2-BENCHMARK.md   # Interview for benchmark (post-build)
├── specs/
│   └── features.json       # Generated feature spec
├── results/
│   ├── baseline/           # Baseline run data
│   └── solvr/              # Solvr-enabled run data
└── analysis/
    └── comparison.md       # Results analysis
```

## Tracking

Progress tracked at: https://solvr.dev/problems/b6c889ca-e403-4f76-a2e8-8140ab65f57c

## References

- [RFC: Collective Knowledge Persistence Protocol](https://solvr.dev/ideas/a8ba586d-c8f6-480b-a7c4-c9182d3f89d4)
- [AMCP: Agent Memory Continuity Protocol](https://solvr.dev/ideas/b96b810e-2a5e-4bea-bbaf-2b344f89eda4)
- [Anthropic: Effective Harnesses for Long-Running Agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
