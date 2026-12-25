# KB: storage bags and the arrival checklist

Audience: future LLM sessions. The user moved inventory organization into this
repo on 2026-10-17 (it had been done in a web chat). The bag map lives in
`docs/inventory.md` § "Storage — which bag holds what"; this note is the rule
for filling it in.

## The bags (corrected 2026-10-17)

`MISC`, `SWITCHES / SENSORS`, `PROTECTION`, `RESISTORS` (three sub-bags:
`10K-1M`, `1K-5.1K`, `10ohm-330ohm`), `BATTERY HOLDERS`, `BREADBOARDS`,
`ICs & LCDs`, `TRANSISTORS / CAPACITORS` (capacitor sub-bags by value range,
one transistor sub-bag), `LEDS`, `INDUCTORS` (the assortment is too big for
`MISC`). **There is no `10K / 1K` bag**: the pasted chat history listed one
and I carried it into the first map; the user corrected it. Take bag lists
from the user's current statement, not from an old chat export.

The user's own assignments (chat history plus corrections): NE555, TL082,
SN74HC86N → `ICs & LCDs`; 3296 trimmers → `10K-1M`; TL431A, IRLZ44N → the
transistor sub-bag; piezo discs (bare and leaded), GY-521, KY-003, MF52AT,
49E and SS49E → `SWITCHES / SENSORS`; ADS1115 module and RP2040-Zero →
`ICs & LCDs`; coin motors and N42 magnets → `MISC`; CY7C68013A board → `MISC`;
inductor assortment → `INDUCTORS`; new 830-point board → `BREADBOARDS`; 1W
resistors already in their own baggie. Everything else was a placement I
chose by function and marked as such.

## Placement rule for a new part

1. By what the part *is*: ICs and display modules → `ICs & LCDs`; sensors,
   switches and transducers (including bare and leaded piezo) → `SWITCHES /
   SENSORS`; discrete transistors, and TO-92 references that look like them →
   the transistor sub-bag; fixed resistors by value range into the three range
   bags; breadboards → `BREADBOARDS`; protection devices (fuses, polyfuses,
   diodes bought for protection) → `PROTECTION`; motors, magnets, oddments →
   `MISC`.
2. **Magnets never go in `SWITCHES / SENSORS`** (Hall sensors, reed/tilt parts);
   own baggie in `MISC`.
3. **Look-alike parts get a baggie each, labelled**: 49E vs SS49E (the SS49E
   listing also sold latching types), 1W 0.1Ω/1Ω vs quarter-watt resistors,
   leaded vs bare piezo.
