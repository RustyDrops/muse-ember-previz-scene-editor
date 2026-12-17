# Legend — Sci-fi action previz, one shot, 9 seconds

Previz blockout only: flat matte colours, primitives (boxes, flat planes,
capsules). One colour means one kind of thing for the whole clip.

## (a) Colour legend

| Colour in scene | Hex | What it is |
|---|---|---|
| Medium grey | `#808080` | Deck / floor plane |
| Slate blue-grey | `#5f7086` | Walls, airlock frame and its two sliding doors, overhead gantry beam and posts |
| Teal | `#1f9e8f` | Crates / cover (crates A, B and C) |
| Light grey | `#d6d6d6` | Shuttle body (main box + nose box) |
| Yellow | `#ffd400` | Shuttle rear ramp and shuttle rear door (flat planes) |
| Magenta | `#ff00e5` | Energy bolts — slender thin boxes only, never thick bars |
| Red | `#ff2222` | NOVA (hero) — capsule, her own colour |
| Orange | `#ff8200` | RAIDER 1 and RAIDER 2 — capsules |
| Near-black blue | `#060a14` | Background (one flat colour) |

Every person also carries a tiny nose cone in their own colour at head
height, pointing in the direction they face; the nose turns with the
character.

## (b) Cast count: 3 capsules

Exactly 3 people, no more:

1. **NOVA** — 1 red capsule. Hero. Sprints across the deck, slides into
   cover behind crate A, vaults the crates, and runs up the shuttle ramp.
2. **RAIDER 1** — 1 orange capsule. Advances from the airlock to x = −1.5,
   z = −11. Fires Bolt 1 at 4.5 s.
3. **RAIDER 2** — 1 orange capsule. Advances from the airlock to x = +1.5,
   z = −11. Fires Bolt 2 at 6.5 s.

Total: 1 red + 2 orange = 3 capsules.

## (c) Camera: the three measured camera keys

One continuous move, no cuts. Position and look-at target are interpolated
smoothly (smoothstep) between the keys. Nothing crosses the lens; all
shapes stay at least 2 m from the camera path.

- **t = 0:** camera at (−4.5, 1.7, 13), looking at (0, 1.2, −6) — down the
  length of the deck toward the airlock at the far end.
- **t = 4.5:** camera has dollied forward and right to (−1.5, 1.9, 7),
  looking at (2.0, 1.0, −2) — Nova's crate (crate A).
- **t = 9:** camera at (1.2, 2.1, 3.5), looking at (4, 1.4, 8.5) — the
  shuttle, as its door closes.

## (d) Timeline: what happens, second by second

Set landmarks (metres): deck 40 long (z −20 to +20) × 12 wide (x −6 to +6);
airlock centred at z = −19 with a 4 × 4 opening; crate A at (2.5, 0, −2)
size 2×1.2×1, crate B at (3.2, 0, 0.5) size 1.4×0.8×1, crate C at
(−3, 0, −6) size 2×1.5×1; shuttle body centred at (4, 0, 10) with its
yellow ramp sloping from the shuttle rear (z = 7.4) down to the deck
(z = 5.6); one gantry beam across the deck at z = −10, y = 5, with posts
at x = −6 and x = +6.

- **0–1 s:** The two slate airlock doors slide sideways apart (left door
  to x = −3, right door to x = +3), opening the airlock. The raiders are
  just inside at z = −20.5, hidden behind the closed doors at the start.
- **0–3 s:** NOVA (red) sprints from (−5, 0, 6) diagonally across the deck
  to (1.8, 0, −1.2) beside/behind crate A, facing her run direction.
- **1–3.5 s:** RAIDER 1 and RAIDER 2 (orange) advance out of the airlock
  from z = −19 to z = −11, spreading to x = −1.5 and x = +1.5, facing +z
  toward Nova and the camera end of the deck.
- **3–4 s:** Nova slides the last metre into cover behind crate A:
  the capsule drops low (centre y drops) and tilts forward, ending
  crouched behind crate A with only the top of the capsule visible above
  the crate.
- **3.5–5.5 s:** The raiders stop at z = −11; their noses turn toward
  Nova's crate, facing (2.5, 0, −2).
- **4.5 s:** Bolt 1 — one slender magenta thin box streaks from Raider 1's
  position (y = 1.4) to crate A; travel time 0.25 s, then gone.
- **5.5–7 s:** Nova vaults crate A: the capsule arcs up and over (peak
  y ≈ 1.8) and lands at (3.4, 0, 1.5), then sprints toward the shuttle
  ramp, reaching (3.8, 0, 5.4) by 7.5 s.
- **6.5 s:** Bolt 2 — one slender magenta bolt streaks from Raider 2 past
  Nova's path to the deck at (2.0, 0, 4.0), a miss; travel 0.25 s, then
  gone.
- **7–8.2 s:** The raiders turn and take two steps forward (+z 1.5 m),
  starting pursuit.
- **7.5–8.7 s:** Nova runs up the yellow ramp into the shuttle — the
  capsule follows the ramp slope up, then into the shuttle body and out
  of sight.
- **8.7–9 s:** The yellow shuttle door plane slides shut. The clip ends
  on the closed shuttle, with the raiders mid-deck.
