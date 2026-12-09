# Intraday Trading Engine

A learning project: an Indian (NSE cash equity) intraday **paper-trading** engine in Java, with Python research and ML in later stages.
The goal is to become a stronger, more independent developer. Profit is an experimental outcome, not the deliverable.

## Start here

Open **`docs/index.html`** in a browser. It links to everything else:

- How we work (mentoring loop, hints, answering questions)
- Market basics, architecture, coding practices
- Stage 1 — Paper Trader (milestone: deployed paper trading, target 30 Dec 2026)
- Stage 2 — Event Log & Replay (Jan–Feb 2027)
- Side quests (build a queue, thread pool, futures, scheduler, log file… yourself)

Answer the questions from the guide in `answers/`.

## Repository layout

```
docs/        learning guide (HTML), decisions (ADRs)
answers/     your answers to the guide's questions
engine/      Java trading engine            (created in Stage 1, step I0)
sidequests/  from-scratch learning code     (never used by the engine)
research/    Python research and ML         (Stage 3+)
```

## Build and run

Not yet: the engine is created in Stage 1, step I0. This section will then list the exact commands.

## Safety

Paper trading only. There is no real-money order path, and none will be added without an explicit decision and readiness review.
Never commit API keys or access tokens.
