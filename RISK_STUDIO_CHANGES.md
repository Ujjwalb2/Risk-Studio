# Risk Studio: changes for the tech team

Working prototype: `risk_studio_live.html` (open it in a browser; sample data, no APIs).
It keeps the live page's layout, tokens and components (shadcn neutral theme, 1104 px container, 708 px inputs column, sticky results column). Everything below is a change to the current live build at `/risk-calculator`. Anything not listed works as it does today.

## 1. Sizing logic

| # | Live today | Change |
|---|---|---|
| 1 | Headline shows the risk-based quantity (e.g. 165). If that breaks max allocation, an amber box offers "Cap to 93 shares". | **Quantity = min(risk-based, allocation-based).** Show one number. The line under it says which limit decided: "Limited by max allocation · your risk alone allows 117" or the reverse. Remove "Cap to N" and "Use risk size again". |
| 2 | Charges are added on top of the max loss. Quantity ignores them. | **Charges come out of the risk budget** when the header toggle is on: risk per unit = \|entry − stop\| × lot + est. charges per unit. A stop-out then costs at most the rule. Toggle off = size on price alone. |
| 3 | Risk only as %. "Custom ₹ cap" lives in the Reward:risk chips and hides the ladder. | **% / ₹ toggle on the Risk per trade label.** Remove "Custom ₹ cap" from the target chips. The ladder always shows. |
| 4 | Futures ignore risk % and max allocation; the user picks lots by hand. | **Futures use the same risk % and max allocation.** The Lots stepper starts at the max the rules allow. The user can step up or down (see 3. States). |
| 5 | Futures badge: "Within 2%" / "Elevated" / "High", hardcoded 2% and 5%. "Ideal capital at 2% risk". | **Measured against the user's own rule:** "Within your 1%" (green), "Above your 1%" (amber), "High risk" above 5% (red). "Ideal capital at your 1%". |
| 6 | Options size lots automatically with no stepper. | **Options get the same Lots stepper** (starts at the max). |
| 7 | Equity shorts are sized and charged like delivery. | **Equity short = intraday (MIS):** editable leverage (default 5×), capital deployed = position ÷ leverage, intraday charges, and an info note about gaps and square-off. |
| 8 | Break-even win rate is "before charges". | Break-even win rate and R:R are shown **after charges** (on-price R:R stays in the R:R tile). |
| 9 | "1 lot uses the full risk at stop ₹X" ignores charges. | Include one lot's charges when charges are on. |

## 2. Inputs and layout (small additions only)

- **Target input** added in the Trade card (Entry | Stop loss | Target). The read-only "SL distance" box is replaced by captions under each field:
  - Stop: `−60.60 pts · 2.28% · 0.76× ATR` (options: `% of premium`)
  - Target: `+121.20 pts · 4.56% · 2.0R`
- **₹ / % toggle on Stop loss and Target** (same mini toggle as Risk per trade). In % mode you type the distance from entry (options: % of premium) and the caption shows the price it gives: `= ₹2,590.00 · −80.10 pts · 1.01× ATR`. A typed % stays fixed when entry changes (stop and target move with entry); switching back to ₹ shows the resulting price. The field keeps exactly the % you typed even though the price is rounded to the tick. Stop presets, R chips and dragging still work in either mode; a % target selects Custom.
- **Stop presets move under the Stop loss field** ("Stop at 1× ATR · 1.5× ATR · Swing low · 2% below · Manual"), the same way "Target at 1R · 2R · 3R · Custom" sits under Target. They leave the Trade card header. Manual goes last, like Custom. Labels shortened ("2% below entry" → "2% below"). The inputs column is 260px so each row wraps to at most two lines.
- **Target is optional** ("Optional" tag on the label). Blank target: sizing still works; reward, R:R and break-even show "—".
- **Target at 1R / 2R / 3R / Custom** chips. Custom focuses the target box for your own price; typing or dragging a target selects Custom.
- **Drag entry, stop or target** on the chart. Dragging entry with a preset stop (ATR, swing, %) moves the stop and an R target with it, the same as typing the entry. With a manual stop, entry can't cross the stop (or a custom target).
- **% / ₹ toggle sits inside the label row** so the Risk per trade and Max allocation labels line up.
- **Profit on the chart is after charges** (target, 1R, 2R, 3R), so the target line always equals the Reward at target tile. The stop line includes charges too.
- **Reward at target can be negative after charges** (very tight stop): it shows as red −₹, never "+−₹".
- **Trade plan becomes a chart inside the Trade card, beside the inputs** (inputs stacked on the left, chart on the right; the separate Trade plan card goes away). It has the same rows as today's list (3R, 2R, 1R, Entry, Stop), drawn to scale. **Stop and target lines can be dragged**, and everything recalculates. Remove the "CMP ₹0" row.
- **Losses to −10%** moves from Trade health to the helper under Risk per trade: `= ₹10,000 at risk · 11 losses in a row = −10%`.
- **"Book 50% at 1R, trail rest"** row is removed: today it is only a label shown when 1R·2R·3R is picked, and it changes no numbers.
- **Reward at target** and **Risk : reward** tiles are added to the result card.
- **Risk vs allocation line** under the quantity: two small boxes, "Risk allows N" (risk ÷ risk per lot/share) and "Allocation allows N" (max allocation ÷ capital per lot/share). The smaller is outlined and marked ✓ Used; when they are equal both are outlined. This replaces the "Limited by …" sentence. The "You chose N · your rules allow M" and 0-quantity sentences stay.
- **Trade health moves to the left column, under the Trade card**, so it sits beside the result instead of below the fold in the right column (both columns now end level). It becomes a row of check cards, each with a coloured top edge (green good, amber watch, red bad, grey n/a), a big value and a one-line verdict. The header sums it up: "2 of 3 look good" / "All checks look good".
  - Break-even win rate (after charges): ≤40% Good, ≤55% OK, above that Hard. No target: "Set a target to see it". Wording uses the real number, "win 36 of 100 trades" (not "win 1 in 3", which is 33%).
  - Stop vs volatility: Normal (green) · Tight / Wide (amber), same live thresholds (<1×, 1–2×, >2× ATR; options use % of premium).
  - Round-trip charges as % of max loss: <5% Low, <15% OK, else High. Charges toggle off: "Not counted in your risk" (grey).
  - Futures only: Capital for this contract (1-lot margin), green if capital ≥ ideal capital at your risk %, amber if it covers 1 lot only, red if below 1 lot.
