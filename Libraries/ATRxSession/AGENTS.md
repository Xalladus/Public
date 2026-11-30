# AGENTS.md - Libraries/ATRxSession

Pine Script v6 computation and state library for session-aware ATR. The library
owns session detection, in-session true-range smoothing, completed-session
retention, rolling averages, and chart-bar ATR fallback selection. Calling
scripts own user inputs, session selection, trading decisions, and all visual
rendering.

## Current release

- Published release: **4**.
- Publication visibility: **Public, open-source library**.
- Confirmation source/date: [TradingView publication](https://www.tradingview.com/script/TT7sLVnP-ATR-by-Session-Library-1CG/), checked 2026-11-09. Its latest listed release notes identify v4 and the config API. This confirms publication status, not byte-for-byte parity of local and published source.

Confirmed import:

```pine
import OneCleverGuy/ATRxSession/4 as ATRxS
```

Other documentation uses `<version>` and links to this section. Executable imports retain numeric dependency pins; local edits do not advance a published release.

## Integration ownership

This library has no imported library dependencies. It exports one
consumer-facing config UDT and two alternative public entry points. Choose one
entry point and call it once on every bar so its persistent state advances
consistently.

## Files and navigation

The maintained component lives in the Public workspace at `Libraries/ATRxSession/`.

| File | Purpose |
|---|---|
| [1CG-ATRxSession-Library.pine](1CG-ATRxSession-Library.pine) | Maintained source; unchanged during the move |
| [ATRxSession-Guide.md](ATRxSession-Guide.md) | Pipeline, state, timing gates, and integration |
| [ATRxSession-Publication.txt](ATRxSession-Publication.txt) | Append-only TradingView publication copy |

---

## Public API

The public functions appear below in source order.

```pine
ATRxS.getSessionAtr(string _timezone, string _session, int _sessionCount) -> float
ATRxS.sessionAtrFromConfig(SessionAtrConfig _config) -> float
```

| Function | Arguments | Return |
|----------|----------:|--------|
| `getSessionAtr(string _timezone, string _session, int _sessionCount)` | 3 | `float` |
| `sessionAtrFromConfig(SessionAtrConfig _config)` | 1 | `float` |

---

## Exported Types

### `SessionAtrConfig`

Consumer-facing configuration for a session ATR request.

| Field | Type | Default | Meaning |
|-------|------|---------|---------|
| `timezone` | `string` | `na` | IANA timezone used to interpret the session |
| `session` | `string` | `na` | Pine session string such as `"0930-1600"` |
| `sessionCount` | `int` | `na` | Completed-session queue capacity and in-session ATR smoothing length |

The UDT does not retain runtime state. The library's core function owns the
persistent queue and ATR state. All fields default to `na`, so consumers must
populate every field before calling `sessionAtrFromConfig()`.

---

## Function Reference

### `ATRxS.getSessionAtr(...) -> float`

| Argument | Type | Required | Meaning |
|----------|------|----------|---------|
| `_timezone` | `string` | yes | IANA timezone used by `time()`, such as `"America/New_York"` |
| `_session` | `string` | yes | Pine session string in `"HHMM-HHMM"` form |
| `_sessionCount` | `int` | yes | Completed sessions retained and ATR smoothing length; internally floored to `1` |

On each bar, the function detects whether the bar is inside the requested
session. While inside, it calculates true range and applies Wilder-style
smoothing with an effective length of `math.max(_sessionCount, 1)`. When the
chart leaves the session after initialization, the current ATR is added to a capped FIFO queue.

The smoothing state carries across sessions; it does not restart at each session
open. True range uses `close[1]` from the chart, including the first in-session
bar's gap from the preceding chart bar. A session exit requires an observed
out-of-session bar; session-only chart history can therefore leave the queue empty.

The normal return is the average of the completed values currently available,
up to the requested session count. The queue does not need to be full before
the average is returned.

The function instead returns its internal chart-bar Wilder ATR when:

- the parsed session duration is less than or equal to one chart bar;
- no completed session ATR is available yet; or
- the session result is `na` or `0`.

Changing the effective session count clears the completed-session queue and
resets the session ATR seed. This function mutates persistent internal state and
must be called once on every bar.

### `ATRxS.sessionAtrFromConfig(...) -> float`

| Argument | Type | Required | Meaning |
|----------|------|----------|---------|
| `_config` | `SessionAtrConfig` | yes | Populated timezone, session, and session-count values |

Returns the same kind of value as `getSessionAtr()` by forwarding the three
config fields directly to the same core implementation. It performs no
additional validation. This is an alternative interface, not a second
calculation to run on the same bar.

### Internal Function Map

| Function | Arguments | Purpose |
|----------|----------:|---------|
| `h_isBarInSession(string _timezone, string _session)` | 2 | Test the current bar against the requested session |
| `h_pushCapped(array<float> _arr, float _val, int _cap)` | 3 | Append a completed ATR and FIFO-trim the queue |
| `h_getFallbackAtr(int _atrLength)` | 1 | Maintain the chart-bar Wilder ATR fallback |
| `h_isSessionWithinOneBar(string _session)` | 1 | Compare the parsed session duration with the chart-bar duration |
| `h_getSessionAtrCore(string _timezone, string _session, int _sessionCount)` | 3 | Own the persistent session, queue, and fallback state |

Internal helpers are implementation details and are not callable by consumers.

---

## Function Hierarchy

```text
ATRxS
|
+-- getSessionAtr(_timezone, _session, _sessionCount) -> float
|   +-- h_getSessionAtrCore(_timezone, _session, _sessionCount)
|
+-- sessionAtrFromConfig(_config) -> float
    +-- h_getSessionAtrCore(_timezone, _session, _sessionCount)
        +-- h_isBarInSession(_timezone, _session)
        +-- h_isSessionWithinOneBar(_session)
        +-- h_pushCapped(_arr, _val, _cap)
        +-- h_getFallbackAtr(_atrLength)
```

---

## Standard Integration Pattern

Use the [current release](#current-release) in place of `<version>`. This
standalone consumer has no dependency on a timezone input library. Call the
selected entry point once on every bar, then validate the result before use.

```pine
//@version=6
indicator("Session ATR Example", overlay = false)

import OneCleverGuy/ATRxSession/<version> as ATRxS

var string iGroupATR = "ATR Settings"

i_timezone = input.string("America/New_York", "Timezone", group = iGroupATR, display = display.none)
i_atrSession = input.session(
    "0200-0730",
    "ATR Session",
    group = iGroupATR,
    tooltip = "Session window used for ATR sampling.",
    display = display.none)
i_atrSampleSessions = input.int(
    30,
    "ATR Sessions",
    minval = 1,
    group = iGroupATR,
    tooltip = "Completed sessions retained in the ATR sample.",
    display = display.none)

ATRxS.SessionAtrConfig atrConfig = ATRxS.SessionAtrConfig.new(
    timezone = i_timezone,
    session = i_atrSession,
    sessionCount = i_atrSampleSessions)

float globalAtr = ATRxS.sessionAtrFromConfig(atrConfig)
bool atrIsUsable = not na(globalAtr) and globalAtr > 0
plot(atrIsUsable ? globalAtr : na, title = "Session ATR")
```

Alternatively, replace the config assembly and runtime call with the direct API:

```pine
float globalAtr = ATRxS.getSessionAtr(i_timezone, i_atrSession, i_atrSampleSessions)
```

The `plot()` belongs in the calling indicator or strategy, never in this
library.

---

## Runtime Flow

```text
every chart bar
    |
    +-- determine whether the bar is inside the requested session
    |
    +-- while inside: update the session's Wilder-smoothed true range
    |
    +-- on session exit: add the completed ATR to the capped queue
    |
    +-- average the completed session values currently available
    |
    +-- use chart-bar ATR fallback when the session value is unavailable
        or the entire session fits within one chart bar
```

---

## Rules And Pitfalls

| Rule | Detail |
|------|--------|
| Use an official timezone | Pass an IANA timezone string, not a display label or timezone enum |
| Call exactly one entry point every bar | The direct and config functions are alternative interfaces to the same stateful computation; choose one and call it consistently |
| Match the working session | Use the same session window that the calling script trades or studies |
| Use the supported session form | Session-duration parsing expects `"HHMM-HHMM"` |
| Completed sessions only | The rolling queue updates on an observed in-session to out-of-session transition, once smoothing has initialized |
| Smoothing continues across sessions | `atrState`, `seedSum`, and `seedCount` are not reset at each session open |
| Keep timing configuration stable | Only an effective count change resets state; changing timezone or session dynamically does not clear retained values |
| Validate positive output | Check `not na(result) and result > 0` before using ATR for sizing or distances |
| Equal start/end times | The duration helper treats an equal-time window as zero minutes and selects fallback; it does not treat it as a 24-hour sample |
| Partial history is valid | Once one session is complete, the result averages the completed values available; the queue need not be full |
| Expect startup fallback | Before the first session completes, the function returns its chart-bar Wilder ATR |
| Expect higher-timeframe fallback | If the session fits within one chart bar, the return selects fallback; internal state still advances |
| Session count has a floor | `_sessionCount` is internally floored to at least `1` |
| Count changes reset state | Changing the effective count clears the queue and session ATR seed |
| Populate every config field | `SessionAtrConfig` fields default to `na`, and the wrapper adds no validation |
| Keep visuals in consumers | The library returns a `float`; indicators and strategies own plots, labels, tables, and trading logic |
| Do not call private helpers | Only `getSessionAtr()` and `sessionAtrFromConfig()` are exported |

## Verification

The 2026-11-09 move preserves the Pine source byte for byte. File placement,
documentation links, and publication markup structure were checked.
Compilation, published-source comparison, and chart execution were not performed
for this documentation and location change.
