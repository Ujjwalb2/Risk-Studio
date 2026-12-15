# Risk Studio — prototype

Working prototype and change notes for the AlphaPad Risk Studio (position sizer).

| File | What it is |
|---|---|
| `risk_studio_live.html` | **Working prototype.** Single file, no build. Open it in a browser (or serve the folder with `python3 -m http.server`). Matches the live page's look; adds the new sizing logic, trade-plan chart, lots stepper and every live error/warning state. Use the "Prototype states" panel (bottom-left) to simulate missing price, search, margin, option chain, slow load and the subscriber gate. |
| `risk_studio_designer.html` | **Designer-layout version.** Same sizing logic in the designer's two-panel layout. Notes: `DESIGNER_VERSION_NOTES.md`. |
| `RISK_STUDIO_CHANGES.md` | Full change list for the tech team: sizing logic, layout, all states and messages, live bugs found, and what is not in the prototype. |
| `risk_studio_v3.html`, `v3_*.png` | Image prototype (v3) for Equity, Futures and Options. |
| `risk_studio_v2.html`, `v2_*.png`, `risk_studio.html`, `risk_studio_*.png` | Earlier drafts, kept for reference. |

Desktop only. Market data in the prototype is static sample data.
