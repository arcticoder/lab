# AliExpress Component Orders

Running log of components ordered for the lab build. Each entry
cross-references which subsystem in
[general_purpose_circuit_dependency.md](general_purpose_circuit_dependency.md)
or [spacetime_circuits_dependency.md](spacetime_circuits_dependency.md) it
supports. Physical part counts are mirrored into
[`inventory.md`](inventory.md), the master inventory (also referenced by
the sibling `pico/` repo via a pointer at `pico/docs/inventory.md`) —
update both files together.

Datasheets/manuals for these parts, where available, are converted to
Markdown under [docs/manuals/](manuals/) (the source PDFs are gitignored;
the converted `.md` files are tracked).

---

## Candidates found, not yet in any cart

Nothing is on order as of 2026-10-19, and no current design needs a purchase:
the function generator is built from parts on hand (`measurement_tools/signal_generator_r2r/`).

### RP2350-Zero (user-sourced boards, 2026-10-19)

- Listing: "1~10PCS RP2350-Zero Mini Development Board RP2350 Based on Raspberry Pi
  RP2350A Dual-Core Built-in 520KB 4MB Flash Type-c USB" —
  [item 1005010561137398](https://www.aliexpress.com/item/1005010561137398.html).
  Found by the user after paying C$1.48 for the RP2040-Zero; price and shipping of
  this one not recorded.
- Worth one board only alongside another need (no shipping fee for it alone). Two
  things to settle first, both in [kb/rp2350_notes.md](kb/rp2350_notes.md): the
  peripheral base addresses differ from the RP2040's (0x40050000 is the system PLL
  there, which this repo's raw-register scripts would write), and chip stepping A2
  has erratum E9 (a pad pull-down can fail).
- Also sourced by the user and not taken: STM32F411 "STM32F103C8T6 CH32F103C8T6 ... STM32F411
  ST-LINK V2" ([item 1005006351138382](https://www.aliexpress.com/item/1005006351138382.html)),
  and ESP32-C3 PRO MINI ([item 1005007403000818](https://www.aliexpress.com/item/1005007403000818.html)).
  Reasons in the kb note.

---

**Both entries below ("USB-C PD trigger board" and "Power resistor assortment") are parked as of 2026-09-24** — they support
`ACTIVELIM`'s bench check, which moved to `TODO-arcticoder.md`'s
"Deferred" section that day: nothing on this bench needs that circuit's
protection yet (it guards `psu_medhigh`/`psu_high`, still Backlog with no
folder), so adding these to cart isn't a real need right now. Revisit
once `psu_medhigh`/`psu_high` is an actual build target — the listings
themselves are still fine candidates then.

### USB-C PD trigger board (fixed/selectable, 5V/9V/12V/15V/20V)

- Listing: "USB Type-c Pd Decoy Trigger Board 100w 5a 5v 9v 12v 15v 20v
  Output Pd 2.0 3.0 Trigger Adapter Cable Connection Polling Detector" —
  [item 1005002483864283](https://www.aliexpress.com/item/1005002483864283.html).
  Found by search 2026-09-22, not vetted beyond the listing text — check
  current price/stock/seller before adding to cart.
- Needed for `protection/active_current_limiter` (`ACTIVELIM`): the
  Lenovo 65W adapter only outputs its PD profiles (5V/2A, 9V/2A, 15V/3A,
  20V/3.25A) once a PD sink controller negotiates one, and none is on
  hand. **The check uses the 5V tap** with the reference divider scaled
  to a ~0.8A trip and two dummy loads (8Ω, 5Ω) — the adapter's 5V
  profile is rated 2A, so a 2A trip can't be shown exceeded at 5V, and
  15V into a 2.5A load is ~37W, past any single resistor here. Never a
  tap above what the Lenovo adapter itself outputs (20V/3.25A, 65W
  total): the board's 100W/5A rating is a spec for a bigger supply than
  this bench has, not a target. Full reasoning in
  `protection/active_current_limiter/README.md` § Validation. See
  [TODO-arcticoder.md](TODO-arcticoder.md)'s "Next order" and "Blocked"
  sections, and
  [kb/bench_photo_diagnostics_notes.md](kb/bench_photo_diagnostics_notes.md)'s
  `ACTIVELIM` entry for the full reasoning.

### Power resistor assortment, 5W/10W ceramic wirewound

- Listing: "10pcs/5pcs 5W 10W Ceramic Wirewound Resistor 0.1 0.22 0.15
  0.5 2 5 8 10 15 20 25 47 100 470 1K Ohm 5 10 Watt Cement Resistance" —
  [item 2251832677195042](https://www.aliexpress.com/i/2251832677195042.html).
  Found by search 2026-09-22, not vetted beyond the listing text.
- The other half of the `ACTIVELIM` bench-test gap above: dummy load
  resistors rated for the wattage the 5V check dissipates — nothing on
  hand is rated for that; the resistors already in inventory are
  small-signal kit parts. Values needed: **5Ω and 8Ω, 10W variant** (5V
  into 5Ω is 5W — exactly the 5W variant's rating, so take the 10W
  part; 8Ω is 3.1W). Both are in the listing's value list.

---

## Shelved

### SparkFun (SFE) Breadboard Power Supply Kit — RobotShop, not AliExpress

**Shelved 2026-10-01; not being ordered.** A tally of every circuit designed
so far shows none needs it: the highest-demand circuit that runs from a
battery rail fits `psu_4xaa` (6.0V, under 300mA), and the newest designs
(`oscillators/vibration_driver` at 96mA worst case, `signal_conditioning/adc_ads1115`
at about 1mA) run from the Pico's own 3V3 pin. The one load beyond AA cells is
`ACTIVELIM`'s 2A bench check, which is itself Deferred. A single-item
RobotShop order would also pay shipping for it alone. Revive it when a
design needs a regulated 3.3V/5V rail above roughly 300mA from wall power; the
notes below stay for that day.

- [ca.robotshop.com/products/sfe-breadboard-power-supply-kit](https://ca.robotshop.com/products/sfe-breadboard-power-supply-kit)
  — LM317, 3.3V/5V switch-selectable, through-hole kit (soldering
  required). Backs `power_supplies/psu_medlow_lm317`.
- Decided 2026-09-23 (since shelved, see above): it was the adjustable-rail PSU that follows
  `psu_4xaa` and the only `psu_medlow` implementation being built —
  `psu_medlow_usbc` was shelved the same day. Separate order channel from
  the AliExpress cart, so the AliExpress $10 free-shipping threshold
  doesn't apply to it.
- Input is an unregulated 9–12V DC barrel jack (2.1mm, center-positive).
  Source: one of the two 12V drive-enclosure wall adapters on the bench
  (labels read 2026-09-25, see `inventory.md`): a 12V/1A unit and a
  12V/1.2A unit, both DC, both centre-positive, both universal-input
  100–240V. Both meet the checklist on voltage, polarity and current, so
  **no adapter purchase is needed** — and none goes on the AliExpress
  cart in any case: mains-connected supplies are not bought from
  AliExpress. The checklist, for reference: (1) DC output (`⎓` or "DC",
  not "AC"), (2) 9–12V, (3) a single round barrel plug (not a
  4-pin/Molex-style connector), 5.5mm outer (the standard size for a 2.1mm
  jack) × 2.1mm inner (a 2.5mm inner-diameter plug is loose in a 2.1mm
  jack; a 2.1mm plug won't seat on a 2.5mm one), (4) centre-positive
  (`⊖–●–⊕` symbol, plug centre = +) and (5) at least ~0.5A. The one
  criterion neither label settles is the plug size (labels give voltage,
  current and polarity only); it is confirmed by a fit test at the kit's
  jack once the kit arrives — a snug seat passes. A 12V adapter works; 9V
  runs the LM317 cooler (it dissipates (Vin − Vout) × I). The kit's input
  diode blocks reverse polarity, so a centre-negative adapter fails safe
  (no power) rather than damaging anything. The PD trigger board below is
  no longer part of this path. The barrel-jack size is the kit listing's
  spec as recorded here, not measured.

---

---

## In cart (not yet checked out)

As of 2026-12-25: a 5-pack of 4-pin JST SH1.0 connectors (C$1.23 with coins, C$2.92 shipping, C$6.78 short of free shipping) for the balance's readout panel. Held, not padded; revisit condition in `open-torsion-balance/docs/TODO-BLOCKED.md`. Confirm before paying that it is a cable with a plug on both ends.

## Ordered, not yet arrived

**ARRIVED 2026-11-26 (glasses and weight set; filed `HAND TOOLS` > `CUT + FILE` and `BALANCE MATERIALS` > `CALIBRATION`; weights still to be weighed): AliExpress order placed 2026-11-14 (balance: brass-cut glasses and calibration weights; cart C$6.21, free shipping):** SCVCN photochromic cycling glasses (C$3.48, listing 1005010228786764; safety glasses for the brass hacksaw cut) and the 1/2/5/10/20 g nickel-plated steel calibration weight set (C$2.73, listing 1005005974937195; the seller's tolerance claim is +/-0.003 g, unverified; it replaces the single 1 g weight 1005005924323638 as the second 1 g weight for the second rider). Expect it in a few weeks. On arrival: weigh and measure the weights (diameters unknown; the rider seat is 10 mm), log them in `inventory.md` with a bag.

The 2026-11-10 AliExpress order (cells, JST-SH cable, hacksaw blades, washers, 1 g weight, 0.1 g scale, needle files) arrived 2026-11-20; the 2026-10-30 order arrived 2026-11-09. JLC boards in transit or in production are tracked in `open-torsion-balance/docs/TODO-arcticoder.md` and `lab/docs/kb/jlc_account_and_quotes.md`.

---

## Received

### AliExpress order placed 2026-10-30, received 2026-11-09 (M3 nuts for the torsion balance, with digital calipers the user was buying anyway)

#### M3 hex thin nuts, 304 stainless, DIN439 (torsion balance: the stainless nuts on the moving arm and the vane holder)

- Listing: https://www.aliexpress.com/item/1005010507401042.html (brand HOWSHENG, model 304-439); variant M3, 20 pieces.
- DIN439 is the **thin** (low) nut: thinner than the standard M3 nut, so it sits loosely in a pocket sized for a standard one. Used for the 10 stainless nuts the balance needs; the other 10 are spares. Check on arrival that a disc magnet does not pull them.
- The digital calipers in the same checkout: listing and price not recorded; logged in `inventory.md` under Tools. They arrived without a battery: they take one SR44/LR44 (1.55 V button cell), so they stayed unusable until 2026-12-07, when the cells of the 2026-11-10 order arrive (still in transit as of 2026-11-20).

### AliExpress order placed 2026-10-24, received 2026-11-05 (torsion-balance materials; the experiment is in the [open-torsion-balance](https://github.com/arcticoder/open-torsion-balance) repo)


#### Stainless-steel sheet, 304, 0.05 mm (torsion strip)

- Listing: https://www.aliexpress.com/item/1005001877385583.html
- Variant: 0.05 × 100 × 1000 mm (304 stainless); the 4 mm strip is cut from it, so one sheet is many strips.
- Ordered 2026-10-24.

#### Foam tape, double-sided PE, 0.3 mm (torsion-balance enclosure: slot shim and lid seal)

- Listing: https://www.aliexpress.com/item/1005008202477750.html; variant 10 m / black / 3 mm wide / 0.3 mm thick.
- PE foam with acrylic adhesive, rated to 80 °C. Used as a slot shim and lid seal.

#### Copper pads, 0.3 mm (damper vane)

- Listing: https://www.aliexpress.com/item/1005002935282949.html; variant 20 × 20 × 0.3 mm, 5 pieces.
- The listing's spec table says "Carbide"; the title and description say copper. On arrival, check that a
  disc magnet doesn't pull it. Used as the damper vane (one or two pads) and as trim weights; the 1.0 mm variant is not needed.

#### Copper foil tape, conductive adhesive

- Listing: https://www.aliexpress.com/item/1005005694527982.html; variant 10 mm × 1 m.
- 99.98% copper with conductive acrylic adhesive per the listing. Now trim material and a spare ground strap (the calibration plates are PCB pads).

#### Brass rod 10 mm (counterweight)

- Listing: https://www.aliexpress.com/item/1005005771688003.html; variant 10 × 100 mm, 1 piece.
- Length is stated to within 1–5 mm.

- Bags (assigned 2026-11-05): everything goes in the new `BALANCE MATERIALS` bag; the stainless sheet came as a roll (not a flat plate as the listing title said) and goes in loosely, with nothing pressing on it (a crease ruins a 0.05 mm strip). The brass rod measured 10 mm diameter and 100 mm long on 2026-11-06 (printed calipers).
- Disc-magnet test, 2026-11-06: no pull on the copper pads, brass rod or stainless sheet (the pads' spec table says "Carbide"; they are not magnetic).

### M3 hardware (arrived before 2026-10-23)

- Bag for the M3 nuts and screws: `MISC TOOLS` (recorded 2026-11-06; since 2026-11-20 `BENCH + FASTENERS`, sub-bag `SCREWS + NUTS`).
- M3 hex nuts, black carbon steel, 55 pieces: https://www.aliexpress.com/item/4000602853448.html
- M3 recessed pan head screws, GB818, 304 stainless: 50 pieces each of 10 mm, 12 mm and 14 mm (listing URLs not recorded).

### SYB-170 Mini Breadboard — 6-in-1 pack (black selected)

- Listing: "1-6 Pcs Mini Breadboard Kit with 170 Tie Points - Solderless
  SYB-170 Prototype PCB Bread Board for Arduino, Raspberry Pi More"
  (variant: black)
- Type SYB170, 170 tie points, 1mm hole diameter, 2.54mm hole pitch, 10mm
  thick, rated 300V / <5A, self-adhesive back, boards can be interlocked for
  expansion.
- Compatible with 22–29 AWG jumper wire.
- Supports: bootstrap-tier builds needing a small breadboard footprint
  (`psu_ultralow_v1`, `psu_low_v2`) — see
  [general_purpose_circuit_dependency.md](general_purpose_circuit_dependency.md)
  `psu_ultralow`/`psu_low` subgraphs.
- Logged received: 2026-08-21.

### Polyfuses (RXEF005 and RXEF050)

- 20 of each hold-current variant received, matching the `psu_ultralow`
  and `psu_low` protection tiers. See
  [parts_reference.md](parts_reference.md#polyfuses-rxef-series) for the
  RXEF naming convention and trip-curve caveat.
- Validated per-unit 2026-08-30: all 20 RXEF005 PASS via
  [ammeter_10ohm](../measurement_tools/ammeter_10ohm/) and all 20 RXEF050
  PASS via [ammeter_1ohm](../measurement_tools/ammeter_1ohm/) (trip and
  reset both confirmed per unit). Those two jigs replaced the original
  [fuse_test_voltmeter](../measurement_tools/fuse_test_voltmeter/)
  voltage-probe plan, whose bench wiring has since diverged. Bulk
  AliExpress buys carry a nonzero DOA rate, which is why the per-unit
  pass mattered; this batch came through clean.
- Logged received: 2026-08-21.

### 1N5817 Schottky diode (1A 20V, DO-41)

- 20 received, for `psu_low` reverse-polarity protection.
- 2 of 20 validated (`psu_4xaa`'s and `psu_low_v2`'s units); the other 18
  are untested — check forward drop (~0.35–0.45V) on each
  before wiring into `psu_low_v2`; see
  [psu_low_v2/README.md](../power_supplies/psu_low_v2/README.md#validation)
  for the Pico-ADC probe procedure used to check it.
- Manual: [schottky-rectifier-diodes-in5817-1a20v-do-41.md](manuals/schottky-rectifier-diodes-in5817-1a20v-do-41.md)
  (source PDF is scanned/image-only with no text layer — listing
  description used instead, see the manual file for the caveat).
- Logged received: 2026-08-21.

### AA battery holder (1×AA, single-cell)

- 5 received, for `psu_ultralow`/`psu_low` tiers (the only batch; 4 are used by `psu_4xaa`, 1 spare).
- No validation step needed — ready for direct use in
  [psu_ultralow_v1](../power_supplies/psu_ultralow_v1/) and
  [psu_low_v2](../power_supplies/psu_low_v2/) builds.
- Manual: [aa-power-battery-holder-lr6-container-with-lead-cables.md](manuals/aa-power-battery-holder-lr6-container-with-lead-cables.md)
- Logged received: 2026-08-21.

### SYB-170 mini breadboard (2pk)

- Listing: "SYB-170 Breadboard", second small-breadboard source, distinct
  from the received 6-pack above.
- 2 received.
- Supports: same bootstrap-tier builds as the black SYB-170 above.
- Logged received: 2026-08-24.

### MB-102 breadboard (400 tie-point)

- 300 terminal-strip + 100 distribution-bar tie points, full-size board
  for larger builds (tier2+). Manual:
  [400-tie-points-solderless-breadboard-_mb-102_-for-diy-electronics.md](manuals/400-tie-points-solderless-breadboard-_mb-102_-for-diy-electronics.md).
- 1 received.
- Logged received: 2026-08-24.

### CD4066BCN (quad bilateral switch, DIP-14)

- 10 received. See
  [parts_reference.md](parts_reference.md#cd4066b-quad-bilateral-switch)
  for pinout. Bring-up/validation jig:
  [measurement_tools/cd4066_switch_tester/](../measurement_tools/cd4066_switch_tester/) —
  switch 1 of all 10 chips PASS 2026-08-28; switches 2–4 (30 of the 40
  individual switches) are untested. Run whichever switch a downstream
  design (tier9 `MUX`, tier4 `DEMOD`) actually pulls through the tester
  first.
- Logged received: 2026-08-24.

### LM358P (dual op-amp, DIP-8)

- 10 received. See
  [parts_reference.md](parts_reference.md#lm358-dual-op-amp) for pinout.
  First use:
  [signal_conditioning/voltage_reference_lm358/](../signal_conditioning/voltage_reference_lm358/)
  (tier1 `REF`).
- Logged received: 2026-08-24.

### TYPE-C Female Test Board (USB3.1 16P → 2.54mm breakout, blue)

- 1 received. See
  [parts_reference.md](parts_reference.md#usb-c-16-pin-test-breakout-board)
  for the pad list and the `U+`/`D+` transcription caveat — verify against
  the physical silkscreen now that it's on hand.
- Logged received: 2026-08-24.

### Panel-mount fuse holder (6×30mm)

- 1 received. EGBO brand, panel opening 12/14mm, rated 10A/250V. See
  [parts_reference.md](parts_reference.md#panel-mount-fuse-holder). Pairs
  with the 2A glass tube fuses below for the `psu_medlow` protection tier —
  neither has a circuit built against it yet.
- Logged received: 2026-09-01.

### NE555 timer IC (DIP-8)

- 10 received, DIP-8 package. See
  [parts_reference.md](parts_reference.md#ne555-timer) for pinout. All 10
  bench-tested PASS 2026-09-13 through
  [oscillators/ne555_astable](../oscillators/ne555_astable/) (swapped
  through one socket, none pinned or stuck).
- Logged received: 2026-09-01.

### Glass tube fuses, 6×30mm 250V

- 10 received, all 2A fast-blow. See
  [parts_reference.md](parts_reference.md#glass-tube-fuses-6x30mm). Not yet
  validated per-unit (bulk consumable-fuse batch, no test jig built yet —
  distinct from the polyfuse tester in
  [measurement_tools/fuse_test_voltmeter/](../measurement_tools/fuse_test_voltmeter/),
  which tests resettable PTC polyfuses, not glass cartridge fuses). Pairs
  with the panel-mount holder above for `psu_medlow`.
- Logged received: 2026-09-01.

### 3296W trimming potentiometer

- 10 received, all 10kΩ. The listing title called this "multi-turn," but
  the 3296 package designation is the standard Bourns-style single-turn
  cermet trimmer — treat "multi-turn" as unverified marketing copy until
  the physical part confirms actual wiper behavior. See
  [parts_reference.md](parts_reference.md#3296-trimming-potentiometer).
- Used as Rb in [oscillators/ne555_astable](../oscillators/ne555_astable/)
  (tier1 `OSC`, bench-tested 2026-09-13).
- Logged received: 2026-09-01.

### TL431A precision shunt reference (TO-92)

- 5 received, TO-92 package. Untested. Supports tier1 `REF` — an
  adjustable bandgap shunt reference, a more precise alternative to the
  resistor-divider + LM358 buffer approach in
  [voltage_reference_lm358](../signal_conditioning/voltage_reference_lm358/).
  See [parts_reference.md](parts_reference.md#tl431a-precision-shunt-reference).
- Logged received: 2026-09-01.

### 18-in-1 wire stripper/crimper pliers

- 1 received. Not an electrical component — a tool; logged in
  [inventory.md](inventory.md) Tools table, not
  here. Resolves the wire-stripper dependency that was blocking AA
  battery holder lead termination for `psu_ultralow_v1`/`psu_low_v2` (see
  [general_purpose_circuit_dependency.md](general_purpose_circuit_dependency.md)).
- **Note:** the URL given for this listing was identical to the glass
  tube fuse listing above (`1005003099267179`) — almost certainly a
  paste artifact, since the two products are unrelated. Not corrected
  here; re-verify the actual order/tracking details against the AliExpress
  order history rather than the URL in this note if it's ever needed.
- Logged received: 2026-09-03.

### Metal film resistor kit (1W, 1%)

- Listing: "20pcs 1W Metal film resistor 1% 0.1R-2.2M 10R 22R 47R 100R
  330R 1K 4.7K 10K 22K 47K 1" —
  https://www.aliexpress.com/item/1005001652734632.html
- **Correction (2026-09-03): this was not a single 20-piece assortment
  pull.** The listing lets the buyer pick specific values instead of an
  assortment, and two separate selections of 20 units each were made from
  it — 20× 0.1Ω and 20× 1Ω, 40 resistors total, no other values included.
  The earlier "20 ordered, assorted values… notably including 0.1Ω"
  description in this file and in
  [parts_reference.md](parts_reference.md#metal-film-resistor-kit-1w-1)
  was wrong on both the total count and the "assorted" framing; both have
  been corrected.
- 0.1Ω (20 received): not previously stocked (the SunFounder Thales kit's
  resistor assortment bottoms out at 10Ω, per
  [inventory.md](inventory.md)). Also 1W-rated,
  above the Thales kit's 1/4W (0.25W) ceiling. Supports replacing the
  jumper-wire-chain shunt currently used in
  [measurement_tools/ammeter_1ohm](../measurement_tools/ammeter_1ohm/)
  (see
  [measurement_tools/resistance_measurement](../measurement_tools/resistance_measurement/)
  for how that chain was characterized at ~1.005Ω in the absence of a
  0.1Ω part) with an actual 0.1Ω resistor.
- 1Ω (20 received): not yet assigned to a tier — candidate reference
  resistor for a tier3 `OHMMETER` (4-wire Kelvin) build alongside the
  0.1Ω value.
- Logged received: 2026-09-03.

### PT334-6C photodiode (5mm)

- Listing: "10pcs/lot PT334-6C 5MM photodiodes photodiode new original In
  Stock" — https://www.aliexpress.com/item/1005007386609423.html
- 10 received. Candidate for a tier2 `TIA` (transimpedance amplifier)
  build alongside the on-hand LM358P — see
  [parts_reference.md](parts_reference.md#pt334-6c-photodiode).
- Logged received: 2026-09-03.

### Multilayer ceramic capacitor assortment (50V)

- Listing: "300pcs 10Value 50V 10pF 20pF 30pF 47pF 56pF 68pF 100pF 1nF
  10nF 100nF Multilayer Ceramic Capacitor Assortment Monolithic Kit Box" —
  https://www.aliexpress.com/item/1005004741548166.html.
- 300 received (10 values × ~30pcs each, matching the ordered count). See
  [parts_reference.md](parts_reference.md#multilayer-ceramic-capacitor-assortment-50v)
  for the physical EIA 3-digit code printed on each cap, confirmed against
  all 10 ordered values. **Operating temperature is still unresolved**
  (listing self-contradicts: −40–80°C spec field vs. −25–185°C description
  text) — the physical markings don't include a temperature figure, so
  this caveat carries forward unchanged.
- Supports: tier3 `CAPBRIDGE` (capacitance bridge) directly, plus general
  bypass/decoupling and NE555-timing (tier1 `OSC`) use.
- Ordered: 2026-08-30. Logged received: 2026-09-10.

### Aluminum electrolytic capacitor kit (16V/25V/50V)

- Listing: "120pcs Electrolytic Capacitor 16V 25V 50V Aluminum
  Electrolytic Capacitor Kit 12 Values 1uF-470uF DIP Electrolyte
  Capacitors". Listing URL still unresolved — the original order used a
  literal `???.html` placeholder (see
  [kb/ordering_ingestion_notes.md](kb/ordering_ingestion_notes.md)); no
  real URL has been supplied since, and none should be guessed.
- 120 received (12 values × 10pcs), brand YTDMEN, radial-lead DIP-style,
  ±20% tolerance — see
  [parts_reference.md](parts_reference.md#aluminum-electrolytic-capacitor-kit-1665025050v)
  for the full per-value table.
- Supports: general PSU output/bulk filtering (`psu_medlow_lm317`,
  `psu_medlow_usbc`) and future tier3 `CAPBRIDGE` use at higher
  capacitance than the ceramic kit above covers.
- Ordered: 2026-08-30. Logged received: 2026-09-10.

### TL082 JFET-input dual op-amp (DIP-8)

- Listing: "10PCS TL061 TL062 TL071 TL072 TL081 TL082 061 062 071 072 081
  082CP CN IP ACN ACP IN DIP-8" — selected variant "TL082" —
  https://www.aliexpress.com/item/1005006751676691.html
- 10 received. Fills the tier5 `EPFIELD`/`CHGAMP` gap identified in
  `docs/history.md` (item 3 of its ~2026-09-01 gap-analysis entry): the
  on-hand LM358 is bipolar-input (~20–100nA bias current) — the wrong
  device class for a high-impedance electrometer/charge-amp front end.
  TL082 is a JFET-input dual op-amp (bias current in the pA range),
  matching what those two nodes need.
- Listing gave no electrical spec beyond generic "standard" placeholders
  (package: DIP, dissipation power: standard, supply voltage: standard) —
  nothing beyond the standard TL082 datasheet ratings to record until the
  part is on hand. See
  [parts_reference.md](parts_reference.md#tl082-jfet-input-dual-op-amp).
- Ordered: 2026-09-03. Logged received: 2026-09-12.

### MF52AT NTC thermistor (10kΩ)

- Listing: "10/500pcs NTC Thermistor Thermal Resistor MF52 NTC-MF52AT 1K
  5K 10K 50K 100K Ohm R 1% B 3950 Little Blackhead" — selected variant
  "10K 10pcs" — https://www.aliexpress.com/item/1005009419869430.html
- 10 received, 10kΩ value. Fills the safety `THERM` gap identified in
  `docs/history.md` (item 7 of the same gap-analysis entry): the existing
  thermistor in `inventory.md` is flagged "suspect faulty."
- **The listing's own spec sheet describes a different value than what
  was ordered**: the pasted datasheet text's worked example is model
  `MF52A₁104F3950`, where the `104` EIA code decodes to 10×10⁴ = 100kΩ —
  that's the listing's generic family sheet, not the 10kΩ (`103` code)
  variant actually selected. The rest of the sheet (±1% tolerance,
  B(25/50) = 3950K±1%, operating range −55–125°C, nickel-tin-plated
  leads, black modified-phenolic body) should still apply across the
  whole MF52 family regardless of R25 value, but treat the R25 figure
  itself as belonging to the 100kΩ example, not the ordered part. The
  sheet's physical-dimension figures (bead diameter Φ0.3±0.05mm) also
  read as a probable OCR/translation error for a leaded bead thermistor
  this size — verify against the physical part once received rather than
  trusting the transcription. See
  [parts_reference.md](parts_reference.md#mf52at-ntc-thermistor-10k).
- Ordered: 2026-09-03. Logged received: 2026-09-12.

### IRLZ44N logic-level N-channel MOSFET (TO-220)

- Listing: "1-20PCS L7905CV L7905 L7918CV L7918 IRLZ44N IRLZ44 TOP245YN
  TOP245 TIP29C TIP29 TIP127 127 TO-220" — selected variant "1PCS
  IRLZ44N" — https://www.aliexpress.com/item/1005012492083603.html
- 1 received. Fills the tier7 `HVPULSE` and protection `ACTIVELIM` gap
  identified in `docs/history.md` (item 5 of the gap-analysis entry): no
  switching MOSFET of any kind was previously on hand — the S8050/S8550
  in inventory are small-signal BJTs, unsuited to either HV pulsing or
  active current limiting.
- Listing gave no electrical spec beyond generic "standard" placeholders
  — record the standard IRLZ44N datasheet ratings (logic-level gate,
  Vgs(th) ~1–2V, Id ~47A, Vds 55V) once the part is on hand and a real
  datasheet is checked in. See
  [parts_reference.md](parts_reference.md#irlz44n-logic-level-mosfet).
- Ordered: 2026-09-03. Logged received: 2026-09-12.

### Piezo element, 12mm disc

- Listing: "20PCS Piezo Elements Buzzer Sounder Sensor Trigger Drum Disc
  Copper Piezo Speaker 12MM 15MM 20MM 27MM Piezoelectric" — selected
  variant "12MM 20PCS" — https://www.aliexpress.com/item/1005009103008432.html
- 20 received, 12mm size. Fills the tier5 `CHGAMP` gap identified in
  `docs/history.md` (item 4 of the gap-analysis entry): `CHGAMP` needs a
  charge-output transducer to actually drive; nothing in inventory
  generates a charge signal. Pairs with the TL082 above (JFET-input
  op-amp front end for the charge amplifier).
- Listing's spec block is mostly boilerplate ("standard"/"international
  standard" placeholders) plus packaging dimensions for the seller's
  shipping lot (10×5×10cm, 20g) — not part specs. No piezo disc
  diameter/capacitance/resonant-frequency datasheet value is available
  from the listing; check the physical part once it arrives. See
  [parts_reference.md](parts_reference.md#piezo-element-12mm-disc).
- Ordered: 2026-09-03. Logged received: 2026-09-12.

### SN74HC86N quad 2-input XOR gate

- Listing: "1-50PCS AT24C32A 24C32 A6252M A6252 93C56 C56WP SN74HC86N
  74HC86 IT8517VG HXS 2SA970-GR 2SA970" — selected variant "1PCS
  SN74HC86N DIP-1" — https://www.aliexpress.com/item/1005012522711553.html
- 1 received. **The variant string's package suffix ("DIP-1") is almost
  certainly truncated** — the SN74HC86N is a standard DIP-14 part, and
  there is no "DIP-1" package in the 74HC86 family. Recorded verbatim per
  the "don't silently fix a listing string" convention in
  [kb/ordering_ingestion_notes.md](kb/ordering_ingestion_notes.md); treat
  as DIP-14 until the physical part confirms otherwise.
- Fills the tier4 `PHASED` → tier6 `LOCKIN` gap identified in
  `docs/history.md` (item 6 of the gap-analysis entry): no logic gate IC
  on hand except the 74HC595 shift register; XOR is the standard
  phase-detector primitive. See
  [parts_reference.md](parts_reference.md#sn74hc86n-quad-2-input-xor-gate).
- Ordered: 2026-09-03. Logged received: 2026-09-12.

### KY-003 A3144 Hall sensor breakout module

- Listing: "1PCS~20PCS EGBO KY-003 A3144 Standard Hall Magnetic Sensor
  Module Works Boards" — https://www.aliexpress.com/item/1005009484498750.html
- 1 received. This listing's text (unlike the other five in this batch)
  had no selected-variant line — a new order-ingestion gap distinct from
  the previously-logged "bundled part-number variants" pattern in
  [kb/ordering_ingestion_notes.md](kb/ordering_ingestion_notes.md): here
  the variant/quantity was simply missing from the message rather than
  ambiguous within it. Resolved by asking the user directly (confirmed
  2026-09-04: 1 unit) rather than guessing.
- Fills the tier5 `HALLAMP` gap identified in `docs/history.md` (item 1
  of the gap-analysis entry) — **only partially**. That gap asked for a
  "linear analog output" Hall sensor; the A3144 is a digital
  **switch-output** Hall IC (per its own datasheet: "the output is a
  digital voltage signal"), and this module wraps it with an onboard
  comparator/pull-up on a 3-pin header (GND, 3V3, GPIO-out). That covers
  a simple presence/proximity digital read straight off a Pico GPIO — no
  amplifier needed — but does **not** unlock the tier5 `HALLAMP`
  op-amp-amplifier design as originally scoped, which still needs a
  genuinely linear/analog Hall element (e.g. a 49E) if that specific node
  is still wanted later.
- Electrical (A3144 die): VCC 4.5–24V, output low ~175mV typ (400mV max)
  at 20mA sink, supply current ~3mA, operating (turn-on) point 7–23mT
  typ, release point 5–17.5mT typ. See
  [parts_reference.md](parts_reference.md#ky-003-a3144-hall-sensor-breakout-module).
- Ordered: 2026-09-03. Logged received: 2026-09-12.

### GY-521 (MPU6050) 3-axis gyro/accelerometer module

- Listing: "1~10PCS EGBO GY-521 GY521 MPU 6050 MPU6050 MPU 6050 Module 3
  Axis Analog Gyro Sensor + Accelerometer for arduino DIY KIT" —
  https://www.aliexpress.com/item/1005001863121268.html — selected variant
  "1pcs Compatible".
- 1 received. MPU-6050 chip, 3.3–5V supply (onboard low-dropout
  regulator), standard I2C, built-in 16-bit ADC, gyro range
  ±250/500/1000/2000°/s, accel range ±2/4/8/16g, 2.54mm pin pitch,
  immersion-gold PCB. Board ~2.1×1.5cm (1.64cm wide including pin pads).
  Untested.
- Substitutes for the originally-scoped ADXL335 to fill the tier5
  `ACCELIF` gap — see
  [kb/ordering_ingestion_notes.md](kb/ordering_ingestion_notes.md)'s
  2026-09-03 gap-analysis cross-reference entry. Designed/simulated
  2026-09-23:
  [signal_conditioning/accelerometer_interface](../signal_conditioning/accelerometer_interface/).
- Ordered: 2026-09-10. Logged received: 2026-09-20.

### EZ-USB FX2LP CY7C68013A USB core board (SCOPELA logic analyzer)

- Listing: "EZ-USB FX2LP CY7C68013A USB Core Board Development Board USB
  Logic Analyzer With I2C Serial SPI Interface Module Mini USB" —
  https://www.aliexpress.com/item/1005008695596102.html.
- 1 received. Board built around a CY7C68013A-56PVXC (low-power, enhanced
  8051 core, 16KB program RAM, 48MHz, USB2.0 480Mbps, backward-compatible
  USB1.1), with an onboard 24LC128 EEPROM (16K) for firmware/VID/PID
  storage and in-system USB programming — no external programmer needed.
  All GPIOs broken out on 2.54mm headers. Board size 55.24×41.68mm overall
  (46.73×34.62mm hole-to-hole), positioning hole Ø3.15mm, weight ~13.11g.
  Operating temperature −40 to +85°C.
- This board *is* the `SCOPELA` tier purchase itself, not a sub-part of
  it — see
  [kb/ordering_ingestion_notes.md](kb/ordering_ingestion_notes.md)'s
  "CY7C68013A board" entry. `sigrok`'s `fx2lafw` firmware supports it out
  of the box — no circuit design needed. Detected by `sigrok-cli --driver
  fx2lafw --scan` 2026-10-01 (16 channels, D0–D15).
  Jumper J4 (the onboard EEPROM) must be out; chip/board documentation
  is linked in [parts_reference.md](parts_reference.md#ez-usb-fx2lp-cy7c68013a-usb-core-board-scopela-logic-analyzer).
- Ordered: 2026-09-10. Logged received: 2026-09-20.

### Color-ring inductor assortment (0307, 1/4W) reorder

- Listing: "12values Color Ring Inductor Assortment 0307 1/4W 0.25W 0410
  1/2W 0510 1W 1UH 10UH 100UH Inductors Inductors Assorted Set Kit" —
  https://www.aliexpress.com/item/32988801481.html (variant selected:
  "0307-120PCS-1lot") — same listing and variant as the cancelled order
  below; still the cheapest available option as of 2026-09-10, so ordered
  again rather than sourcing an alternate listing.
- 120 received (12 values × 10pcs): 1µH, 10µH, 22µH, 33µH, 47µH, 100µH,
  150µH, 220µH, 330µH, 470µH, 560µH, 1mH. Axial, color-ring-coded,
  epoxy-coated, 0307 package (1/4W/0.25W). Rated dielectric withstand
  250V AC rms, operating temperature −25 to 85°C. Same spec as the
  cancelled order — see
  [parts_reference.md](parts_reference.md#color-ring-inductor-assortment-0307-14w).
  Untested — color-band values not yet cross-checked against a known
  reading.
- Supports: tier3 `INDBRIDGE` (inductance bridge) directly, and any
  future filter/oscillator tank-circuit use. Designed/simulated
  2026-09-23:
  [measurement_tools/inductance_bridge](../measurement_tools/inductance_bridge/).
- Ordered: 2026-09-10. Logged received: 2026-09-20.

---

### 2026-10-02 order (5 line items) — received by 2026-10-17

Placed 2026-10-02, AliExpress; the whole order arrived by 2026-10-17 (reported). The ADS1115 and coin
motor are different listings from the candidates recorded 2026-10-01, and
only one ADS1115 was ordered (not two). Read each listing's own variant
string: the titles bundle many part numbers.

#### Piezo element, 12mm disc, leaded — variant "Wire-12mm-10PCS"

- Listing: "5/10PCS Piezoelectric Piezo Ceramic Wafer Plate piezo element
  Diameter 12MM 15MM 18MM 20MM 27MM 35MM 50MM For Buzzer Loudspeaker" (brand
  Eiechip) — [item 1005003133740770](https://www.aliexpress.com/item/1005003133740770.html).
  The same item number that was recorded in the cart as "12mm 12x8x0.55mm
  Piezoelectric Diaphragm Piezo Disc with Wire Leads"; the listing title has
  since changed. 10 ordered, not the 12 first planned.
- Fills the `CHGAMP` blocker (leaded discs, no fluxless soldering).
- Spec for the 12mm size (table "FT-12T-16A1"): resonance 16.5±0.7kHz,
  static capacitance 5000pF ±30%, brass plate 12mm, ceramic 10mm, 0.13mm
  plate, 0.33mm total, allowable input 1.5–30Vp-p, operating −20 to +70°C.
  **The first parameter table on the listing page (4.1kHz, 28000pF) is the
  27mm disc's, not this one's** — the page mixes sizes. Use the per-size
  table. Static capacitance is what `CHGAMP`'s `Cf` choice cares about.
- Received by 2026-10-17 (reported); untested.

#### Linear Hall-effect sensor, 49E — variant "10pcs/lot 49E"

- Listing: "49E TO-92 AH49E OH49E SS49E S49E Linear Hall-Effect IC" (brand
  CazenOveyi) — [item 32912682330](https://www.aliexpress.com/item/32912682330.html).
  10 ordered. Fills `HALLAMP`'s linear-sensor gap.
- Received by 2026-10-17 (reported); untested.

#### Linear Hall-effect sensor, SS49E — variant "SS49E", 5pcs

- Listing: "5pcs/lot SS40AF SS41F SS495A SS49E S49E 40AF 41F 495A 49E high
  sensitivity Hall sensor" (brand CazenOveyi) —
  [item 1005007499191934](https://www.aliexpress.com/item/1005007499191934.html).
  Intended as a replacement for the line above; both ended up in the order,
  so 15 49E-family sensors are coming. The title bundles latching/switch
  parts (40AF, 41F) next to the linear ones, so the selected variant string
  "SS49E" is what matters. Check the top mark of each unit on arrival.
- Received by 2026-10-17 (reported); untested.

#### ADS1115 16-bit ADC module — 1 pc

- Listing: "1 - 10PCS ADS1115 ADC Analog to Digital Converter Module with
  Programmable Gain Amplifier 16 Bit I2C 2.0V To 5.5V for Arduino RPi" —
  [item 1005009879589790](https://www.aliexpress.com/item/1005009879589790.html)
  (not the 2026-10-01 candidate, item 32648046830). One ordered, deliberately:
  if it is a dud the plan is a refund, then decide.
- Pins per the listing's photo, front side, top to bottom: `VDD, GND, SCL,
  SDA, ADDR, ALRT, A0, A1, A2, A3`; back side prints "Max AIN: VDD, VDD:
  2.0–5.5V". Board 17 × 28mm in the photo notes, but the text says
  38 × 18 × 3mm: the two disagree. The listing does not say whether the pin
  headers are soldered; assume they may not be, and that a strip of headers
  and the iron may be needed (the solder wick matters for that too).
- Listing specs: 16-bit, I2C address 0x48–0x4B by `ADDR`, 4 single-ended or
  2 differential channels, programmable full-scale ±0.256V to ±6.144V,
  8–860 SPS, VDD 2.0–5.5V, 150µA in continuous mode. `adc_ads1115`'s design
  already assumes all of that, so no redesign is needed.
- Received by 2026-10-17 (reported); untested.

#### Coin vibration motor — variant "10Pcs 1027"

- Listing: "10Pcs DC 3V 3-5V Micro Vibration Motor 0820 0827 0830 0834
  10000-12000rpm Coin Button Motor Wire Connection 1027 1030 1034 1234" —
  [item 1005012621890312](https://www.aliexpress.com/item/1005012621890312.html).
  Not the 2026-10-01 candidate listing (item 1005007703166995).
- 10mm diameter × 2.7mm, leaded (red +, blue or black −). Rated 3V (working
  range 2.7–3.3V in the performance table; "3–5V" in the headline), starting
  voltage 2.3V, rated current 80–90mA, **stall current 120mA max**, 10000–
  12000rpm. This is above the 90mA that `vibration_driver` was sized for;
  the design was revised 2026-10-02 (see its README).
- Received by 2026-10-17 (reported); untested.

### 2026-10-05 order (4 line items) — received by 2026-10-17

Placed 2026-10-05, AliExpress; the whole order arrived by 2026-10-17 (reported). Checkout total not
recorded here.

#### Solder wick — variant "1.0mm 1.5m/1Pcs"

- Listing: "2.0mm 3.5mm 1.5M Welding Wires Desoldering Braid Solder Remover Mesh
  Wick Wire Repair Tool Soldering Braid Tape Copper Wire" —
  [item 1005010113718196](https://www.aliexpress.com/item/1005010113718196.html).
  1.0mm width, 1.5m length, one roll.
- Clears the bridged GY-521 header pins (`ACCELIF`'s first power-up), and any
  bridge on the ADS1115's headers. Received by 2026-10-17 (reported); untested.

#### Neodymium disc magnets — variant "N42 NdFeB D6x3mm/10PCS"

- Listing: "10/50PCS/LOT Disc N42 Radial Magnetization NdFeB Magnet 6*1 6*2 6*3
  6*4 Strong Permanent Neodymium Magnets 6x1 6x2 6x3 6x4 6x5" —
  [item 1005012687239354](https://www.aliexpress.com/item/1005012687239354.html).
  10 discs, 6mm diameter × 3mm, N42, nickel-copper-nickel plated, max 80°C.
- **Radially magnetized**: the poles are on the curved sides (north and south
  halves of the cylinder wall), not on the two flat faces. For `HALLAMP`'s
  field source, a flat face brought to the sensor sees little axial field;
  present the disc with its side to the sensor and rotate it to find the pole
  (the sensor's reading flips sign across 180°). Measured 3.03mm × 6.00mm in
  the listing's photos.
- Listing's attached test report (a 20×6×2mm sample, not this size) reads Fe
  63.1%, Nd 5.20%, Pr 1.99%, Gd 2.84%, Y 0.84%, B 1.05%, with no Dy or Tb
  detected. That is about 11% total rare earth against the roughly 30% in
  typical NdFeB, so treat the listed N42 grade as unverified; strength on
  arrival is untested. Received by 2026-10-17 (reported); untested.

#### RP2040-Zero microcontroller board — 1 pc

- Listing: "RP2040-Zero RP2040 For Raspberry Pi Microcontroller PICO Development
  Board Module Dual-core Cortex M0+ Processor 2MB Flash" —
  [item 1005005108143219](https://www.aliexpress.com/item/1005005108143219.html).
- Ordered so a second RP2040 can stay wired into a semi-permanent build while
  the Pico moves on to the next experiment. Details, pinout and differences
  from the Pico are in [parts_reference.md](parts_reference.md#rp2040-zero).
- The listing does not say whether pin headers are fitted; assume they are
  not until it arrives. Received by 2026-10-17 (reported); untested.

#### Full-size breadboard (ordered as "800-point") — 1 pc

- A second full-size breadboard, ordered as 800-point; it arrived as an 830-point board, the same as the first:
  circuits are going semi-permanent, and breadboard-and-wire proved cheaper
  than perfboard for what these validations need. Listing not recorded.
  Received by 2026-10-17 (reported); untested.

---

## Cancelled

### Color-ring inductor assortment (0307, 1/4W)

- Ordered 2026-08-30 (see full listing/spec detail below, carried over
  from the "On order" entry this replaces). **Cancelled by
  AliExpress/the seller 2026-09-07** over a shipping issue, before it
  shipped — refund in progress, expected within 2 business days of
  cancellation. Not received, and no longer counted as "on order."
- **Replacement reordered 2026-09-10** — same listing/variant (still the
  cheapest available), logged as a new entry in "On order" below rather
  than editing this record in place; this entry stays as the record of
  what was originally ordered and why it didn't arrive. See
  [inventory.md](inventory.md) § "Cancelled / needs replacement".
- Listing: "12values Color Ring Inductor Assortment 0307 1/4W 0.25W 0410
  1/2W 0510 1W 1UH 10UH 100UH Inductors Inductors Assorted Set Kit" —
  https://www.aliexpress.com/item/32988801481.html (variant selected:
  "0307-120PCS-1lot").
- 120 ordered (12 values × 10pcs). The listing title bundles three
  different package sizes (0307 1/4W, 0410 1/2W, 0510 1W) under one
  product; the selected variant is the 0307 1/4W size only. Values: 1µH,
  10µH, 22µH, 33µH, 47µH, 100µH, 150µH, 220µH, 330µH, 470µH, 560µH, 1mH.
  Axial, color-ring-coded, epoxy-coated. Rated dielectric withstand 250V
  AC rms, operating temperature −25 to 85°C.
- Supports: tier3 `INDBRIDGE` (inductance bridge) directly, and any
  future filter/oscillator tank-circuit use. See
  [parts_reference.md](parts_reference.md#color-ring-inductor-assortment-0307-14w).

---

---

## On order (placed, not yet received)

### 2026-12-03 order (AliExpress, soldering bench and a button cell; placed by the user 2026-12-03, 3 line items; the tips (fit the iron) and the tip cleaner (plated iron wire, per the listing) arrived (user, 2026-12-20), the CR927 cells arrived, reported 2026-12-24)

| Item | Listing | Variant | Price |
|------|---------|---------|-------|
| Pointed soldering iron tips, 5 pcs, 30 W/40 W/60 W set | https://www.aliexpress.com/item/1005001334201531.html | `30W` (listing: 3.7 mm diameter, 65 mm long, copper plated with iron, nickel and chromium, pre-tinned lead-free) | not given |
| Soldering-tip cleaner: steel-wool mesh in a stainless/aluminium dome stand (70 x 66 mm, listing model ZXC016) | https://www.aliexpress.com/item/1005009272198246.html | `H` | not given |
| CR927 lithium button cells (3 V, 38 mAh, 9.5 x 2.7 mm), 2 pcs | https://www.aliexpress.com/item/1005005765011164.html | `2PCS CR927` | not given |

Why: a spare stock of tips (the iron's tip was oxidised and the user swapped in the spare on 2026-12-04, so there is no spare left until these arrive; the WorkPro 30 W iron's own tips are 5/32 in = about 4 mm, so check the fit on arrival); the steel-wool cleaner replaces the wet sponge (the user expects the plated tips to wear faster on it; the listing says to push the tip into the wool, never brush it); the cell is for a use outside this repo, and one of the two stays in inventory. The listings' manuals (read 2026-12-04, files deleted) hold nothing beyond the listing text: the cleaner's is a generic page (use the wool without water, store dry), the cell's is a generic coin-cell sheet for CR2032-type cells (no CR927 data; do not store with metal objects, do not recharge).

### 2026-11-10 order (AliExpress, balance workshop; placed by the user 2026-11-10, 7 line items; 6 received 2026-11-20, the LR44 cells received 2026-12-07; AliExpress now promises delivery by 2027-01-13, although the parcel left Humen on 2026-11-18 for the Hong Kong airline and is tracked by two carriers: probably a padded promise date, not a real delay)

Prices in CAD as in the cart; the order cleared the Choice free-shipping threshold (it was C$0.66 short before the files were added). Cart total C$14.19.

| Item | Listing | Variant | Price |
|------|---------|---------|-------|
| LR44 button cells, 5-pack | https://www.aliexpress.com/item/1005005805225475.html | 5-pack | C$2.85 |
| JST-SH 1.0 mm 2-pin cable, 10 cm, 5-pack | https://www.aliexpress.com/item/1005004138501132.html | 2-pin, 10 cm | C$1.04 |
| 6-inch 24T mini hacksaw blades, 10 pcs | https://www.aliexpress.com/item/1005001586493266.html | 150 mm x 6 mm x 0.4 mm | C$1.92 |
| Stainless flat washers DIN125 | https://www.aliexpress.com/item/4000174460068.html | M3 x 7 x 0.5, 100 pcs | C$0.73 |
| 0.5 kg / 0.1 g digital pocket scale (takes AAA cells, none included) | https://www.aliexpress.com/item/32454982206.html | as listed | C$3.79 |
| M1 calibration weight | https://www.aliexpress.com/item/1005005924323638.html | 1 g | C$2.48 |
| Diamond needle file set, 14 cm | https://www.aliexpress.com/item/1005007161620280.html | 2 pcs | C$1.38 |

Why: cells for the calipers (and spares); cable for the balance's strip sensor; blades for the brass-rod saw cut; washers for the M3 screws; scale and weight for the calibration route (`open-torsion-balance/docs/procedures.md` B.1); files to finish the sawn brass face and deburr. **Arrived 2026-11-20** (the JST-SH cable, hacksaw blades, washers, scale (powers on and off), 1 g weight and needle files (flat, red-handled); the LR44 cells have NOT arrived (user, 2026-11-20), so the calipers still have no cell). Logged in `inventory.md`. Still to check: whether the 1 g weight is magnetic (touch an N42 disc to it).
