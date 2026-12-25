# Parts Reference

Pinouts and electrical notes for components that don't have a proper
datasheet checked in yet. See [orders.md](orders.md) for what was ordered
and why; see individual [manuals/](manuals/) for converted PDF manuals where
one exists.

---

---

## Breadboard variants on hand

| Type | Tie points | Size | Source |
|---|---|---|---|
| SYB-170 (received, 6-pack) | 170 | 35 × 47mm approx, 10mm thick | black variant received |
| SYB-170 (received, 2-pack) | 170 | same as above | second listing, separate order; received 2026-08-24 |
| MB-102 (received) | 400 (300 terminal-strip + 100 distribution-bar) | 8.5 × 5.5 × 1.0cm | [manual](manuals/400-tie-points-solderless-breadboard-_mb-102_-for-diy-electronics.md); received 2026-08-24 |
| Full breadboard (existing inventory) | 830 | — | SunFounder Thales kit, see `inventory.md` |
| Full breadboard, 830-point (second) | 830 | — | second full-size board; ordered 2026-10-05 as "800-point" (listing not recorded), arrived by 2026-10-17 and is 830-point like the first |

MB-102 terminal strips: rows labeled a–e and f–j are connected horizontally
within a row, split by the center DIP channel. Distribution bars (side
rails) are marked red (+) / blue (−) and run vertically the length of the
board. Rated for low-voltage prototyping only, current limit ~2A per the
manual; wire gauge 21–26 AWG recommended for the spring clips.

---

## CD4066B (quad bilateral switch)

10 received 2026-08-24, DIP-14 package. Switch 1 of all 10 chips PASS
2026-08-28; switches 2–4 per chip are untested (deliberately — validate
whichever one a build pulls). See
[measurement_tools/cd4066_switch_tester/](../measurement_tools/cd4066_switch_tester/)
for the bring-up jig that checks a switch before trusting it
downstream. Four independent analog switches, each gated by
its own digital control pin (logic high = closed/conducting). Useful for:
analog multiplexer (tier9 `MUX`), sample-and-hold gating (tier9 `SAMHOLD`),
synchronous demodulator switching (tier4 `DEMOD`).

DIP-14 pinout, **corrected 2026-10-02 against TI's CD4066B datasheet**
(SCES, 14-pin PDIP figure 4-1). The table this entry carried before had
`VSS` on pin 6 and `Control 3` on pin 7, which is wrong: `VSS` is pin 7, as on
nearly every 14-pin 4000-series part, and pin 6 is `Control C`. Switches are
labelled A–D in the datasheet and 1–4 in this repo (A=1 … D=4).

| Pin | Function | Pin | Function |
|---|---|---|---|
| 1 | Switch 1 I/O A | 14 | VDD |
| 2 | Switch 1 I/O B | 13 | Control 1 |
| 3 | Switch 2 I/O B | 12 | Control 4 |
| 4 | Switch 2 I/O A | 11 | Switch 4 I/O A |
| 5 | Control 2 | 10 | Switch 4 I/O B |
| 6 | Control 3 | 9 | Switch 3 I/O B |
| 7 | **VSS (GND)** | 8 | Switch 3 I/O A |

Datasheet limits that matter at 3.3V: supply (VDD−VSS) 3–18V, so the Pico's
3V3 pin is at the bottom of the range; signal pins must stay between VSS and
VDD; control-high threshold is 0.7×VDD (2.3V at 3.3V, so a 3.3V GPIO
clears it); unused control pins must be tied to VSS or VDD, never left
floating. On-resistance at 3.3V isn't in the datasheet table (it quotes 5V
and up) and is much higher than at 5V: budget about 1kΩ, not the 200Ω the
`cd4066_switch_tester` netlist assumes.

**Bench-history caveat.** The 2026-08-28 pass of switch 1 on all ten chips was
recorded against the old table, which put the ground wire on pin 6. Which pin
actually carried ground on the bench is not recorded. A chip with VSS left
floating and its other pins tied to ground can still switch, through its
input protection diodes, so that pass shows the switches conduct and
block, not that the wiring was right. Re-run `cd4066_switch_tester` once with
ground on pin 7 (its `breadboard.md` now says so) the next time one is
assembled; no need to build it just for this.

Switches are bidirectional — either I/O pin can be signal in or out.

---

## LM358 (dual op-amp)

10 received 2026-08-24, DIP-8. First use:
[signal_conditioning/voltage_reference_lm358/](../signal_conditioning/voltage_reference_lm358/).
Standard pinout:

| Pin | Function |
|---|---|
| 1 | Output 1 |
| 2 | Inverting input 1 (−) |
| 3 | Non-inverting input 1 (+) |
| 4 | VEE / GND |
| 5 | Non-inverting input 2 (+) |
| 6 | Inverting input 2 (−) |
| 7 | Output 2 |
| 8 | VCC |

Single-supply capable (input range includes GND), which is why it shows up
as the go-to cheap op-amp for battery-powered analog frontends. Candidate
for tier2 voltmeter/ammeter frontends and tier4 differential amp — though
precision op-amps (OPA2277, TL072) are the preferred choice where
noise/offset actually matters; LM358 is the budget/bring-up substitute.

**Not rail-to-rail on the high side:** the output pulls up to only about
Vcc − 1.5V (it sinks to within tens of mV of ground). Powered from 3.3V
it tops out near 1.8V. This matters when the output has to turn
something on — a MOSFET gate, a transistor — rather than just feed an
ADC that ignores anything past its own range: `active_current_limiter`
runs its LM358 from 5V for this reason (gate reaches ~3.5V).

---

## USB-C 16-pin test breakout board

1 received 2026-08-24, blue variant. Board size 21.6×14.2mm, 2.54mm hole
pitch, FR-4, double-sided (front/back plug testing). Breakout pads, as
silkscreened, left to right:

`CC2, D+, D-, SBU1, SBU2, CC1, VBUS, GND`

