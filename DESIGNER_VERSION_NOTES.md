# Risk Studio: designer-layout version

File: `risk_studio_designer.html`. The earlier prototype (`risk_studio_live.html`) is unchanged and stays available.
Sizing logic, checks and messages are the same as in `RISK_STUDIO_CHANGES.md`. This note lists only what differs.

## Taken from the designer's UI
- Two equal panels: Enter Details (left), Your Results (right), with segment tabs on top.
- Full-width Long / Short (Buy / Sell) buttons; red when short or sell.
- The search box shows name, exchange, price and change.
- Result card with a large quantity, then three tiles (four for futures: Leverage).
- Trade Health with Good / OK tags, coloured bars and "2/3 healthy".
- Copy button, Advanced Options, FAQ as two columns of cards.

## Kept from our prototype
- Trade plan chart: 1R / 2R / 3R rows with price, % and profit after charges; drag entry, stop or target.
- Stop and target presets as tags, not dropdowns. They sit in two full-width rows under Entry / Stop / Target ("Stop at", "Target at"), equal-width tags, one line each. ₹ / % entry on both. Target is optional.
- "Risk allows" vs "Allocation allows" with the sums, allocation bar, free capital.
- Charges switch (always visible), Save journal, lots and margin per lot, compare lot sizes, contract details, Option Studio link.
- Every empty, error and warning state.

## New or changed
- Trading capital sits at the top of Enter Details, beside the title. One value is shared by Equity, Futures and Options.
- − / + beside the quantity works for shares as well as lots. After a change: "You chose 57 · your rules allow 56 · Use 56".
- The result card turns amber over the risk rule, and red over the allocation or capital.
- Copy puts a plain-text plan on the clipboard. Save and Copy are disabled until the trade is valid.
- Lot size and intraday leverage sit in Advanced Options, which opens by itself if either has an error.

## Left out of the designer's UI
- Quick Examples (three cards), the "Recommended position size" label, the preset dropdowns, the price-axis graph and the ⋮ menu.
