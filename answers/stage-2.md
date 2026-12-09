# Answers — Stage 2 — Event Log & Replay

Questions from `docs/stage-2-event-log.html`. Write your answer under each **Answer:** line. Leave a question empty if you haven't reached it yet; write "I don't know yet" if you tried and got stuck.

Claude will add `> Feedback:` blocks below your answers.

## S2-Q01

> Why should time be the event's own time (from the tick or the simulated clock) and not "when we wrote it to disk"? What breaks in replay if we use wall-clock time?

**Answer:**


## S2-Q02

> Ticks are about 95% of all events by count. Option A: keep ticks only in the daily tick files from Stage 1 and log only the other events. Option B: put ticks in the same log. Which do you choose? What does each mean for replay, ordering between ticks and timers, and disk size?

**Answer:**


## S2-Q03

> Should BarClosed be logged at all, given that bars can be recomputed from ticks? What's the argument for logging derived events?

**Answer:**


## S2-Q04

> In paper mode, which option would you pick, and would your answer change for live orders? Rule of thumb to consider: anything that will cause an external effect (sending a real order) must be durable before the effect happens.

**Answer:**


## S2-Q05

> Do you agree with A for the engine and B as a side quest, or do you want to try B in the engine directly? What would make you confident B is safe enough?

**Answer:**


## S2-Q06

> During recovery we re-apply an OrderStateChanged(SUBMITTED) event. Why must recovery not call OrderGateway.submit() again? How does your design make that impossible rather than just "remembered"?

**Answer:**


## S2-Q07

> JSON or a binary format (your own, or something like Protocol Buffers) for payloads? Compare: readability, size, speed, schema evolution, number of dependencies.

**Answer:**


## S2-Q08

> Explain event sourcing to someone who knows only CRUD apps, using a bank account example. Then explain one thing that is harder with event sourcing than with CRUD.

**Answer:**


## S2-Q09

> The engine appended event 1,042 and crashed before applying it. On restart, what happens to event 1,042? What if it was half-written?

**Answer:**


## S2-Q10

> You changed the strategy and replayed last Tuesday: 2 trades differ. How do you find out whether that's the intended change or a determinism bug?

**Answer:**