**Resolved 2026-09-22** — confirmed against the listing's own full
specifications-and-picture transcription (supplied directly, not
re-derived): the second pad is `D+`, not `U+`. The earlier `U+` reading
came from a third-party transcription in the order notes and was a
transcription slip; no standard USB-C pinout has a `U+`, and `D+` is the
expected pad alongside `D-`. Two SMD resistors near the connector
(labeled `512` and `215`) are almost certainly the CC1/CC2 pull-down or
configuration-channel resistors used to advertise a fixed current/role
to a USB-C source — verify values with a Pico-based reading (e.g.
`resistance_measurement`) rather than a multimeter (none on hand — see
`kb/circuit_lifecycle_and_repo_scope.md`) before assuming a specific
standard resistance.

**Shelved 2026-09-23:** this board is not being used — `psu_medlow_lm317`
replaces the USB-C path — and the CC readings below were never taken.
The board stays in inventory. The rest of this entry is what was
inferred before that decision.

**Inference, not yet measured (2026-09-23):** the `215` marking is very
likely the same `512` part read upside-down (the board is
double-sided/flippable, so the two parts sit in opposite orientations).
Read as an EIA 3-digit code, `215` would be 2.1MΩ, which is not a
plausible CC termination; `512` is 5.1kΩ, the standard Rd. Expect
`CC1`→`GND` and `CC2`→`GND` to each read ~5.1kΩ. If a later session
does take the reading (`measurement_tools/resistance_measurement/`, lead
A on the pad, lead B on `GND`, with a positive control first), replace
this inference with it.

---

## Polyfuses (RXEF series)

Naming pattern: `RXEF<NNN>` where the numeric suffix is the hold current in
amps, decimal point implied — e.g. `RXEF005` = 0.05A hold, `RXEF050` =
0.5A hold. This matches the RXEF005/RXEF050 already used in the
`psu_ultralow`/`psu_low` design. Trip
current and trip time are *not* implied by the part number alone (typically
higher than hold current by some multiple, and time-dependent) — check the
Littelfuse/Bourns datasheet for the exact trip curve before relying on a
specific trip threshold.

Both values received 2026-08-21 (20 each):

- RXEF005 (0.05A / 50mA) — `psu_ultralow` tier
- RXEF050 (0.5A / 500mA) — `psu_low` tier

