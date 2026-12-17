# tuocelery

The **Celery job-queue system from `shallowflaws/` reimplemented in
[tuonelang](../tuonelang)** — the task state machine, the eight-queue broker,
`task_routes`, retry policies, and the beat scheduler, as a program the
compiler checks and 57 colocated specs prove.

```bash
tuo test                    # 57 passed, 0 failed
tuo run  $(ls src/*.tuo)    # exit 0 — the thread pool agrees with the model
```

## Why the queue and not the tasks

Celery is two separable things: an **engine** (routing, retries, states,
scheduling, delivery) and the **task bodies** it runs. The engine is pure
logic, and it is where the bugs that page you at 3am live — a message routed
to a queue no worker consumes, a retry storm, a task lost when a worker dies.
The bodies in `app/tasks/` call SQLAlchemy, Gemini, and PIL, none of which
tuonelang v0 has bindings for.

So the engine is modelled faithfully and the bodies are deterministic stubs.
`worker::run_body` reduces a task body to the single bit the queue actually
cares about — did it succeed — and every failure path in the engine is
reachable from a spec because of it.

## The eight modules

| Module | Celery counterpart | What it pins |
|---|---|---|
| [`task.tuo`](src/task.tuo) | task state + `@task(max_retries=…)` | PENDING → STARTED → SUCCESS/RETRY/FAILURE; fixed and exponential backoff |
| [`routing.tuo`](src/routing.tuo) | `task_routes` | the 8 queues; glob vs exact precedence |
| [`broker.tuo`](src/broker.tuo) | Redis/AMQP lists | FIFO per queue, ETA gating, `prefetch=1`, `acks_late` |
| [`registry.tuo`](src/registry.tuo) | the task registry + `include=[…]` | 14 real task names → policy → queue, each transcribed from its decorator |
| [`beat.tuo`](src/beat.tuo) | `beat_schedule` | the 7 periodic entries and their periods |
| [`worker.tuo`](src/worker.tuo) | the worker loop | reserve → run → ack, or requeue with the retry's ETA |
| [`stats.tuo`](src/stats.tuo) | `celery inspect` | per-queue depths, per-outcome counts, JSON encoding |
| [`api.tuo`](src/api.tuo) | Flower, roughly | `/health`, `/stats`, `/jobs` over real TCP |

## Three things the model pins that the config only comments

**1. Route precedence is enforced, not ordered.** `celery_config.py` has
`run_deep_analysis_task` listed above `analysis_tasks.*` with the comment
*"More specific than the glob below, so it must come first."* That is a
correctness property defended by line order in a dict — reorder the file and
deep analysis silently moves to the wrong queue. Here `route_of` scores every
match and takes the most specific, so order cannot matter, and a spec proves
the exact route wins in both dev and prod:

```tuo
then queue_code(route_of(dev_table,  "…run_deep_analysis_task")) == 5;  // llm_queue
then queue_code(route_of(prod_table, "…run_deep_analysis_task")) == 4;  // analysis_queue
```

**2. Queue names are an enum, not strings.** A mistyped queue string in
Celery produces a task that enqueues successfully and is never consumed. Here
it is an `R0002` at compile time.

**3. A task is dispatched on an id, not a string.** Celery resolves a dotted
name to a callable at runtime and raises `NotRegistered` in production when it
cannot. tuonelang v0 has no dynamic dispatch by name, so the engine carries a
stable `name_id` instead and every property a task has — its route, its retry
policy — is a total function of that id.

Worth stating precisely, because it is weaker than it first looks:
`name_of`, `policy_of` and `run_body` are `if`-chains with a fallthrough
`else`, so an id outside `0..task_count()` does **not** fail to compile — it
quietly takes the last branch. The registry is closed by convention and by
`every registered task routes to a real queue`, not by the type system. An
exhaustive `match` over a `TaskName` enum would buy the real `T0007`
guarantee, and is the obvious next change.

## The registry is transcription, and transcription drifts

The routing and beat tables are checkable against `celery_config.py` by
reading one file. The registry is not: each entry's retry policy lives on a
`@celery_app.task(...)` decorator in `app/tasks/`, and its dotted name is the
Python function's own. Nothing in this package can verify either — the specs
assert against the model's constants, so a mis-transcribed policy passes.

That gap was real. An earlier revision had `crawl_site` and
`discover_businesses` policies swapped, and four names — `process_image_task`,
`extract_documents_task`, `verify_identity_task`,
`send_verification_email_task` — that no Python function answers to. All four
still routed correctly, because they matched their module's glob, so every
spec stayed green. The beat schedule's daily extraction entry pointed at the
retrying `extract_document_task` rather than the bare
`cleanup_extraction_sources_task` the config actually schedules.

These are fixed, and the specs now pin the values that were wrong — both
crawler budgets and delays, and the four corrected names as string equalities
— so the same swap fails rather than passes. The general risk remains: when
`app/tasks/` changes a decorator, nothing here notices. Generating
`registry.tuo` from the Python source is the fix that would close it.

