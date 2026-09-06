# tuocelery

The **Celery job-queue system from `shallowflaws/` reimplemented in
[tuonelang](../tuonelang)** — the task state machine, the eight-queue broker,
`task_routes`, retry policies, and the beat scheduler, as a program the
compiler checks and 38 colocated specs prove.

```bash
tuo test                    # 38 passed, 0 failed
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

## The five modules

| Module | Celery counterpart | What it pins |
|---|---|---|
| [`task.tuo`](src/task.tuo) | task state + `@task(max_retries=…)` | PENDING → STARTED → SUCCESS/RETRY/FAILURE; fixed and exponential backoff |
| [`routing.tuo`](src/routing.tuo) | `task_routes` | the 8 queues; glob vs exact precedence |
| [`broker.tuo`](src/broker.tuo) | Redis/AMQP lists | FIFO per queue, ETA gating, `prefetch=1`, `acks_late` |
| [`registry.tuo`](src/registry.tuo) | the task registry + `include=[…]` | 14 real task names → policy → queue |
| [`beat.tuo`](src/beat.tuo) | `beat_schedule` | the 7 periodic entries and their periods |
| [`worker.tuo`](src/worker.tuo) | the worker loop | reserve → run → ack, or requeue with the retry's ETA |

## Three things the types caught that the config only comments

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

**3. An unregistered task is a compile error.** Celery resolves a dotted name
to a callable at runtime and raises `NotRegistered` in production when it
cannot. tuonelang v0 has no dynamic dispatch by name, so the engine dispatches
on a registered id via `match` — and a missing arm is `T0007` at build time.
The language's limitation and the safer design are the same thing here.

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