Validated per-unit 2026-08-30: all 20 RXEF005 PASS via
[ammeter_10ohm](../measurement_tools/ammeter_10ohm/) and all 20 RXEF050
PASS via [ammeter_1ohm](../measurement_tools/ammeter_1ohm/) (trip and
reset confirmed per unit) — see
[orders.md](orders.md#polyfuses-rxef005-and-rxef050).

---

## 1N5817 Schottky diode

See [manuals/schottky-rectifier-diodes-in5817-1a20v-do-41.md](manuals/schottky-rectifier-diodes-in5817-1a20v-do-41.md).
1A / 20V, DO-41, ~0.45V forward drop. Cathode-banded end.

20 received 2026-08-21. Two units now confirmed-good via a GP26 divider
check (the correct-orientation reading matching a known target voltage
— see `psu_4xaa`/`psu_low_v2`'s own README § Validation for each check):

- `psu_4xaa`'s unit (confirmed 2026-09-13, ~1.990V) — identifiable by
  curled legs and no tape.
- `psu_low_v2`'s unit (confirmed 2026-09-17, ~1.007V) — **has no legible
  cathode band** (paint worn off); it was actually installed backward at
  first on a guess, then flipped once the divider check caught it. Since
  it can't be visually re-identified once mixed back into the bin
  (ephemeral-circuit convention — see
  `kb/circuit_lifecycle_and_repo_scope.md`), don't trust its orientation
  by eye if it's pulled for a future build (e.g. `psu_3xaa`); re-confirm
  electrically the same way.

Remaining 18 units still straight-legged, taped, and unvalidated —
verify forward drop/orientation per unit before use in `psu_3xaa` or
elsewhere; see [orders.md](orders.md#1n5817-schottky-diode-1a-20v-do-41).

---

## AA battery holder (single-cell)

See [manuals/aa-power-battery-holder-lr6-container-with-lead-cables.md](manuals/aa-power-battery-holder-lr6-container-with-lead-cables.md).
ABS housing, red/black lead wires. Manual's only real content: insert
battery per polarity marking, avoid humid environments, don't let bare
lead ends touch once a battery is loaded (short-circuit risk), wires are
thin/low-current rated only.

5 received 2026-08-21, ready to use — no per-unit validation needed.

---

## 3296 trimming potentiometer

10 received 2026-09-01 (10kΩ variant). See
[orders.md](orders.md#3296w-trimming-potentiometer).

Standard 3-pin cermet trimmer, top-adjust screw wiper. The listing calls
it "multi-turn," but the 3296 package designation is normally a
**single-turn** trimmer (a multi-turn part in this size class is usually
labeled 3296X or similar) — verify actual wiper travel/turns-per-span
against the physical part once received rather than trusting the listing
title. Pinout: two outer pins are the fixed ends of the resistive
element (10kΩ end-to-end), the middle pin is the wiper. Candidate use:
calibration trim for tier1 `OSC` timing or fine-adjusting a reference
divider ratio.

---

## Panel-mount fuse holder (6×30mm)

1 received 2026-09-01. See
[orders.md](orders.md#panel-mount-fuse-holder-6x30mm). EGBO brand, panel
opening 12/14mm, rated 10A/250V max, accepts standard 6×30mm glass tube
fuses (also fits 5×20mm per the listing, though the selected variant is
sized for 6×30mm). Pairs with the 2A glass tube fuse below for the
`psu_medlow` protection tier.

---

## NE555 timer

10 received 2026-09-01, DIP-8 package; all 10 bench-tested PASS
2026-09-13 in `oscillators/ne555_astable/`. See
[orders.md](orders.md#ne555-timer-ic-dip-8). Standard NE555 pinout:

| Pin | Function | Pin | Function |
|---|---|---|---|
| 1 | GND | 8 | VCC |
| 2 | Trigger | 7 | Discharge |
| 3 | Output | 6 | Threshold |
| 4 | Reset | 5 | Control Voltage |

Supply 4.5–16V typical. Astable configuration designed & simulated
2026-09-01 in `oscillators/ne555_astable/` (tier1 `OSC`, 5V rail, 1kΩ Ra +
3296 10kΩ trimpot as Rb + 100nF timing cap — ~686Hz–2.9kHz recommended
trim range); bench-tested 2026-09-13 (~1.5kHz, inside that range). Also a
candidate for tier2 `FREQC` (as a gate-time generator for a frequency
counter).

---

## TL431A precision shunt reference

5 received 2026-09-01, TO-92 package; untested. See
[orders.md](orders.md#tl431a-precision-shunt-reference-to-92). 3-terminal
adjustable shunt regulator/reference: Cathode, Anode, Reference. Internal
bandgap reference is 2.495V between Ref and Anode; feeding back a
resistor divider from Cathode to Ref sets any output from 2.5V up to 36V,
regulated by the device sinking current at Cathode to hold Ref at 2.495V.
**Pinout and limits, added 2026-10-02 from TI's TL431 datasheet
(SLVS543S):** TO-92 (LP package), flat face toward you, leads down, left to
right: **1 = CATHODE, 2 = ANODE, 3 = REF** (TI's table: LP cathode 1, anode 2,
ref 3; the figure's top-to-bottom order is the same). The `TL431A` grade has
Vref 2.470–2.520V (±1%, 2.495V typical), continuous cathode current 1–100mA,
minimum cathode current for regulation 0.4mA typical and 1mA maximum,
cathode voltage from Vref to 36V. AliExpress clones in TO-92 normally follow
this order; check the first build's cathode reads about 2.49V with REF tied
to it and a 330Ω pull-up from 3V3 (`safety/overvoltage_monitor/`).
**Don't put a capacitor on the cathode**: the TL431 can oscillate with
capacitive loads from about 1nF to several µF.

Needs a pull-up/current source into Cathode (it only sinks, never
sources) — unlike the LM358 buffer in
[voltage_reference_lm358](../signal_conditioning/voltage_reference_lm358/),
which is a true low-impedance source output. Candidate as a more
temperature-stable tier1 `REF` alternative once wired with its required
external pull-up resistor.

---

## Glass tube fuses (6×30mm)

10 received 2026-09-01, 2A fast-blow variant, 250V rated; untested/not yet
validated per-unit (bulk consumable-fuse batch, no per-unit test jig built
yet — distinct from the polyfuse tester in
[measurement_tools/fuse_test_voltmeter/](../measurement_tools/fuse_test_voltmeter/),
which tests resettable PTC polyfuses, not glass cartridge fuses). See
[orders.md](orders.md#glass-tube-fuses-6x30mm-250v). Same listing offers
0.1A–30A variants; 2A was the selected SKU. Pairs with the panel-mount
holder above for the `psu_medlow` protection tier (2A fast-blow +
polyfuse backup, per
[general_purpose_circuit_dependency.md](general_purpose_circuit_dependency.md)'s
`PROTMEDLOW` node).

---

## Metal film resistor kit (1W, 1%)

40 received 2026-09-03 (ordered 2026-08-30). See
[orders.md](orders.md#metal-film-resistor-kit-1w-1). Axial metal film,
1% tolerance, 1W power rating (vs. the SunFounder Thales kit's 1/4W
stock). **Not an assortment pull** — the listing lets the buyer pick
specific values from its range (0.1Ω, 10Ω, 22Ω, 47Ω, 100Ω, 330Ω, 1kΩ,
4.7kΩ, 10kΩ, 22kΩ, 47kΩ, up to 2.2MΩ), and two values were specifically
selected at 20 units each: **0.1Ω** and **1Ω**, 40 pieces total, no other
values received. (An earlier version of this entry described a single
20-piece "assorted" pull including 0.1Ω — that was wrong on both count
and framing; corrected here and in
[orders.md](orders.md#metal-film-resistor-kit-1w-1).) The 0.1Ω value
replaces the jumper-wire-chain shunt in
[ammeter_1ohm](../measurement_tools/ammeter_1ohm/) with an actual
resistor. The 1Ω value has no assigned use yet — candidate reference
resistor for a tier3 `OHMMETER` (4-wire Kelvin) build.

---

## PT334-6C photodiode

10 received 2026-09-03 (ordered 2026-08-30), 5mm package; 1 of 10
exercised (light-dependent output confirmed 2026-09-17), the other 9
untested. See
[orders.md](orders.md#pt334-6c-photodiode-5mm). Silicon PIN photodiode,
used in zero-bias (photovoltaic) mode in
[signal_conditioning/transimpedance_amplifier/](../signal_conditioning/transimpedance_amplifier/)
(tier2 `TIA`, bench-tested 2026-09-17): anode to GND, cathode
through a feedback resistor to the LM358's virtual-ground inverting
input. Pin identification: the longer lead is the anode, matching standard
photodiode/LED lead convention — confirm against the physical part
before wiring, since some photodiode packages reverse this convention
relative to LEDs.

---

## Color-ring inductor assortment (0307, 1/4W)

**Reordered 2026-09-10, received 2026-09-20** — the original 120-unit
order (placed 2026-08-30) was cancelled by AliExpress/the seller over a
shipping issue before shipping (refund processed); the same
listing/variant was still the cheapest available option, so it was
ordered again rather than sourcing an alternate listing. See
[orders.md](orders.md#color-ring-inductor-assortment-0307-14w-reorder)
for the reorder's own record and
[orders.md](orders.md#color-ring-inductor-assortment-0307-14w) for the
cancelled original. Axial,
color-ring-coded, epoxy-coated, 0307 package (1/4W/0.25W) — the listing
also offers 0410 (1/2W) and 0510 (1W) packages under the same title, but
those variants were **not** selected. 12 values × 10pcs: 1µH, 10µH, 22µH,
33µH, 47µH, 100µH, 150µH, 220µH, 330µH, 470µH, 560µH, 1mH. Rated
dielectric withstand 250V AC rms, operating temperature −25 to 85°C.
Untested — physical units not yet cross-checked against this table.
Read the color-ring code the same way as resistor color bands (the
listing gives no photo of the actual band-to-value mapping) — verify
against an LCR-adjacent bridge circuit once
[INDBRIDGE](general_purpose_circuit_dependency.md) exists, rather
than trusting the band colors alone, since misprinted/faded bands on
cheap bulk assortments are a known failure mode for color-coded passives.
First candidate use: tier3 `INDBRIDGE` (inductance bridge) directly, or
any future RF/filter/oscillator tank-circuit design. `INDBRIDGE` was
designed/simulated 2026-09-23 as
[measurement_tools/inductance_bridge](../measurement_tools/inductance_bridge/)
(not yet built); it reads L from a resonance sweep against a known 10nF
capacitor, and is good to about the tolerance of that capacitor (see its
README § Accuracy).

---

## Multilayer ceramic capacitor assortment (50V)

300 received 2026-09-10 (ordered 2026-08-30). See
[orders.md](orders.md#multilayer-ceramic-capacitor-assortment-50v).
Through-hole/in-line MLCC, 50V rated, 10% tolerance, 5.08mm lead pitch.
10 values × ~30pcs (physical count confirmed): 10pF, 20pF, 30pF, 47pF,
56pF, 68pF, 100pF, 1nF, 10nF, 100nF. **Operating temperature is still
unresolved** — the listing's own structured spec field says −40 to 80°C
while its free-text description says −25°C to 185°C for the same part;
the physical markings carry no temperature figure, so treat both as
unconfirmed until a datasheet settles it. Ceramic capacitors have no
polarity — either lead can go to either node.

Each cap is printed with a 3-digit EIA code (picofarads, third digit =
×10^n multiplier), confirmed against all 10 ordered values on receipt:

| Printed code | Decodes to | Ordered value |
|---|---|---|
| 100 | 10×10⁰ = 10pF | 10pF |
| 200 | 20×10⁰ = 20pF | 20pF |
| 300 | 30×10⁰ = 30pF | 30pF |
| 47  | 47pF (2-digit, no multiplier) | 47pF |
| 560 | 56×10⁰ = 56pF | 56pF |
| 680 | 68×10⁰ = 68pF | 68pF |
| 101 | 10×10¹ = 100pF | 100pF |
| 102 | 10×10² = 1000pF = 1nF | 1nF |
| 103 | 10×10³ = 10000pF = 10nF | 10nF |
| 104 | 10×10⁴ = 100000pF = 100nF | 100nF |

Useful going forward for sorting/identifying an individual cap pulled
from the assortment box without a meter — read the printed code, decode
per this table, rather than guessing from cap size/color alone.

**Not** the range
[measurement_tools/capacitance_bridge/](../measurement_tools/capacitance_bridge/)
(tier3 `CAPBRIDGE`, designed/simulated 2026-09-13) actually targets — that
circuit's RC charge-time technique needs charge times a Pico polling loop
can resolve (tens of ms and up), and this assortment's pF/nF values would
charge in microseconds at a practical `Rref`; see that circuit's README
§ Range. General bypass/decoupling across any circuit here, and NE555
timing capacitors (tier1 `OSC`) remain candidate uses — the 100nF/10nF
SunFounder-kit ceramic caps (already on hand, not this assortment) cover
the [NE555 timer](#ne555-timer)'s `OSC` design in
`oscillators/ne555_astable/` (built & bench-tested), so this assortment
isn't actually needed for that use either.

---

## Aluminum electrolytic capacitor kit (16V/25V/50V)

120 received 2026-09-10 (ordered 2026-08-30). See
[orders.md](orders.md#aluminum-electrolytic-capacitor-kit-1665025050v) —
**the listing URL is still unresolved** (the original order used a
literal `???` placeholder instead of a real item ID, and no real URL has
been supplied since); don't trust any URL that might later get attached
to this part without re-verifying against the actual AliExpress order
history. Brand YTDMEN, radial-lead DIP-style, ±20% tolerance. 12 values ×
10pcs, by voltage/capacitance:

| # | Voltage | Capacitance |
|---|---------|-------------|
| 1 | 50V | 1µF |
| 2 | 50V | 2.2µF |
| 3 | 50V | 3.3µF |
| 4 | 50V | 4.7µF |
| 5 | 50V | 10µF |
| 6 | 25V | 22µF |
| 7 | 25V | 33µF |
| 8 | 25V | 47µF |
| 9 | 16V | 100µF |
| 10 | 16V | 220µF |
| 11 | 16V | 330µF |
| 12 | 16V | 470µF |

**Polarized — orientation matters.** Long lead = positive; the can body
is marked with a stripe (usually with `−` symbols) on the negative side.
Per the listing's own manual text: solder at 350–380°C for ≤3 seconds
per joint (prolonged heat can damage the electrolyte), keep the working
voltage at or below 80% of the rated voltage for the selected value, and
mount vertically with pin spacing matched to the pad spacing. Used
(a 10µF unit) as the design/test point in
[measurement_tools/capacitance_bridge/](../measurement_tools/capacitance_bridge/)
(tier3 `CAPBRIDGE`, designed/simulated 2026-09-13) — this kit's whole
1µF–470µF range is what that circuit's RC charge-time technique targets
(see its README § Range). Also a candidate for bulk output filtering on
`psu_medlow_lm317`/`psu_medlow_usbc`.

---

## TL082 JFET-input dual op-amp

10 received 2026-09-12 (ordered 2026-09-03), DIP-8; 1 of 10 exercised
(`EPFIELD`, 2026-09-15), the other 9 untested. See
[orders.md](orders.md#tl082-jfet-input-dual-op-amp-dip-8). Same physical
pinout convention as the on-hand LM358:

| Pin | Function |
|---|---|
| 1 | Output 1 |
| 2 | Inverting input 1 (−) |
| 3 | Non-inverting input 1 (+) |
| 4 | V− |
| 5 | Non-inverting input 2 (+) |
| 6 | Inverting input 2 (−) |
| 7 | Output 2 |
| 8 | V+ |

Unlike LM358 (bipolar-input, ~20–100nA bias current), TL082 is
JFET-input with bias current in the low pA range — the device class
tier5 `EPFIELD` (electric field probe) and `CHGAMP` (charge amplifier)
actually need, since both front-ends present a very high source
impedance to the op-amp's input. Typically needs a dual (split) supply
or a mid-rail bias network for single-supply use, unlike LM358's
single-supply-friendly input range down to GND — confirm the specific
TL082 variant's input common-mode range against its datasheet before
wiring a single-supply front end. Used (1 of 10 each) in
[signal_conditioning/electric_field_probe](../signal_conditioning/electric_field_probe/)
and
[signal_conditioning/charge_amplifier](../signal_conditioning/charge_amplifier/)
(`EPFIELD` bench-tested 2026-09-15 and confirmed working on 3.3V; `CHGAMP`
designed/simulated 2026-09-13, build paused 2026-09-16, waiting on the
leaded piezo) — both use
the 1MΩ/1MΩ VCC/2 bias-divider pattern and run off `psu_pico_rail` rather
than a battery PSU tier specifically so their output can't exceed the
Pico ADC's 0-3.3V range; see either circuit's own README for the
caveat that 3.3V single-supply is below TL082's typical recommended
minimum (it worked in the `EPFIELD` build, so that figure isn't a hard
floor for that unit).

---

## MF52AT NTC thermistor (10kΩ)

10 received 2026-09-12 (ordered 2026-09-03); 1 of 10 exercised
(`THERM`, 2026-09-21), the other 9 untested. See
[orders.md](orders.md#mf52at-ntc-thermistor-10k). 2-lead bead
thermistor, no polarity. R25 = 10kΩ ±1%, B(25/50) = 3950K ±1%, operating
range −55–125°C, black modified-phenolic body, nickel-tin-plated leads.
**Caveat:** the listing's own spec sheet's worked example decodes a
different part (`104` EIA code = 100kΩ) than the 10kΩ (`103` code)
variant actually ordered — treat only the tolerance/B-value/temperature-
range figures as trustworthy for this specific part, not the R25 value
in the sheet's example. Used (1 of 10) in
[safety/thermal_monitor](../safety/thermal_monitor/) (bench-tested
2026-09-21: 23.3–23.5°C ambient baseline, finger-pinch rise; the alarm
trip itself not yet exercised) — fills the safety `THERM`
gap; the existing thermistor in `inventory.md` is flagged "suspect
faulty."

---

## KY-003 A3144 Hall sensor breakout module

1 received 2026-09-12 (ordered 2026-09-03); untested. See
[orders.md](orders.md#ky-003-a3144-hall-sensor-breakout-module). 3-pin header
module wrapping an A3144 Hall-switch IC plus onboard pull-up:

| Pin | Function |
|---|---|
| 1 | GND |
| 2 | 3V3 |
| 3 | GPIO (digital output) |

**This is a digital switch-output sensor, not a linear analog one** —
the A3144 die's own datasheet describes its output as "a digital
voltage signal." Output is open-collector-style, active-low near a
sufficient magnetic field (turn-on ~7–23mT typ, release ~5–17.5mT typ),
so it reads as a simple presence/proximity digital input on a Pico
GPIO — no amplifier stage needed. Fills the tier5 `HALLAMP` gap only
partially: it does not exercise an actual Hall-amplifier design, since
there's nothing analog to amplify. A linear/analog Hall element (e.g. a
49E) would still be needed if the `HALLAMP` op-amp circuit itself is
still wanted as a build target.

---

## IRLZ44N logic-level MOSFET

1 received 2026-09-12 (ordered 2026-09-03), TO-220; untested. See
[orders.md](orders.md#irlz44n-logic-level-n-channel-mosfet-to-220).
Standard TO-220 pinout, tab facing away, pins left to right:

| Pin | Function |
|---|---|
| 1 | Gate |
| 2 | Drain (also the metal tab) |
| 3 | Source |

Logic-level N-channel MOSFET — gate threshold voltage low enough (~1–2V
typ) to switch fully on from a 3.3V Pico GPIO directly, unlike a
standard-level MOSFET that needs a ~10V gate drive. Typical ratings:
Vds 55V, Id ~47A (heatsink-dependent), Rds(on) low-mΩ range at Vgs=5V.
The only unit on hand is used in
[protection/active_current_limiter](../protection/active_current_limiter/)
(general-purpose `ACTIVELIM`, designed/simulated 2026-09-13, not yet
physically assembled) — returns to inventory once that build's bench
check passes (per this repo's ephemeral-circuit convention) and can then
serve tier7 `HVPULSE`, which is still blocked on a scope decision
(target voltage/energy, safety design) regardless of part availability;
a second unit is only needed if both circuits must be assembled at once,
not the case today — see `docs/TODO-agent.md` and
`docs/kb/circuit_lifecycle_and_repo_scope.md`.

---

## Piezo element, 12mm disc

20 received 2026-09-12 (ordered 2026-09-03); 19 remain (1 destroyed, see
below). See [orders.md](orders.md#piezo-element-12mm-disc). 2-terminal
ceramic disc element (brass or copper backing plate + piezoceramic
layer), no fixed polarity convention like a diode — used either as a
driven buzzer/actuator or, wired into a charge-amplifier front end, as a
charge-output transducer (mechanical flex/vibration → small charge
signal). Used in
[signal_conditioning/charge_amplifier](../signal_conditioning/charge_amplifier/)
(tier5 `CHGAMP`, designed/simulated 2026-09-13). No diameter-specific
capacitance or resonant-frequency spec is available from the listing —
measure or look up once the physical part is on hand.

**Soldering caveat (2026-09-16 bench finding):** the disc has no
pre-attached leads — wiring it into a breadboard requires soldering
thin leads directly onto the ceramic disc's two contacts first. A
fluxless attempt destroyed one unit: without flux, wetting the joint
takes enough extra heat/dwell time on the disc's own poorly-conductive
ceramic that it's easy to crack the ceramic layer or depole the
piezoelectric effect before the joint takes. Use rosin flux (paste or
pen) and a quick, low-heat touch. Applies to any future use of this
batch, not just `CHGAMP`. **The `CHGAMP` build attempt was paused as a
result** — no acceptable non-AliExpress/non-RobotShop flux source was
found (see [orders.md](orders.md) and
[kb/todo_list_conventions.md](kb/todo_list_conventions.md) for why), so
the remaining 19 discs (and the rest of that build's parts) went back to
inventory rather than sitting mid-assembly. **2026-09-19 decision: retry
with a leaded piezo disc from AliExpress instead of sourcing flux for
this bare-disc batch** — see [TODO-arcticoder.md](TODO-arcticoder.md)'s
"Next order" section. The 19 bare discs stay in inventory, unused, as a
reserve stock (still useful for anything that doesn't need pre-attached
leads).

---

## SN74HC86N quad 2-input XOR gate

1 received 2026-09-12 (ordered 2026-09-03), DIP-14; gate 1 of 4
bench-tested PASS 2026-09-19, gates 2–4 untested. See
[orders.md](orders.md#sn74hc86n-quad-2-input-xor-gate). Standard 74HC86
pinout (verify against the specific manufacturer's datasheet before
building, same caveat as the CD4066B entry above):

| Pin | Function | Pin | Function |
|---|---|---|---|
| 1 | 1A | 8 | 3Y |
| 2 | 1B | 9 | 3A |
| 3 | 1Y | 10 | 3B |
| 4 | 2A | 11 | 4Y |
| 5 | 2B | 12 | 4A |
| 6 | 2Y | 13 | 4B |
| 7 | GND | 14 | VCC |

Four independent 2-input XOR gates. The only unit on hand is used
(gate 1 only) in
[signal_conditioning/phase_detector](../signal_conditioning/phase_detector/)
(tier4 `PHASED`, bench-tested 2026-09-19): XOR is the standard phase-detector primitive (output duty
cycle proportional to phase difference between two square waves), which
feeds tier6 `LOCKIN`. That circuit compares `ne555_astable`'s output tap
against an independently-generated Pico PWM reference — the two aren't
phase-locked, which turned out to be the actual point (see
`phase_detector/README.md` § Design notes), not a limitation to fix.
**Listing's own variant string had a truncated package suffix
("DIP-1")** — treated as DIP-14 until the physical part confirms
otherwise; see the caveat in
[orders.md](orders.md#sn74hc86n-quad-2-input-xor-gate).

---

## EZ-USB FX2LP CY7C68013A USB core board (SCOPELA logic analyzer)

1 received 2026-09-20 (ordered 2026-09-10). Enumerates as `04b4:8613`
with jumper J4 removed (2026-09-24), and `sigrok-cli --driver fx2lafw
--scan` lists it as a 16-channel device (D0–D15; 2026-10-01). See
[orders.md](orders.md#ez-usb-fx2lp-cy7c68013a-usb-core-board-scopela-logic-analyzer).
Built around a CY7C68013A-56PVXC: low-power enhanced-8051 core, 16KB
program RAM, 48MHz main clock, USB2.0 480Mbps (backward-compatible
USB1.1). Onboard 24LC128 EEPROM (16K) holds VID/PID and firmware for
in-system USB reprogramming — no external programmer needed. All GPIOs
broken out on 2.54mm headers. Board 55.24×41.68mm overall
(46.73×34.62mm hole-to-hole), positioning hole Ø3.15mm, ~13.11g.
Operating temperature −40 to +85°C.

Chip documentation: the CY7C68013A is the EZ-USB FX2LP USB 2.0
peripheral controller, designed by Cypress Semiconductor and now made by
Infineon Technologies —
[datasheet (Infineon)](https://www.infineon.com/assets/row/public/documents/24/49/infineon-cy7c68013a-cy7c68014a-cy7c68015a-cy7c68016a-ez-usb-fx2lp-usb-microcontroller-high-speed-usb-peripheral-controller-datasheet-en.pdf?fileId=8ac78c8c7d0d8da4017d0ec9f7974252).
The seller's wiki page for this board design is
[wiki.geeetech.com/index.php/CY7C68013](https://wiki.geeetech.com/index.php/CY7C68013);
its board is identical to this one except that it doesn't label the
jumper "J4". Jumpers: **J4** (wiki: "24c128 jumper cap") connects the
onboard 24LC128 EEPROM to the chip — **keep it removed** for `sigrok`,
so the chip comes up at its default `04B4:8613` identity instead of
booting whatever the EEPROM holds; the jumper on the right ("D1 D2
power switch") only connects/opens the power-LED anodes. Details in
[kb/bench_photo_diagnostics_notes.md](kb/bench_photo_diagnostics_notes.md).

This board *is* the `SCOPELA` tier purchase, not a component feeding into
one — see
[kb/ordering_ingestion_notes.md](kb/ordering_ingestion_notes.md)'s
"CY7C68013A board" entry. `sigrok`'s `fx2lafw` firmware (package
`sigrok-firmware-fx2lafw` on Debian/Ubuntu) supports it directly with
PulseView, no vendor software. **Uses a Mini-USB port, not Micro-USB** —
the listing's own title said so ("...Module Mini USB"), missed on first
read; confirmed 2026-09-22 attempting to plug it in and finding only
Micro-USB and USB-C cables on hand, neither of which fits. A Mini-USB
cable was acquired directly 2026-09-24.


**Header map (read off a photo of the board, 2026-10-01).** The silkscreen
has no `D0`–`D15`. J2 (left, 10 rows × 2) is labeled, top to bottom, left pad
then right pad: `PD5 PD6`, `PD7 GND`, `CLK GND`, `RDY1 RDY0`, `GND VCC`,
`GND IFCLK`, `SCL SDA`, `PB0 PB1`, `PB2 PB3`, `GND VCC`. J1 (right, 10 rows × 2):
`PD4 PD3`, `PD2 PD1`, `PD0 PA7`, `PA6 PA5`, `PA4 PA3`, `PA2 PA1`, `PA0 CTL2`,
`CTL1 CTL0`, `PB7 PB6`, `PB5 PB4`.
`sigrok`'s generic profile for this chip names 16 channels `D0`–`D15`; the
expected mapping is `PB0`–`PB7` → `D0`–`D7` and `PD0`–`PD7` → `D8`–`D15`
(from the sigrok project's description of the FX2 family; **confirmed on this
board 2026-10-02**: a signal on pad `PB0` toggles only `D0`, so `PB0`→`D0`
holds. The other pads were not individually probed). Several pads
are `VCC`; keep signal wires off them. J4 (bottom left, 2 pads) is the EEPROM
jumper, kept out; the jumper on the right is the LED power switch.

**First capture (2026-10-02).** Pico GP15 → `PB0`, Pico GND → J2's bottom-row
`GND`: `check_capture.py` read the Pico's 1kHz/25% PWM as 999.9Hz / 25.0%
(24 full periods) at 1MHz and again at 4MHz, and `--find-channel` reported
`D0` alone. 4MHz is not the board's ceiling, only the fastest rate tried.

**WSL attachment (2026-10-01).** `sigrok-cli` uploads `fx2lafw` to RAM on first
use and the board re-enumerates; `usbipd` drops the reconnected device
(`Device failed to renumerate`), and its bind does not survive the
re-enumeration. See `measurement_tools/logic_analyzer_check/breadboard.md`.

---

## GY-521 (MPU6050) 3-axis gyro/accelerometer module

1 received 2026-09-20 (ordered 2026-09-10), untested. Designed/simulated
2026-09-23 as
[signal_conditioning/accelerometer_interface](../signal_conditioning/accelerometer_interface/)
(not yet built). See
[orders.md](orders.md#gy-521-mpu6050-3-axis-gyroaccelerometer-module).
MPU-6050 chip: 3.3–5V supply (onboard low-dropout regulator), standard
I2C (SDA/SCL), built-in 16-bit ADC per axis. Gyro range
±250/500/1000/2000°/s, accel range ±2/4/8/16g, onboard temperature
sensor. 2.54mm pin pitch (breadboard-compatible), immersion-gold PCB.
Board ~2.1×1.5cm (1.64cm including pin pads).

Substitutes for the originally-scoped ADXL335 to fill the tier5
`ACCELIF` gap — see
[kb/ordering_ingestion_notes.md](kb/ordering_ingestion_notes.md)'s
2026-09-03 gap-analysis cross-reference entry. The MPU-6050's onboard DMP
also supports 9-axis motion fusion if an external magnetometer is added
later, though nothing here currently plans for that. Interfaces to the
Pico over I2C (SDA/SCL + 3V3 + GND, 4 wires total) — no analog frontend
needed, unlike most other tier5 sensor nodes.

---

## Piezo element, 12mm disc, with wire leads (2026-10-02 order)

10 ordered 2026-10-02; arrived by 2026-10-17, untested. See
[orders.md](orders.md#piezo-element-12mm-disc-leaded--variant-wire-12mm-10pcs).
Same family as the bare 12mm discs above, but with leads attached at the
factory, so none of the soldering that destroyed a bare disc on 2026-09-16.
Per the listing's 12mm table (FT-12T-16A1): resonance 16.5±0.7kHz, resonant
impedance ≤400Ω, static capacitance 5000pF ±30%, brass plate 12mm, ceramic
10mm, plate 0.13mm, total thickness 0.33mm, allowable input 1.5–30Vp-p,
operating −20 to +70°C. Other sizes on the same page have other numbers
(35mm: 2.6kHz, 35000pF); the first table shown on the page (4.1kHz,
28000pF) is the 27mm disc's. The page's headline calls it a "welding wire"
buzzer; the variant ordered is the wired 12mm × 10.

What the capacitance means for `signal_conditioning/charge_amplifier/`: a
5nF source into a charge amplifier with `Cf` = 10nF gives a closed-loop
voltage gain of `Cp/Cf`≈0.5 for a voltage-mode disturbance, and a charge
sensitivity of `1/Cf` = 100mV per nC. The ±30% tolerance is a gain
uncertainty in the former, not in the latter. Measure the real value of one
disc with `measurement_tools/capacitance_bridge`'s method if it matters (it
is below that tool's range: 5nF is not measurable by it; see its README).

---

## Linear Hall sensors, 49E / SS49E (TO-92) — 2026-10-02 orders

15 ordered 2026-10-02 (10 as "49E", 5 as "SS49E"); arrived by 2026-10-17, top marks not yet checked. See
[orders.md](orders.md#linear-hall-effect-sensor-49e--variant-10pcslot-49e).
Three-pin TO-92, flat face toward you, legs down: `VCC`, `GND`, `OUT` left
to right (**recalled from the usual 49E/SS49E datasheet, confirm against
the physical part and a magnet before powering; a reversed 49E heats up**).
Ratiometric analog output: at zero field `OUT` ≈ VCC/2, and it moves
about 1.4mV per gauss at 5V (recalled datasheet typical, scales with VCC),
north-pole-facing-the-marked-face raising it. Supply 2.7–6.5V per the usual
datasheet, so 3.3V works and keeps `OUT` inside the Pico ADC's range. The
zero-field output has a unit-to-unit offset of roughly ±10% of VCC; that is
why `HALLAMP` nulls it with a trimpot rather than just amplifying `OUT`.
The 49E clones sold as "OH49E/AH49E" should behave the same; the 40AF/41F
numbers in the SS49E listing's title are latching parts and must not be
mistaken for it. Verify by the zero-field level: a linear part reads about
half of VCC with no magnet; a latching or switch part reads at one rail.

---

## ADS1115 16-bit ADC module — 2026-10-02 order

1 ordered 2026-10-02; arrived by 2026-10-17, untested (header state not reported). See
[orders.md](orders.md#ads1115-16-bit-adc-module--1-pc). Module pins per the
listing's photo, in order: `VDD, GND, SCL, SDA, ADDR, ALRT, A0, A1, A2, A3`
(photo-transcribed, so provisional until the board is in hand; see
`kb/ordering_ingestion_notes.md` on transcription slips). Address 0x48 with
`ADDR` to GND (0x49 to VDD, 0x4A to SDA, 0x4B to SCL). VDD 2.0–5.5V, analog
inputs must stay within GND−0.3V…VDD+0.3V. Programmable full scale
±0.256, 0.512, 1.024, 2.048, 4.096, 6.144V (the last two cannot be used
above VDD), 8–860 SPS, internal reference and oscillator. Single-ended
inputs only use the positive half, so on 3.3V the usable span is 0–3.3V.
Used by `signal_conditioning/adc_ads1115/`.

---

## Coin vibration motor, 1027 type — 2026-10-02 order

10 ordered 2026-10-02; arrived by 2026-10-17, untested. See
[orders.md](orders.md#coin-vibration-motor--variant-10pcs-1027). Flat coin
motor, 10mm diameter, 2.7mm thick, two flying leads: red = +, blue or black
= −. Listing: rated 3V; the headline says 3–5V but the performance table says
2.7–3.3V, and the table is the one to trust (a coin motor run at 5V wears out
fast). Starting voltage 2.3V, rated current 80–90mA, **stall current 120mA
max**, speed 10000–12000rpm (167–200Hz), operating −20 to +70°C. Brushed,
8-flat coreless, so it makes brush noise on whatever rail feeds it. Used by
`oscillators/vibration_driver/` (revised 2026-10-02 for the 120mA stall
figure) and, later, `RIPPLETANK`'s dipper.


## RP2040-Zero (2026-10-05 order)

Item [1005005108143219](https://www.aliexpress.com/item/1005005108143219.html);
ordered 2026-10-05; arrived by 2026-10-17 with its header pins, soldered by the user 2026-12-23. The listing includes no USB-C cable. Same RP2040 and 2MB flash (W25Q16JV) as
the Pico, on an 18.00 × 23.50mm board with USB-C, BOOT and RESET buttons, an
ME6211-class 3.3V LDO (listing says 800mA; treat 500mA as the limit) and one
WS2812 RGB LED on GP16. Pitch 2.54mm; castellated edges so it can also be
soldered flat onto a board.

Pins, from the listing's pinout text (taken as listed, not checked against a
board): header pins `5V`, `GND`, `3V3`, `GP0`–`GP15` and `GP26`–`GP29`
(20 GPIO); back solder pads `GP17`–`GP25` and a `GND`. `GP16` is the LED's
data line.

Differences from the Pico that matter to this repo's scripts:

| Pico behaviour in this repo | On the Zero |
|-----------------------------|-------------|
| Pin numbers in `main.py` files | Same GPIO numbers; no change for `GP0`–`GP15` and `GP26`–`GP28` |
| `GP16` used as an output (`frequency_counter`, `vibration_driver`) | `GP16` is the WS2812's data pin and is not on a header. Remap to a header pin (`GP0`–`GP15`), keeping a PWM-capable pin |
| `GP25` onboard LED (`fuse_test_voltmeter`) | No plain LED; `GP25` is a back pad. The script runs but nothing lights |
| 3V3(OUT) pin 36, GND pin 38 etc. in breadboard tables | Pin numbers differ; use the silkscreen names `3V3`, `GND`, `GPn` |
| `GP29` | Free ADC3 on a header (on the Pico it measures VSYS) |
| `ADC_VREF` pin (planned `REFGEN2`) | Not broken out, so an external ADC reference can't be fitted |
| Breadboard | With all headers soldered it cannot be seated: the pins run along three sides and some always land on the center channel. Use it off the board with male-to-female jumpers |

### First power-up

Needs a USB-C data cable (not part of the listing). Steps 1 to 5 were all done by 2026-12-23:

1. Solder the header pins.
2. Hold `BOOT`, plug in the USB-C cable, release: a drive named `RPI-RP2` appears in
   Windows. Copy `RPI_PICO-20251209-v1.27.0.uf2` onto it (the same MicroPython
   build the Pico on the bench runs, from
   `https://micropython.org/resources/firmware/RPI_PICO-20251209-v1.27.0.uf2`; the
   board also works with micropython.org's `WAVESHARE_RP2040_ZERO` build). It
   reboots by itself.
3. Attach it to WSL from PowerShell: `usbipd.exe list` (the board is `2e8a:0005`), `usbipd bind --busid <id>` once (from an
   administrator shell), then `usbipd.exe attach --wsl --busid <id>`.
4. `mpremote devs` lists it (`2e8a:0005`). Check the chip with
   `mpremote connect id:<serial> exec "import sys; print(sys.implementation)"`.
5. `mpremote connect id:<serial> mount . run loopback_test.py` in
   `measurement_tools/signal_generator_r2r/` is a no-wiring self-test of its PIO and DMA.

This board: serial `50552078a8998b1c`; on 2026-12-23 it reported MicroPython 1.27.0 (`RPI_PICO` build, so the machine name says
Raspberry Pi Pico) and `loopback_test.py` passed all seven rates up to 62.5 MS/s. Over `usbipd`, `mpremote` can end with a
`TimeoutError` traceback while closing the port, after the script's output is complete; the board stays attached.

With the Pico and the Zero both attached, always name the board:
`mpremote connect id:<serial> ...`; plain `mpremote run` picks the first it finds.

## Neodymium disc magnets, N42 D6×3mm (2026-10-05 order)

Item [1005012687239354](https://www.aliexpress.com/item/1005012687239354.html),
variant "N42 NdFeB D6x3mm/10PCS": 10 discs, 6.00mm × 3.03mm (listing photo
of calipers), nickel-copper-nickel, up to 80°C. **Radially magnetized**: the
north and south poles are the two halves of the cylinder wall, so the flat
faces are not the poles. The listing's composition report (a 20×6×2mm
sample, not this size) shows about 11% rare earth in total, lower than usual
for NdFeB. Arrived by 2026-10-17; strength untested.

