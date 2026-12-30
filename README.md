# Hi, I'm Hao En Fu

I study Business and Management at the University of Glasgow, with exchange experience in Seoul, Milan and Singapore. I build software for everyday business decisions, from checking a supplier’s quote to approving a customer’s refund.

I’m especially interested in how AI can help people read a message, check the evidence and decide what to do next.

## Selected projects

| Project | Context | What it does | Try it |
| :--- | :--- | :--- | :--- |
| **[ScriptZen (NoScript)](https://github.com/Fu93/NoScript)** | Solo · Built over 4 months for creators and students | Desktop teleprompter hidden from screen capture, with offline Whisper voice sync, resilient recording, and local storage | [Repo](https://github.com/Fu93/NoScript) |
| **[TradeOS](https://github.com/Fu93/tradeos)** | Solo · PayPal AI Hackathon | Gives merchants one inbox for refunds, size exchanges and safety reviews. | [Sandbox](https://tradeos-s33z.onrender.com) · [Evaluation](https://github.com/Fu93/tradeos/blob/main/docs/eval/results.md) |
| **[TradeFlow AI](https://github.com/Fu93/tradeflow-ai)** | Solo · Nebius × NVIDIA Hackathon | Helps buyers verify unit prices, compare landed costs and draft counteroffers. | [Desk](https://tradeflow-ai-demo.onrender.com/desk) · [Quote study](https://github.com/Fu93/tradeflow-ai/blob/master/docs/QUOTE_READER_EVAL.md) |
| **[Nexus QuantOS](https://github.com/Fu93/nexus-quantos)** | Taiwan equity research | Replays trading decisions using the information available on each date. | [Benchmarks](https://fu93.github.io/nexus-quantos/?lang=en#benchmarks) · [Replay checks](https://github.com/Fu93/nexus-quantos/blob/main/docs/REPLAY_CHECKS.md) |
| **[Everwell](https://github.com/Fu93/everwell)** | University of Glasgow · Group project on venture feasibility | I built two prototypes to explore consent and visit planning using simulated wearable data. | [Care app](https://fu93.github.io/everwell/app.html) · [Dashboard](https://fu93.github.io/everwell-dashboard/) |
| **[Shared Equipment Rescue](https://github.com/Fu93/shared-equipment-rescue)** | Amazon Developer Hackathon · A teammate led the concept. I built and tested the workflow. | Finds affected lab bookings and proposes a new schedule for the manager to approve. | [Simulation](https://shared-equipment-rescue.onrender.com) |

## How I Think About Building

I use AI coding tools to build and test my projects.

- In [TradeOS](https://github.com/Fu93/tradeos/blob/main/docs/eval/results.json), I scored **intent, reason and requested action together**. In one run on 52 multilingual messages I wrote and labelled, the model matched all three in 41 cases, compared with 17 for the keyword rules.
- In [TradeFlow AI](https://github.com/Fu93/tradeflow-ai/blob/master/docs/QUOTE_READER_EVAL.md), a price of 31.00 appeared below a forwarding marker. I changed the parser to **separate price history from current offers** so the buyer can check the quote before negotiating.
- The [QuantOS portfolio](https://fu93.github.io/nexus-quantos/?lang=en#benchmarks) held only cash on 88 of 120 closing dates. I wrote a script to compare the portfolio with an index that follows the **same daily allocation to stocks**.
- **Learning by shipping:** Each project here taught me something different, from four months of refining a desktop app (`ScriptZen`) to teaming up with classmates across hackathons and coursework.

## More work on AI evaluation

[PhoenixRepo Pro](https://github.com/Fu93/phoenixrepo-pro) helps developers decide whether to revive a repository. Reviewers can follow a recommendation back to the competing projects and source quotes, then [compare 16 decisions with human judgements](https://github.com/Fu93/phoenixrepo-pro/blob/main/docs/SCORED_RUN_AUDIT.md).

[AxVigil](https://github.com/Fu93/axvigil) connects an AI agent’s task history to its identity. The [testnet demo](https://fu93.github.io/axvigil/) shows how a task result gets approved.
