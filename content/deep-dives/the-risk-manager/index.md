---
title: "The Risk Manager: A Trailing Stop That Never Needs a Take-Profit"
date: 2026-12-01
draft: false
description: "How the scalping bot protects every options trade with a two-phase trailing stop-loss, watched every 0.2 seconds, with no take-profit order — and the one exit it can't protect against."
summary: "A deep dive into the risk manager: the 20% initial stop, the breakeven lock, the stepping trail, a real trade worked through to the rupee, and what 158 recorded exits say about where the money is actually lost."
tags: ["risk-management", "orders", "python"]
categories: ["Deep Dives"]
projects: ["algo-trading-bot"]
---

{{< lead >}}
Entries get all the attention, but exits decide the P&L. This post breaks down the two-phase trailing stop that manages every position the bot opens — and the one kind of exit it was never designed to handle.
{{< /lead >}}

## Every trade ends in one of five ways

The strategy engine decides *when* to get in. From that moment, a separate component — the **risk manager** — owns the position, and it has exactly five ways to close it:

| Exit | Meaning |
| --- | --- |
| `SL` | The initial stop-loss was hit before the stop ever moved |
| `TRAILING` | The stop had already been moved up when it was hit |
| `FORCE_EXIT` | The bot closed it on purpose: 15:25 cut-off, or a shutdown |
| `OPPOSITE_SIGNAL` | A signal in the other direction arrived |
| `TP` | A fixed take-profit — only in the first two sessions of the earliest version; no longer used |

Across the 158 trades in my database, **118 — three in four — ended on a trailing stop**, and the average one lasted only **87 seconds**. For a scalper, the trailing stop isn't a safety net. It *is* the exit strategy.

## Why there is no take-profit order

[The first post in this series](/deep-dives/building-a-resilient-options-scalping-bot/) covered the **naked short margin trap**: place a stop-loss and a take-profit at the same time, and a retail broker may reject the second order for insufficient margin. That's reason enough to avoid a take-profit order. But there's a better one.

A fixed target puts a ceiling on your best trades. One paper trade on 27 July bought a put at ₹77.15 and was closed by its trailing stop 42 seconds later at ₹80.80 — a **4.7% move**, worth ₹2,372.50 on that position. A hypothetical 1% target would have taken about a fifth of it and watched the rest go by.

So the bot never sets a target. It sets a stop, and then it **drags the stop up behind the price** until the market takes it away.

## The state machine

Every position moves through three states, and the stop only ever moves in one direction — up:

{{< mermaid >}}
flowchart LR
    A["INITIAL: stop at -20%"] -->|"price reaches +0.50%"| B["BREAKEVEN LOCKED: stop at +0.25%"]
    B -->|"price reaches +0.75%"| C["STEP TRAILING: stop 0.30% behind target"]
    C -->|"price reaches the next target, 0.25% higher"| C
    A -->|"price falls to the stop"| X["Exit: SL"]
    B -->|"price falls to the stop"| Y["Exit: TRAILING"]
    C -->|"price falls to the stop"| Y
{{< /mermaid >}}

**Phase 1 — eliminate the risk.** The stop starts 20% below entry. The moment the premium is up 0.5%, the stop jumps to just *above* the entry price. From here the trade cannot lose money.

**Phase 2 — the infinite trail.** Once the premium is up 0.75%, the stop is set 0.3% behind that level. Every further 0.25% of progress drags it up again, with no upper limit.

In code, the whole thing is a handful of lines (tick rounding omitted):

```python
if state == "INITIAL" and pnl_pct >= trigger_pct:
    state, sl = "BREAKEVEN_LOCKED", entry * (1 + lock_pct)
elif state != "INITIAL" and pnl_pct >= target_pct:
    state, sl = "STEP_TRAILING", entry * (1 + target_pct - gap_pct)
    target_pct += step_pct              # the next rung of the ladder

if premium <= sl:                       # checked every 0.2 seconds
    reason = "TRAILING" if state != "INITIAL" else "SL"
```

