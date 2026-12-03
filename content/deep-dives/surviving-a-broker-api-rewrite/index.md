---
title: "Surviving a Broker API Rewrite: Bridging an Async WebSocket into a Threaded Bot"
date: 2026-12-03
draft: false
description: "The broker replaced its callback WebSocket with an async client. How I rebuilt the bot's ingestion layer around two threads and a queue, and the order-call bug that paper trading could never catch."
summary: "When Kotak replaced its callback-based market feed with an async client, the old calls stopped working. Here's the two-thread bridge, the subscription reconciler, and the bug that would have rejected every live order."
tags: ["websockets", "asyncio", "migration"]
categories: ["Deep Dives"]
projects: ["algo-trading-bot"]
---

{{< lead >}}
When a broker rewrites the API your bot lives on, the bot doesn't necessarily crash — it just stops seeing the market. This post is about rebuilding the ingestion layer around a new async client without rewriting everything that sits on top of it.
{{< /lead >}}

## What the provider changed

In [The Ingestion Engine](/deep-dives/the-ingestion-engine/) I described a persistent WebSocket feeding 15-second candles. That design survives, but the plumbing underneath it didn't. Kotak replaced the old callback-based market feed with a new **async/await client**, and the old interface was removed rather than deprecated.

- `client.subscribe(...)` and `client.un_subscribe(...)` now raise `NotImplementedError`.
- Assigning `client.on_message`, `on_error`, `on_open` or `on_close` does **nothing** — the attributes still exist, but nothing reads them.
- Ticks no longer arrive as dicts with short keys like `tk` and `ltp`. They arrive as typed objects with fields like `last_traded_price`.

The callbacks are the dangerous part. A callback that is never called raises no error at all. Worse, my own error handling caught the failed `subscribe` call, logged it and scheduled a retry — so the old code would have kept running, politely logging errors, while receiving not a single price.

## Option one: make everything async

The obvious fix is to rewrite the bot as an `asyncio` program. I decided against it, and the reason is what happens *inside* a tick callback:

```text
tick arrives -> candle closes -> strategy runs -> signal -> place_order()
```

That last step is a blocking REST call that waits for the broker to answer. In an event loop, a blocking call freezes everything on that loop — including the WebSocket's own heartbeat and every tick queued behind it. And "everything" here is some twenty modules that were written assuming ordinary blocking code.

{{< alert "lightbulb" >}}
**Rule of thumb:** when a library changes its concurrency model, don't change yours — put a queue between the two. The queue is the one place where the two models can meet safely.
{{< /alert >}}

## Option two: two threads and a queue

The SDK's own documentation suggests the same shape for synchronous apps: a background thread owns the event loop, and plain code reads from a queue. I built my version around two threads.

{{< mermaid >}}
flowchart TB
    subgraph feed["Feed thread (asyncio)"]
        A[SFeed WebSocket] --> B[Decoded messages]
    end
    subgraph disp["Dispatcher thread (blocking)"]
        C[Candle aggregator] --> D[Strategy and tick callbacks]
        D --> E[Order placement]
    end
    B -->|"stamped with arrival time"| Q[("Thread-safe queue")]
    Q --> C
{{< /mermaid >}}

The **feed thread** does as little as possible. It reads a message and puts it on the queue with the time it arrived:

```python
async for message in ws:                      # feed thread: receive and hand off, nothing else
    self._messages.put((message, datetime.now()))
```

The **dispatcher thread** does everything slow:

```python
while True:
    message, received_at = self._messages.get()   # dispatcher thread
    self._dispatch(message, received_at)          # strategy, indicators, order calls
```

Two details make this safe. Ticks are stamped **on arrival**, not when the dispatcher reaches them, so a backed-up queue can't push a tick into the wrong 15-second candle. And if processing ever falls more than two seconds behind the feed, the bot logs a warning — a blocked callback now shows up as *lag*, not as missed ticks.

The candle aggregator itself didn't change. All 132 lines of it are byte-for-byte what they were.

## Subscriptions as desired state

The old code issued a `subscribe` call whenever the strategy shifted its at-the-money cluster. That's fragile: if the socket is mid-reconnect when the call is made, the subscription is simply lost.

The new code never talks to the socket from strategy code. Instead, strategy code edits a **registry** — "I want these instruments" — with reference counts, so two components holding the same contract can't unsubscribe it from under each other. A reconciler on the feed thread compares that registry with what the connection actually has live, and sends only the difference, as batched frames.

It runs whenever the registry changes and at least every five seconds. A subscription attempted while the socket was down is retried automatically once it's back, with no special case.

The SDK reconnects by itself after a drop, but gives up after five attempts. When it does, the bot opens a brand-new connection with exponential backoff — one second doubling to a thirty-second cap, with ±20% jitter — and the reconciler re-subscribes everything from the registry.

## Names, not tokens

One quirk is worth a section of its own. Options are subscribed by numeric instrument token, but **indices are subscribed by name** — `"Nifty 50"` — and the server streams them back under a numeric token of its own choosing. Matching on the token I originally registered would silently drop every spot tick.

So index ticks are routed by a normalised name match (lowercase, alphanumerics only), and if a message matches nothing, the bot logs one warning instead of staying silent. This is the one assumption I can't fully test offline: the exact name the live feed sends.

## The bug paper trading could never find

While migrating I ran the provider's own scanner over the codebase. It flagged the feed — and then it flagged something I hadn't expected:

```text
place_order(...): parameter(s) [market_protection, pf] no longer exist
in kotakneoapi and will raise TypeError.
```

The new SDK dropped two arguments from `place_order`, and I passed both in **all three** order paths — the entry, the stop-loss and the emergency exit. In live mode, every single order would have failed.

{{< alert "triangle-exclamation" >}}
**What dry-run can't see:** Paper trading skips the order API, so it also skips every bug inside it. The only code that would have caught this was code that places real orders. Treat your simulated path and your live path as two programs.
{{< /alert >}}

Fixing it was deleting six lines. Finding it took a scanner I didn't write. `modify_order` also needed attention: I'd been calling it with positional arguments, and with parameters removed, positions can silently shift onto the wrong field. It now uses keywords.

## Testing without a market

The market is only open six and a half hours a day, so most of this had to be verified without it:

1. **The provider's scanner** went from five errors on my code to zero.
2. **28 tests drive the real ingestion class** against a fake socket that emits the SDK's *real* message objects — index routing, ref-counted unsubscribes, a subscribe attempted mid-reconnect, a deliberately blocking callback, the SDK giving up and a fresh connection opening, and a clean shutdown.
3. **The four order paths** are checked against the SDK's actual function signatures and its own input validators.

What I haven't done yet is run it through a full live session. As I write this, the migration sits on its own branch, and the main branch still runs the old feed code until it has.

### Takeaways

1. **Put a queue between concurrency models** instead of converting one to the other.
2. **Describe the state you want, then reconcile.** It makes reconnects and retries free instead of special cases.
3. **Your paper-trading mode is blind to the code that matters most.** Scan, validate and test the live path separately.
