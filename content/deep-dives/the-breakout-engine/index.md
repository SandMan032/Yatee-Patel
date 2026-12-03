---
title: "The Breakout Engine: Why I Deleted My Smartest Filter"
date: 2026-12-02
draft: false
description: "How a day-high breakout strategy ended up with a one-sentence rule instead of a clever positional filter, and what three live sessions taught me about tuning against rare events."
summary: "The story of a feature that looked brilliant on paper — a zone filter to arbitrate between EMA crossovers and day-high breakouts. Three sessions of logs later, I replaced it with one sentence."
tags: ["strategy", "design-decisions", "breakout"]
categories: ["Deep Dives"]
projects: ["algo-trading-bot"]
---

{{< lead >}}
The best change I made to this bot was a deletion. This post is about a filter that was clever, carefully built and wrong — and the one-sentence rule that replaced it.
{{< /lead >}}

## A second strategy, reading a different price

The EMA crossover from the [strategy engine post](/deep-dives/the-strategy-engine/) watches the *index*. The breakout engine watches something else entirely: the **option's own premium**, tick by tick, against its own high for the day.

When the bot starts, it locks one call and one put at the at-the-money strike and fetches each contract's day high as a baseline. From then on the logic is almost embarrassingly short:

```python
if tick.ltp > baseline_high:
    emit_signal()                  # at most one every 5 seconds
if tick.ltp > baseline_high:
    baseline_high = tick.ltp       # ratchet: the same move can't fire twice
```

The two strategies behave very differently:

| | EMA crossover | Day-high breakout |
| --- | --- | --- |
| Watches | The index, in 15-second candles | An option's premium, every tick |
| Fires when | The fast EMA crosses the slow one | The premium prints a new high for the day |
| Character | Late, filtered, cautious | Immediate, almost unfiltered |
| Position size (NIFTY profile) | 10 lots (650 units) | 2 lots (130 units) |

Running both in one profile raised an obvious question: when they disagree, who wins?

## The clever idea: a zone

My theory was neat. Near the day's high or low, a *breakout* is what actually happens — the EMAs are still catching up. Away from the extremes, the crossover is the better guide. So I built a **zone**: when spot sits within a band of the day's high or low, suppress EMA signals and let only breakouts trade.

It wasn't a simple filter. By the time I was done it had a band sized as a percentage of the day high, a minimum-range guard so the zones couldn't swallow a quiet day, a wider exit band so it wouldn't flicker, and a one-sided proximity test to cope with stale day extremes. Every piece had a reason. Every piece was tested against stub data and passed.

## Session one: the zone that never opened

On 27 July the put's premium climbed from about ₹77 to over ₹103 in ten minutes. The breakout detector fired again and again, and it was right every time. **Not one of those breakouts became a trade.**

The reason was the minimum-range guard. The band was about 36 points, and the guard wanted the day's range to be at least four bands — roughly 144 points — before it would trust the zone. That morning's range was **73 points**. The zone never armed, so every breakout was held back, silently, while spot sat on a fresh low.

{{< alert "triangle-exclamation" >}}
**The silent veto:** A safety check I'd never watched trigger had quietly blocked every trade for the whole session. The only trace was a debug-level log line the dashboard filters out.
{{< /alert >}}

## Session two: the zone that couldn't sit still

I fixed it properly. The band became a percentage of *the day's range* instead of the index level, and the guard went away. On 5 August the zone finally armed — and then it flapped. There were **53 zone transitions in a single morning**, some of them in and out within the same second, as spot walked along the boundary.

Of that morning's 15 breakouts, four arrived with the zone open. One became a trade: it lasted 17 seconds and made ₹6.50. Whether a given breakout traded came down to which side of a line spot happened to be on at that exact instant. That isn't a strategy. It's a coin flip with extra steps.

{{< alert "lightbulb" >}}
**The tuning trap:** A parameter that only matters on rare days can't be tuned. I got one data point per session, and each told me something different. You can't fit a filter to an event you see once a week.
{{< /alert >}}

## The rule that replaced it

I deleted the zone, the guard, the exit band and the two config fields, and put one sentence in their place:

> **Every breakout trades immediately. After any breakout, ignore EMA crossovers for five minutes.**

The code is correspondingly small:

```python
def _on_breakout_signal(self, signal, spot_price):
    # every breakout re-arms the lockout; no preconditions
    self._ema_suppressed_until = now + timedelta(minutes=5)
    self.signal_callback(signal, spot_price)
```

{{< mermaid >}}
flowchart TD
    A[Option tick] --> B{"Above its day high?"}
    B -->|no| Z[Keep watching]
    B -->|yes| C[Place breakout trade]
    B -->|yes| D["Block EMA signals for 5 min"]
    E[EMA crossover] --> F{"Inside the lockout?"}
    F -->|yes| G[Dropped]
    F -->|no| H[Place EMA trade]
{{< /mermaid >}}

Here it is on the same day, a few hours later. The put breaks its high by ten paise, and the entry happens in the same second:

```text
12:59:44 | PE BREAKOUT! NIFTY2681124500PE LTP (₹139.30) > Baseline (₹139.20)
12:59:44 | Breakout fired — EMA suppressed for 5 min (until 13:04:44)
12:59:44 | DRY-RUN ORDER: BUY NIFTY2681124500PE qty=130 @ limit ₹139.30
13:01:32 | PE BREAKOUT! NIFTY2681124500PE LTP (₹140.85) > Baseline (₹140.20)
13:01:32 | Signal ignored — post-trade cooldown active (110.5 seconds remaining)
```

*(Log lines trimmed for width.)* Two smaller rules survived because they're about **positions**, not positioning:

- **Size follows the signal's origin.** Every signal carries its source, so a breakout is sized at 130 units and a crossover at 650, even inside the same profile.
- **An EMA signal can't force-exit a breakout trade.** A sharp reversal is exactly the kind of move that flips a fast EMA, and I didn't want a crossover cutting a fresh breakout short before its own stop had a say.

## What simplicity costs

I won't pretend the new rule is free. The breakout side has **no minimum move size** — the trade above fired on a ₹0.10 break of a ₹139 premium. On a choppy day that will mean a lot of small entries, and the only brakes are the five-second throttle, the two-minute cooldown and the one-position limit.

That's the next thing to measure. But a simple rule I can measure beats a clever one I can't — and at 09:31, when something misbehaves, I can explain this one in a sentence.

### Takeaways

1. **A filter you've never watched trigger is a liability.** Log every veto at a level you'll actually see.
2. **Don't tune against rare events.** If you only see the situation once a week, build the rule you can reason about instead.
3. **If you can't say a rule in one sentence, you can't debug it under pressure.**
