# Answers — Stage 1 — Paper Trader

Questions from `docs/stage-1-paper-trader.html`. Write your answer under each **Answer:** line. Leave a question empty if you haven't reached it yet; write "I don't know yet" if you tried and got stuck.

Claude will add `> Feedback:` blocks below your answers.

## S1-Q01

> Deadline vs scope. Option A: keep 30 Dec and apply the cut order. Option B: keep full scope and move the milestone to ~10 Jan 2027. Option C: your own plan. Which, and why?

**Answer:**


## S1-Q02

> Build tool. Maven (XML, very common, you may know it from your REST project) or Gradle (Kotlin/Groovy script, more flexible, faster builds)? Pick one; give one reason.

**Answer:**


## S1-Q03

> JDK and package. Proposal: JDK 25 (current LTS), base package in.prashant.trading (or your choice). Also: when is your weekday hour, morning or evening? (This matters: the live feed only works 09:15–15:30 on trading days.)

**Answer:**


## S1-Q04

> Money. long paise with small wrapper types, or BigDecimal everywhere? Read Money and numbers first.

**Answer:**


## S1-Q05

> Database. SQLite (a file, zero setup), H2 (embedded, Java), or PostgreSQL on the same VM (what you probably used before)? Compare on: crash safety, backups, setup effort, what you want to learn.

**Answer:**


## S1-Q06

> Upstox access. Do you already have an Upstox account with a developer app (API key/secret)? Have you generated an access token once? Have you checked whether the new long-lived read-only "Analytics Token" works with the V3 WebSocket feed?

**Answer:**


## S1-Q07

> VM. Which provider and region (an Indian region keeps latency low)? Budget is part of the ₹3,000/month cap. Don't buy anything yet; just propose.

**Answer:**


## S1-Q08

> Which 50 stocks, from which list and which date? Why does "as of a date" matter?

**Answer:**


## S1-Q09

> 5, 15 or 30 minutes for the opening range? What do you gain and lose with a shorter window?

**Answer:**


## S1-Q10

> Touch vs bar close: write one price sequence where "touch" enters but "close" doesn't, and say which outcome you'd prefer.

**Answer:**


## S1-Q11

> RVOL: lookback days, threshold, and what to do with missing history. Where will the historical data come from (Upstox historical candle API)? Is it available for 1-minute candles over 20+ days?

**Answer:**


## S1-Q12

> Entry, stop and target: if a single tick jumps below the stop and above the target in the same minute (gap), which happened first? What conservative rule do we use in paper mode?

**Answer:**


## S1-Q13

> Sizing: compute qty for entry ₹1,000.00, stop ₹990.00, capital ₹1,00,000, risk 1%, cap 20%. Then: what if the stop is only ₹0.50 away?

**Answer:**


## S1-Q14a

> Cut-off and exit times: what numbers, and why those?

**Answer:**


## S1-Q15

> Design exercise: list each type with its fields and types (no code yet). Mark which are records (immutable) and which are mutable classes, and say who owns the mutable ones.

**Answer:**


## S1-Q16

> Which format (properties, JSON, YAML)? Properties needs no library; JSON/YAML need one. Which config values may change while running (e.g. kill switch) and which need a restart (e.g. symbol list)?

**Answer:**


## S1-Q17

> Should the recorder write on the feed thread or the engine thread? What happens to the feed if the disk is slow?

**Answer:**


## S1-Q18

> Decide the three bar rules above: (a) what to do with a late tick for an already emitted minute, (b) whether a minute with no ticks produces no bar or a flat bar, (c) whether a timer closes bars at each minute boundary. Give one reason for each.

**Answer:**


## S1-Q19

> (scenario from the brief) Two symbols break out in the same second. Each needs ₹60,000; free cash is ₹1,00,000. Walk through what our design does, step by step. What would go wrong without reservation?

**Answer:**


## S1-Q20

> Complete the transition table: for each state, list the allowed next states and the event that causes each. Where can UNKNOWN go, and what must happen before it moves? Which states are terminal?

**Answer:**


## S1-Q21

> (scenario from the brief) We send an order; after 5 seconds there is no reply. Why is "send it again" dangerous? What do we do instead? What does the clientOrderId have to do with it?

**Answer:**


## S1-Q22

> Why must the paper broker use the next tick and not the current one? Give an example of how using the current price makes results look better than reality.

**Answer:**


## S1-Q23

> GST is charged on which components? Is rounding applied per charge or on the total? Find out from the broker's contract note or calculator and write down the rule you'll implement.

**Answer:**


## S1-Q24

> Queue overflow policy: block the producer, drop the oldest, or conflate per symbol (keep only the newest tick per symbol)? Which is safest for bars and volume? (Careful: conflation loses intermediate prices; does that matter for high/low?)

**Answer:**


## S1-Q25

> When exactly do we write: before applying the change in memory, or after? What can go wrong in each order if the process dies between the two steps? (This question leads straight into Stage 2.)

**Answer:**


## S1-Q26

> What must be persisted so that the engine, restarted at 11:00, makes the same decisions as if it had never stopped? (Think: opening ranges, "already traded today" flags, RVOL inputs.)

**Answer:**


## S1-Q27

> What should happen if the VM reboots at 10:30 during a trading day? Walk through systemd → app start → recovery → status, and list what you'd check on /status.

**Answer:**


## S1-Q28

> (pending from our first session) Without class names: list the steps from "strategy wants to buy RELIANCE" to "paper position recorded". Who checks what, and who decides the fill price?

**Answer:**


## S1-Q29

> Predict: if the engine thread takes 200 ms per event and 300 ticks/second arrive at 09:15, what happens to the queue after 10 seconds? What would you measure first?

**Answer:**


## S1-Q30

> Explain to a friend (5 sentences) why our paper results will probably be better than real results would be, even with slippage. What could we do to narrow that gap?

**Answer:**

