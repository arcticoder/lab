# Component Inventory

Parts available from the **SunFounder Thales Kit** and other sources.
Update quantities as components are used or added.

Moved here from `pico/docs/inventory.md` on 2026-09-07 — this repo (`lab/`)
is where most of the ordering/build work referencing it happens day to
day. `pico/docs/inventory.md` is now a one-line pointer back to this file,
kept so `pico/`'s own generic circuit BOMs still resolve a path without
requiring `lab/` to be cloned alongside it — see
[kb/repo_docs_conventions.md](kb/repo_docs_conventions.md).

---

## Storage — which bag holds what

Parts live in labelled bags. Top-level bags (user, 2026-11-20): `ELECTRONICS` (holds the small labelled bags `LEDS` to `MISC` below as inner bags), `BALANCE MATERIALS` (no inner bags yet; sub-bags planned) the two tool bags `HAND TOOLS` and `BENCH + FASTENERS` (the old `MISC TOOLS`, split 2026-11-20) and `BUILDS IN PROGRESS` (user, 2026-11-30: assemblies under construction; holds the two printed hacksaw-handle bodies that become the open-torsion-balance arm cradle; the printed `fixture_arm_cradle_floor` strip joined it 2026-12-01; on 2026-12-05 the user taped them into the finished arm cradle and moved it to `JIGS`, so this bag holds nothing from that build now). The assignments come from the earlier chat-session
notes plus the user's corrections of 2026-10-17; the placement rule for future
arrivals is in `kb/inventory_storage_notes.md`. When a part moves, change it
here.

| Bag | Holds |
|-----|-------|
| `LEDS` | Red, blue, green, white, yellow LEDs (10 each), RGB LED, 7-segment display, WS2812 8-LED strip (the last two are placements I chose) |
| `RESISTORS` | Three sub-bags: `10ohm-330ohm` (10Ω, 100Ω, 220Ω, 330Ω, 10 each; the 1W metal-film 0.1Ω and 1Ω in their own baggie), `1K-5.1K` (1kΩ, 2kΩ, 5.1kΩ), `10K-1M` (10kΩ, 100kΩ, 1MΩ; the 3296 10kΩ trimmers; the kit potentiometer) |
| `TRANSISTORS / CAPACITORS` | **Transistor sub-bag:** S8050 ×2, S8550 ×2, IRLZ44N, TL431A ×5. **Capacitor sub-bags, by value range:** the 10nF and 100nF kit capacitors, the 300-piece ceramic assortment, the 120-piece electrolytic kit |
| `ICs & LCDs` | NE555 ×10, LM358P ×10, CD4066BCN ×10, TL082 ×10, SN74HC86N, 74HC595, I2C LCD 1602, Raspberry Pi Pico when stored, ADS1115 module, RP2040-Zero |
| `SWITCHES / SENSORS` | Slide switches ×5, push buttons ×10, tilt switch, LDR ×2, the old NTC (suspect), MF52AT ×10, PIR, KY-003, GY-521, PT334-6C ×10, bare piezo discs ×19, leaded piezo discs ×10, 49E ×10 and SS49E ×5 |
| `PROTECTION` | RXEF005 ×20, RXEF050 ×20, 1N5817 ×20, glass fuses ×10, panel fuse holder |
| `BATTERY HOLDERS` | 1×AA holders ×5 (all five; `psu_4xaa` is disassembled) |
| `BREADBOARDS` | Both 830-point boards, MB-102 400-point, SYB-170 ×3 |
| `INDUCTORS` | The inductor assortment (too big for `MISC`) |
| `MISC` | CY7C68013A (SCOPELA) board, 9G servo, passive and active buzzers, USB-C test board, coin vibration motors ×10, N42 magnets ×10 (bubble-wrapped) |
| `BALANCE MATERIALS` | Torsion-balance stock and printed parts, in sub-bags (full list in the filing plan below): `FAB BOARDS`, `PRINTED FRAME`, `PRINTED SMALL`, `JIGS`, `ENCLOSURE PRINTS`, `STRIP SHEET`, `BRASS + COPPER`, `CALIBRATION`, `CABLES`. Steel weights stay away from the N42 discs in `MISC` |
| `HAND TOOLS` | Sub-bags `CUT + FILE`, `GRIP + STRIP`, `MEASURE`, `PRINTER` (with `NOZZLES`); see the filing plan below |
| `BENCH + FASTENERS` | Sub-bags `SCREWS + NUTS` (M3 nuts, screws, washers), `SOLDERING`, `DRIVERS`, `GLUE + GREASE`; see the filing plan below |

### Filing plan for the tools and balance bags (final 2026-11-20 after the user's identifications; the user sorts the bags, from the photos in `lab/docs/img/tools_bags_2026-11-20/`)

Mat coordinates below are in cm on the cutting mat: x along the long printed ruler, y down the side ruler; images are in `lab/docs/img/tools_bags_2026-11-20/` as `tools_01_cutters_calipers_xacto_stripper.jpg`, `tools_02_glue_pliers_wick_deburr.jpg`, `tools_03_tweezers_usb_sponge_screwdriver.jpg`, `tools_04_iron_stands_files_grease.jpg`, `tools_05_adhesive_squares_blades_washers.jpg` and `tools_06_washers_clip_pencil.jpg` (the text below uses the `tools_0N` prefix). `tools_01` to `tools_03` are portrait (y grows downward from the top ruler); `tools_04` and `tools_05` are landscape (y grows upward); `tools_06` is landscape with the mat rotated 180 degrees.

