---
title:          "🕒 TIL: how to use time.time the right way"
description:    "Why time.time() can lie to you about durations, and what to use instead"
date:           2026-05-25T12:00:00+03:00
draft:          true
---
I recently saw a time measurement in Python using `time.time()`. I'd heard many times that this is bad practice and that `time.perf_counter()` is the right tool — but never knew why. Time to find out (or, you know, maybe finally read [the docs](https://docs.python.org/3/library/time.html#time.time)...). Here's the sample:

```python
@app.post("/extract_tags")
async def extract_tags_endpoint(request: TextRequest):
    start_time = time.time()
    tags = extract_tags_simple(request.text)
    processing_time = time.time() - start_time

    return TagResponse(
        tags=tags,
        count=len(tags),
        processing_time=round(processing_time, 3)
    )
```

## What `time.time()` actually is
`time.time()` is wall clock time — basically "what time is it right now?" on your machine. It returns the number of seconds since January 1, 1970 (Unix epoch). And it turns out the difference between two calls can return a negative interval. The [docs](https://docs.python.org/3/library/time.html#time.time) describe the function in detail.

## What NTP is and why it messes with your clock
Time on a computer is measured the same way as on a wristwatch — through a quartz crystal. And it drifts over time, usually by several seconds a day. That's what NTP daemons are for (`chrony`, `systemd-timesyncd`, `ntpd`). They periodically:
1. Ask a reference server: "what time is it on your end?"
2. Compare with the local clock
3. Correct it — in one of two ways:
    - Slew: smoothly speeds up or slows down the clock to catch up over a few minutes
    - Step: hard-jumps the clock to the right value. Used when the drift exceeds a threshold (128 ms by default in `ntpd`)

Step is what breaks `time.time()`. If NTP decides "your clock is 200 ms fast, rolling it back" — the next call to `time.time()` returns a value smaller than the previous one.

You can hit an NTP server manually:
```bash
sntp time.apple.com
>>> +0.011577 +/- 0.023279 time.apple.com 17.253.38.35
```

And also you can try to reproduce the weirdness yourself. In one terminal, run a jump detector:
```python
import time

prev = time.time()
while True:
    now = time.time()
    delta = now - prev
    if abs(delta) > 0.5:
        print(f"JUMP: delta = {delta:+.3f}s at {now:.3f}")
    prev = now
    time.sleep(0.1)
```

In another terminal — force NTP correction (on macOS):
```bash
sudo sntp -sS time.apple.com
```

Flags: `-s` set the system clock, `-S` step the time (hard correction). In the first terminal you'll see something like:
```
JUMP: delta = -0.012s at 1748019432.123
```

## What to use instead of `time.time()`
`time.perf_counter()` is a different system call: `clock_gettime(CLOCK_MONOTONIC)`. Monotonic clock, with some guarantees:
- Never goes backward
- Doesn't get affected by NTP step corrections (slew does affect it, but within fractions of a percent)
- Doesn't depend on DST, timezone, or manual clock changes

```python
import time

start = time.perf_counter()
tags = extract_tags_simple(request.text)
processing_time = time.perf_counter() - start
```

The fact that these are different kinds of "clocks" is visible right from the standard library:
```python
>>> import time
>>> time.get_clock_info('time')
namespace(adjustable=True,  implementation='clock_gettime(CLOCK_REALTIME)',  monotonic=False, resolution=1e-09)
>>> time.get_clock_info('perf_counter')
namespace(adjustable=False, implementation='clock_gettime(CLOCK_MONOTONIC)', monotonic=True,  resolution=1e-09)
```

Two differences worth noting in the output:
- `monotonic=False/True` — whether the clock values are monotonic
- `adjustable=True/False` — whether NTP can correct the clock

And if you ever want to measure something longer than 2^53 ns (LOL, that's 104 days) and don't want to lose precision to accidental rounding — there's `time.perf_counter_ns()`. It returns an `int` instead of a `float`, preserving precision at any value.

## A `perf_counter` cameo
Jupyter Notebooks have a magic command `%%timeit` that measures cell execution time. I went and looked at how it's implemented. It's basically a wrapper around the `timeit` module from the standard library, which calls `time.perf_counter()` under the hood — [GitHub](https://github.com/python/cpython/blob/main/Lib/timeit.py#L30):

```python
# Lib/timeit.py:
default_timer = time.perf_counter
```

## When `time.time()` is actually the right choice
`time.perf_counter()` is a counter — its absolute value is meaningless (the reference point is arbitrary, different across machines). It's only good for intervals.

`time.time()` is still useful — it's literally a wall clock, "what time is it right now". You want it when you need a moment, not a duration:
- Event logging — timestamps like `2026-05-22T14:33:21Z`
- `created_at`/`updated_at` in databases
- Cache TTLs with a fixed lifetime
- JWT `exp`/`iat` signatures

Anywhere a value is shown to a human or shared between systems — wall clock. Anywhere you're measuring duration — monotonic.

## Nitpick

Bit of a pet peeve. Rounding is the client's job (Grafana rounds for display, the logger picks how many digits to show). The API should return the raw value. Otherwise you get "optimizations" like 0.0004 → 0.000.
```python
processing_time=round(processing_time, 3)
```