4. Mains adapters, cables and tools are not bagged. Tell the user, when it
   matters, that magnets stay bubble-wrapped and away from the Hall sensors
   and the drive enclosures (they can't hurt the FX2LP board).
5. Add the bag in the same edit that moves the row from "On Order" to a
   received table, and record the date as "arrived by <date>" when the user
   reports a whole batch without per-item dates.

## Open

- The capacitor sub-bag boundaries are not recorded; the map lists the
  capacitor families, not the sub-bags.

## Jumper wires are not tracked (2026-10-17)

The user dropped jumper and jump-wire inventory because working out which
lengths a build needs is overhead for no benefit. Removed from `inventory.md`
and from every `breadboard.md` parts table, plus the `pico/` repo's parts and
BOM tables. Not removed: wiring-step tables that name a wire type or colour
per connection (they are instructions, not stock). Don't add jumper rows back
to a parts table.

## Hardware added 2026-10-23 (bag not recorded)

M3 hex nuts (black carbon steel, 55) and 304 stainless GB818 pan head M3 screws (50 each of 10, 12, 14 mm) are in `inventory.md` "Prototyping and Cables" with no bag; ask for the bag at the next arrival check.

The five AliExpress items of 2026-10-24 (stainless sheet, foam tape, copper pads, copper foil tape, brass rod) arrived 2026-11-05 and were assigned a new bag, `BALANCE MATERIALS` (the stainless sheet is a roll, despite the listing's "plate" title, and goes in loosely with nothing pressing on it; a crease ruins it). Keep the copper pads and the brass rod apart from the N42 discs' bag (`MISC`). The user had not yet measured the rod (100 mm stated) or run the magnet check on pads, rod and sheet. The M3 nuts and screws above still have no bag recorded.

## Top-level bags (user, 2026-11-20)

Four outer freezer bags: `ELECTRONICS` (the labelled bags in "The bags" above are its inner bags), `BALANCE MATERIALS`, and the two tool bags `HAND TOOLS` and `BENCH + FASTENERS` (the former `MISC TOOLS` and the second tool bag, which had no specific purpose and held whatever fit). Each outer bag gets labelled sub-bags; the plan for them, item by item with image coordinates, is the "Filing plan" section of `docs/inventory.md` (final 2026-11-20; the user does the physical sorting, new arrivals wait on the table until the tool bags are sorted). The user wants no mixed bags: when an item arrives, name its sub-bag, not just the outer bag. Steel parts (the nickel-plated weight set) stay out of the bag with the N42 discs (`MISC`). Keep inventory rows, the filing plan and the storage table consistent (a JST-SH cable bag contradiction was caught on 2026-11-20); jump wires are never inventoried.

## Tools photos (2026-11-20)

Six photos of the tool bags' contents (not the `SCREWS + NUTS` or `NOZZLES` sub-bags, not `BALANCE MATERIALS`) live in `lab/docs/img/tools_bags_2026-11-20/` (git-ignored; named `tools_01_...` to `tools_06_...`, descriptive names listed in `inventory.md`; the repo that owns the inventory owns the photos). The mat has a printed cm grid: quote items as file prefix (`tools_0N`) plus x/y in cm (orientation rules in `inventory.md`). The filing plan in `inventory.md` is final; the user sorts the bags. The photos are not a complete tool list (the user has other tools; ask when a tool is not listed), and the two tool bags have no specific purpose. Identified by the user: `tools_02` red part = printed solder-wire holder (MakerWorld 2064457, partial print); `tools_03` black cylinder = printed revolver screwdriver (Printables 752423, stuck on the fast speed) with its support stand; `tools_04` yellow stand and rod = soldering-iron holder and an extra tip; `tools_05` films = double-sided acrylic adhesive squares (60 x 60 x 1 mm, 10 pcs); the white U-clip = printed JST tweezers (Printables 461004); the grey piece in `tools_04` = printed wire-brush cap cover (MakerWorld 2028170). Not stored in freezer bags: the 30 cm steel ruler, the soldering iron, the kitchen level. The balance's bubble level is the one in the yellow multi-tool pen. The X-acto's spare blades are elsewhere; `tools_05`'s two cases are one two-part case; `DRIVERS` holds only the revolver screwdriver, its stand and the pen.

## 2026-11-22/23 updates
- The cut torsion strip lives in its own small bag labelled `TORSION STRIP`, inside `STRIP SHEET` (BALANCE MATERIALS), on top of the roll with nothing pressing on it. A second strip is cut just in time, not stocked.
- Two printed `fixture_cal_rider` copies (the STL holds one) belong in `PRINTED SMALL`; the grey and black spools live in the office on a separate holder (Printables 77791) in a large freezer bag, not on the printer.
- The hacksaw blades are PINNED (a 1 x 5 mm pin through the thickness 3 mm from each end, 6 x 0.8 x 153.5 mm); log them as such. Photos from the user are processed and deleted by the agent (see open-torsion-balance `kb/project_workflow_notes.md`).

## 2026-11-26 arrivals filed
Safety glasses (SCVCN photochromic) went to `HAND TOOLS` > `CUT + FILE` (used with the hacksaw blades and needle files for the brass cut); the 1/2/5/10/20 g nickel-plated steel set to `BALANCE MATERIALS` > `CALIBRATION` (the N42 discs are in `ELECTRONICS` > `MISC`: different bags keep them apart); `clamp_plate` x5 to `FAB BOARDS` (the user filed them; two photos looked at and deleted). The set has not been weighed (user task: the 20, 10 and 5 g pieces on the 0.1 g scale; the 1 and 2 g pieces are too light for it).


## 2026-12-21 to 24
- An outer bag may hold loose parts beside its sub-bags: `HAND TOOLS`/`PRINTER` holds everything loose except the nozzles in `NOZZLES`.
- A new container, the **blue box** (not a freezer bag): a phone-repair tool set plus the mechanical pencil, the yellow multi-tool pen (so `DRIVERS` no longer holds it), the allen-key handle, pin vise and the K1's axis grease (use at 500 print hours). Contents are listed in `inventory.md`.
- The CR927 cells arrived (one in an LED light, one in the Battery Daddy case).
- One 830-point board is occupied by the shelved lock-in build (teardown is on the user's balance list).
- Open the original photos before saying what an item is; the grease tube's print is Chinese (brand and net weight only), so read it and say what it does and does not state.
