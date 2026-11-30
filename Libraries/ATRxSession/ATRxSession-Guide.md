# ATR by Session Library - Developer Guide

ATRxSession measures bar volatility during a selected session, retains ATR
snapshots at observed session exits, and averages those snapshots. This guide
traces the pipeline in [source](1CG-ATRxSession-Library.pine); the
[API and current release](AGENTS.md#current-release) live in AGENTS.md.
The consumer owns inputs, trading decisions, and rendering.

## Core philosophy and data flow

**Configure -> advance state every bar -> retain exit snapshots -> choose output.**
There are no imported libraries. `SessionAtrConfig` holds settings, while internal
`var` variables hold calculation state. The session count serves two purposes:
it sets both the Wilder smoothing length and the completed-snapshot queue capacity.
The return is in price units, not ticks, pips, or a whole-session high-low range.

The following arrows show calls and data dependencies, not a separate scheduler.
Both public entry points are alternatives; a consumer selects one call site.

```mermaid
flowchart TD
    inputs["Consumer inputs: timezone, session, sessionCount"] --> cfg["SessionAtrConfig"]
    cfg --> wrapper["sessionAtrFromConfig(_config)"]
    inputs --> direct["getSessionAtr(_timezone, _session, _sessionCount)"]
    wrapper --> core["h_getSessionAtrCore()"]
    direct --> core
    core --> result["float: averaged snapshots or fallback ATR"]
    result --> consumer["Consumer validates result and renders or trades"]
```

## Stage 1: define a stable request

Populate all three config fields. Defaults are `na`; the wrapper performs no
validation. Use an IANA timezone such as `America/New_York` and a single session
window such as `0930-1600` or `2200-0200`. Keep the timing configuration stable
for each call site. Although Pine's session syntax supports more forms, the
library's duration parser only handles a single `HHMM-HHMM` window reliably.

`h_getSessionAtrCore()` floors the count at one. An effective count change clears
`sessionQueue` and resets `atrState`, `seedSum`, `seedCount`, and
`atrInitialized`. `h_getFallbackAtr()` independently resets its seed when the
length changes. A timezone or session-string change does not reset those states.

## Stage 2: advance the session state

`h_isBarInSession()` evaluates `time(timeframe.period, _session, _timezone)` on
each call. In-session bars contribute true range, using the preceding chart
close even on the first bar of a session. After `atrLen` sampled bars, the seed
mean initializes `atrState`; subsequent in-session bars use Wilder smoothing:

```text
atrState = atrState + (trueRange - atrState) / atrLen
```

Smoothing pauses outside the session and continues at the next session. It is
not reseeded at every session open. If initialization spans multiple sessions,
early exits do not produce queue entries.

These arrows describe execution order inside `h_getSessionAtrCore()`; the
diamonds are timing gates and the named variables are actual internal state.

```mermaid
flowchart TD
    core["h_getSessionAtrCore(): every chart bar"] --> reset{"atrLen != prevSessionCount?"}
    reset -->|yes| clear["Clear sessionQueue; reset ATR seed and prevSessionCount"]
    reset -->|no| timing["h_isBarInSession() -> inSession"]
    clear --> timing
    timing --> inside{"inSession?"}
    inside -->|yes| smooth["Update seedSum / seedCount or atrState"]
    inside -->|no| exit{"wasInSession and not inSession and atrInitialized and valid atrState?"}
    smooth --> exit
    exit -->|yes| push["h_pushCapped(sessionQueue, atrState, atrLen)"]
    exit -->|no| remember["wasInSession := inSession"]
    push --> remember
    remember --> mean["sessionAtr := mean(sessionQueue), or na when empty"]
```

## Stage 3: retain completed-session snapshots

On an observed transition from inside to outside the session, an initialized ATR
is passed to `h_pushCapped()`. This helper removes the oldest value at capacity
before appending the new one. The result averages all available snapshots; the
queue need not reach the requested capacity.

The chart must contain out-of-session bars for this transition to occur.
Regular-session-only data can jump directly from one session's bars to the next,
so `wasInSession` may never turn false. No calendar-day or time-gap detector
substitutes for that missing transition. An overnight window works when the
chart supplies its membership transitions.

## Stage 4: select the output

`h_getFallbackAtr()` advances on every call using every chart bar, independently
of session membership. It seeds with the mean of available chart true ranges,
then applies Wilder smoothing once its full length is reached. Its early values
therefore need not match the warm-up behavior of `ta.atr()`.

The arrows below show data feeding the return decision. Both helpers run while
the core executes; fallback selection does not disable session-state updates.

```mermaid
flowchart TD
    queue["sessionQueue"] --> mean["sessionAtr: available snapshot mean"]
    chart["Chart OHLC, every bar"] --> fallback["h_getFallbackAtr(atrLen)"]
    window["_session + timeframe.period"] --> duration["h_isSessionWithinOneBar()"]
    mean --> gate{"Session fits one bar, or sessionAtr is na or zero?"}
    duration --> gate
    gate -->|yes| useFallback["Return fallbackAtr"]
    fallback --> useFallback
    gate -->|no| useSession["Return sessionAtr"]
```

The duration helper compares the parsed number of session minutes with the
chart timeframe. A window equal to one bar selects fallback too. Equal start
and end times parse as zero minutes and always select fallback on ordinary
timeframes. Prefer time-based intraday charts with a session wider than a bar
when actual session sampling is required.

## Consumer integration

Replace `<version>` with the import recorded in
[Current release](AGENTS.md#current-release). This example is a complete
indicator after that substitution; it requires no other library.

```pine
//@version=6
indicator("Session ATR Example", overlay = false)

import OneCleverGuy/ATRxSession/<version> as ATRxS

var string iGroupAtr = "Session ATR"
i_timezone = input.string("America/New_York", "Timezone", group = iGroupAtr, display = display.none)
i_session = input.session("0930-1600", "Session", group = iGroupAtr, display = display.none)
i_sessionCount = input.int(30, "Sessions / smoothing length", minval = 1, group = iGroupAtr, display = display.none)

ATRxS.SessionAtrConfig atrConfig = ATRxS.SessionAtrConfig.new(
    timezone = i_timezone,
    session = i_session,
    sessionCount = i_sessionCount)

float sessionAtr = ATRxS.sessionAtrFromConfig(atrConfig)
bool atrIsUsable = not na(sessionAtr) and sessionAtr > 0
plot(atrIsUsable ? sessionAtr : na, title = "Session ATR")
```

The direct alternative replaces config assembly and the wrapper call with:

```pine
float sessionAtr = ATRxS.getSessionAtr(i_timezone, i_session, i_sessionCount)
```

## Critical execution patterns

| Requirement | Reason |
|---|---|
| Call the selected API at global scope every bar | Conditional calls skip state advancement and can miss session exits |
| Validate `not na(sessionAtr) and sessionAtr > 0` | Flat or missing data can leave output unusable for distance calculations |
| Use one stable timing request per call site | Settings live in the consumer; internal history is not keyed by session string |
| Expect provisional startup output | A positive fallback is usable data but does not prove a session snapshot exists |
| Interpret output as per-bar volatility | Multiplying by a session's bar count does not reconstruct its high-low range |
| Keep all inputs and visuals in the consumer | The library owns computation and persistent state |

## Integration and validation references

Use [AGENTS.md](AGENTS.md) for exact signatures, state rules, and verification
scope, and [publication copy](ATRxSession-Publication.txt) for TradingView text.
The source was relocated without calculation changes; this move does not
establish a new TradingView release or a fresh chart execution pass.
