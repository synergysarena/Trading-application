# TradePro Analytics Suite — Platform Guide (Documentation)

> Archived copy of the in-app **📖 Documentation / Platform Guide** page, which was removed from the sidebar.
> Generated directly from the page's source content (`apps/frontend/src/modules/docs/content/*`) so the text is identical to what the page showed.

_Module documentation for traders, and application details for developers._

## Product Information

Overview of this platform and its release. (July/26)

| Field | Value |
|---|---|
| Product Name | TradePro Analytics Suite |
| Version | 1.0 |
| Developed By | Dezprox LLP |
| Category | Enterprise Trading Analytics Platform |
| Development Status | Production Ready |
| License | Commercial |
| Website | https://www.dezprox.com |

Developed by **Dezprox** (https://www.dezprox.com)

## Contents

- [Module 1](#module1)
  - 1 — Overview
  - 2 — Login & Session
  - 3 — Dashboard Overview
  - 4 — Market Selection
  - 5 — Live Worksheet
  - 6 — Table Columns
  - 7 — Indicators
  - 8 — Calculations
  - 9 — Excel Export
  - 10 — Live Updates
  - 11 — Market Status & Messages
  - 12 — Troubleshooting
  - 13 — FAQ
- [Module 2](#module2)
  - Module 2 documentation
- [Application Details](#app-details)
  - 1 — System Architecture
  - 2 — Frontend Architecture
  - 3 — Backend Architecture
  - 4 — Database (MongoDB)
  - 5 — Redis / Caching Strategy
  - 6 — Authentication
  - 7 — Session Management / Lifecycle
  - 8 — API Reference
  - 9 — WebSocket Lifecycle
  - 10 — Market Data Pipeline
  - 11 — Environment Variables
  - 12 — Deployment
  - 13 — Security
  - 14 — Performance Optimizations
  - 15 — Data Retention
  - 16 — Known Limitations
  - 17 — Technical Notes

---

<a id="module1"></a>

# 📘 Module 1

_For traders — how to use the screen_

## 1 — Overview

Module 1 is a live market worksheet for NIFTY options. You pick one Call option and one Put option — your chosen strike and expiry — and the screen shows their prices candle by candle, side by side with the NIFTY Future and the NIFTY Spot index, in an Excel-style table that updates by itself while the market is open.

For every candle the table works out MMA, TLA and Ranking for all four instruments, plus five indicator columns: SMC, FIB, RSI, EMA and VWAP. Ranking is the module's core output — it tells you, candle by candle, whether the Call side or the Put side is currently stronger.

Without this screen you would need a broker terminal open on four instruments plus a spreadsheet to do the same maths by hand for every candle. Module 1 automates the whole chain: it connects to your broker, receives every price tick live, builds the candles, applies the formulas, and keeps the table current.

> **Note:** This is an analysis tool only. It shows prices and calculations to help you decide — it never places, modifies or cancels any order.

- **What it watches:** One Call option, one Put option, the nearest NIFTY Future, and the NIFTY Spot index — all four for the strike/expiry you select.
- **What it produces:** A live, scrolling table of candles with MMA, TLA and Ranking for each instrument, plus SMC, FIB, RSI, EMA and VWAP.
- **Who it's for:** Traders who want a single screen answering: which side — Call or Put — is dominant right now, and why.

## 2 — Login & Session

### 2.1 Signing in to the application

Signing in to the application is separate from connecting to your broker. You sign in once with your username and password; depending on how your account is configured you may also be asked for a one-time password (OTP) sent to complete sign-in.

### 2.2 Connecting your broker (Module 1)

The first time you open Module 1 — or any time your connection has fully expired — you'll see a "Connect to Zebu Trading Account" screen. This is what actually starts the live market feed; nothing in Module 1 shows real data until this step is complete.

- **User ID:** Your Zebu client ID.
- **Password:** Your Zebu trading password.
- **Factor 2 / TOTP:** Whatever second factor your Zebu account is registered with — PAN, date of birth, or a TOTP code.
- **Remember Credentials:** This checkbox is present on the form, but at the moment it does not change anything — session length is always the same (see 2.3) whether or not it is ticked.

> **Note:** There's no partial validation on this form — if a field is wrong or missing, the connection attempt is sent to Zebu and their own rejection message is shown to you.

### 2.3 Active session

Once connected, your Module 1 broker session stays active for 8 hours. During that time you can navigate away from Module 1 and come back without reconnecting.

### 2.4 Session resume

If you reload the page or come back to Module 1 later in the same 8-hour window, the screen automatically re-establishes the live feed in the background — you do not need to re-enter your broker credentials. If that automatic resume can't succeed (for example the broker ended the session from their side), the screen falls back to the normal "Broker Disconnected" recovery message (see section 11).

### 2.5 Switching broker credentials

From the Module Selection screen, if Module 1 already has an active session you'll see a "Switch credentials" link under the Module 1 card. Using it takes you back to the connection screen so you can log in with a different Zebu account.

### 2.6 Logout

> **⚠ Warning:** Logging out of the application also disconnects your Module 1 broker feed — there is currently no way to sign out of the app while keeping only the broker connection alive, and no way to disconnect the broker without also signing out of the app.

If your broker session ends unexpectedly mid-day (for example you logged into the same Zebu account elsewhere), the screen shows "Broker Session Expired" and you'll need to connect again with your credentials — this does not happen automatically.

## 3 — Dashboard Overview

Once connected, the Module 1 screen has three parts, top to bottom: a slim title bar, a selection area for choosing what to watch, and the live worksheet itself.

### 3.1 Title bar

- Shows the platform name.
- A "PP" toggle (4-Bar / Classic) sits on the right. This is a legacy control from an earlier version of the table — it currently has no visible effect on any column shown today.

### 3.2 Selection area

A bar showing the live Spot and Future prices, followed by the Instrument, Symbol, Expiry Date, Call Strike and Put Strike dropdowns (see section 4). Click the bar to collapse it into a one-line summary and give the table more room; click again to expand it.

### 3.3 Toolbar

- Timeframe buttons — 1m, 2m, 3m, 5m, 10m, 15m, 30m, 45m, 1h, 2h, 3h, 4h.
- A status light showing the live feed's current state (see section 11).
- Download Excel — exports exactly what's currently on screen.
- Columns — show/hide and reorder columns.

### 3.4 Worksheet area

Shows either the live table, or — while the market is closed, the broker isn't connected, or the feed has a problem — a full-screen message explaining the situation and what to do about it (see section 11).

## 4 — Market Selection

The selection fields form a chain — each one depends on the one before it. Changing a field clears everything after it, so you can never end up with a mismatched combination.

### 4.1 Instrument

The instrument type, shown as the exchange's own codes (OPTIDX, FUTIDX, INDEX, EQ, OPTSTK, FUTSTK, FUTCUR, OPTCUR, FUTCOM, OPTCOM). "OPTIDX" (Index Options) is pre-selected and is the type Module 1 is built around.

### 4.2 Symbol

The underlying you want to trade — the list includes NIFTY, BANKNIFTY, FINNIFTY, MIDCPNIFTY, NIFTYNXT50, SENSEX and BANKEX. At the moment, live prices, expiries and strikes are only actually available for NIFTY, BANKNIFTY, FINNIFTY and MIDCPNIFTY — the other symbols appear in the list but will not return live expiries or strikes yet.

### 4.3 Expiry Date

The settlement date of the option — the nearest valid expiry is pre-selected for you, and dates already in the past are never shown. Hidden entirely for instrument types that don't settle (INDEX, EQ).

### 4.4 Call Strike / Put Strike

The strike price of each option, chosen from the real list of strikes available for that symbol and expiry. Module 1 currently always watches both a Call and a Put together — there is no Call-only or Put-only mode available on screen.

### 4.5 Starting the table

You don't need to press a "Generate" button — the table starts itself automatically the moment your selection is complete (Instrument, Symbol, Expiry, both strikes) and the live feed confirms real prices are flowing. Changing any part of your selection afterwards clears the table and restarts the process with the new choice.

## 5 — Live Worksheet

Every row in the table is one candle of your chosen timeframe. Rows run oldest to newest, top to bottom — the newest candle is always the bottom row, and it refreshes about twice a second while it's still forming. When its time window ends, it freezes as a permanent history row and a fresh live row starts underneath it.

- Twelve timeframes are available: 1m, 2m, 3m, 5m, 10m, 15m, 30m, 45m, 1h, 2h, 3h, 4h. Switching timeframe reloads the day's completed candles at the new size and restarts the live row.
- Minute-based candles line up on clean clock boundaries (a 5m candle always starts at :00, :05, :10 …). Hour-based candles are anchored to the 09:15 market open, so the first 1-hour candle always runs 09:15–10:15.
- The table shows the current trading session only — it does not carry candles over from a previous day.
- You can click-and-drag to select a block of cells, then press Ctrl+C (Cmd+C on Mac) to copy them — they paste cleanly into Excel.
- Drag any column's header edge to resize it, or use the Columns panel in the toolbar to hide columns and reorder them; your layout is remembered for your account and restored next time you log in.

> **Note:** The table is deliberately honest about missing data — if an instrument has no trade in a given candle, its cells show "—" rather than borrowing a number from somewhere else. The one documented exception: if a Spot candle is ever missing, the table uses the Future's candle for that row only.

## 6 — Table Columns

### 6.1 How the table is organised

The table has 31 data columns arranged in 7 groups, plus one reserved blank spacer column between Future and Spot for visual separation (it never carries data). Reading left to right: Date & Time (frozen so it never scrolls out of view), six columns for the Call, six for the Put, the single Ranking column, six for the Future, the spacer, six for the Spot, and finally the five indicator columns.

Notation used below: O = Open (first price of the candle), H = High (highest price), L = Low (lowest), C = Close (last price). "Premium" means the price of the option itself. Click any column name to expand its full explanation.

### 6.2 Column reference

#### Date & Time  _(Neutral)_

**What it is:** The starting time of the candle, in Indian Standard Time, 12-hour format with AM/PM (e.g. "15 Jul, 10:35 AM"). Frozen on the left so it stays visible while you scroll sideways.

**How to read it:** Tells you exactly which slice of the trading day the row describes. On a 5m timeframe, "10:35 AM" covers 10:35:00 to 10:39:59.

#### Call — Open / High / Low / Close  _(Call side)_

**What it is:** The traded price (premium) of your selected Call option during that candle — where it started, the highest and lowest it reached, and where it ended. These are the option's own prices, never the index level.

**How to read it:** A rising Call Close usually means the market is moving up. "—" means no Call trade arrived in that candle.

#### Call MMA  _(Call side)_

**Formula:**

```
MMA = (Open + High + Low − Close) ÷ 4

Example: O=70.70, H=76.75, L=70.15, C=75.20
MMA = (70.70 + 76.75 + 70.15 − 75.20) ÷ 4 = 35.60
```

**What it is:** A per-candle strength number for the Call, calculated from that candle's own four prices exactly as specified: add Open, High and Low, subtract Close, divide by four.

**How to read it:** Not read on its own — its job is to be compared against the Put MMA in the Ranking column. Because Close is subtracted, the value is roughly half the option's price — that is expected, not an error.

#### Call TLA  _(Call side)_

**Formula:**

```
TLA = (2 × MMA) − High

Example: MMA = 35.60, High = 76.75
TLA = (2 × 35.60) − 76.75 = −5.55
```

**What it is:** A follow-on value from the Call's MMA: double the MMA, minus the candle's High.

**How to read it:** TLA is often negative — that is normal and expected with the current MMA formula, not an error.

#### Put — Open / High / Low / Close  _(Put side)_

**What it is:** The same four prices for your selected Put option. Put columns are amber-tinted so you always know which side you're reading.

**How to read it:** A rising Put Close usually means the market is moving down. "—" means no Put trade in that candle.

#### Put MMA  _(Put side)_

**Formula:**

```
MMA = (Open + High + Low − Close) ÷ 4

Example: O=73.30, H=74.40, L=70.05, C=71.20
MMA = (73.30 + 74.40 + 70.05 − 71.20) ÷ 4 = 36.64
```

**What it is:** The same MMA formula, applied to the Put option's candle.

**How to read it:** Compared against the Call MMA in the Ranking column — whichever is bigger wins the candle for its side.

#### Put TLA  _(Put side)_

**Formula:**

```
TLA = (2 × MMA) − High

Example: MMA = 36.64, High = 74.40
TLA = (2 × 36.64) − 74.40 = −1.13
```

**What it is:** The same TLA formula, applied to the Put's MMA and High.

**How to read it:** Same reading as Call TLA — negative values are normal.

#### Ranking  _(Neutral)_

**Formula:**

```
Ranking = the HIGHER of (Call MMA, Put MMA)
If they are exactly equal, Call wins.
If only one side has data, that side wins outright.

Example: Call MMA = 35.60, Put MMA = 36.64
Ranking = 36.64 (Put wins)
```

**What it is:** The module's core output. For each candle it compares Call MMA against Put MMA and shows the winner's value — nothing else feeds into it, no weighting, no history.

**How to read it:** White background; a bold green "+" prefix means the value is higher than the previous candle's, a bold red "−" prefix means lower. If unchanged (or on the very first row), the text colour instead names the winner: blue = Call side, amber = Put side. The number shown is always the actual Ranking value, never a difference.

#### Future — Open / High / Low / Close  _(Neutral)_

**What it is:** The four prices of the NIFTY futures contract for that candle — an index-level number, not an option premium. The Future also feeds RSI, SMC and FIB.

**How to read it:** Shows the direction of the underlying market driving both your options. If no fresh price has arrived for more than 8 seconds, the live row shows "—" rather than repeating a stale price.

#### Future MMA / Future TLA  _(Neutral)_

**Formula:**

```
Same formulas as the option columns:
MMA = (O + H + L − C) ÷ 4    TLA = (2 × MMA) − High
```

**What it is:** The same MMA/TLA calculations applied to the Future's candle so all four instruments can be compared on the same basis.

**How to read it:** Context columns — they do not affect the Ranking.

#### Spot — Open / High / Low / Close  _(Neutral)_

**What it is:** The four prices of the NIFTY 50 cash index for that candle. The Spot also feeds the EMA indicator.

**How to read it:** Your baseline market level. If a Spot candle is ever missing, the table borrows the Future's candle for that row — the only place any substitution is allowed.

#### Spot MMA / Spot TLA  _(Neutral)_

**Formula:**

```
MMA = (O + H + L − C) ÷ 4    TLA = (2 × MMA) − High
```

**What it is:** The same MMA/TLA calculations applied to the Spot index candle.

**How to read it:** Context columns, same reading as the Future's MMA/TLA.

#### SMC (nearest key level)  _(Neutral)_

**Formula:**

```
Compares the Future price to four reference levels —
session High (SWH), session Low (SWL),
previous candle High (PDH), previous candle Low (PDL) —
and shows whichever is closest.
```

**What it is:** Answers, for each candle: which important price level is the market sitting nearest to right now? Shows the level's name and value, e.g. "SWH 24,474.30".

**How to read it:** Price reacting near a key high or low is more meaningful than movement in open space. "SWH …" means the market is pressing against the day's high; "SWL …" means it's near the day's low.

#### FIB (nearest Fibonacci level)  _(Neutral)_

**Formula:**

```
Level = High − (High − Low) × ratio
Ratios: 23.6%, 38.2%, 50%, 61.8%, 78.6%
(High/Low = the session's range so far)
```

**What it is:** Splits the day's price range into the five classic Fibonacci retracement levels and shows the one the Future price is currently closest to, e.g. "61.8% 24,411.55".

**How to read it:** Fibonacci levels are widely-watched turning-point zones — price often pauses or reverses near them.

#### RSI (14)  _(Neutral)_

**Formula:**

```
RSI = 100 − 100 ÷ (1 + RS)
RS = average gain ÷ average loss over the last 14 candles
(Wilder's smoothing — the industry-standard method)
```

**What it is:** Relative Strength Index — a momentum gauge from 0 to 100, calculated on the Future's closing prices. Needs 14 candles of history before it can show its first value.

**How to read it:** Above 70 = overbought (the rise may be tiring); below 30 = oversold (the fall may be tiring); around 50 = neutral.

#### EMA  _(Neutral)_

**Formula:**

```
Shows the result of comparing EMA20 to EMA200 of the Spot index (see section 8).
```

**What it is:** This column does not show a raw moving-average number. It shows a signal — CALL, PUT or NEUTRAL — describing whether the Spot index's short-term trend (EMA20) is currently above or below its long-term trend (EMA200). See section 8 for the full logic.

**How to read it:** "CALL (+1)" = short-term trend above long-term (bullish bias). "PUT (-1)" = below (bearish bias). "NEUTRAL (0)" = equal or not yet available.

#### VWAP  _(Neutral)_

**Formula:**

```
VWAP = Σ(Typical Price × Volume) ÷ ΣVolume, since the session start.
Typical Price = (High + Low + Close) ÷ 3
```

**What it is:** The true volume-weighted average price the Future contract has traded at since the market opened today, recalculated every candle.

**How to read it:** Future above VWAP = the market is trading above its volume-weighted average for the day (buyers in charge); below VWAP = below average (sellers in charge). Shows "VWAP Not Available" until the first traded volume of the session is recorded — this is expected at the very start of a session, not an error.

## 7 — Indicators

Module 1 shows five indicator columns: SMC, FIB, RSI, EMA and VWAP. Each is explained below in full — what it's for, the exact logic behind it, and how it behaves on screen today.

### 7.1 SMC

- **Purpose:** Tells you, for every candle, which important reference price level the market is currently closest to.
- **Business logic:** Four candidate levels are always tracked: the session's High and Low so far (SWH / SWL), and the previous candle's High and Low (PDH / PDL). Whichever of the four is numerically closest to the current price is shown.
- **Formula:** distance = |candidate level − current price| for each of SWH, SWL, PDH, PDL; the smallest distance wins.
- **Output:** A short label plus the level's value, e.g. "SWH 24,474.30" or "PDL 24,401.10".
- **Example:** Session High = 24,480, Session Low = 24,390, price = 24,472 → closest level is SWH, so the cell shows "SWH 24,480.00".
- **Display rules:** Plain text, no colour coding. Recalculated on every candle, live and historical.
- **Current UI behaviour:** Available on every timeframe from the first candle of the session onward (the very first candle uses its own high/low as the previous-candle reference, since there is no earlier candle yet).

> **Note:** SMC here refers specifically to this nearest-reference-level indicator. It does not currently include structure concepts such as Break of Structure, Change of Character, Fair Value Gaps, Order Blocks, Liquidity Sweeps, or Premium/Discount zones.

### 7.2 Fibonacci (FIB)

- **Purpose:** Shows which classic Fibonacci retracement level the market is currently sitting closest to.
- **Business logic:** The day's trading range (session High to session Low) is split into five widely-watched retracement levels; the one nearest to the current price is displayed.
- **Formula:** Level = High − (High − Low) × ratio, for ratios 23.6%, 38.2%, 50%, 61.8%, 78.6%.
- **Output:** A percentage label plus the level's value, e.g. "61.8% 24,411.55".
- **Example:** High = 24,500, Low = 24,300 → the 61.8% level = 24,500 − (200 × 0.618) = 24,376.40.
- **Display rules:** Plain text, no colour coding.
- **Current UI behaviour:** Recalculated every candle from the Future's session range; shows "—" only if the session hasn't yet established a High/Low range.

### 7.3 RSI

- **Purpose:** A momentum gauge that shows whether the market has been rising or falling too quickly to be sustained.
- **Business logic:** Uses Wilder's smoothing method (the industry-standard version of RSI), calculated from the Future contract's closing prices — never the option premiums.
- **Formula:** RSI = 100 − 100 ÷ (1 + RS), where RS = average gain ÷ average loss over the last 14 candles.
- **Output:** A number from 0 to 100.
- **Example:** Average gain 12, average loss 4 → RS = 3 → RSI = 100 − 100/4 = 75 (overbought territory).
- **Display rules:** Shown as a whole number; plain text, no colour coding.
- **Current UI behaviour:** Needs 14 candles of Future price history before it can show a value — earlier rows show "—" by design, not as an error.

### 7.4 EMA

- **Purpose:** Tells you whether the Spot index's short-term trend is currently running above or below its long-term trend.
- **Business logic:** Two Exponential Moving Averages of the Spot index are tracked behind the scenes: a 20-candle EMA (EMA20, the short-term trend) and a 200-candle EMA (EMA200, the long-term trend). Only the comparison between them is shown in the table — the two underlying numbers are not displayed as separate columns.
- **Formula:** EMA20 and EMA200 are each calculated as: EMA = (Close × k) + (previous EMA × (1 − k)), with k = 2 ÷ 21 for EMA20 and k = 2 ÷ 201 for EMA200, each seeded from a simple average of its first candles.
- **Comparison logic:** IF EMA20 > EMA200 → display "CALL (+1)". IF EMA20 < EMA200 → display "PUT (-1)". ELSE (equal, or either value not yet available) → display "NEUTRAL (0)".
- **Output:** One of exactly three labels: "CALL (+1)", "PUT (-1)", or "NEUTRAL (0)". No raw EMA price is shown in this column.
- **Example:** EMA20 = 24,410, EMA200 = 24,380 → EMA20 is above EMA200 → the cell shows "CALL (+1)".
- **Display rules:** Plain text label, no colour coding beyond the text itself.
- **Current UI behaviour:** EMA20 needs 20 candles of Spot history and EMA200 needs 200 before each can produce a value; the column shows "—" until both are ready. Prior-session candles are used automatically to "warm up" this history where possible so a value is available as early as possible in the trading day.

> **Note:** Only the comparison result (CALL / PUT / NEUTRAL) is displayed in the Indicator column — the EMA20 and EMA200 numbers themselves, and a set of related internal scoring/rating values, are calculated behind the scenes but are not shown as columns on screen or in the Excel export.

### 7.5 VWAP

- **Purpose:** Shows the true volume-weighted average price the market has traded at since today's session opened — a common reference for whether the current price is "expensive" or "cheap" relative to the day so far.
- **Business logic:** Calculated from the NIFTY Future contract's own traded volume (the Spot index has no traded volume of its own to weight by, so it is never used for VWAP).
- **Formula:** VWAP = Σ(Typical Price × Volume) ÷ ΣVolume, accumulated since the session start. Typical Price = (High + Low + Close) ÷ 3.
- **Volume requirement:** VWAP is a true volume-weighted calculation — it requires real traded volume data to produce a value. It resets to zero every time the table is (re)started.
- **Output:** A whole-number price, or the literal text "VWAP Not Available".
- **"VWAP Not Available" behaviour:** Shown whenever no traded volume has been recorded yet for the session — typically only for the first few moments right after the table starts. As soon as the first volume is recorded, VWAP begins showing a real value and keeps accumulating from there.
- **Display rules:** Plain text, no colour coding.
- **Current UI behaviour:** Updates on every live tick as new volume is recorded for the forming candle, and on every completed candle thereafter.

## 8 — Calculations

A consolidated reference of every formula used in the table (full detail for each is in sections 6 and 7).

| Calculation | Formula |
|---|---|
| MMA | (Open + High + Low − Close) ÷ 4 |
| TLA | (2 × MMA) − High |
| Ranking | Higher of Call MMA / Put MMA — ties favour Call |
| RSI (14) | 100 − 100 ÷ (1 + average gain ÷ average loss), Wilder's smoothing |
| EMA20 / EMA200 | (Close × k) + (previous EMA × (1 − k)); k = 2/21 for EMA20, 2/201 for EMA200 |
| EMA signal | EMA20 > EMA200 → CALL (+1); EMA20 < EMA200 → PUT (-1); equal/unavailable → NEUTRAL (0) |
| VWAP | Σ(Typical Price × Volume) ÷ ΣVolume since session start; Typical Price = (High+Low+Close)÷3 |
| Fibonacci levels | High − (High − Low) × ratio, for 23.6% / 38.2% / 50% / 61.8% / 78.6% |
| SMC nearest level | Nearest of Session High, Session Low, Previous-candle High, Previous-candle Low |

> **Note:** Every calculation always uses full-precision values internally — only the on-screen display is rounded (two decimals for option-side numbers, whole numbers for index-level numbers).

## 9 — Excel Export

- Download Excel (in the toolbar) exports the table exactly as it currently looks — same columns, same order, same values, same hidden columns excluded. It's disabled until at least one row of data exists.
- The file is automatically named after your symbol, timeframe and the trading date, e.g. Module1_NIFTY_5Min_2026-07-15.xlsx.
- An automatic export also happens once per trading day, shortly after the market closes (15:45 IST) — so you always have an end-of-day copy even if you forget to download manually. It only runs once per day, even if you reload the page after it's already happened.

## 10 — Live Updates

1. The broker sends a price update every time any of your four instruments trades — during busy periods that can be several hundred updates per minute.
2. These updates are folded into candles for all twelve timeframes at once, so switching timeframe is instant.
3. The bottom row of your table (the live candle) refreshes about twice per second: its High creeps up as new highs print, its Low creeps down, and its Close is always the latest price.
4. When the candle's time window ends, that row freezes as history and a fresh live row starts. All formulas recompute for the new candle.

- Market hours: Monday–Friday, 09:00–15:45 IST. The table always starts from the 09:15 session open.
- The live feed only starts after you connect your broker — the system never connects on its own.
- History shown is for the current trading session only.

## 11 — Market Status & Messages

| Term | Meaning |
|---|---|
| **Live (green)** | Everything is working — prices are updating normally. |
| **Connecting…** | The screen is establishing the connection to the market feed. Wait a moment. |
| **Market Closed** | It's outside trading hours (Mon–Fri 09:00–15:45 IST). Nothing to do — come back when the market opens. |
| **Authentication Required** | The broker connection is not active. Connect with your broker credentials (section 2.2). |
| **Reconnecting…** | The broker feed dropped and the system is retrying automatically (up to 5 attempts). Usually resolves within a minute. |
| **Broker Disconnected** | Automatic reconnection gave up. Press Retry; if that fails, connect to the broker again. |
| **Broker Session Expired** | The broker ended the session (for example, logged in elsewhere). A fresh broker connection is required. |
| **API Error** | A data request failed. Press Retry — your selection is kept, only the data is re-fetched. |
| **Connection Lost** | Your internet connection to the server dropped. The screen reconnects automatically and re-joins all live feeds once your network returns. |
| **Feed interrupted** | A brief banner shown above the table if the live feed hiccups mid-session while the table stays visible; it clears itself once the feed recovers. |

## 12 — Troubleshooting

| Term | Meaning |
|---|---|
| **The strike dropdown is empty** | Strike lists depend on the live price cache for that symbol. If it's temporarily empty, wait a few seconds and reselect the expiry, or check that your broker connection is Live. |
| **Call or Put cells all show "—"** | No trade has occurred yet for that option since you started the table. This clears itself as soon as the first trade prints — it is never filled in with another instrument's price. |
| **EMA shows "—" for a long time** | EMA20 needs 20 candles and EMA200 needs 200 candles of Spot history before either can produce a value. On slower timeframes (like 1h or above) this can take a while within a single session, even though prior-session history is used to help wherever possible. |
| **VWAP shows "VWAP Not Available"** | No traded volume has been recorded yet for the session. This normally clears within moments of the table starting. |
| **The table is empty after selecting everything** | Confirm the status light isn't showing an error (section 11) — an incomplete broker connection or a closed market will prevent the table from starting even with a full selection. |
| **My column layout reset** | Your hidden/reordered columns are saved to your account. If you're on a different account or a different browser profile, your saved layout won't carry over. |
| **The Download Excel button is greyed out** | There's no data yet to export. Wait for at least one row to appear in the table. |

## 13 — FAQ

**Q: Does Module 1 place trades?**

A: No. It is a read-only analysis screen — it never places, modifies or cancels any order.

**Q: Why is TLA often a negative number?**

A: TLA is derived from MMA (which itself subtracts the Close), so a negative TLA is mathematically normal with the current formula — not an error.

**Q: On a tie, why does Call win the Ranking?**

A: That's the specified rule: if Call MMA and Put MMA are exactly equal, Call is shown as the winner.

**Q: Can I watch a Call-only or Put-only table?**

A: Not currently from the screen — Module 1 always watches both sides of your chosen strike together.

**Q: Can I look at a custom date range instead of today?**

A: Not currently available from the screen — the table always shows the current trading session.

**Q: Is the data real-time?**

A: Yes — prices come from a live broker feed and the visible candle refreshes roughly twice a second while the market is open.

**Q: Why do option prices show two decimals but the Future/Spot show whole numbers?**

A: Option premiums move in small ticks where the decimals matter; index-level prices are shown rounded for readability. Full precision is always used in the underlying calculations either way.

**Q: Does the EMA column show me a moving average price?**

A: No — it shows only the CALL / PUT / NEUTRAL result of comparing the short-term and long-term Spot trend to each other (see section 7.4). The underlying numbers are not displayed.

---

<a id="module2"></a>

# 📘 Module 2

_Coming soon_ — **Coming soon**

## Module 2 documentation

> **Note:** Coming Soon — Module 2 documentation has not been written yet.

---

<a id="app-details"></a>

# ⚙ Application Details

_For developers — architecture & implementation_

## 1 — System Architecture

| Layer | Technology |
|---|---|
| Frontend | React 19 + TypeScript, Vite, Zustand, TanStack React Query, Socket.IO client, xlsx |
| Backend | Node.js + Express + TypeScript, Socket.IO server, Mongoose, ioredis/Upstash REST, ws (raw broker WebSocket) |
| Database | MongoDB — FuturesOHLC (candles), PivotLevels (pivot cache), User, Watchlist |
| Cache | Redis — Upstash REST, or ioredis, or an in-process MockRedis fallback if neither is reachable |
| Broker (Module 1) | Zebu (MYNT) — REST QuickAuth login, raw WebSocket (Noren protocol) tick feed |
| Realtime transport | Socket.IO, JWT-authenticated, backend ↔ frontend |

Monorepo layout: apps/backend, apps/frontend, packages/shared (Zod schemas/types shared by both), managed as npm workspaces. docker-compose.yml provisions MongoDB 7.0 and Redis 7.2 containers alongside the two app containers.

_Data flow (summary)_

```
Zebu broker (WebSocket, Noren protocol)
  -> zebuMarketDataClient.ts -> dataFeed.ts (processIncomingTick)
       -> redisWriteBuffer.ts (in-memory mirror + throttled Redis persistence)
       -> module1OiService.ts (per-second OI matrix, in-memory only)
       -> ohlcAggregator.ts (12 simultaneous timeframe candles)
            -> in-memory finalized-candle cache (400/symbol/timeframe cap)
            -> batched MongoDB bulkWrite (FuturesOHLC, 45-day TTL)
  -> socketService.ts (tick / market_ready / latest-oi / indicators / pivots / broker_status)
  -> frontend useSocket.ts -> useStore (global price/OI cache)
       -> modules/dashboard/index.tsx (row builder)
  -> Worksheet.tsx (renders DashboardRow[]) -> excelExport.ts
```

> **Note:** Two independent pivot/indicator systems exist. Frontend: apps/frontend/src/calc/index.ts's pivotForBar computes PP/R1-R3/S1-S3 per row from that row's own Future OHLC bar (4-Bar or Classic method, toggled in the InfoBar) — feeds the worksheet's hidden pivot columns. Backend: apps/backend/src/services/pivotService.ts + utils/pivotEngine.ts recompute Classic/Camarilla/Fibonacci pivots on every finalized candle for every symbol/timeframe, persist to MongoDB, and serve them via GET /api/market/pivots/:symbol/:tf and a pivots Socket.IO event — this entire subsystem, plus GET /module1/indicators/:symbol and the indicators event, is implemented but never invoked by the current frontend (no UI code calls setModule1IndicatorRoom or fetches /module1/indicators).

## 2 — Frontend Architecture

### 2.1 Component tree

```
App.tsx
  Auth.tsx                      (/login — app-level sign in, optional OTP step)
  ModuleDashboardLayout          (socket init happens here, not at App root)
    ModuleTopBar / ModuleSidebar
    ModuleSelection.tsx           (/dashboard, /dashboard/home)
    ModuleWorkspace.tsx            (/dashboard/module-1, /dashboard/module-2)
      Module1LoginPanel.tsx OR Module1.tsx -> modules/dashboard/index.tsx (Dashboard)
        InfoBar / ConfigRow.tsx / TimeframeRow.tsx / Worksheet.tsx / StatusPanel
      Module2LoginPanel.tsx OR Module2Tabs (Module2.tsx / Module2Live.tsx)
    DocsPage                      (/dashboard/docs)
```

Module1.tsx is a 5-line wrapper that renders Dashboard from modules/dashboard/index.tsx — that file is the actual Module 1 orchestrator (toolbar, status handling, row-building effects).

### 2.2 State management

| Store | File | Holds |
|---|---|---|
| Global app store | store/useStore.ts | App auth (user, accessToken), module tokens (module1Token/module2Token, sessionStorage-persisted), live price cache, OI metrics, marketDataReady flag, Module 2 tracker session |
| Module 1 dashboard store | modules/dashboard/store.ts | Config selection chain, FeedStatus, rows: DashboardRow[], hiddenCols/colOrder (localStorage, per-user scoped), pivotMethod |

Both are Zustand stores. React Query is used only for expiry/strike lookups (staleTime: Infinity — fetched once per unique key) and for /api/market/status and /api/module/status polling (refetchInterval 15000ms / 10000ms respectively, in ModuleDashboardLayout).

### 2.3 Calculation engine

apps/frontend/src/calc/index.ts is a pure TypeScript module (no React imports) exporting: OHLCBar, DashboardRow (the row model), mmaBar/tlaFromMMA, computeRanking, computeEMASeries, computeVWAPSeries, computeRsiSeries, fibLevels/nearestFibLabel, smcNearest, compareScore/totalScoreFromParts/ratingFromTotalScore/signalFromRating, pivotForBar/clientPivot4Bar/classicPivot. Covered by apps/frontend/src/calc/index.test.ts.

### 2.4 Row builder (modules/dashboard/index.tsx)

- Effect 1 — fires on any selection change ([isGenerated, instrument, timeframe, customRange, reloadKey, generateKey, expiryDate, callStrike, putStrike, type]): checks /api/market/status, fetches Future/CE/PE/Spot OHLC in parallel plus a 200-bar Spot warm-up series, builds every historical row synchronously, seeds EMA/EMA200/VWAP continuation state (prevEmaRef, prevEma200Ref, vwapStateRef) and session high/low (swHighRef/swLowRef). reloadKey (useDashStore) replaces the old local retryKey state — it's bumped by the manual Retry button, by broker_status:"live" socket events while stuck in an error state, and by a periodic auto-retry (Effect 1b) so recovery never requires a manual refresh.
- Effect 1b — automatic recovery: while feedStatus is api-error/auth-error/no-network it bumps reloadKey every 5s, and every 60s while market-closed, so a stale point-in-time check or a tab left open across the market-open transition self-heals without user interaction.
- Effect 2 — a 500ms setInterval that builds/updates the live row: reads prices from useStore, polls GET /api/market/futures/:symbol?timeframe=... for the backend's authoritative running Future volume (used for live VWAP), finalizes the previous live bar into the running EMA/VWAP/RSI state when the timeframe boundary rolls over, and calls appendRow/updateLatestRow.
- Effect 3 — a 60s setInterval that triggers the automatic end-of-day Excel export once IST time passes 15:45 on a weekday, deduped via a per-user, per-day localStorage flag.
- FRESH_TTL_MS = 8000 — Future/Spot prices older than 8s are rendered as a missing bar (MISSING_BAR) rather than re-stamped, though the raw LTP still feeds ranking/SMC/Fibonacci.
- MISSING_BAR sentinel: {o,h,l,c: NaN} — propagates cleanly through mmaBar/tlaFromMMA without polluting neighbouring values; p0() renders NaN as "—".

### 2.5 UI controls present in code but hidden

> **⚠ Warning:** The Option Type selector (Call/Put/Call+Put), the Generate and Reset buttons, the config-collapse arrow button, and the Custom timeframe pill (plus its entire date-range panel) are all implemented in ConfigRow.tsx / TimeframeRow.tsx but wrapped in style={{display:"none"}} per an explicit "hidden per client request" code comment. The store logic (setType, generate, reset, setCustomRange) remains fully wired — re-exposing any of these is a pure UI change, not new development. The app is functionally locked to type="Call+Put" and auto-generate as a result.

## 3 — Backend Architecture

### 3.1 Folder structure (apps/backend/src)

| Folder | Contents |
|---|---|
| controllers/ | market.ts, brokerAuth.ts, zebuOAuth.ts, auth.ts, module2*.ts, tracker.ts |
| routes/ | market.ts, auth.ts, module2.ts, tracker.ts |
| services/ | dataFeed.ts, zebuMarketDataClient.ts, ohlcAggregator.ts, module1OiService.ts, pivotService.ts, redisWriteBuffer.ts, socketService.ts, instrumentTokenService.ts, zebuOAuthService.ts, monitoringService.ts, plus Module 2-only services (marketDataPipelineService.ts, minuteAggregationService.ts, candleHistoryService.ts, candleArchiveService.ts, subscriptionService.ts, etc.) |
| models/ + schemas/ | FuturesOHLC, PivotLevels, User, Watchlist, SpotTicks (Mongoose models + Zod-adjacent schema definitions) |
| middleware/ | auth.ts (JWT + blacklist check) |
| utils/ | token.ts (JWT issuance/secret resolution), pivotEngine.ts (pivot formulas), startupCheck.ts, fixDb.ts |
| config/ | db.ts (Mongo connection), redis.ts (3-tier Redis client resolution) |

### 3.2 Module 1 vs Module 2 services — do not conflate

> **⚠ Warning:** marketDataPipelineService.ts, minuteAggregationService.ts, marketDataSessionService.ts, marketDataWebSocketService.ts, marketDataCacheService.ts, marketBroadcastService.ts, marketDataEvents.ts, candleHistoryService.ts, candleArchiveService.ts, subscriptionService.ts, subscriptionSyncService.ts, instrumentService.ts, instrumentValidation.ts, redisService.ts, and cacheStore.ts are all Module 2 (Symphony XTS/Aetram) infrastructure — verifiable from their own doc-comments ("Module 2 Redis Connection Manager", "Symphony XTS / AETRAM"). Module 1's actual pipeline is dataFeed.ts, zebuMarketDataClient.ts, ohlcAggregator.ts, redisWriteBuffer.ts, module1OiService.ts, pivotService.ts, instrumentTokenService.ts, socketService.ts (shared with Module 2, but Module 1-relevant events are documented in section 9).

### 3.3 Startup / shutdown (server.ts)

- runStartupCheck() runs first: validates JWT_SECRET, JWT_REFRESH_SECRET, MONGODB_URI, FRONTEND_URL against a fixed insecure-defaults list; exits the process (process.exit(1)) in production if any are missing/insecure, only warns in development.
- No broker authentication happens at server startup — deliberately removed. Both Module 1's Zebu feed and Module 2's Aetram feed only start in response to their respective POST /auth/module{1,2}-broker-login calls.
- helmet() and cors({origin: FRONTEND_URL || "*", credentials:true}) applied server-wide. Global rate limiter: 200 requests/15min on all /api/* routes.
- GET /health folds in monitoringService.getMonitoringStatus() plus a throttled (max once/60s) MongoDB/Redis connectivity check.
- Graceful shutdown (SIGTERM/SIGINT, 15s force-kill timeout) calls stopDataFeed() and stopMonitoringLoop().

## 4 — Database (MongoDB)

| Collection | Key fields | Indexes |
|---|---|---|
| FuturesOHLC | symbol, timeframe, bar_open/high/low/close, bar_time, volume | Unique compound {symbol,timeframe,bar_time}; TTL on bar_time, 45 days |
| PivotLevels | symbol, date, timeframe (enum: 1m\|3m\|5m\|custom only), method (classic\|camarilla\|fibonacci), pivot, r1-r4, s1-s4, computed_at | Compound {symbol,timeframe,computed_at desc}; no TTL — accumulates indefinitely |
| User | username (unique), password (bcrypt cost 12), name, status (active\|inactive) | username indexed |
| Watchlist | user_id (ref User), symbols_json, column_prefs_json | user_id indexed |
| SpotTicks | symbol, ltp, timestamp, volume | TTL on timestamp, 24h — defined but no code path writes to it (unused model) |

> **⚠ Warning:** PivotLevels.timeframe only allows 1m/3m/5m/custom, but ohlcAggregator.ts finalizes candles for 12 timeframes. A finalized 15m/30m/45m/2h/3h/4h candle's pivot recalculation silently fails Mongoose validation on PivotLevelsModel.create — the error is swallowed by pivotService.ts's try/catch, so pivots still compute correctly and populate the in-memory cache, they're just never persisted to Mongo for those timeframes.

One-time startup migration (ensureUniqueCandleIndex): deduplicates any pre-existing (symbol,timeframe,bar_time) collisions in FuturesOHLC (keeping the most recently-written document by ObjectId order) before enforcing the unique index — must run after Mongo connects and before live ticks start persisting.

## 5 — Redis / Caching Strategy

config/redis.ts resolves a three-tier client behind a Proxy so every call site sees one dynamic reference regardless of backend: Upstash REST client (if UPSTASH_REDIS_REST_URL/TOKEN set) -> standard ioredis (REDIS_URL, default redis://127.0.0.1:6379) -> in-process MockRedis (Map-backed, setTimeout-based expiry) if both fail.

- **In-process mirror:** redisWriteBuffer.ts keeps an in-process "mirror" Map that is the authoritative live-value store. readLive() is a zero-Redis-command hit in the common case.
- **What actually gets persisted:** Only 3 keys are ever durably written back to Redis: ltp:NIFTY-SPOT, ltp:NIFTY-FUT, oi:NIFTY-FUT — at most once per 60,000ms each (PERSIST_MIN_INTERVAL_MS), and only if the value changed. Purely for restart-warmup durability.
- **Flush cadence:** FLUSH_INTERVAL_MS = 500 — a setInterval drains the dirty map via one pipelined SETEX batch.
- **TTL:** MARKET_TTL_SECONDS = 90000 (25h) on every persisted key.
- **Negative caching:** Absent keys are cached as "confirmed absent" for 60,000ms (ABSENT_CACHE_MS) to avoid repeated GETs for missing keys.
- **Legacy key hygiene:** sweepLegacyMarketKeys() is a one-time startup pass that stamps a 25h TTL onto any legacy ltp:*/oi:* key written without one (guarded by a maint:ttl_sweep_done marker, re-runs after 7 days).
- **Other Redis uses:** JWT blacklist (blacklist:<token>, TTL = token's remaining lifetime), custom-timeframe config (config:custom_timeframe, no TTL — durable), persisted broker session (module1:broker-session, 8h TTL).

> **Note:** Documented worst-case steady-state write load: about 4 keys/minute during market hours.

## 6 — Authentication

### 6.1 Application-level auth (controllers/auth.ts)

- Two parallel credential sources: env-var (APP_LOGIN_USERNAME/APP_LOGIN_PASSWORD, plaintext compare, synthetic user id __app_env_user__) takes priority; otherwise MongoDB User lookup + bcrypt.compare, falling back to an in-memory guest user (username "guest") if MongoDB is unreachable.
- Optional OTP gate: APP_OTP_ENABLED=true + APP_LOGIN_OTP=<code> server-side, VITE_APP_OTP_ENABLED=true client-side. When enabled, /auth/login returns {otpRequired:true, loginToken} (5-minute JWT, type:"otp-pending") instead of a session; POST /auth/verify-otp {loginToken, otp} exchanges it for the real session.
- Registration (POST /auth/register) is disabled (403) whenever env-var auth mode is active.

> **⚠ Warning:** Inconsistency: auth.ts's OTP-pending token signing (lines ~67,114,160) reads process.env.JWT_SECRET directly with its own inline insecure-placeholder fallback string, bypassing utils/token.ts's resolveSecret() production-fatal check. In practice runStartupCheck() would already have exited the process if JWT_SECRET were unset in production, so this is latent rather than currently exploitable, but the two code paths are inconsistent and worth unifying.

### 6.2 Token issuance (utils/token.ts)

| Token | Expiry | Signing |
|---|---|---|
| accessToken | 8h | jwt.sign({userId}, JWT_SECRET) |
| refreshToken | 7d | jwt.sign({userId}, JWT_REFRESH_SECRET), httpOnly + sameSite:strict cookie |
| moduleToken (module1) | 8h | jwt.sign({moduleId:"module1", userId, type:"module-access"}, JWT_SECRET) |
| loginToken (OTP-pending) | 5min | jwt.sign({sub, type:"otp-pending", username, name}, JWT_SECRET) |

resolveSecret(envKey, label) rejects a fixed list of insecure placeholder strings. If insecure/unset and NODE_ENV==="production", it throws fatally. In development it falls back to a deterministic dev-only-<envkey>-not-for-production string so tokens survive dev-server restarts.

### 6.3 authenticate middleware (middleware/auth.ts)

Two-tier revocation check to minimize per-request Redis load: (1) an in-memory revokedTokens: Map<token, revokedUntilMs> checked first, zero I/O, populated synchronously on logout within the same process; (2) a clearedTokens: Set<token> negative-cache — once a token is checked against Redis and found not blacklisted, it's never re-checked for the life of that Set (capped at 5000 entries, cleared entirely once exceeded). Only on first sighting does it hit redis.get("blacklist:<token>"). A Redis error is swallowed (with a warning) in development but rethrown in production.

> **Note:** The negative-cache tradeoff means a token blacklisted by a different process (e.g. after a restart, or in a multi-instance deployment) is only caught if this process hadn't already cached it as "cleared" — explicitly accepted in-code as fine for a single-instance deployment.

### 6.4 Module 1 broker login (controllers/brokerAuth.ts)

1. Validate userId + password (required); factor2 optional.
2. Hash credentials for Zebu QuickAuth: pwd = SHA256(password); appkey = SHA256("${userId}|${MOD1_API_KEY}") — this exact ordering is required, a different common Zebu-integration formula is explicitly wrong per an in-code comment.
3. POST jData=<JSON> (form-encoded, no jKey suffix, no encodeURIComponent) to Zebu's QuickAuth endpoint, 15000ms axios timeout.
4. HTTP failure -> 502; Zebu rejects (stat !== "Ok" or no susertoken) -> 401.
5. On success, asynchronously (not awaited) calls startDataFeedWithCredentials(userId, sessionToken) — the login HTTP response does not wait for the WebSocket to actually connect.
6. Issues moduleToken (see 6.2) using the strict JWT_SECRET from utils/token.ts (not auth.ts's loose inline-fallback pattern). Returns 200 {moduleToken, moduleId:"module1", userId}.

> **⚠ Warning:** A successful login response only proves Zebu accepted the credentials — it does not guarantee the WebSocket step (5) actually connected, since that call isn't awaited. A downstream failure surfaces later via broker-disconnected/api-error status, not via the login response itself.

### 6.5 Zebu OAuth callback (dormant)

GET /api/module1/zebu/oauth/callback and /status (controllers/zebuOAuth.ts) exist but are not part of the live login flow. The callback caches an authorization code in memory and requires a manual backend restart to exchange it — an operational procedure for a deployment mode where the backend authenticates using only .env credentials, not per-user login. zebuOAuthService.resolveZebuSessionToken()/getCachedZebuSessionToken() have no importers outside zebuOAuthService.ts/zebuOAuth.ts — confirmed dormant via repo-wide search.

### 6.6 Rate limiting

authRateLimiter: 15 requests/15min on /register, /login, /verify-otp, /module1-broker-login, /module2-broker-login, /module1-resume-session. Global limiter: 200 requests/15min on all /api/* routes (note: auth routes are mounted at both /auth and /api/auth — only the /api/auth mount is additionally covered by the global limiter).

## 7 — Session Management / Lifecycle

| Endpoint | Auth required? | Purpose |
|---|---|---|
| POST /auth/module1-broker-login | App JWT | Full credentialed Zebu login (section 6.4). Issues moduleToken. |
| POST /auth/module1-resume-session | App JWT, no broker credentials | Reconnects the backend's Zebu WebSocket from a Redis-persisted session (module1:broker-session, 8h TTL) without re-running QuickAuth. Returns "already-live" \| "resumed" \| "no-session". |
| POST /auth/logout | App JWT | Blacklists the JWT AND unconditionally calls stopDataFeed() — application logout always disconnects the Module 1 broker feed too. |

- **Frontend resume trigger:** ModuleWorkspace.tsx's useResumeModule1Session hook fires exactly once, only when module1Token was already present on the component's very first render (a genuinely restored session, e.g. page reload) — never for a token just set by a fresh login within the same mount.
- **"Switch credentials":** ModuleSelection.tsx:210-222 runs useStore.setState({ module1Token: null }) directly — this clears the in-memory Zustand state but does NOT call setModule1Token(null), so it does not remove the m1_token key from sessionStorage. Since the store's initial state only reads sessionStorage once at module load, a reload before completing a new login would resurface the old token.
- **No dedicated broker-only logout:** Confirmed by grep of routes/auth.ts and controllers/brokerAuth.ts — no endpoint disconnects Zebu without also blacklisting the app JWT via /auth/logout.
- **Session expiry detection:** zebuMarketDataClient.ts pattern-matches the Zebu WS connection-ack text (isSessionExpiredMessage: matches emsg/s against "session expired", "invalid session", "token expired", "susertoken", "not_ok", "login", "unauthorized", "invalid user") and invokes onSessionExpired() instead of the generic reconnect path.
- **Reconnect backoff:** handleFeedDisconnect (dataFeed.ts): delay = 4000 * 2^attempts (4s/8s/16s/32s/64s), MAX_RECONNECT_ATTEMPTS = 5. Refreshes NFO instrument tokens before each attempt. After exhausting attempts, clears stored credentials and broadcasts broker-disconnected.

## 8 — API Reference

### 8.1 Market data (routes/market.ts) — all require authenticate unless noted

- **`GET /api/watchlist`** — Per-user saved watchlist; in-memory fallback if Mongo down
  - Response: `{symbols, columnPrefs}`
- **`PUT /api/watchlist`** — Update watchlist
  - Params: `body: WatchlistSchema (zod)`
  - Response: `{message, symbols, columnPrefs}`
- **`GET /api/market/spot/:symbol`** — Latest cached spot price
  - Response: `{symbol, ltp, timestamp} or 404`
- **`GET /api/market/futures/:symbol`** — Latest price + forming candle (incl. running volume, used for live VWAP)
  - Params: `?timeframe (default 5m)`
  - Response: `{symbol, ltp, activeCandle}`
- **`GET /api/market/ohlc/:symbol/:tf`** — Session-scoped historical bars, 3-step fallback (section 9)
  - Params: `?limit (default 400)`
  - Response: `OhlcBar[]`
- **`GET /api/market/ohlc-history/:symbol/:tf`** — Arbitrary-range historical bars (custom timeframe mode)
  - Params: `?date= or ?from=&to=`
  - Response: `OhlcBar[]`
- **`GET /api/market/ohlc-warmup/:symbol/:tf`** — Bars strictly before today's session — EMA200 seed only
  - Params: `?count (default 200)`
  - Response: `OhlcBar[]`
- **`GET /api/market/pivots/:symbol/:tf`** — Backend pivot system — dormant for Module 1's own UI
  - Response: `{symbol, timeframe, classic, camarilla, fibonacci}`
- **`GET /api/market/option-chain/:index`** — Synthetic +/-5-strike chain around ATM
  - Response: `{index, spotPrice, atmStrike, strikes[]}`
- **`POST /api/market/custom-timeframe`** — Registers a custom aggregation timeframe
  - Params: `body {timeframe}`
  - Response: `{message, timeframe, minutes}`
- **`GET /api/market/status`** — Time-based market-hours check + live broker-connectivity flag
  - Response: `{status:"LIVE"|"CLOSED", zebuConnected}`
- **`GET /api/module/status`** — Coarse per-module connection status
  - Response: `{module1, module2}`
- **`GET /module1/indicators/:symbol`** — Dormant (section 1)
  - Params: `?timeframe, ?method`
  - Response: `Indicator object or 404`
- **`GET /module1/latest-oi`** — Current OI matrix row
  - Auth: none
  - Response: `OI snapshot`
- **`GET /module1/expiries/:symbol`** — Real NFO-master expiry list
  - Response: `{symbol, expiries:[{id, expiry}]}`
- **`GET /module1/strikes/:symbol/:expiryId`** — Real NFO-master strike list
  - Response: `{symbol, expiryId, strikes:[{value}]}`

### 8.2 Authentication (routes/auth.ts)

- **`POST /auth/register`** — Disabled (403) when env-var auth mode is active
- **`POST /auth/login`** — Rate-limited; may return {otpRequired, loginToken} instead of a session
- **`POST /auth/verify-otp`** — Exchanges {loginToken, otp} for a real session
- **`POST /auth/refresh`** — Cookie-based; rotates both tokens
- **`POST /auth/logout`** — Blacklists JWT + calls stopDataFeed()
  - Auth: App JWT
- **`GET /auth/me`** — Current user
  - Auth: App JWT
- **`POST /auth/module1-broker-login`** — Rate-limited; issues moduleToken (section 6.4)
- **`POST /auth/module1-resume-session`** — Rate-limited; no credentials required (section 7)
- **`POST /auth/module2-broker-login`** — Module 2 — not part of Module 1
- **`GET /api/module1/zebu/oauth/callback, /status`** — Dormant (section 6.5)

## 9 — WebSocket Lifecycle

### 9.1 Backend <-> Zebu broker (raw WebSocket, Noren protocol)

1. Open WS to Zebu's feed endpoint (ZEBU_WS_URL / CLIENT_API_URL).
2. Send {t:"c", uid, actid, susertoken, source} on open.
3. Wait for {t:"ck", s:"OK"} ack — subscription is NOT sent before this ack (sending early previously caused a live->reconnecting loop, fixed and documented in-code).
4. onConnected() fires only after the ack + subscribe send — this is what flips the frontend out of "connecting".
5. Ticks are deltas: only changed fields are sent. A lastKnownLtp map fills in the last-seen price so an OI-only delta still produces a usable tick rather than being dropped (a delta with no price ever seen for that symbol is dropped).
6. Runtime subscription: subscribeTokens() adds instruments to an already-open connection via a new {t:"t", k:...} frame without reconnecting; requests made before the initial ack queue in pendingExtra and flush right after.

Heartbeat: h message type is logged only, no explicit ping/pong handling beyond that. Per-minute stats logging ("Feed:STATS") every 60s: message count, tick count, instrument count, last tick.

### 9.2 Backend <-> Frontend (Socket.IO)

| Event | Direction | Notes |
|---|---|---|
| tick | server -> client | Raw LTP relay, to market:<symbol> room |
| market_ready | server -> client | Fires once, first valid NIFTY-FUT tick (ltp>0) this session; late joiners get an immediate replay |
| latest-oi | server -> client | Throttled to 250ms minimum interval (OI_EMIT_MIN_INTERVAL_MS) |
| indicators | server -> client | Throttled 500ms/room (INDICATOR_EVAL_MIN_INTERVAL_MS); dormant — no current UI joins this room |
| pivots | server -> client | Dormant, same reason |
| broker_status | server -> client | Carries moduleId so Module 1/2 status changes never overwrite each other |
| join:symbol / leave:symbol | client -> server | market:<symbol> room, raw tick relay |
| subscribe:options | client -> server | Resolves {instrument, expiry, callStrike, putStrike, type} to exact NFO tokens and runtime-subscribes them on the live broker connection |
| join:indicators / leave:indicators | client -> server | indicators:<symbol>:<tf>:<method> room; dormant |
| join:tracker / leave:tracker | client -> server | Module 2 option-tracker rooms |

Auth: socket.handshake.auth.token / query.token, verified via verifyAccessToken (the application JWT, not the module token); connection rejected if missing/invalid. Frontend client config: reconnectionAttempts:10, reconnectionDelay:3000ms (useSocket.ts) — layered on top of the backend's own broker-level reconnect (section 7).

> **Note:** resetMarketReady() clears the market_ready latch on every new broker connection so a reconnecting client doesn't get a false-positive replay from a stale previous session before real ticks arrive.

## 10 — Market Data Pipeline

### 10.1 OHLC aggregation (ohlcAggregator.ts)

- Every tick for a futures/spot/option symbol is aggregated into 12 timeframes simultaneously: 1m,2m,3m,5m,10m,15m,30m,45m,1h,2h,3h,4h.
- getBoundaryTime: timeframes < 60min align to fixed clock boundaries; >= 60min are explicitly anchored to 09:15 IST session open.
- A proactive setInterval every 1000ms force-finalizes any active candle whose boundary has passed even without a new tick (re-checks candle identity after the await to avoid a double-finalize race).
- finaliseCandle(): snapshots the candle, updates the in-memory finalizedCandlesCache[symbol][timeframe] (capped at 400 via .shift()), pushes onto persistQueue.
- drainPersistQueue(): a single serialized worker batches all queued candles into ONE FuturesOHLC.bulkWrite() upsert ({ordered:false}), keyed on (symbol, timeframe, bar_time); retries individual E11000 duplicate-key races. Prunes bars older than 45 days once per (symbol,timeframe) per session day. Fires onCandleFinalized serially per candle (triggers pivotService.recalculatePivots).
- This batching replaced a prior per-candle awaited-Mongo-op design that caused OOM incidents under tick bursts (per in-code reference to a prior validation report).

### 10.2 Historical read fallback (getOHLCBars, controllers/market.ts)

1. Query FuturesOHLC for {symbol, timeframe, bar_time >= sessionOpen}, sorted descending, deduped by exact bar_time, limited to fetchLimit (default 400), reversed to ascending.
2. If step 1 returned zero bars (empty collection OR a caught Mongo error) -> fall back to getCachedOHLCBars(symbol, tf, fetchLimit), the in-memory finalized-candle cache (also session-scoped via getTodaySessionOpenMs()).
3. Always additionally checks getActiveCandle(symbol, tf): seeds it as the sole element if bars is still empty, or appends it if newer than the last returned bar. Guarantees the matrix has at least the currently-forming candle even before any candle has closed this session.

### 10.3 Instrument tokens (instrumentTokenService.ts)

- Downloads Zebu's NFO_symbols.txt.zip on every broker login, cached CACHE_TTL_MS = 4h.
- Filters to NSE_INDEX_SYMBOLS = [NIFTY, BANKNIFTY, FINNIFTY, MIDCPNIFTY] x FUTIDX/OPTIDX only — BSE instruments (SENSEX, BANKEX) are not in this NSE-only master despite appearing in the frontend's static Symbol list.
- ATM seed priority: ltp:NIFTY-SPOT -> ltp:NIFTY-FUT (basis-adjusted proxy) -> hardcoded fallback. atmIsReliable flag distinguishes a real-price seed from the fallback.
- Strike radius: +/-1000 around ATM when the seed is reliable, widened to +/-5000 when it's a stale fallback.
- getAvailableExpiries(symbol) / getAvailableStrikes(symbol, expiryIso) power the Module 1 Expiry/Strike dropdown endpoints directly off cached NFO rows — no synthetic generation.
- resolveOptionInstrument() / recomputeOptionBandFromLivePrice() power on-demand/self-healing subscription (socketService.ts's subscribe:options handler, and dataFeed.ts's ATM self-heal on the first genuine live tick if it started from a stale seed).

### 10.4 module1OiService.ts — OI matrix

- Purely in-memory, tick-driven; not persisted to MongoDB (only a Redis-mirrored oi:NIFTY-FUT scalar for restart warm-up).
- createOrUpdateLatestRow buckets by whole second; c_tl/p_tl = sum of OI across all currently-tracked CE/PE strike symbols; c_mn/p_mn = running average; c_hig/c_low/p_hig/p_low = running max/min; c_buy/c_sell/p_buy/p_sell/f_buy/f_sell = positive/negative delta vs the previous row (change-in-OI, not real traded volume).
- Row history capped at 240 rows (per-second buckets -> a rolling ~4-minute window).
- callSignal threshold cascade (500-lot threshold) -> STRONG_BULL/MILD_BULL/STRONG_BEAR/MILD_BEAR/DIVERGENCE/NEUTRAL. putSignal is always the mechanical inverse via a fixed lookup table (PUT_INVERSE), never independently computed from put-side deltas.
- dataSource: "LIVE_MARKET_API"|"SIMULATOR" — "SIMULATOR" only means not currently broker-backed; values freeze at last-known rather than being replaced with generated numbers. No literal buildFallbackOiMetrics() function exists — the equivalent behavior is getLatestModule1OiMetrics() synthesizing an all-zero row via createOrUpdateLatestRow(new Date()) when nothing has arrived yet.
- resetModule1OiMaps() clears both OI maps + latestFuturesOi on every login/reconnect, specifically so stale option OI from an expired weekly series can never leak into a new session (a past incident froze OI at stale values from an expired contract).
- Option-side OI (CE/PE maps) is deliberately never warmed from Redis at startup — only latestFuturesOi is (from oi:NIFTY-FUT) — for the same stale-expired-contract reason.

### 10.5 Backend pivot service (pivotService.ts, utils/pivotEngine.ts)

| Method | Formula |
|---|---|
| Classic | P=(H+L+C)/3; R1=2P-L,S1=2P-H; R2=P+(H-L),S2=P-(H-L); R3=H+2(P-L),S3=L-2(H-P) |
| Camarilla | range=H-L; R4/S4=C+/-range*1.1/2; R3/S3=C+/-range*1.1/4; R2/S2=C+/-range*1.1/6; R1/S1=C+/-range*1.1/12 (no P value returned) |
| Fibonacci | P=(H+L+C)/3; R1/S1=P+/-0.382*range; R2/S2=P+/-0.618*range; R3/S3=P+/-1.0*range |

initPivotService() registers onCandleFinalized so every finalized candle (any timeframe, any symbol) triggers recalculatePivots(). getPivotLevels() resolves in 3 tiers: in-memory latestPivots cache -> latest PivotLevels Mongo document -> compute on the fly from the latest finalized FuturesOHLC candle's H/L/C (also persists/caches the result). A final fallback if even that candle doesn't exist: reads live cached LTP (hardcoded 22100 if unavailable) and synthesizes an artificial H/L/C as {currentPrice+50, currentPrice-50, currentPrice} — a genuine "never return null" synthetic fallback, not real historical-range-derived pivots.

getCallIndicator/getPutIndicator (pivotEngine.ts): divergence check first (div = |spot-ltp|/spot*100; if >0.5% -> DIVERGENCE_WARNING/SENTIMENT_ALERT, short-circuiting), otherwise a 6-branch cascade against P/R1/S1 (near-threshold bands R1*0.998/S1*1.002, equality tolerance |ltp-P|/P<0.001) producing one of 7 states per side. evaluateIndicators() ties hasDivergenceWarning to the same 0.5% threshold, so they're always in sync by construction.

## 11 — Environment Variables

### 11.1 Backend (apps/backend/.env.example)

| Variable | Purpose |
|---|---|
| NODE_ENV, PORT, FRONTEND_URL | App/runtime basics; FRONTEND_URL also drives CORS |
| JWT_SECRET, JWT_REFRESH_SECRET | Must be strong random secrets — app refuses to start in production with an insecure/placeholder value |
| MONGODB_URI | MongoDB connection string |
| UPSTASH_REDIS_REST_URL / _TOKEN (or REDIS_URL) | Redis backend — falls back to an in-process mock if neither reachable |
| RESEND_API_KEY, EMAIL_FROM | Transactional email (not part of Module 1's core flow) |
| ZEBU_USER_ID, ZEBU_API_KEY, ZEBU_VENDOR_CODE, ZEBU_TOTP_SECRET | Zebu broker credentials/config |
| ZEBU_NIFTY_FUT_TOKEN, ZEBU_NIFTY_SPOT_TOKEN | Stable instrument tokens |
| ZEBU_NIFTY_CE_TOKENS, ZEBU_NIFTY_PE_TOKENS | Fallback only — real tokens auto-downloaded from Zebu's NFO master on every login |
| APP_OTP_ENABLED, APP_LOGIN_OTP | App-level login OTP gate |
| APP_LOGIN_USERNAME, APP_LOGIN_PASSWORD | Fixed single-tenant login credentials, bypassing the MongoDB User collection |

### 11.2 Frontend (apps/frontend/.env)

| Variable | Purpose |
|---|---|
| VITE_API_URL | Backend REST base URL |
| VITE_SOCKET_URL | Backend Socket.IO URL (defaults to VITE_API_URL if unset) |
| VITE_APP_OTP_ENABLED | Must match the backend's APP_OTP_ENABLED for the OTP UI step to appear |

## 12 — Deployment

- docker-compose.yml provisions 4 services: mongodb (mongo:7.0-jammy), redis (redis:7.2-alpine), backend (apps/backend/Dockerfile), frontend (apps/frontend/Dockerfile).
- Backend scripts: npm run build (tsc), npm run start (node dist/server.js), npm run dev (ts-node-dev --respawn --transpile-only).
- Frontend scripts: npm run dev (vite), npm run build (tsc && vite build), npm run test (vitest run).
- render.yaml exists at repo root for Render.com deployment.
- Monorepo managed via npm workspaces (packages/*, apps/*); packages/shared holds Zod schemas/types consumed by both apps.

## 13 — Security

- JWT secrets: resolveSecret() refuses insecure/placeholder values in production (fatal exit via runStartupCheck at boot, and again defensively at first token operation).
- Refresh tokens: httpOnly, sameSite:"strict", secure (prod only) cookie, 7-day maxAge — never exposed to client-side JS.
- Logout blacklists the access token both durably (Redis, TTL = remaining token lifetime) and in-process (instant same-process revocation).
- helmet() applied server-wide; CORS restricted to FRONTEND_URL with credentials:true.
- Rate limiting: 15/15min on auth-sensitive routes, 200/15min global on /api/*.
- No user enumeration: inactive users get the same generic "Invalid username or password" message as a wrong password.
- Broker credentials (Zebu userId/password) are submitted directly to the backend per login — not stored client-side beyond the resulting moduleToken in sessionStorage.

> **⚠ Warning:** "Switch credentials" clears the module token from in-memory Zustand state only, not sessionStorage (section 7) — not a security hole (the JWT still must be accepted by the backend) but a real, observable session-state quirk worth fixing if it causes confusion.

## 14 — Performance Optimizations

### 14.1 Backend

- Batched bulkWrite candle persistence off the tick hot path (fixed a prior OOM-causing per-candle-awaited-write design).
- In-memory finalized-candle cache (400-entry cap per symbol/timeframe) serves normal reads without hitting MongoDB.
- In-process Redis mirror bounds Upstash's metered command usage — only 3 keys ever durably persisted, at most once/60s each.
- Negative caching (60s) of confirmed-absent Redis keys.
- latest-oi/indicators broadcasts throttled (250ms/500ms) rather than emitted on every single tick.
- monitoringService.getMonitoringStatus() reads memory-first (avoids ~100K Redis commands/month for data the tick pipeline already holds in-process).

### 14.2 Frontend

- getVisibleColumns/getCellValue are pure functions shared by the live table and Excel export — no duplicated formatting logic to drift out of sync.
- React Query staleTime: Infinity on expiry/strike lookups — fetched once per unique selection.
- Dev-only "frozen column" detector (Worksheet.tsx) — warns if any column (excluding datetime/smc/fib/vwap/ema) shows an identical value across every visible row, catching data-pipeline regressions before QA.
- table-layout:fixed with an explicit <colgroup> avoids column-width reflow as rows stream in.

### 14.3 EMA / VWAP warm-up pipeline

GET /api/market/ohlc-warmup/NIFTY-SPOT/:tf?count=200 fetches up to 200 candles strictly before today's session open, purely to seed EMA20/EMA200 continuation (prevEmaRef/prevEma200Ref) so a value can exist from the start of the trading session. This data is never turned into worksheet rows. VWAP has no warm-up — it is deliberately session-cumulative only, resetting to zero on every (re)generate, since it's a same-day reference by definition.

## 15 — Data Retention

| Data | Retention / TTL |
|---|---|
| FuturesOHLC candles | 45 days (bar_time TTL index) — widened from an original 25h specifically to support EMA200 warm-up on higher timeframes |
| In-memory finalized-candle cache | 400 entries per symbol/timeframe (not time-based) |
| Persisted Redis LTP/OI keys | 25h (MARKET_TTL_SECONDS) |
| JWT blacklist entries | Remaining lifetime of the blacklisted token |
| Persisted broker session (module1:broker-session) | 8h, matching moduleToken's lifetime |
| PivotLevels documents | No TTL — accumulates indefinitely |
| SpotTicks | 24h TTL defined, but the collection is unused (no writers) |
| Live worksheet display | Always session-scoped (today's 09:15 IST open onward) regardless of underlying storage retention |

## 16 — Known Limitations

- VWAP depends on a 500ms polling call to the backend's running-volume endpoint; if that call fails, VWAP silently keeps its last-known cumulative state rather than erroring.
- EMA200 needs 200 Spot closes; on coarser timeframes a single session may never accumulate that many candles even with warm-up, so EMA200 (and everything derived from it) can legitimately show "-" for extended periods.
- Hard broker + session dependency — no data without an active Zebu login; both the module JWT and the Redis-persisted broker session expire after 8h with no silent refresh.
- Several UI controls are implemented but hidden (Option Type selector, Generate/Reset, Custom timeframe) — see section 2.5.
- "Remember Credentials" checkbox on the Module 1 login form is a non-functional no-op.
- "Switch credentials" clears only the in-memory token, not sessionStorage (section 7/13).
- SMC is a simple nearest-reference-level indicator, not a Smart Money Concepts (BOS/CHoCH/FVG/Order Block/Liquidity/Premium-Discount) engine.
- The server-side pivot/indicator subsystem (pivotService.ts, /module1/indicators, indicators/pivots socket events) is fully built but never consumed by the current frontend.
- SpotTicks MongoDB model is defined but has no writers anywhere in the codebase.
- PivotLevels.timeframe enum (1m/3m/5m/custom) doesn't cover all 12 aggregated timeframes — pivot persistence silently fails validation for 15m/30m/45m/2h/3h/4h (still computes/caches correctly in-memory, just isn't saved to Mongo).
- BSE indices (SENSEX, BANKEX) and NIFTYNXT50 are selectable in the frontend's static Symbol list but have no backing NFO instrument-token data (NSE-only master).
- The backend pivot service's final fallback fabricates an artificial +/-50-point H/L/C range around the last known price when no real candle exists yet — not real historical-range-derived pivots.
- Inconsistent product branding across the UI ("SYNERGY · Trading Dashboard" / "TradePro" / "Pivot Intelligence v1.0" in different places) — cosmetic only.

## 17 — Technical Notes

- **Why candle persistence is batched:** An earlier design awaited a MongoDB write per finalized candle on the tick-processing hot path; under bursty tick volume this caused out-of-memory incidents. The current design queues finalized candles and drains them via a single batched bulkWrite on a separate cycle.
- **Why option OI is never warmed from Redis on restart:** A past incident froze stale OI values from an already-expired weekly options series. The fix: futures OI IS warmed from Redis on startup, but Call/Put option OI maps are deliberately left empty on every login/reconnect and rebuilt purely from fresh live ticks within seconds — trading a few seconds of empty OI for a guarantee that stale/expired-contract data can never leak into a new session.
- **Why the in-memory Redis mirror exists:** An earlier per-tick or per-500ms Redis write pattern burned through Upstash's metered command quota. The mirror makes the in-process Map authoritative for all live reads, and only durably persists 3 specific keys, at most once a minute each, purely for restart-warmup.
- **Why hidden columns/controls were kept in code rather than deleted:** The EMA200/score/rating/signal/pivot columns and the Option Type/Generate/Reset/Custom-timeframe controls were explicitly hidden per client direction, but their calculation logic, store wiring, and column-order plumbing were deliberately left intact rather than removed — re-exposing any of them later is a UI-only change, not new development.
- **Why there's no cross-instrument fallback for missing option data:** An earlier version silently substituted the Futures LTP into a Call/Put cell with no option tick yet, which could visually read as a real option price. The current row-builder renders a hard "-" instead — honest-missing over plausible-but-wrong.
- **Why the Excel export shares code with the live table:** getVisibleColumns/getCellValue/rankingDisplayValue are the single source of truth for both, specifically so a discrepancy between "what the screen shows" and "what the download contains" is structurally impossible rather than something kept in sync by hand.
- **Why EMA200 warm-up fetches prior-session candles:** EMA200 needs 200 prior closes before it can produce a value. Rather than requiring the user to wait through 200 live candles, the row-builder fetches up to 200 prior-session Spot candles purely as calculation seed data (never rendered), so EMA200 can already have a value at market open on fine timeframes.
- **Why session resume exists as a separate endpoint from login:** A cached module1Token surviving a page reload only proves the frontend still thinks it's authenticated — the backend's live Zebu WebSocket is a separate, process-scoped resource that doesn't survive a backend restart. POST /auth/module1-resume-session reconnects that backend resource without forcing the user through a full credentialed re-login every time they reopen the tab.

- Future improvement candidates (not implemented): re-exposing the hidden Option Type/Custom-timeframe/Generate-Reset controls; wiring the frontend to the existing-but-dormant server-side pivot/indicator subsystem instead of maintaining two parallel pivot implementations; extending PivotLevels.timeframe to cover all 12 aggregated timeframes; adding NFO instrument-token coverage for BSE indices (SENSEX/BANKEX) so they function, or removing them from the Symbol list if they won't be supported; fixing "Switch credentials" to also clear sessionStorage.