## `acks_late`, which is the setting that matters

`task_acks_late=True` with `worker_prefetch_multiplier=1` is what makes a
crashed worker's message survive. The broker models it directly — a reserved
message moves to an *unacked* set rather than disappearing — and the spec is
the failure it exists for:

```tuo
spec "late ack: a lost worker's message returns to its queue" {
    when let _got = reserve(b, Queue::Analysis, 0);
    then depth(b, Queue::Analysis) == 0;      // gone from the queue…
    then unacked_count(b) == 1;               // …but still owned by the broker
    when let moved = requeue_unacked(b);      // the worker dies
    then depth(b, Queue::Analysis) == 1;      // nothing lost
}
```

Beat gets the same treatment: a scheduler that sleeps through 100 periods
fires **once** and re-dates from now, rather than replaying a 100-message
backlog — pinned by *"a late tick fires once, not once per missed period"*.

## Concurrency

`main` runs the workload twice: serially, and across a real OS thread pool via
`std::rt::par_map` — v0's single concurrency primitive, structured fork-join,
no async and no detached spawn. Because the eight queues partition the work,
each thread owns its own broker and the pool needs no shared mutable state.

**The model is the oracle.** `main` exits 0 only when the pool reproduces the
serial answer exactly; a disagreement exits 1. It is verified on both
backends — Cranelift (`tuo run`) and LLVM (`tuo run --release`).

## Monitoring

The engine computes plenty an operator wants and used to throw all of it
away: `settle` decided each message's fate, `drain` reduced the lot to one
integer, and `main` reduced *that* to an exit code. Nothing was printed, so
the only way to learn a queue's depth was to add a spec.

`worker::drain_reported` keeps what `drain` discards — a `DrainReport` of
`succeeded` / `failed` / `retried` / `requeued` / `retries_spent`. `drain` is
now that function with the detail dropped, so a caller wanting the count
cannot see a different number from one wanting the breakdown, and *outcome
buckets partition the settled count* pins that the parts always sum to the
whole.

`api::serve` puts three read-only routes over it:

```bash
tuo run $(ls src/*.tuo) serve.tuo   # a 3-line entrypoint calling serve_api(8077, 3)

curl -s localhost:8077/stats | jq
```

```json
{"settled":14,"succeeded":13,"failed":0,"retried":1,"retries_spent":1,
 "backlog":1,"unacked":0,
 "queues":[{"queue":"llm_queue","depth":1,"settled":1,"succeeded":0,"retried":1}, …]}
```

```bash
curl -s localhost:8077/jobs | jq
```

```json
[{"id":4,"task":"app.tasks.analysis_tasks.run_deep_analysis_task",
  "queue":"llm_queue","state":"RETRY","retries":1,"eta":1080}]
```

That last line is the point of `/jobs`: a depth count cannot tell a retry
waiting out its 180-second backoff from a message nothing will ever consume,
and those are very different pages at 3am. The ETA distinguishes them.

**Two tiers, sharply split**, because an effectful function can never appear
in a spec (`R0007`). Routing, status selection, request-target parsing and
every byte of JSON are *pure* and specced; only `serve`/`serve_once` and the
socket calls are effectful, and they have no specs at all. The socket layer
uses the `std::rt` primitives rather than the `std::net` wrappers, as
`examples/http-service` does, so the package stays self-contained.

**Every wait is bounded.** `accept_timeout` and `read_byte_timeout` mean a
peer that goes away is a value the program branches on rather than a hang,
and `serve` takes a request budget so it always terminates. A monitoring
endpoint that can hang is worse than none.

**It is a snapshot, not a live view.** The broker drains to completion inside
a run, so `serve` snapshots once at startup and answers from that. `/jobs`
shows what the run *left behind*. A genuinely live view — where `/jobs` shows
work in flight — needs a step-wise engine whose broker survives between
requests; that is a real change to the engine's shape, and deliberately not
what this is.

`serve_api` is kept out of `main` on purpose: `main` is the acceptance oracle
and has to stay a fast, terminating comparison of the serial and parallel
engines. A server blocking on `accept` would destroy that contract.

## What is deliberately not here

Refused rather than faked, in the language's own spirit:

- **No Redis/AMQP wire protocol.** The broker is in-memory. A real RESP client
  is possible over `std::net` TCP, but v0 has no DNS or TLS, so it would be
  limited to a numeric-host plaintext connection.
- **No Python task bodies.** See above.
- **`chord`, `chain`, `group`, `canvas`.** Not modelled.
- **Result backend.** Task state is tracked in the engine, not persisted.

## Note on the standard library

`std::str::len` and `byte_at` are compiler *builtins*, but the `std::str`
algorithm module is a stdlib **source file** that must be compiled alongside
any program using it. `routing.tuo` needs only a prefix test, so it builds
`starts_with` on the builtins and the package stays a self-contained set of
inputs — nothing outside `src/` is required to check, spec, or run it.
