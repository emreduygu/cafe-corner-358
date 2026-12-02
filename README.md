# The Café Corner — interactive prototype (COMD 358)

Student prototype · **all data is simulated**. Prices (demo TL), times, orders and walking routes are fictional. No real Bilkent or café systems are contacted.

## Launch (offline)

- Double-click `index.html` (Chrome, Edge or Firefox). It is one self-contained file: no internet, libraries, sign-ins, card fields, camera or hardware.
- Optional: open it in a **second tab** too (e.g. exit board on the projector, student app on a laptop). Tabs of the same file stay in sync through browser storage.
- Direct links: `index.html#board`, `#student`, `#staff`, `#kiosk`, `#kit`.
- The dark **Backstage** bar at the top switches the five views, shows the demo clock and has **+1 min** and **Demo controls** (reset, failure presets, event log, CSV export, automated checks, backstage project numbers). It is not part of the student app.
- State survives refresh. **Demo controls → Reset demo** (click twice) restores 12:20, the seeded bookings and five doors per site.

## One-minute classroom demo

1. **Exit board** (`#board`, press *Full screen*): at 12:20, Coffee Break says *Fits this break* (back 12:24–12:25). Fiero Café says *Risks missing class* (up to 12:32). Queue means the counter line, not the number of people inside.
2. Click the **Coffee Break** row. This opens the student app on its menu.
3. Add **Wrapped biscuits**. The route reads *Locker pickup · sealed items only*. Add a **Latte** to show that a mixed basket switches to the *staffed counter*, then remove it again.
4. **Choose pickup window**. The 12:20–12:30 window shows ready ≈ 12:24 and back ≈ 12:26, with 1 of 4 slots left. Later windows are tagged *After your break*.
5. **Review** → **Pay 25 demo TL in demo**. This creates the anonymous order **CB-0415** (Accepted). No pickup code is shown yet.
6. **Staff**: *Mark preparing* → door 04 is preselected → tick *loaded* and *closed* → **Mark Ready**. (The button stays disabled until both boxes are ticked.)
7. **Student app**: the private 6-digit code appears, valid for 10 demo minutes → *Demo: walk to pickup unit*.
8. **Pickup kiosk**: **Scan phone** opens door 04 → **Close door 04** records the collection once and frees the door.
9. (Optional, about 20 s) **Demo controls → Stale reading**: the board shows *Estimate unavailable* and drops the recommendation. Then **Staff → Publish queue update** brings it back.

Other presets: *System pause*, *Full window*, *All doors occupied* (the student must accept counter pickup or a later window), *Missed pickup* (the door stays *Awaiting clearance* until staff press *Clear*).

## Visual kit (`#kit`)

- (a) 16:9 exit-board panel
- (b) labelled locker front elevation
- (c) three-frame student journey
- Scene A — exit decision
- Scene B — pickup

Each panel has **Download SVG** (vector) and **Print / save as PDF**, which prints only that panel. Image generation was not used: the scenes are vector illustrations with copyable image-generation prompts. Their captions mark them as concept illustrations.

## Fixed demo data

| | Coffee Break — Library Building, Ground Floor | Fiero Café — G Building |
|---|---|---|
| Walk each way | 1 min | 3 min |
| Walk-up service | 2–3 min | 4–6 min |
| Upper bound (walk + service + walk) | 5 min → 12:25 | 12 min → 12:32 |
| Pre-order (12:20–12:30 window) | ready 12:24 → back 12:26 | ready 12:26 → back 12:30 (tight) |
| Seeded bookings 12:20–12:30 | 3 of 4 (doors 01, 02 reserved; 1 counter) | 1 of 4 |
| Doors | 03 awaiting clearance from an earlier window; 04, 05 free | 01–05 free |

**Rules**

- Return = now + max(walk, minutes until ready) + 1 min handover + walk back.
- Window capacity is 4 orders per 10 minutes per café, counting locker and counter orders together. It is tracked separately from door occupancy.
- A staff reading older than 3 demo minutes becomes *Estimate unavailable*.
- A pickup expires 10 demo minutes after Ready.

## Tests actually run (1 Dec 2026, Chrome-based browser pane, local static server and in-page)

- **Automated checks A–E**: *Demo controls → Run checks*. They run on a sandbox copy and also run in Node. All PASS.
- **UI, real clicks, 390 px phone**:
  - Board → student → snack → window 12:20 (ready 12:24 / back 12:26) → double-click Pay → one order (window 4/4).
  - Staff: Ready stays disabled until loaded + closed.
  - Kiosk: wrong-site code at Fiero is rejected with no state change; scan at Coffee Break opens door 04 only; double-click Close gives 1 collection and frees the door.
  - Refresh → replayed code is rejected as *Already collected*.
- **Mixed basket (B)**: routed to the counter with no door used; a wrong code at staff handover is rejected; the correct code completes the order.
- **Capacity (C)**: the 12:20 window shows Full; the next window is offered as *After your break*; Fiero capacity is unchanged.
- **Failure cases (D)**:
  - Stale preset hides the estimate; a staff update restores it.
  - All-doors-occupied: Pay books nothing until *Accept staffed counter pickup* is clicked.
  - Early phone scan is rejected with no state change.
  - Ready + 10 × (+1 min) → expired, door awaiting clearance, expired code rejected, staff *Clear* frees the door.
- **Keyboard only (E)**: Tab/Enter/Space through board → order → staff Ready → kiosk scan → close.
- **Layouts**: 390×844, 768×1024 and 1440×900 have no horizontal scroll. At 1920×1080 the board fits exactly, both normal and full screen.
- **Other**:
  - Two-tab sync: clock and pause propagate.
  - All 5 SVG downloads parse as valid SVG.
  - The print hook isolates one panel.
  - The CSV export is headed *SIMULATED DEMO DATA*.
  - The file loads nothing from the network (its only URL is the SVG namespace).

**Not verifiable here**

- The native print dialog. The hook and CSS were tested, not the dialog itself.
- Native browser full screen. The embedded preview fell back to the built-in full-window mode, which was tested. Normal Chrome and Edge use the real full-screen API.
- The QR code. It stays a labelled placeholder until a real deployment URL exists.
