# Your answers

Each page of the learning guide (`docs/*.html`) has question boxes with IDs like `S1-Q05`.
This folder holds one Markdown file per page with every question already listed:

| File | Page |
| --- | --- |
| `index.md` | Home |
| `how-we-work.md` | How we work |
| `market-basics.md` | Market basics |
| `architecture.md` | Architecture |
| `coding-practices.md` | Coding practices |
| `stage-1.md` | Stage 1 — Paper Trader |
| `stage-2.md` | Stage 2 — Event Log & Replay |
| `side-quests.md` | Side quests (plus a quest log) |

## How to answer

1. Write below the `**Answer:**` line of the question.
2. Short is fine. Honest is better than polished. "I don't know yet, my guess is…" is a good answer.
3. For code exercises, paste the output or link the file in `sidequests/`.
4. Commit: `git commit -m "answers: S1-Q01..Q07"` and push.

## What happens next

In the next session Claude reads the changed files and adds a `> Feedback:` block under each answer.
If an answer changes a plan or makes a decision, Claude updates the guide and drafts an ADR in `docs/decisions/` for you to review.
