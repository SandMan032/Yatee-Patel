---
title: "The Strategy Engine: Why a Crossover Is Not a Signal"
date: 2026-11-30
draft: false
description: "How the scalping bot turns 15-second candles into trade signals: a TWAP regime filter, a strict EMA crossover and three more checks a candle must pass."
summary: "A deep dive into the strategy engine — how TWAP and a 5/15 EMA crossover are computed candle by candle, and why a signal only exists when five separate checks agree."
tags: ["strategy", "indicators", "python"]
categories: ["Deep Dives"]
projects: ["algo-trading-bot"]
---

{{< lead >}}
Anyone can code "buy when the fast average crosses the slow one". The hard part is everything that has to be true before the bot is allowed to act on it. This post walks through the five checks every 15-second candle must pass before it becomes a trade.
{{< /lead >}}

## A crossover is an event, not a state

Here are three consecutive candles from a real session on 5 August, taken straight from the bot's log:

```text
13:00:15 | Candle #511 | Close=24516.15 | TWAP=24608.19 | 5-Period EMA=24520.78 | 15-Period EMA=24527.50
13:00:30 | Candle #512 | Close=24516.30 | TWAP=24608.01 | 5-Period EMA=24519.28 | 15-Period EMA=24526.10
13:00:45 | Candle #513 | Close=24514.90 | TWAP=24607.83 | 5-Period EMA=24517.82 | 15-Period EMA=24524.70
```

By every measure the market is bearish. Price sits roughly **90 points under the day's average**, and the fast EMA is below the slow one. And yet the bot does nothing — no signal, no order, three candles in a row.

That's deliberate. A signal fires on the candle where the relationship **flips**, never on the candles where it merely holds. Trading every candle of a trend would mean re-entering the same move dozens of times. In code, the rule is two lines:

```python
# a strict crossover: the relationship must flip on THIS candle
bullish_cross = prev_fast <= prev_slow and fast > slow
bearish_cross = prev_fast >= prev_slow and fast < slow
```

The engine keeps the previous candle's EMA values around for exactly this comparison.

## Two indicators, two different jobs

The strategy leans on two ideas, and it's worth being clear about which does what.

**TWAP is the filter.** The Time Weighted Average Price is the running average of every candle's *typical price* — `(high + low + close) / 3` — since the 09:15 open. If price is above it, the bot only looks for calls; below it, only puts. It answers one question: *which side of the day are we on?*

**The EMA pair is the trigger.** A 5-period and a 15-period exponential moving average of the close. Each update blends the new close into the old average:

```python
k = 2.0 / (period + 1)          # 5 -> 0.333, 15 -> 0.125
ema = (close - ema) * k + ema   # seeded with the first candle's close
```

Because every candle is 15 seconds, a "period" is a candle, not a minute. The fast EMA remembers roughly **75 seconds**, the slow one about **225 seconds** (3.75 minutes). The EMA isn't a sliding window — every past candle still has a vote, its weight just decays.

{{< alert "lightbulb" >}}
**Rule of thumb:** TWAP is a filter, the EMA cross is a trigger. A filter tells you *whether* you're allowed to trade; a trigger tells you *when*. Mixing the two up is how strategies end up trading every wiggle.
{{< /alert >}}

You might ask why TWAP and not VWAP, the volume-weighted version most traders reach for. The answer is simple: the Nifty 50 is a calculated index, not a traded instrument, so its feed reports **zero volume** on every candle in my logs. There is nothing to weight by.

## Five checks between a candle and an order

A closed candle has to survive every gate below. Fail any one, and the engine returns nothing:

{{< mermaid >}}
flowchart TD
    A[Closed 15s candle] --> B{"1. Warm-up done?"}
    B -->|no| X[No signal]
    B -->|yes| C{"2. EMAs crossed on this candle?"}
    C -->|no| X
    C -->|yes| D{"3. Gap above the minimum?"}
    D -->|no| X
    D -->|yes| E{"4. Price on the right side of TWAP?"}
    E -->|no| X
    E -->|yes| F{"5. No fresh day high or low in 5 min?"}
    F -->|no| X
    F -->|yes| G[Signal: LONG_CE or SHORT_PE]
{{< /mermaid >}}

**1. Warm-up**
No signal until the slow EMA has seen 15 candles. Before that, the averages are mostly the seed value, and any "crossover" is an artefact of how they were initialised.

**2. A strict flip**
The crossover rule above. The previous candle must have the fast EMA on the far side (or level), and the current candle must put it *strictly* across. Merely touching the slow EMA isn't a cross.

**3. A minimum gap**
This is the one people forget. On a 24,000-point index, two averages can cross while sitting a fraction of a point apart. The engine ignores any cross where the EMAs are closer than `min_ema_gap` (0.25 points on the NIFTY profile).

{{< alert "triangle-exclamation" >}}
**The noise problem:** One real signal from 27 July had the fast EMA at 23,916.27 and the slow at 23,916.66 — a gap of **0.39 points**, about 0.0016% of the index. Crossovers that small happen constantly, and without a minimum gap each one would be a trade.
{{< /alert >}}

**4. Regime agreement**
A bullish cross only counts if the close is *above* TWAP, a bearish one only if it's *below*. That same 27 July signal had spot at 23,913.20 against a TWAP of 23,930.63 — 17 points under the average, so a bearish cross was allowed through:

```text
🚨 SIGNAL: SHORT_PE | Spot=23913.20 | TWAP=23930.63 | FastEMA=23916.27 | SlowEMA=23916.66
```

**5. The cool-off**
If the index set a new day *high* in the last five minutes, long signals are ignored; a new day *low* blocks shorts. The idea is not to buy a call at the exact moment a spike prints. It's direction-specific on purpose — a fresh high says nothing about whether a short is a bad idea.

## State that survives a restart

The engine writes its state to a small JSON file after **every candle**: the typical prices so far, TWAP, both EMAs, the previous candle's EMAs, and the candle count. On startup it restores that file *if* the date and index match today, and otherwise starts clean.

That means a crash at 11:00 doesn't cost four minutes of blindness while the EMAs warm up again. It also leads to one deliberate omission: the **day high and low are never restored** from the file. They're re-fetched from the broker's quote on every start, so a restart can't resurrect a stale extreme.

{{< alert "lightbulb" >}}
**Design note:** Persist what you *computed*, re-fetch what you *observed*. Computed state is only ever wrong if your code is; observed state can go stale the moment the process stops.
{{< /alert >}}

## What the engine refuses to do

The strategy engine never touches an order. Its whole contract is: take a candle, return a `Signal` or `None`. A signal carries the direction, the spot price, the indicator values and — as we'll see in a later post — where it came from. Everything about *whether to act* (a two-minute cooldown after each trade, one position at a time, entry-hour limits) lives downstream in the execution layer.

Keeping those apart is what makes the engine testable: you can feed it a recorded day of candles and check every decision, with no broker anywhere in sight.

### What's next?

A signal is only the beginning of a trade. Next up is **The Risk Manager** — how every position is watched every 0.2 seconds, and why the bot never places a take-profit order at all.
