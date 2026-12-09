# Answers — Architecture

Questions from `docs/architecture.html`. Write your answer under each **Answer:** line. Leave a question empty if you haven't reached it yet; write "I don't know yet" if you tried and got stuck.

Claude will add `> Feedback:` blocks below your answers.

## AR-Q01

> Do you accept the "single engine thread owns all trading state" rule? Name one advantage and one disadvantage in our situation.

**Answer:**


## AR-Q02

> Why should the Strategy not call the database or the broker directly? Give a concrete test that becomes easy because of this.

**Answer:**


## AR-Q03

> The HTTP thread wants to show positions. Why is it dangerous for it to read the engine's HashMap of positions directly? What could go wrong?

**Answer:**


## AR-Q04

> Which component would you change, and which would stay untouched, if we switched from Upstox to Zerodha?

**Answer:**


## AR-Q05

> Is there anything in this architecture you disagree with or don't understand? (Write "nothing" only if you truly mean it.)

**Answer:**

