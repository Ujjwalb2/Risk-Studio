# Risk Studio: designer-layout version

File: `risk_studio_designer.html`. The earlier prototype (`risk_studio_live.html`) is unchanged and stays available.
Sizing logic, checks and messages are the same as in `RISK_STUDIO_CHANGES.md`. This note lists only what differs.

## Taken from the designer's UI
- Two equal panels: Enter Details (left), Your Results (right), with segment tabs on top.
- Full-width Long / Short (Buy / Sell) buttons; red when short or sell.
- The search box shows name, exchange, price and change.
- Result card with a large quantity, then three tiles (four for futures: Leverage).
- Trade Health card: each box (background, border and value) is coloured green (good), amber (watch) or red (poor), with one line of explanation. Boxes that are not scored stay white. No Good / OK tags, bars or "2/3 healthy".
- Copy button, FAQ as two columns of cards.

## Kept from our prototype
- Trade plan: 1R / 2R / 3R with price and profit after charges; drag entry, stop or target.
- Stop and target presets as tags, not dropdowns. ₹ / % entry on both. Target is optional.
- "Risk allows" vs "Allocation allows" with the sums, allocation bar, free capital.
- Charges switch (always visible, on the top line of the result card, under Save journal), Save journal, lots and margin per lot, contract details, Option Studio link.
- Every empty, error and warning state.

## New or changed
- ⋮ beside Save journal opens the saved journal in a pop-up: every saved trade, newest first, with quantity, entry, stop, target, max loss, reward and time. Filter by segment. Open puts a trade back in the calculator with its saved quantity; x deletes it, with Undo. It replaces the list under the calculator.
- Prototype stores the journal in the browser. In the app, save it to the user's AlphaPad account.
- Edge cases covered: nothing saved, no target, expired contract (opens the nearest expiry and says so), blocked or damaged browser storage.
- Trading capital sits at the top of Enter Details, beside the title. Both panel headers are one line of the same height, so the first field and the result card start level, and the chart stretches so both panels end level. Keep the tab strip darker than the results panel: when they share a colour, the right side looks like it starts lower. One value is shared by Equity, Futures and Options.
- − / + beside the quantity works for shares as well as lots. After a change: "You chose 57 · your rules allow 56 · Use 56".
- The result card turns amber over the risk rule, and red over the allocation or capital.
- Copy puts a plain-text plan on the clipboard. Save and Copy are disabled until the trade is valid.
- No Advanced Options bar. Lot size sits beside "Lots" (set from the exchange, editable). Intraday leverage shows under Long / Short only when Short is selected in Equity.

## Keep it uncluttered
- Sections are separated by clear lines (#8595a8): instrument and direction, contract (Options), risk and size, trade levels. The same line splits the two panels and the figures in the result cards. Card and input borders are #c1ccd8.
- Entry, Stop and Target are three columns. Points from entry show on hover over Stop and Target. All tags sit on one line below: stop on the left, target on the right.
- Typing or dragging a price is the custom value: no tag stays selected, and a custom target shows its R below the box. A caption appears only when needed (error, live price differs, price for a typed %).
- One selected style for presets (soft blue) and one for unit switches (white on grey). No solid black blocks.
- Result card: "Risk allows" and "Allocation allows" on one line. Hover shows the sum behind each.
- Max loss, Reward and Risk : Reward share one card, split by thin lines. The price move in % sits beside the Max loss and Reward amounts.
- Chart: a green "You make" block and a red "You lose" block, sized to price distance, amounts after charges. Labels on the block edges drag entry, stop and target.
- The chart shows up to one R level beyond the target, so the blocks fill the space. Labels move apart when the stop is very close; an R row hides if it has no room. With no target, only the red block and the R levels show.
- "N losses in a row = -10%" shows when hovering the risk amount.

## Removed messages
- "Above the 0.5–2% range most traders use" and "Risk per trade is above 5%" no longer show, nor the Futures "High risk" version. The green Futures line "Within your 1%. One stop-out costs…" is gone too: it repeated the figure under Max loss. "Over your risk rule" still shows when a chosen quantity goes past the user's own limit.

## Removed from our earlier prototype
- Compare lot sizes table (Futures and Options). The − / + buttons show the same effect one lot at a time.

## Left out of the designer's UI
- Quick Examples (three cards), the "Recommended position size" label, the preset dropdowns and the price-axis graph.
