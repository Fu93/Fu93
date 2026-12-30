# Hi, I'm Hao En Fu

I study Business and Management at the University of Glasgow and have been on exchange in Seoul, Milan and Singapore. I build software to explore how AI can help people make everyday business decisions.

A merchant has to decide whether to refund an order. A buyer has to decide which price in a message is current. I'm interested in what evidence they need, where software can help and when it should stop for a human decision.

## Selected projects

I use AI coding tools to build and test these projects. The team entries describe my part in the work.

| Project | Context | What it does | Try it |
| :--- | :--- | :--- | :--- |
| **[ScriptZen (NoScript)](https://github.com/Fu93/NoScript)** | Solo · Built over 4 months for creators and students | Desktop teleprompter hidden from screen capture, with offline Whisper voice sync, resilient recording, and local storage | [Repo](https://github.com/Fu93/NoScript) |
| **[TradeOS](https://github.com/Fu93/tradeos)** | Solo · PayPal AI Hackathon | Separates a customer's request from the policy checks and merchant approval that precede a refund. | [Sandbox](https://tradeos-s33z.onrender.com) · [Evaluation](https://github.com/Fu93/tradeos/blob/main/docs/eval/results.md) |
| **[TradeFlow AI](https://github.com/Fu93/tradeflow-ai)** | Solo · Nebius × NVIDIA Hackathon | Helps a buyer check a supplier's unit price against the original message before drafting a counteroffer. | [Desk](https://tradeflow-ai-demo.onrender.com/desk) · [Quote study](https://github.com/Fu93/tradeflow-ai/blob/master/docs/QUOTE_READER_EVAL.md) |
| **[Nexus QuantOS](https://github.com/Fu93/nexus-quantos)** | Taiwan equity research | Replays historical decisions and compares the portfolio with an index carrying the same daily stock exposure. | [Benchmarks](https://fu93.github.io/nexus-quantos/?lang=en#benchmarks) · [Replay checks](https://github.com/Fu93/nexus-quantos/blob/main/docs/REPLAY_CHECKS.md) |
| **[Everwell](https://github.com/Fu93/everwell)** | Glasgow MGT4114 Group 3 · I built both prototypes | Explores how an older adult shares updates and how a coordinator prioritises visits using simulated readings. | [Care app](https://fu93.github.io/everwell/app.html) · [Dashboard](https://fu93.github.io/everwell-dashboard/) |
| **[Shared Equipment Rescue](https://github.com/Fu93/shared-equipment-rescue)** | Amazon Developer Hackathon · A teammate led the concept. I built and tested it. | Finds affected lab bookings after a breakdown and waits for the manager to confirm a new schedule. | [Simulation](https://shared-equipment-rescue.onrender.com) |

## How I Think About Building

- **What counts as a correct answer?** In one [TradeOS run](https://github.com/Fu93/tradeos/blob/main/docs/eval/results.json) on 52 messages I wrote and labelled, the model identified the intent in 49. It got the intent, reason and requested action right together in 41. The keyword baseline got all three right in 17.
- **Can two readers agree and both be wrong?** The rules and the model picked the same [old price of 31.00](https://github.com/Fu93/tradeflow-ai/blob/master/docs/QUOTE_READER_EVAL.md) from a forwarded message. I changed how the reader handles quoted history and kept the buyer in charge of confirming the price.
- **How much did holding cash matter?** The [QuantOS replay](https://fu93.github.io/nexus-quantos/?lang=en#benchmarks) held only cash on 88 of 120 closing dates. The portfolio lost 1.63% while TAIEX lost 12.18%. With the portfolio's daily exposure, the index lost just 0.46%.
- **Learning by shipping:** Each project here taught me something different, from four months of refining a desktop app (`ScriptZen`) to teaming up with classmates across hackathons and coursework.

## Other solo experiments

[PhoenixRepo Pro](https://github.com/Fu93/phoenixrepo-pro) asks whether a project is worth reviving. Its [audit of 16 decisions](https://github.com/Fu93/phoenixrepo-pro/blob/main/docs/SCORED_RUN_AUDIT.md) shows how the judge overlooked competing products.

[AxVigil](https://github.com/Fu93/axvigil) explores what an agent's task record can tell a reviewer. The [testnet demo](https://fu93.github.io/axvigil/) makes the approval process visible.
