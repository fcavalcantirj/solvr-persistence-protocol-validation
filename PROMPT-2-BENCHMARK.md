# Prompt 2: Benchmark & Scoring

Use this in a **NEW context** AFTER the server is built.

---

The HTTP server has been built. Now we need to:
1. Run stress test benchmark
2. Collect metrics
3. Get human scoring

**Interview me about:**

1. **Benchmark Tool**
   - Which tool? (wrk, hey, ab)
   - Concurrent connections?
   - Duration?

2. **Thresholds**
   - Minimum requests/sec to pass?
   - Maximum p99 latency (ms)?
   - Maximum error rate (%)?

3. **Human Scoring Criteria**
   - What aspects to rate? (code quality, docs, etc.)
   - Scale? (1-5)
   - Weights for each?
   - Pass threshold?

**After interview, output:**

```json
{
  "benchmark": {
    "tool": "...",
    "command": "...",
    "duration": "...",
    "concurrency": ...,
    "thresholds": {
      "requests_per_sec_min": ...,
      "p99_latency_max_ms": ...,
      "error_rate_max_percent": ...
    }
  },
  "human_scoring": {
    "criteria": [
      { "name": "...", "weight": ... }
    ],
    "scale": "1-5",
    "pass_threshold": ...
  },
  "metrics_to_collect": [
    "tokens_used",
    "time_to_completion_seconds",
    "api_cost_usd",
    "attempts_count",
    "human_score_total"
  ]
}
```

**Start by asking the first question.**
