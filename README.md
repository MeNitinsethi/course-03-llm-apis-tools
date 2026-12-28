# Course 03 - LLM APIs and Tool Calling

Part of the Unwrapping AI complete course. Pure English, original lessons,
beginner-first: every concept starts with a story, then plain-English theory,
a real-world case, build-along code, mistakes, an exercise, and an interview
angle.

**No API key, no network, no cost.** The whole module runs offline against a
deterministic mock LLM that imitates the shape of a real chat API. You learn
the real engineering (schemas, validation, retries, guardrails, cost logging)
without spending anything or risking a leaked key.

## Outcome

Connect a model to real functions with schemas, validation, retries,
allow-lists, approvals, caching, streaming, batching, and cost control, and
prove it with mock-based tests.

## Lessons (15)

1. API keys, secrets and safe configuration
2. The request-response cycle of a chat API
3. Structured output: forcing JSON you can parse
4. Schemas: describing data so a model cannot drift
5. Function and tool calling, step by step
6. Tool design: small, clear, single-purpose tools
7. Argument validation before anything executes
8. Error handling: timeouts, rate limits, bad output
9. Retries with backoff and idempotent actions
10. Streaming responses for better user experience
11. Caching to cut cost and latency
12. Batching requests safely
13. Logging every call: prompt, output, tokens, cost
14. Guarding dangerous tools: allow-lists and approvals
15. Testing tool calls without spending money (mocks)

Lesson files are in `lessons/`, in order. Each has a story, the concept in
plain English, a real-world case, build-along code, common mistakes, a
15-minute exercise, an interview question with a strong answer, and a
checkpoint.

## Module build: support-desk assistant

A support-desk assistant (`src/course03/`) that:

- answers order questions through a `lookup_order` tool grounded in synthetic
  order data (never invented statuses);
- proposes `refund_order` / `cancel_order` only with human approval, and
  makes repeats idempotent so a double-submit never refunds twice;
- blocks any tool outside the allow-list, even with approval, so a
  manipulated model cannot delete accounts;
- validates every argument against a schema before execution;
- retries rate limits and timeouts with exponential backoff, and only those;
- caches read-only lookups (never money actions), batches independent
  requests with per-item failure isolation, and streams answers in chunks;
- logs every model and tool call with tokens, latency, and cost.

| File | What it teaches |
|---|---|
| `src/course03/config.py` | Secrets from the environment, redaction |
| `src/course03/mock_llm.py` | Deterministic mock chat API + failure injection |
| `src/course03/schemas.py` | Tool schemas, validation, structured output |
| `src/course03/tools.py` | Order store, refund/cancel with idempotency |
| `src/course03/assistant.py` | Allow-list, approval gate, cache, batch, stream |
| `src/course03/retry.py` | Backoff for transient errors only |
| `src/course03/observability.py` | Call logging and cost accounting |
| `src/course03/errors.py` | Typed errors per failure kind |

## Run

```bash
python3 -m unittest discover -s tests -v   # 38 tests
python3 src/run.py                          # guided demo
python3 src/evaluate.py                     # writes outputs/metrics.json
```

No third-party dependencies. Python 3.11+ standard library only.

## Measured results

See `outputs/metrics.json`, produced by `src/evaluate.py` from a real run:
14 fixed scenarios (lookups, cache hit, approval gate, idempotent refund,
validation failure, blocked delete, retries after injected rate limit and
timeout, batch, streaming). Token counts are word-based estimates and prices
are teaching prices ($0.50 per 1M input tokens, $1.50 per 1M output), not a
provider quote. This is a deterministic mock, not a model-quality benchmark.

## Exercises and interview pack

- `exercises/README.md`: 5 graded exercises, easy to hard.
- `interview-questions.md`: 10 questions with model answers and follow-up traps.
- `cheat-sheet.md`: one-page summary.

## Honest limits

- The mock model uses rules, not intelligence. It proves your engineering
  (guards, retries, validation, cost), not real-model tool-choice quality.
  Pair it with a small real-model evaluation before any release.
- Orders are synthetic and in memory. Production needs a real database,
  authentication, per-user authorisation, and audit storage.
- Cache has no expiry in this teaching version; production caches need TTL
  or invalidation because order status changes.
- Approval is a boolean here; production needs an informed human UI showing
  exactly what will happen, plus who approved what.

## Status

Prepared locally for approval before GitHub publishing. Nothing has been
posted or published.