## One trade, to the rupee

Here is the ladder for an entry at ₹139.30 — a real trade from 5 August. Every price is rounded to the ₹0.05 tick size, which matters more than it sounds:

| Stage | Premium reaches | Stop moves to |
| --- | --- | --- |
| Initial | — | ₹111.45 (−20%) |
| Phase 1 | ~₹140.00 (+0.50%) | ₹139.65 (+0.25%) |
| Phase 2, step 1 | ~₹140.35 (+0.75%) | ₹139.95 (+0.45%) |
| Phase 2, step 2 | ~₹140.70 (+1.00%) | ₹140.30 (+0.70%) |
| Phase 2, step 3 | ~₹141.05 (+1.25%) | ₹140.60 (+0.95%) |

What actually happened, from the log:

```text
12:59:44 | POSITION ENTERED: NIFTY2681124500PE @ ₹139.30
13:01:22 | PHASE 1 BREAKEVEN | Premium ₹140.20 hit +0.5% | SL moved to ₹139.65
13:01:23 | TRAILING HIT | Premium ₹139.50 <= SL ₹139.65
13:01:23 | POSITION CLOSED | P&L=₹26.00 | Reason=TRAILING
```

*(Log lines trimmed for width.)* The premium touched ₹140.20, the stop locked at ₹139.65, and one second later the price fell through it. The trade never reached phase 2 — but it closed **above its entry**. Note that the stop was ₹139.65 and the exit print was ₹139.50: a stop is a trigger, not a guaranteed price.

{{< alert "triangle-exclamation" >}}
**The tick-size trap:** The exchange only accepts prices in multiples of ₹0.05, but the maths doesn't care — 0.25% above ₹139.30 is ₹139.648. Every price goes through `round(round(price / tick) * tick, 2)` before it's sent. An order that bounces for a bad price is a stop-loss that doesn't exist — and you won't find out until you need it.
{{< /alert >}}

## In live mode, the stop is a real order

In paper trading the risk manager simply watches the in-memory price every 0.2 seconds. In live mode it does the same, but the stop also exists **at the broker**:

- At entry it places a stop-loss-limit order. The trigger is the stop price; the limit sits ₹0.15 below it so the order actually fills when triggered.
- Each step of the trail is a `modify_order` call on that same order.
- If the stop can't be placed at all, the bot doesn't carry on unprotected — it closes the position immediately.
- Exits that the bot initiates use a **marketable limit** order (last price minus a small buffer), because the exchange doesn't accept market orders on options.

{{< alert "lightbulb" >}}
**Rule of thumb:** a stop that lives only in your process dies with your process. In live trading the broker-side order is the safety net; the 0.2-second loop is just what moves it.
{{< /alert >}}

## The exit I didn't design

Here is the uncomfortable part. I split the paper-trading exits by reason, and the result wasn't what I expected. The eight `FORCE_EXIT` trades lost roughly **eight times** as much as every stop-loss and opposite-signal exit combined.

I assumed those were the 15:25 cut-off doing its job. They weren't — **none of the four largest happened anywhere near 15:25**. I traced the biggest one, and another on the same day, to two consecutive log lines:

```text
10:57:50 | Received signal — initiating shutdown
10:57:51 | [NIFTY_NORMAL] Open position detected during shutdown — force-exiting
```

That's me, stopping the bot with a position open. The shutdown path is built to leave nothing behind, so it flattens whatever is open — at whatever the market happens to be. The trailing stop never got a vote.

The lesson is that risk isn't only price risk. **The bot itself stopping is an exit event**, and it's decided by whoever is watching the screen. The code can't fix that one; a habit can — stop the bot when you're flat.

### What's next?

So far, every entry has come from the EMA crossover. Next time: **The Breakout Engine** — a second strategy that reads option prices instead of the index, and the clever filter I built for it, tested against real sessions, and then deleted.
