# Architecture Decision Records (ADRs)

One file per significant decision: `NNNN-short-title.md`, e.g. `0001-build-tool.md`.
Write one when a choice is hard to reverse, affects several components, or adds a dependency.

## Template

```markdown
# NNNN. Title

- Status: proposed | accepted | superseded by NNNN
- Date: YYYY-MM-DD
- Question: (e.g. S1-Q05)

## Context
What problem or constraint forces a decision? What do we know (with sources or measurements)?

## Options considered
1. Option A: pros / cons
2. Option B: pros / cons

## Decision
What we chose, in one or two sentences.

## Consequences
What becomes easier, what becomes harder, what we must now do, and when we would revisit this.
```

## Expected first ADRs (from Stage 1 decision questions)

- 0001 Build tool (S1-Q02)
- 0002 JDK version and package name (S1-Q03)
- 0003 Money representation (S1-Q04)
- 0004 Database (S1-Q05)
- 0005 Market data provider and token handling (S1-Q06, after the I3 spike)
- 0006 Milestone scope vs deadline (S1-Q01)
