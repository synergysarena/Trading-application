# Module 1 — Cell Colour Rules: Change History & Revert Guide

Code: [`cellColorRules.ts`](./cellColorRules.ts) · Tests: [`cellColorRules.test.ts`](./cellColorRules.test.ts)

---

## Change 1 — Open/High/Low/Close: "one green" rule (2026-12-10)

**Applies to:** Call / Put / Future / Spot — **Open, High, Low, Close** (16 columns:
`ce-o ce-h ce-l ce-c pe-o … spot-c`).
**Not changed:** SMC, FIB, RSI, EMA, VWAP, MA/TMA, C Sign / P Sign, SPACE, Ranking.

**Why:** client asked that green should not appear on every up-move — only ONE
green cell per column, like blue.

### NEW rule (current)

Each O/H/L/C column is ranked as a whole (function `rankOhlcColumn`):

| Colour | Cell |
|---|---|
| Blue  | The highest value in the column. If it repeats, the **first** one stays blue. |
| Green | **One cell only** — the highest of the remaining cells. On a tie the **latest** cell wins (so a repeat of the top value becomes green). |
| Black | The lowest value in the column (first occurrence), only if lower than the highest. |
| Pink  | Every other cell. |
| none  | Missing / 0 / NaN values. |

Client examples (top → bottom = oldest → newest):

```
10 pink | 10 pink | 11 pink | 15 BLUE | 13 GREEN | 12 pink | 10 pink | 9 BLACK
10 BLACK| 10 pink | 11 pink | 12 pink | 15 BLUE  | 10 pink | 12 pink | 12 GREEN | 11 pink
```

### OLD rule (before 2026-12-10) — "compare with the row above"

Each column is walked top to bottom, comparing every cell with the previous
valid cell in the **same** column (function `nextColorStep`):

| Situation | Colour |
|---|---|
| First valid value in the column | no colour |
| Value **≥** previous **and** higher than every earlier value (new high) | **Blue** |
| Value **≥** previous, not a new high (equal counts as up) | **Green** |
| Value **<** previous **and** lower than every earlier value (new low) | **Black** |
| Value **<** previous, not a new low | **Pink** |
| Missing / 0 / NaN | no colour, skipped (doesn't affect tracking) |

Plus "singleton" behaviour:
- Only the **most recent** new high stays blue — when a later row becomes the new
  high, the previous blue cell goes back to **no colour**.
- Only the **most recent** new low stays black — when a later row becomes the new
  low, the previous black cell turns **pink**.
- Green and pink can appear on any number of rows.

Old-rule examples (from the old tests):

```
55,56,57,60,58,44,61       → –, –, –, –, pink, black, blue
55,56,57,58,59,60,58,56,44 → –, –, –, –, –, blue, pink, pink, black
100,80,90,70,85,60         → –, pink, green, pink, green, black
100,82,85                  → –, black, green
220,220,220                → –, green, green
```

Values are compared as the original decimals (not the whole number shown on
screen) — this is the same in both rules.

Palette ("hlc" theme) is unchanged by either rule: light green / light pink
backgrounds, dark blue / black backgrounds with white text.

### How to REVERT to the old rule

The old logic still exists in the code (it is still used by the indicator
columns), so reverting is small:

1. In `cellColorRules.ts` → `buildLiveColorGrid`, delete this branch:
   ```ts
   if (OHLC_RANK_COLUMN_IDS.has(colId)) {
     colColors = rankOhlcColumn(normalizedValuesByColId[colId] ?? []);
   } else
   ```
   (keep the `if (colId === "space") {` that follows). The O/H/L/C columns then
   fall through to the final `else` branch, which is exactly the old rule.
2. Optionally delete `OHLC_RANK_COLUMN_IDS` and `rankOhlcColumn`, and the
   "NOTE:" lines at the top of the file.
3. Restore the old tests: `git log -- apps/frontend/src/modules/dashboard/cellColorRules.test.ts`
   → take the version from **before** the "one green" change (the last commit
   before 2026-12-10 is `5753069`):
   `git show 5753069:apps/frontend/src/modules/dashboard/cellColorRules.test.ts`
4. Run the frontend tests — the old expectations above must pass.
5. Delete this section or mark it "Reverted on <date>".