**Bag `HAND TOOLS`** (sub-bags):
- `CUT + FILE`: X-acto with its one blade (`tools_01`, y 19.5-21.5; the user's other blades are stored elsewhere), utility-knife blades and their one two-part case (`tools_05`, x 21-27), the two red-handled diamond needle files (`tools_04`, x 21-23), deburring tool (`tools_02`, y 26-29), the safety glasses (arrived 2026-11-26; worn for the brass cut). The 30 cm steel ruler stays out of the bags.
- `GRIP + STRIP`: blue side cutters (`tools_01`, y 0-5), needle-nose pliers (`tools_02`, y 14-19), red 18-in-1 stripper (`tools_01`, y 22-28), ESD tweezers (`tools_03`, x 1-3.5), the printed JST tweezers (white U-clip: `tools_03`, x 15-22, y 11-14.5; `tools_06`, x 3-6, y 14.5-21; Printables 461004).
- `MEASURE`: digital calipers (`tools_01`, y 14-19) with the spare LR44 cells. (The mechanical pencil moved to the blue box, 2026-12-21.)
- `PRINTER`: `NOZZLES` (existing sub-bag, stays closed), black scraper (`tools_01`, y 6.5-12), the two blue-capped tubes of needles (`tools_04`, x 2-12, y 0.5-2.5), brass wire brush (`tools_04`, x 25-28) with its printed cap cover (grey, `tools_04`, x 27-30, y 20-22; MakerWorld 2028170), white plastic pry stick (`tools_04`, bottom, x 13-26), white spudger (`tools_03`, x 4-5.5).

**Bag `BENCH + FASTENERS`** (sub-bags):
- `SCREWS + NUTS` (existing, stays closed; the washer zip bag with its label goes in unopened, `tools_05`, x 17-27).
- `SOLDERING`: black iron tray (`tools_04`, x 2-9), coil iron stand (`tools_04`, x 9-15), yellow iron holder with the extra tip beside it (`tools_04`, x 15-20, y 15-21), yellow sponge (`tools_03`, x 18-22), solder tube (`tools_03`, y 5-8), the printed red solder-wire holder (`tools_02`, x 15-22, y 0-8; partial print, works as is), solder wick (`tools_02`, y 20-25). The iron itself stays out of the bags.
- `DRIVERS`: the printed revolver screwdriver (`tools_03`, x 12-22, y 16-20; stuck on the fast, low-torque speed) with its support stand (the black part, `tools_03`, x 17.5-22, y 21-25) (The yellow multi-tool pen, which carries a small bubble level for the balance trim, moved to the blue box, 2026-12-21.) Nothing else goes in `DRIVERS`.
- `GLUE + GREASE`: Gorilla super glue (`tools_02`, y 8-13), plumber's silicone grease (`tools_04`, bottom left), the clear double-sided acrylic adhesive squares (60 x 60 x 1 mm, 10 pcs, `tools_05`, x 1-17, y 1-22; leave them in their bag).
- `tools_03`'s two USB sticks (x 7-9 and x 17-22, y 9-12) and the hacksaw blades' packaging stay out of both bags: sticks go in `MISC` (in `ELECTRONICS`).

**Bag `BALANCE MATERIALS`** (sub-bags; it must not stay one mixed bag):
- `FAB BOARDS`: arm x5, elec_board x10, clamp_ground x5, clamp_plate x5 (arrived 2026-11-26, in the bag; soft contact only; the ENIG pads scratch), and the `main_board` boards (2 assembled, 3 bare, arrived 2026-11-30; the user filed them here with the other PCBs).
- `PRINTED FRAME`: `base` (the baseplate everything is bolted to), `gantry` (the upright frame that holds the torsion head), `head` (the round torsion head that sits in the gantry and carries the strip's upper clamp), and the four enclosure corner posts `encl_post_nn`, `encl_post_np`, `encl_post_pn`, `encl_post_pp` (the two letters are the corner's sign in x and y: n negative, p positive) with their four inner corner bars `encl_post_nn_bar`, `encl_post_np_bar`, `encl_post_pn_bar`, `encl_post_pp_bar` (separate pieces the wall slots cut out of each post).
- `PRINTED SMALL`: `sensor_bracket` (holds the optical sensor around the arm's flag), `damper_holder` (holds the four damper magnets either side of the vane), `elec_bracket` (holds the fixed calibration electrode board), `vane_holder` (the one moving printed part: carries the copper vane on the arm), the four lid shelves `encl_shelf_nx_0`, `encl_shelf_nx_1`, `encl_shelf_px_0`, `encl_shelf_px_1`, and two printed copies of `fixture_cal_rider` (the STL holds one rider; calibration riders: saddles that clip over the arm board's top edge with a seat on top for the 1 g weight or a bent filament piece, used in pairs for the added-inertia calibration, `docs/procedures.md` B.1).
- `JIGS`: the two printed Printables-handle thumbscrews (printed 2026-12-01; they go with the Printables handle, which prints Dec 2), `fixture_strip_guide` (guides the knife when cutting the 4 mm strip), `fixture_gap_gauge` (a 1.00 mm gauge for setting the electrode gap), `fixture_hacksaw_handle_body` and `fixture_hacksaw_handle_cover` (the printed handle that holds the hacksaw blade; the two printed bodies went into the arm cradle), and the finished open-torsion-balance arm cradle (the two bodies and `fixture_arm_cradle_floor` taped together, not glued; stored here by the user 2026-12-05; reusable if the arm is ever re-hung). The brass-rod saw guide (`fixture_saw_guide_base` and the four blocks) is retired (2026-12-07; it cannot clamp the rod): to be binned.
- `ENCLOSURE PRINTS`: the six strips now (the four `encl_print_wall_*_mullion` wall strips and the two `encl_print_lid_*_mullion` lid strips); the wall plates `encl_print_wall_*_a` / `_b` and lid tiles `encl_print_lid_*_a` / `_b` later (flat, a large freezer bag).
- Where the files are: all of these are STL files in `open-torsion-balance/hardware/balance/cad/` under the names above. `balance.3mf` in the same folder holds 36 of the 66 STL files (read 2026-11-21; the user is adding the rest when a part's file must be identified): the 19 original ones (`base`, `gantry`, `head`, `sensor_bracket`, `damper_holder`, `elec_bracket`, `vane_holder`, the four `encl_post_*`, the four `encl_shelf_*`, `fixture_gap_gauge`, `fixture_saw_guide_base`, `fixture_saw_guide_plate`, `fixture_strip_guide`) plus `fixture_cal_rider`, the two `fixture_hacksaw_handle_*` parts, the twelve `encl_print_wall_*` plates and the two `encl_print_lid_*_mullion` strips. Still only STL files: the corner bars `encl_post_*_bar`, the four `encl_print_lid_*_a/_b` tiles, the older `encl_lid_*`, `panel_*`, `arm`, `elec_board`, `clamp_*`, `strip`, `vane`, `ballast`, `magnet_*`, `hw_*` and `dut_card`. The 3MF's object names are the STL file names.
- `STRIP SHEET`: the 0.05 mm stainless roll alone, loose, no creases, always on top of the bag (nothing pressing on it); the cut torsion strip (made 2026-11-22, in its own small bag labelled `TORSION STRIP`) goes in here with the roll, also on top.
- `BRASS + COPPER`: brass rod, five copper pads, copper foil tape, PE foam tape.
- `CALIBRATION`: the 0.1 g scale, the 1 g weight, and the 1-20 g set (arrived 2026-11-26; nickel-plated steel: keep away from the N42 discs, which stay in `MISC`).
- `CABLES`: the JST-SH cables (and the `GROUND WIRE` if the balance is ever taken apart).

**Blue box** (the user's blue tool box, from 2026-12-21; contents photographed that evening, mat coordinates in cm, x across the top ruler, y down the right ruler, portrait, mat 22 x 30): the mechanical pencil and the yellow multi-tool pen (moved here by the user; neither is in the photo, so they sit in the box besides it); white plastic spudger or pry stick (x 0.5-2.5, y 1-11; from the phone-repair tool set that makes up much of this box; not the printed spudgers); five steel L-shaped hex keys of different sizes (left edge, x 0.5-5, y 1-13 and 15.5-27); three SIM-eject pins and a looped one (x 5-8 and 7-9, y 5-11 and 16-22); white-handled cleaning brush with a hole (x 9-11.5, y 4-8.5); a clear suction cup with a yellow knob (x 1-5, y 12-17); four blue guitar-pick style pry tools (x 7-11, y 10-17.5) and a pale-blue/white one (x 7.5-10.5, y 24-28); a small socket-head screw (x 8-10.5, y 18.5); about five small black screws (x 3-7, y 24-29); two blue C-clips (x 6-8, y 22-24); a flat washer with a pin (x 6-8, y 20); a large black printed allen-key handle with its 2.5 mm L key in it (Printables 620223; x 6-22, y 0-3.5; read from the photo: the key's short leg shows at the side); the 10 g tube of printer grease from the Creality K1's accessory kit (x 13-21.5, y 4-8; label `CX&HL`, net 10 g; kept for the X/Y/Z axis lubrication at 500 h of printing); the printed pin vise (x 13-22, y 8-10; Printables 133502); four jeweller's screwdrivers in gold, blue (marked 0.8, ELECKNG), green and purple (x 11-22, y 10-17.5; the gold one is not the multi-tool pen); a Fuller 804 Phillips screwdriver with a yellow handle (x 10-22, y 19-21); a steel spatula-type spudger (x 10-22, y 21-23); a small black-handled flat screwdriver (x 13-22, y 23-25); a chrome L-shaped socket wrench (x 12-22, y 26-29).

Not bagged: USB cables, the mains adapters, the soldering iron itself, the 30 cm steel ruler, the kitchen level and the spare X-acto blades.


**Placement notes:**

- **Magnets.** The 6×3mm N42 discs are kept bubble-wrapped in `MISC`, away from
  the Hall sensors in `SWITCHES / SENSORS`. They can't damage the FX2LP board
  next to them in `MISC`: nothing on it stores data magnetically (the firmware
  loads from the host, the EEPROM is not a magnetic part), and a disc this size
  is not strong enough to induce harmful currents by moving past it. The things
  that do care are hard drives (the two drive enclosures on the bench), magnetic
  stripe cards, and a Hall sensor whose reading will jump while a disc is near
  it. Steel tweezers and screwdriver tips pick up a magnetized edge, which is
  a nuisance, not damage.
- **Look-alike parts get a baggie each, labelled**: 49E vs SS49E (the SS49E
  listing also sold latching types, and the TO-92 body looks like a transistor
  or the TL431A), the 1W 0.1Ω/1Ω resistors vs the quarter-watt ones, leaded vs
  bare piezo. Already the case for the 1W resistors.
- **1kΩ and 10kΩ differ in one colour band** (`brown black black brown brown`
  against `... red brown`), and a 10kΩ was found in the lock-in's 1kΩ slot on
  2026-10-05; `measurement_tools/resistance_measurement` is the arbiter.

---

## LEDs

| Component  | Quantity |
|------------|----------|
| Red LED    | 10       |
| Blue LED   | 10       |
| Green LED  | 10       |
| White LED  | 10       |
| Yellow LED | 10       |
| RGB LED    | 1        |

One red 5 mm LED measured 2026-12-08: body 4.6 mm, rim 5.0 mm, body length 8.6 mm.

---

## Resistors

All values below are the SunFounder Thales kit's standard **1/4W (0.25W)**
axial resistors — the kit does not include any higher-wattage part. No
value/quantity row in this table is individually rated ≥1W. The 1W parts on
hand are not from the kit: the 0.1Ω and 1Ω metal-film resistors listed under
"Prototyping, Analog ICs & Test Equipment" below. A circuit needing more than
~0.2W of continuous dissipation at another value needs a series/parallel
network of these to spread the load. See
`lab/measurement_tools/fuse_test_voltmeter/breadboard.md` for a worked
example (RXEF050 tier's 10 Ω test load).

| Value   | Quantity |
|---------|----------|
| 10 Ω    | 10       |
| 100 Ω   | 10       |
| 220 Ω   | 10       |
| 330 Ω   | 10       |
| 1 kΩ    | 10       |
| 2 kΩ    | 10       |
| 5.1 kΩ  | 10       |
| 10 kΩ   | 10       |
| 100 kΩ  | 10       |
| 1 MΩ    | 10       |

**2026-09-13 bin-mixup caution:** a resistor pulled for the 10 kΩ role in
`oscillators/ne555_astable`'s output divider turned out to actually be a
220 Ω part (confirmed both by color bands and by
`measurement_tools/resistance_measurement`) — see that circuit's
`README.md` § Validation. Quantities above are unaffected (still 10 of
each), but treat any already-placed 10 kΩ/220 Ω pull from this kit as
worth re-checking with `resistance_measurement` before trusting it in a
new build, rather than by eye alone.

---

## Active Components and Sensors

| Component                     | Quantity | Notes                              |
|-------------------------------|----------|------------------------------------|
| S8550 Transistor (PNP)        | 2        |                                    |
| S8050 Transistor (NPN)        | 2        |                                    |
| Tilt Switch                   | 1        |                                    |
| Potentiometer                 | 1        |                                    |
| 100 nF Capacitor              | 10       |                                    |
| 10 nF Capacitor               | 10       |                                    |
| Photoresistor (LDR)           | 2        |                                    |
| Thermistor (NTC)              | 1        | Suspect faulty — prefer photoresistor for initial analog experiments |
| 9G Servo                      | 1        |                                    |
| PIR Motion Sensor             | 1        |                                    |
| 74HC595 Shift Register        | 1        |                                    |

---

## Output and Interface

| Component               | Quantity | Notes                        |
|--------------------------|----------|------------------------------|
| Passive Buzzer          | 1        |                              |
| Active Buzzer           | 1        |                              |
| 7-Segment Display       | 1        |                              |
| I2C LCD 1602            | 1        |                              |
| WS2812 RGB LED Strip    | 1        | 8-LED strip                  |
| Slide Switch            | 5        | 3-pin SPDT slide switch (SunFounder Thales kit part). Pin 2 (middle) is the fixed/common contact; sliding the bar left connects pin 2 to pin 1, sliding it right connects pin 2 to pin 3 — one throw is always made, never both open at once. No printed pin markings; identify pin 2 by continuity/position (it's the one that stays connected across both slide directions) rather than by probing for a floating pin. Used as an ARMED/DISARMED signal switch (pin 2 to a GPIO with the GPIO's internal pull-down enabled, pin 1 to 3V3, pin 3 left unconnected — only one throw is ever wired to a rail, since the switch never bridges both outer pins at once, so wiring the second outer pin to GND would do nothing but invite a bridging risk for no benefit; the GPIO reads a defined HIGH on the 3V3 throw and a defined pulled-down LOW on the unconnected throw) in `lab/measurement_tools/fuse_test_voltmeter/`, gating trip/reset detection so manually connecting/disconnecting the battery under test isn't misread as a fuse trip. |
| Push Button             | 10       | Used as a "ready" signal (Pin.PULL_UP, active-low) in circuits that need to pause mid-run for a physical action — `mpremote run` can't forward keystrokes for `input()`, so a hardcoded countdown was the old workaround; a button removes the time pressure. See `lab/signal_conditioning/voltage_reference_lm358/` |

---

## Prototyping and Cables

| Component              | Quantity | Notes                                                    |
|--------------------------|----------|-------------------------------------------------------------|
| Breadboard (full)      | 1        | 830-point                                                 |
| Breadboard (full, second) | 1  | 830-point, the same as the first (ordered 2026-10-05 as "800-point"); for builds that stay assembled; arrived by 2026-10-17 |
| `clamp_ground` FR4 boards (JLC, 1.2 mm, 16 x 14 mm, ground pad and plated hole) | 5 | Received 2026-11-14 (placed 2026-11-06). All five pads look the same (the colour difference in the photo was lighting). Bag: not recorded |
| `elec_board` electrode FR4 boards (JLC, 1.2 mm; pad face and SIG/GUARD silk side) | 10 | Received 2026-11-16 (placed 2026-11-05): 5 ordered, 10 delivered; all intact (dark look in the photos is reflection). Photos in `open-torsion-balance/docs/img/elec_board_electrode_*_2026-11-16.jxl`. Bag: not recorded |
| `arm` FR4 boards (JLC, 1.2 mm, 208 x 60 mm, black mask, ENIG pads) | 5 | Received 2026-11-18 (placed 2026-11-03). All five intact; photos in `open-torsion-balance/docs/img/arm_*_2026-11-18.jxl`. Bag: not recorded |
| `main_board` PCBA (JLC Economic PCBA, 4 layers, 120 x 90 mm, LIS2DW12 U7 not placed) | 2 | Received 2026-11-30 (placed 2026-11-18, UPS; import charges paid 2026-11-27). Photos looked at: nothing visibly missing or damaged. For `docs/bringup.md` sections 0-1. Bag: `BALANCE MATERIALS`, sub-bag `FAB BOARDS` (filed by the user with the other PCBs) |
| `main_board` bare PCB (same design, no parts) | 3 | Received 2026-11-30 with the assembled boards. Bag: `BALANCE MATERIALS`, sub-bag `FAB BOARDS` (with the other PCBs) |
| Breadboard (mini SYB-170) | 1     | 170-point, black; from a 6-in-1 color pack (AliExpress). See `lab/docs/orders.md` / `lab/docs/parts_reference.md` for full specs |
| Micro USB Cable        | 1        | For Pico power + data                                     |
| Mini-USB Cable         | 1        | Acquired directly (non-AliExpress) 2026-09-24; removed from the AliExpress cart. Used with `SCOPELA`'s CY7C68013A board |
| M3 hex nut, black carbon steel | 55 | AliExpress item 4000602853448; magnetic (keep clear of the balance's moving parts); bag `BENCH + FASTENERS`, sub-bag `SCREWS + NUTS` |
| M3 thin hex nut, DIN439, 304 stainless | 20 | Received 2026-11-09 (AliExpress item 1005010507401042). 10 go on the balance's moving arm and vane holder, 10 spare; thinner than the standard nut, so they sit loosely in the captured pockets. Magnet check on arrival not yet reported. Bag: `BENCH + FASTENERS`, sub-bag `SCREWS + NUTS` (M3 hardware; confirm) |
| M3 recessed pan head screw, GB818, 304 stainless, 10 mm | 50 | bag `BENCH + FASTENERS`, sub-bag `SCREWS + NUTS` |
| M3 recessed pan head screw, GB818, 304 stainless, 12 mm | 50 | bag `BENCH + FASTENERS`, sub-bag `SCREWS + NUTS` |
| M3 recessed pan head screw, GB818, 304 stainless, 14 mm | 50 | bag `BENCH + FASTENERS`, sub-bag `SCREWS + NUTS` |
| Stainless steel sheet, 304, 0.05 × 100 × 1000 mm | 1 | Received 2026-11-05. Torsion strip stock (the 4 mm strip is cut from it); arrived as a roll; keep it loosely rolled with nothing pressing on it, no creases. Disc-magnet check 2026-11-06: no pull. Bag: `BALANCE MATERIALS`, sub-bag `STRIP SHEET` |
| Foam tape, double-sided PE, 3 mm × 10 m, 0.3 mm thick | 1 | Received 2026-11-05. Enclosure slot shim and lid seal. Bag: `BALANCE MATERIALS`, sub-bag `BRASS + COPPER` |
| Copper pad, 20 × 20 × 0.3 mm | 5 | Received 2026-11-05. Damper vane and trim weights; listing's spec table says "Carbide": magnet check pending. Bag: `BALANCE MATERIALS`, sub-bag `BRASS + COPPER` |
| Copper foil tape, conductive adhesive, 10 mm × 1 m | 1 | Received 2026-11-05. Trim material, spare ground strap. Bag: `BALANCE MATERIALS`, sub-bag `BRASS + COPPER` |
| Brass rod, 10 mm diameter × 100 mm | 1 | Received 2026-11-05. One saw cut makes the balance's ballast; the 100 mm length is the listing's figure, not yet measured; diameter 9.8 mm (calipers, 2026-12-08). Bag: `BALANCE MATERIALS`, sub-bag `BRASS + COPPER` (or beside it if it will not fit) |
| Stainless flat washer, DIN125, M3 x 7 x 0.5 mm | 100 | Received 2026-11-20 (2026-11-10 AliExpress order, 4000174460068). The balance needs about 20. Bag: `BENCH + FASTENERS`, sub-bag `SCREWS + NUTS` |
| Mini hacksaw blade, 6 in, 24T, 150 x 6 x 0.4 mm | 10 | Received 2026-11-20 (1005001586493266). For the brass ballast cut in the printed handle. Bag: `HAND TOOLS`, sub-bag `CUT + FILE` |
| Diamond needle file set, 14 cm, 2 pcs | 1 | Received 2026-11-20 (1005007161620280). Flat (user, 2026-11-20). Bag: `HAND TOOLS`, sub-bag `CUT + FILE` |
| LR44 button cell, 1.55 V | 5 (1 in the calipers) | Received 2026-12-07 (2026-11-10 order, 1005005805225475); the calipers work with one. Bag: `HAND TOOLS`, sub-bag `MEASURE` (spares with the calipers) |
| JST-SH 1.0 mm 2-pin cable, 10 cm, flying leads | 5 | Received 2026-11-20 (1005004138501132). Strip-sensor and plate-driver leads. Bag: `BALANCE MATERIALS`, sub-bag `CABLES` |
| Digital pocket scale, 0.1 g / 0.5 kg | 1 | Received 2026-11-20 (32454982206). Powers on and off (user). Takes AAA cells (none included). Zero and 1 g check passed 2026-11-27 (1.0 g with both 1 g pieces; 2/5/10/20 g read 2.0/5.0/10.0/20.0 g). Bag: `BALANCE MATERIALS`, sub-bag `CALIBRATION` |
| Calibration weight, 1 g | 1 | Received 2026-11-20 (1005005924323638). Not magnetic (N42 disc test by the user, 2026-11-20). Bag: `BALANCE MATERIALS`, sub-bag `CALIBRATION` |
| Calibration weight set 1/2/5/10/20 g, nickel-plated steel | 1 set | Received 2026-11-26 (1005005974937195, 2026-11-14 order). Seller tolerance claim +/-0.003 g, not testable on the 0.1 g scale; weighed 2026-11-27: 1/2/5/10/20 g read 1.0/2.0/5.0/10.0/20.0 g; diameters (calipers, 2026-12-08): 20 g 12.9 mm, 10 g 9.7 mm, 5 g 7.9 mm. Keep away from the N42 discs (`MISC`, a different bag). Bag: `BALANCE MATERIALS`, sub-bag `CALIBRATION` |
| Safety glasses, SCVCN photochromic cycling glasses | 1 | Received 2026-11-26 (1005010228786764, 2026-11-14 order). For the brass hacksaw cut. Bag: `HAND TOOLS`, sub-bag `CUT + FILE` (next to the blades and files they are used with) |
| Ground wire, open-torsion-balance upper strip clamp | 1 | Prepared 2026-11-29 from the longest Dupont male-male jumper (about 24 cm, white): one Dupont housing cut off, 5 mm stripped and tinned; the other end keeps its Dupont pin until assembly.md 8.3 decides the join. Installed in the balance (assembly.md 5.1), so not in a bag; if the balance is taken apart: label `GROUND WIRE`, bag `BALANCE MATERIALS`, sub-bag `CABLES` |

---

Jump wires and Dupont jumpers are not tracked here: circuits assume enough
are on the bench.
Exception: a jumper converted into a dedicated part (cut, stripped, tinned for one
assembly step) is tracked, with its own label and bag: e.g. the open-torsion-balance
ground wire for the upper strip clamp (prepared from a Dupont jumper; logged above).

---

## Microcontroller

| Component              | Quantity | Notes                         |
|------------------------|----------|-------------------------------|
| Raspberry Pi Pico      | 1        | RP2040, no wireless           |
| RP2040-Zero (USB-C, 18×23.5mm, castellated) | 1 | Ordered 2026-10-05, arrived by 2026-10-17. Headers came with it, not yet soldered. Second RP2040 for semi-permanent builds; see `parts_reference.md#rp2040-zero` for the pinout differences from the Pico |

---

## Power Supply & Protection Components

For the `lab/` repo's spacetime research PSU tiers (`psu_ultralow`,
`psu_low`). Full specs and datasheets in `lab/docs/orders.md` and
`lab/docs/parts_reference.md`.

| Component                              | Quantity | Notes                                                           |
|------------------------------------------|----------|--------------------------------------------------------------------|
| Polyfuse RXEF005 (0.05A / 50mA)         | 20       | Received 2026-08-21; validated 2026-08-30 — all 20 units PASS (trip + reset confirmed) via `lab/measurement_tools/ammeter_10ohm/`, superseding the earlier `fuse_test_voltmeter` voltage-probe approach |
| Polyfuse RXEF050 (0.5A / 500mA)         | 20       | Received 2026-08-21; validated 2026-08-30 — all 20 units PASS (trip + reset confirmed) via `lab/measurement_tools/ammeter_1ohm/` |
| 1N5817 Schottky diode (1A 20V, DO-41)   | 20       | Received 2026-08-21; 2 of 20 confirmed-good via GP26 divider check (`psu_4xaa`'s unit — curled legs/no tape; `psu_low_v2`'s unit — no legible cathode band, was installed backward at first, then corrected). Remaining 18 straight-legged/taped, untested — verify forward drop/orientation per unit before use in `psu_3xaa` or elsewhere; see `parts_reference.md#1n5817-schottky-diode` |
| Lenovo 65W USB-C PD wall adapter        | 1        | On the bench; profiles per `lab/docs/general_purpose_circuit_dependency.md`'s `PSUMEDHIGH` node (20V/3.25A, 15V/3A, 9V/2A, 5V/2A). Outputs nothing above USB default without a PD sink board negotiating it — see the PD trigger board in `lab/docs/orders.md` |
| DC barrel wall adapter, 12V/1A (label "PSU") | 1 | Read 2026-09-25: input 100–240V~ 50/60Hz 1.2A, output 12V DC 1A, positive centre, made 2007. Plugged into one of the two drive enclosures. Passes the voltage, polarity and current checks for `psu_medlow_lm317`'s SparkFun kit; the label doesn't print the plug size, so the barrel is confirmed only by the fit test when the kit arrives |
| DC barrel wall adapter, 12V/1.2A (CS-1208200) | 1 | Read 2026-09-25: input 100–240V~ 1.5A max 50/60Hz, output 12V DC 1.2A, centre positive. Plugged into the other drive enclosure. Same result as the adapter above — passes on the label, plug size unconfirmed. Either one can feed the SparkFun kit; the other stays with its enclosure |
| AA battery holder (1×AA, single-cell)  | 5        | 5 received 2026-08-21 (the only batch); 4 were used in `psu_4xaa` (since disassembled; all 5 are back in inventory). Ready for direct use in `psu_ultralow_v1`/`psu_low_v2`. Confirmed-working temporary lead termination (2026-08-28, ahead of the wire stripper order arriving): twist a bare solid-core jump wire around each bare holder lead and wrap in electrical tape — no soldering/crimping needed. Treat as a stand-in until leads are stripped/soldered to Dupont connectors, not a wiring defect if seen on a breadboard. All five are on hand: `psu_4xaa` is the largest series stack, and nothing on this bench runs two AA-cell supplies simultaneously (each build is disassembled after its own bench check, see `lab/docs/kb/circuit_lifecycle_and_repo_scope.md`). |

---

## Prototyping, Analog ICs & Test Equipment

For the `lab/` repo's spacetime research build. Full specs and datasheets
in `lab/docs/orders.md` and `lab/docs/parts_reference.md`.

| Component                              | Quantity | Notes                                                           |
|------------------------------------------|----------|--------------------------------------------------------------------|
| Breadboard (mini SYB-170, 2pk)         | 2        | Received 2026-08-24; separate listing from the black SYB-170 already in "Prototyping and Cables" above |
| Breadboard (MB-102, 400-point)         | 1        | Received 2026-08-24; 300 terminal + 100 distribution-bar tie points |
| CD4066BCN (quad bilateral switch, DIP-14) | 10    | Received 2026-08-24; analog switch/mux — see `lab/measurement_tools/cd4066_switch_tester/` for the per-unit bring-up check before trusting one in a downstream design. All 10 units' switch 1 (I/O A pin 1 / I/O B pin 2 / control pin 13) bench-tested PASS 2026-08-28 after an earlier FAIL was root-caused to DIP pin misidentification, not a bad chip — see `lab/docs/parts_reference.md` for the correct pinout before wiring. Switches 2–4 on each chip are not yet individually tested. |
| LM358P (dual op-amp, DIP-8)            | 10       | Received 2026-08-24; budget op-amp for bring-up circuits — see `lab/signal_conditioning/voltage_reference_lm358/` |
| TYPE-C Female Test Board (USB3.1 16P → 2.54mm) | 1 | Received 2026-08-24; **not being used** (`psu_medlow_usbc` shelved 2026-09-23); blue variant, pads `CC2, D+, D-, SBU1, SBU2, CC1, VBUS, GND` per `lab/docs/parts_reference.md#usb-c-16-pin-test-breakout-board` |
| Fuse holder, panel-mount (6×30mm, 10A/250V)   | 1        | Received 2026-09-01; EGBO panel-mount socket, opening 12/14mm, rated 10A/250V. Pairs with the 2A glass fuse below for the `psu_medlow` protection tier. See `lab/docs/parts_reference.md#panel-mount-fuse-holder` |
| NE555 timer IC (DIP-8)                        | 10       | Received 2026-09-01; **all 10 units bench-tested PASS 2026-09-13** via `lab/oscillators/ne555_astable/` (swapped through the same socket/divider, `psu_4xaa`, `oscillation_probe`) — swing ~2.2-2.25V, crossings in the low hundreds, none pinned/stuck. One unit reassembled 2026-09-19 to feed `lab/signal_conditioning/phase_detector/`'s bench test (tier4 `PHASED`), then disassembled 2026-09-21 per this repo's ephemeral-circuit convention — all 10 back in inventory. Also candidate for tier2 `FREQC` (frequency counter). See `lab/docs/parts_reference.md#ne555-timer` and `lab/oscillators/ne555_astable/README.md` § Validation. |
| Glass tube fuse, 6×30mm 250V 2A (fast-blow)   | 10       | Received 2026-09-01; untested/not yet validated per-unit — no per-unit test jig built yet for this bulk consumable-fuse batch. Pairs with the panel-mount holder above for `psu_medlow`. See `lab/docs/parts_reference.md#glass-tube-fuses-6x30mm` |
| 3296 trimming potentiometer, 10 kΩ            | 10       | Received 2026-09-01; single-turn cermet trimmer (listing's "multi-turn" claim not yet verified against the physical part). Used as Rb (0-10kΩ, wired as a glitch-safe 2-terminal rheostat) in the `lab/oscillators/ne555_astable/` tier1 `OSC` design — bench-tested 2026-09-13, reassembled 2026-09-19 to feed `lab/signal_conditioning/phase_detector/`'s bench test, then disassembled 2026-09-21 per this repo's ephemeral-circuit convention — all 10 back in inventory. See `lab/docs/parts_reference.md#3296-trimming-potentiometer` |
| TL431A precision shunt reference (TO-92)      | 5        | Received 2026-09-01; untested. Adjustable 2.5–36V bandgap reference — candidate alternative/upgrade to the LM358 divider-buffer for tier1 `REF`; needs an external pull-up/current source into Cathode (sink-only device). See `lab/docs/parts_reference.md#tl431a-precision-shunt-reference` |
| Metal film resistor, 1% 1W, 0.1Ω              | 20       | Received 2026-09-03; untested. Not a random assortment pull — the AliExpress listing offers an assortment of values to choose from, and this was one of two values specifically selected (20 units each; see the 1Ω row below), no other values included. Intended to replace the jumper-wire-chain shunt currently used in `lab/measurement_tools/ammeter_1ohm/` (see `lab/measurement_tools/resistance_measurement/`) with an actual resistor; also 1W-rated, above the SunFounder Thales kit's 1/4W ceiling. See `lab/docs/parts_reference.md#metal-film-resistor-kit-1w-1`. |
| Metal film resistor, 1% 1W, 1Ω                | 20       | Received 2026-09-03; untested. The second of the two specifically-selected values from the same listing/order as the 0.1Ω row above (not a separate order). Not currently assigned to a tier — a tier3 `OHMMETER` 4-wire Kelvin upgrade would use this alongside the 0.1Ω value, but `lab/measurement_tools/resistance_measurement/` (2-wire divider) already satisfies the present need; deferred until something specifically needs the improved precision (see `lab/docs/TODO-arcticoder.md`). See `lab/docs/parts_reference.md#metal-film-resistor-kit-1w-1`. |
| PT334-6C photodiode (5mm)                     | 10       | Received 2026-09-03; 1 of 10 exercised, 9 untested. Body 4.8 mm, rim 5.1 mm, body length 8.5 mm (calipers, 2026-12-08). Silicon PIN photodiode, used (1 of 10) in `lab/signal_conditioning/transimpedance_amplifier/` (tier2 `TIA`, bench-tested 2026-09-17, light-dependent output confirmed) alongside an on-hand LM358P. See `lab/docs/parts_reference.md#pt334-6c-photodiode`. |
| Multilayer ceramic capacitor assortment, 50V (10 values, 10pF-100nF) | 300 | Received 2026-09-10 (ordered 2026-08-30); untested. Physical EIA 3-digit codes confirmed against all 10 ordered values — see `lab/docs/parts_reference.md#multilayer-ceramic-capacitor-assortment-50v` for the decode table. Operating temperature still unresolved (listing self-contradicts). **Not** in scope for `lab/measurement_tools/capacitance_bridge/`'s RC charge-time technique (see that circuit's README § Range — its charge times at this range are microseconds, too fast for Pico ADC polling). |
| Aluminum electrolytic capacitor kit, 16V/25V/50V (12 values, 1µF-470µF) | 120 | Received 2026-09-10 (ordered 2026-08-30); untested. Polarized, radial-lead DIP-style, ±20% tolerance. See `lab/docs/parts_reference.md#aluminum-electrolytic-capacitor-kit-1665025050v` for the full per-value table. This is the range `lab/measurement_tools/capacitance_bridge/` (tier3 `CAPBRIDGE`, designed/simulated 2026-09-13) targets — its 10µF design/test point comes from this kit. |
| TL082 JFET-input dual op-amp, DIP-8 | 10 | Received 2026-09-12 (ordered 2026-09-03). 1 unit built & bench-tested 2026-09-15 in `lab/signal_conditioning/electric_field_probe/` (tier5 `EPFIELD`) — confirmed working, then broken back down per this repo's ephemeral-circuit convention. A second unit was assigned to `lab/signal_conditioning/charge_amplifier/` (tier5 `CHGAMP`); that build attempt was paused (piezo lead-soldering failed without flux) and this unit returned to inventory unused — retry once the leaded-piezo replacement arrives, see `lab/docs/TODO-arcticoder.md`. 8 of 10 untested. See `lab/docs/parts_reference.md#tl082-jfet-input-dual-op-amp`. |
| MF52AT NTC thermistor, 10kΩ, B3950, 1% | 10 | Received 2026-09-12 (ordered 2026-09-03); 1 of 10 exercised, 9 untested. 1 of 10 used in `lab/safety/thermal_monitor/` (safety `THERM`), bench-tested 2026-09-21 (alarm trip itself not yet exercised) — the existing thermistor in this table (Active Components and Sensors, above) is flagged "suspect faulty." See `lab/docs/parts_reference.md#mf52at-ntc-thermistor-10k`. |
| IRLZ44N logic-level N-channel MOSFET, TO-220 | 1 | Received 2026-09-12 (ordered 2026-09-03); untested. The only unit on hand is used in `lab/protection/active_current_limiter/` (general-purpose `ACTIVELIM`), designed/simulated 2026-09-13, not yet physically assembled — returns to this inventory once that build's bench check passes (per this repo's ephemeral-circuit convention) and can then serve tier7 `HVPULSE` (still blocked on a scope decision, not a part — see `lab/docs/TODO-agent.md`); a second unit is only needed if both circuits must be assembled simultaneously, not the case today (see `lab/docs/kb/circuit_lifecycle_and_repo_scope.md`). See `lab/docs/parts_reference.md#irlz44n-logic-level-mosfet`. |
| Piezo element, 12mm disc | 19 (usable); 1 destroyed | Received 2026-09-12 (ordered 2026-09-03). 1 of 20 destroyed 2026-09-16 attempting to solder leads onto it without flux for `lab/signal_conditioning/charge_amplifier/` (tier5 `CHGAMP`). That build attempt was paused as a result — the rest of its parts (a TL082, resistors, a capacitor) also came back to inventory rather than staying mid-assembly. **2026-09-19 decision: retry with a leaded piezo disc ordered separately, rather than sourcing flux for this bare-disc batch** (see `lab/docs/TODO-arcticoder.md`). The 19 bare discs stay in inventory, untested, as a reserve. See `lab/docs/parts_reference.md#piezo-element-12mm-disc`. |
| SN74HC86N quad 2-input XOR gate, DIP-14 | 1 | Received 2026-09-12 (ordered 2026-09-03). The only unit on hand is bench-tested PASS 2026-09-19 in `lab/signal_conditioning/phase_detector/` (tier4 `PHASED`, feeds tier6 `LOCKIN`) — only gate 1 of 4 on the chip was wired. Disassembled 2026-09-21 per this repo's ephemeral-circuit convention — back in inventory. See `lab/docs/parts_reference.md#sn74hc86n-quad-2-input-xor-gate`. |
| KY-003 A3144 Hall sensor breakout module | 1 | Received 2026-09-12 (ordered 2026-09-03); untested. Fills the tier5 `HALLAMP` gap only partially — this is a digital switch-output Hall IC, not the linear analog sensor the gap called for. See `lab/docs/parts_reference.md#ky-003-a3144-hall-sensor-breakout-module`. |
| GY-521 (MPU6050) 3-axis gyro/accelerometer module | 1 | Received 2026-09-20 (ordered 2026-09-10); untested; **header pins bridged since 2026-09-24: clear with solder wick before powering (the user can do this when a build needs it, 2026-12-23).** Substitutes for the originally-scoped ADXL335 to fill the tier5 `ACCELIF` gap. Designed/simulated 2026-09-23 as `lab/signal_conditioning/accelerometer_interface/`, not yet built. See `lab/docs/parts_reference.md#gy-521-mpu6050-3-axis-gyroaccelerometer-module`. |
| EZ-USB FX2LP CY7C68013A USB core board (SCOPELA logic analyzer) | 1 | Received 2026-09-20 (ordered 2026-09-10); enumerates as `04b4:8613` with jumper J4 removed (keep J4 out). *Is* the `SCOPELA` tier purchase itself, not a component — no circuit design needed. **Bench-validated 2026-10-02**: with the Pico's GP15 on pad `PB0` and grounds shared, `sigrok-cli` captures `D0` (so `PB0`→`D0` holds) at 1MHz and 4MHz; 1kHz/25% wave read back as 999.9Hz / 25.0%; no other channel toggled. Under WSL it needs usbipd `bind` + `attach --auto-attach` on the firmware-loaded device (`lab/measurement_tools/logic_analyzer_check/breadboard.md`). Header pads are `PB0`–`PB7`/`PD0`–`PD7`, not `D0`–`D15` (see `parts_reference.md`). Mini-USB port, cable acquired 2026-09-24. See `lab/docs/parts_reference.md#ez-usb-fx2lp-cy7c68013a-usb-core-board-scopela-logic-analyzer`. |
| Color-ring inductor assortment, 0307 1/4W (12 values, 1µH-1mH) — reorder | 120 | Received 2026-09-20 (ordered 2026-09-10); untested — color-band values not yet cross-checked against a known reading. Fills the tier3 `INDBRIDGE` gap; designed/simulated 2026-09-23 as `lab/measurement_tools/inductance_bridge/`, not yet built. See `lab/docs/parts_reference.md#color-ring-inductor-assortment-0307-14w`. |
| Piezo element, 12mm disc, with wire leads (variant "Wire-12mm-10PCS") | 10 | Ordered 2026-10-02, arrived by 2026-10-17; untested. Leaded, so `CHGAMP` needs no soldering to the disc. 5000pF ±30%, resonance 16.5kHz per the listing's 12mm table. For `lab/signal_conditioning/charge_amplifier/`. Keep apart from the 19 bare discs above. See `lab/docs/orders.md`. |
| Linear Hall sensor 49E, TO-92 (variant "10pcs/lot 49E") | 10 | Ordered 2026-10-02, arrived by 2026-10-17. For `HALLAMP` (`lab/signal_conditioning/hall_amplifier/`). Top mark not yet checked. |
| Linear Hall sensor SS49E, TO-92 (variant "SS49E", 5pcs) | 5 | Ordered 2026-10-02 as a replacement for the line above; both orders went through, so 15 in total, arrived by 2026-10-17. Listing bundles latching/switch part numbers: check each top mark before use. Keep apart from the 49E bag. |
| ADS1115 16-bit ADC module (I2C) | 1 | Ordered 2026-10-02, arrived by 2026-10-17; untested. **Headers soldered with bridges on 2026-10-22: clear with solder wick before powering (the user can do this when a build needs it, 2026-12-23).** One unit only; a refund is the plan if it is a dud. For `lab/signal_conditioning/adc_ads1115/`. Headers came with it, not yet soldered. |
| Coin vibration motor, 3V, 10×2.7mm (variant "10Pcs 1027") | 10 | Ordered 2026-10-02, arrived by 2026-10-17; untested. Rated 3V, 80–90mA, stall 120mA max, starts at 2.3V. For `lab/oscillators/vibration_driver/`. |
| Neodymium disc magnet, N42, D6×3mm, radially magnetized (variant "N42 NdFeB D6x3mm/10PCS") | 10 | Ordered 2026-10-05, arrived by 2026-10-17; strength untested. Poles on the curved sides, not the flat faces; for `HALLAMP`'s field source. |

---

## Filament (3D printing)

Creality Hyper PLA, 1.75 mm, all Creality spools. Printing range on every label: nozzle 190-230 °C, fan on. Bed 25-60 °C (cardboard spools; the grey spool's label gives only "tray ≤ 100 °C"). Weights are the user's gross measurements. Remaining = gross − spool tare: an empty cardboard Creality spool is 155-180 g (±10 g with humidity); the grey spool is not cardboard and its tare is not known. Opened unless the user says otherwise. The usage-window photos were transcribed here and deleted (2026-11-07). Empty-spool tares: cardboard 155-180 g; plastic (grey) about 200-240 g.

| Item | Qty | Notes |
|------|-----|-------|
| Hyper PLA Red, cardboard spool, 1 kg net | 1 | **Opened; planned for the hacksaw handle (about 40 g) on 2026-11-15, then the red lid tiles (about 120 g).** Gross 1016 g → about 840 g left (836-861 g). Usage window shows filament across most of its length; the weight is the basis. Bag: not recorded |
| Hyper PLA Grey, plastic spool, 1 kg net | 1 | **Opened (assumed).** Gross 1151 g. Plastic spool: empty tare about 200-240 g (user's figure, average about 220 g), so about 910-950 g left (about 930 g). Winding fills the window to its rim. Label: tray ≤ 100 °C. Bag: not recorded |
| Hyper PLA White, cardboard spool, 1 kg net | 1 | **Unopened** (plastic wrap and desiccant still in). Gross 1224 g, 44-69 g over the expected 1155-1180 g; wrap or desiccant, not checked. Treat as 1 kg. Bag: not recorded |
| Hyper PLA Black, cardboard spool, 1 kg net | 1 | **Opened (before 2026-11-11, per the user).** Last gross 1228 g when sealed (48-73 g over the expected 1155-1180 g); used for the gantry and every frame part since 2026-11-11: about 200 g by 2026-11-12 plus about 70 g on 2026-11-14 (post pp L, wall and lid strips), so an estimate of about 720-750 g left on 2026-11-14 (not weighed). Loaded in the K1 and kept in a sealed freezer bag on a roller (the strand feeds through the bag). Next: the black frame parts; the hacksaw handle uses the red spool. Bag: not recorded |
| Hyper PLA White, cardboard spool, 1 kg net | 1 | **Opened, nearly empty, but kept for use.** Gross 195 g → about 15-40 g left; filament no longer visible in the window. The user wants the rest used: a white print that outlasts it needs a pause at the swap, the next white spool loaded, and a manual extrusion to restore flow (plan with the user when it comes up). Do not discard. Bag: not recorded |
| Hyper PLA Black, cardboard spool, 1 kg net | 1 | **Opened.** Gross 245 g → about 65-90 g left; filament no longer visible in the window. Bag: not recorded |

Printing with these: the balance's frame plan is in `open-torsion-balance/docs/print_requirements.md` (section 6 for the slicer values, the bed capped at 60 °C for Hyper PLA).

---

## Tools

| Component                    | Quantity | Notes                                                    |
|-------------------------------|----------|-------------------------------------------------------------|
| WorkPro 30W Soldering Iron    | 1        | Received 2026-08-24                                        |
| Rosin core solder (tube)      | 1        | Included with iron                                          |
| Soldering iron stand          | 1        | Included with iron                                          |
| Soldering tip, 5/32 in.       | 2        | Included with iron. 2026-12-04: the oxidised one was swapped out and is retired in a ziploc bag (the user did not say which sub-bag); the other is in the iron. The yellow holder's extra tip became the iron's tip. 5 new 30 W pointed tips arrived (reported 2026-12-20; they fit the iron, confirmed 2026-12-21; `orders.md`, 2026-12-03 order). Bag: `BENCH + FASTENERS` / `SOLDERING` (filed by the user). 2026-12-23: a new tip is in the iron, tinned, and solder flows well; the user tins it before putting it away |
| Soldering-tip cleaner, dome stand with wool mesh (ZXC016) | 1 | Arrived (reported 2026-12-20). The listing says plated iron wire, not brass (the user assumes the tips wear faster and keeps spares; no magnet test, 2026-12-21). Replaces the wet sponge; push the tip in, never brush it. Bag: `BENCH + FASTENERS` / `SOLDERING` (filed by the user) |
| 18-in-1 wire stripper/crimper pliers | 1 | Received 2026-09-03; high-carbon steel + PVC handle. Resolves the wire-stripper dependency that was blocking `psu_ultralow_v1`/`psu_low_v2` AA-holder lead termination in `lab/`. |
| Digital calipers (LCD) | 1 | Received 2026-11-09 (AliExpress, with the thin nuts); working since the LR44 cells arrived 2026-12-07. Resolution 0.1 mm (0.01 in), accuracy ±0.2 mm: ask for one decimal. Bag: `HAND TOOLS`, sub-bag `MEASURE` |
| X-acto knife with one blade fitted | 1 | Owned (user, 2026-11-20); the spare blades are stored elsewhere. Strip cutting. Bag: `CUT + FILE` |
| Steel ruler, stainless, 30 cm | 1 | Owned (user, 2026-11-20). Strip cutting. Stays out of the freezer bags for now |
| Yellow multi-tool pen with a built-in small bubble level | 1 | Owned (user, 2026-11-20). This is the bubble level for the balance trim (another small level is on a tape measure in the kitchen). Bag: `DRIVERS` |
| Printed solder-wire holder (MakerWorld 2064457) | 1 | Owned; partial print because of fit issues, works as is. Bag: `SOLDERING` |
| Printed revolver 2-speed screwdriver (Printables 752423) | 1 | Owned; stuck on the fast, low-torque speed. Bag: `DRIVERS` |
| Printed JST tweezers (Printables 461004) | 1 | Owned. Bag: `GRIP + STRIP` |
| Printed wire-brush cap cover (MakerWorld 2028170) | 1 | Owned. Bag: `PRINTER`, with the brush |
| Mechanical pencil | 1 | Owned. Bag: `MEASURE` |
| Soldering-iron holder (yellow) with an extra tip | 1 | Owned. Bag: `SOLDERING` |
| Double-sided clear acrylic adhesive squares, 60 x 60 x 1 mm | 10 | AliExpress 1005008517680972 (variant 60x60 mm, 10 pcs); order date not recorded; count not verified. Bag: `GLUE + GREASE` |
| IKEA FIXA cordless screwdriver, 7.2 V | 1 | Owned (user, 2026-12-06); used to drill the saw guide's holes. Bag: not assigned |
| Pin vise, printed (Printables 133502) | 1 | Owned (user); its PLA chuck cannot hold twist drills (2026-12-06), so it is not a drilling tool. Bag: blue box (2026-12-21) |
| Allen-key handle, printed (Printables 620223) with its 2.5 mm key | 1 | Owned (user). Bag: blue box |
| Spudger set, printed (Printables 238014) | several | Owned (user, 2026-12-23); probably in `HAND TOOLS` / `PRINTER` / `NOZZLES` (the user's best recollection) |
| K1 accessory-kit axis grease, 10 g tube | 1 | For the X/Y/Z lubrication at 500 h total print time (user, 2026-12-23). Bag: blue box |
| Dremel 3000 rotary tool | 1 | Owned (photographed 2026-11-11). Corded, 1/8 in collet, wrench, belt hook. No stand, guard or flex shaft. Bag: not assigned |
| Dremel rotary-tool accessories | 1 set | Photographed 2026-11-11: Dremel reinforced cut-off wheel (31 mm diameter, 1.0 mm thick by the user's measurement), a screw mandrel, five sanding drums, four felt polishing wheels and polishing compound, two aluminium-oxide grinding stones, eight carbide/HSS carving burrs, about five twist drills, a dressing stone. Bag: not assigned |
| Solder wick (desoldering braid), 1.0mm × 1.5m | 1 | Ordered 2026-10-05, arrived by 2026-10-17. Clears the GY-521's bridged header pins (procedure in `signal_conditioning/accelerometer_interface/breadboard.md`) and any bridge on the ADS1115's or RP2040-Zero's headers. Bag: `BENCH + FASTENERS`, sub-bag `SOLDERING` |