- **Options: multi-leg link.** A quiet banner at the bottom of the Instrument card, options only: "Trading more than one leg? Spreads, straddles and iron condors are built and sized in Option Studio. Open Option Studio →" linking to `/option-studio` (new tab). Risk Studio stays single-leg. The "Consider a hedge in Option Studio" notes on option sells link there too.
- **Futures:** Leverage tile in the result card. Minimum capital and ideal capital in Trade health.
- **Options:** the instrument chip shows `NIFTY 25,900 CE · 15 Dec · Premium ₹153.05 · Spot ₹25,860` (today it shows the premium as "NIFTY LTP"). The contract breakdown is folded into one summary line (moneyness, IV, delta, breakeven) that opens to the full grid.
- **Compare lot sizes** (F&O, folded by default): loss at SL, margin/premium and status (Fits / Over risk / Over alloc.) for 1 to max+2 lots.

## 3. States and messages (all of them, kept or changed)

### Empty states (dashed box in the result card), checked in this order
1. Enter your trading capital to size the trade.
2. Enter a risk % to size the trade. / Enter a risk amount to size the trade.
3. Enter a max allocation % to size the trade.
4. Enter the lot size to size the trade. (F&O)
5. Enter the strike to size the trade. (options)
6. Enter an entry price and a stop-loss to size the trade.
7. Fetching the margin… (futures, while loading)

### Validation errors (red box; the field it is about gets a red border)
- Trading capital must be greater than 0
- Risk % must be between 0.01 and 100
- Enter a risk amount greater than 0 · Risk amount cannot exceed trading capital (₹ mode)
- Entry price must be greater than 0
- Stop-loss must be greater than 0
- Max allocation must be between 0.01% and 100%
- Lots must be a whole number of at least 1
- Lot size is missing · Lot size must be a whole number
- Margin unavailable (futures, short options)
- Leverage must be 1× or more (equity short)
- Stop-loss cannot equal entry price
- Stop-loss must be below entry for a long trade / above entry for a short trade
- Target must be above/below entry · A premium cannot fall below ₹0 (target only: the size still shows)

Several errors at once show as a list: "Fix these to size the trade:".

### Warnings (amber, the size still shows)
- Risk per trade is above 5% · Above the 0.5–2% range most traders use
- Risk budget is below 1 share/lot. One lot risks ₹X
- Position value is larger than trading capital (equity, e.g. leveraged shorts)
- Uses 0.79% risk, not your full 1.00%. Max allocation is the limit here.
- Over your risk rule. A stop-out costs ₹X (Y%), above your ₹Z. (user stepped lots above the max)
- One lot's premium is ₹X. Without this stop, max loss is the full premium. (long options, only when one lot's premium is above the risk budget; same rule as live)

### Hard stops (red)
- **Not enough capital** (futures, replaces the size, as live): "N lots need ₹X margin. You are short by ₹Y." plus Minimum capital (1 lot) and Ideal capital at your risk %.
- Under Margin per lot: "Capital is below the margin for one lot (₹X)."
- Over your N% allocation (user stepped above the max).
- Too risky for your rule / Not enough allocation (quantity is 0).

### Info (blue)
- Equity short: intraday, leverage, gap and square-off note.
- Short options: open-ended risk, hedge in Option Studio.
- Futures: leverage note.

### Data and network (unchanged from live; the prototype has a "Prototype states" switch, bottom left, to show each one)
- Live price unavailable. Type the entry. (toast + caption under Entry, LTP shows —)
- Stock search is unavailable · No match for X
- Margin is unavailable for this contract. Try again shortly or pick another expiry. (futures) · Live margin is unavailable. Type the margin per lot. (short options)
- Expiries/strikes unavailable, Fetching live margin…, Loading…
- Subscription required / "Risk Studio is for subscribers" gate
- Pick a stock to use ATR or swing stops. · ATR is unavailable for this stock. (ATR and swing chips are disabled, not hidden)

## 4. Bugs found on live (fix regardless)

1. Trade plan shows **"CMP ₹0"**.
2. Options header shows the **premium as "NIFTY LTP"**.
3. Searching "NIFTY DEC" shows a raw **"NA"**.
4. Search can stick on **"Searching…"** until the text is retyped.
5. **Switching segment loses the picked stock** and inputs. Keep state per segment.
6. Futures **"Within 2%"** shows green while above the user's own risk %.
7. Ladder stop P&L formatted **"₹-9,895"**; use **"−₹9,895"**.
8. "Use this stop" ignores charges.
9. Equity shorts use delivery charges and the footnote says "equity delivery".

## 5. Not in this prototype
- Mobile bottom bar (live has one; keep it, add Reward to it).
- MCX/BSE lot multipliers (logic unchanged; only sample NSE data here).
- Multi-leg sizing (idea parked: size by sets via Option Studio hand-off).
