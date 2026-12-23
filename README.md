# ATX 24-Pin Inline Power Monitoring Board

A board that sits between a desktop ATX power supply and the motherboard on the 24-pin main power connector. It passes all 24 pins through and measures the voltage and current of the +3.3 V, +5 V, +12 V and -12 V rails and the board temperature. An ESP32-S3 module reads the sensors and reports over UART, I2C or USB.

This repository holds the complete KiCad 10 project (schematic and board) and the fabrication and assembly data.

**Status: ready to fabricate, not yet built or tested.** To order boards, follow [fab/README.md](fab/README.md). Using the board also needs a 24-wire jumper cable that is not part of it, see [Connecting it](#connecting-it). There is no firmware in this repository.

![Top side of the board, computer rendering](docs/board-top.png)

The rendering shows revision 1.3 without J1, J2, R23, R24 and R25, for which KiCad has no 3D models.

![System overview](overview.png)

## What it does

- **Pass-through of all 24 pins**, 1:1, from J1 to J2. The four measured rails pass through a shunt resistor each.
- **Four voltage and four current channels**: +3.3 V, +5 V, +12 V and -12 V.
- **Board temperature** with a TMP102.
- **Three host interfaces**: UART header J3, I2C header J4, USB-C connector J5. USB can also program the module.
- **Runs in standby.** The module is supplied from +5 VSB, so monitoring continues while the main rails are off.
- **PS_ON# control.** The module can pull PS_ON# low through Q1, in parallel with the motherboard. It can therefore start the supply, but it cannot stop it while the motherboard holds PS_ON# low. A reset of the module releases PS_ON#: a computer that is held on by this board alone switches off then.
- **PWR_OK LED** (D1).

## Limit of the board

**The design current is 6 A per connector pin. That is 12 A on +12 V, 24 A on +3.3 V and 30 A on +5 V for one rail, and 48 A for all rails together, because the eight COM pins carry the return of all of them.** The connector sets this limit: Molex product specification PS-5556-001 rev. E1, table 3, gives 6 A per circuit for 12 to 24 circuits with brass terminals and 16 or 18 AWG wire, for a terminal temperature rise of 30 C. With phosphor bronze terminals the same table gives 5 A.

**In still air the calculated limit is lower: one third of these currents, 24 A for all rails together, up to 30 C ambient.** See Temperature below.

| Rail | Pins of J1 and J2 | Design current | What a supply typically offers (1) |
|---|---|---|---|
| +3.3 V | 1, 2, 12, 13 | 24 A | 14 to 22 A |
| +5 V | 4, 6, 21, 22, 23 | 30 A | 12 to 15 A |
| +12 V | 10, 11 | 12 A | 8 to 14 A on 12V1 |
| -12 V | 14 | 1 A (measuring range) | 0.3 A |
| +5 VSB | 9 | 6 A | 2.5 A, 3.5 A peak |
| COM | 3, 5, 7, 15, 17, 18, 19, 24 | 48 A, limit for the sum of all rails | return of all rails |

(1) ATX12V Power Supply Design Guide 2.2, tables 3 to 7.

- **Sum of all rails: 48 A.** All rails return through the eight COM pins, 6 A in each. The design currents add up to 72 A, so at most two thirds of them can flow at the same time.
- The current of a rail is taken to divide evenly over its pins. The Molex drawing states that the parts are not designed for current sharing, so single pins can carry more than the average.
- Some supplies offer more than 12 A on +12 V. Do not draw more than 12 A of it through this connector.
- The CPU and PCI Express power connectors do not pass through this board. Their +12 V current is not measured.
- **Temperature.** The design currents are not a still-air rating. By calculation, in still air and with all rails loaded together, the board stays below 75 C at J1 and J2 at one third of the design currents (8 A on +3.3 V, 10 A on +5 V, 4 A on +12 V, 2 A on +5 VSB, 24 A in total) up to 30 C ambient. Above that, move air over the board, stay below 48 A in total, measure the temperature at J1 and J2 and keep it at or below 75 C. [Section 9 of the design notes](docs/design-notes.md) has the calculation.
- **Voltage drop on +3.3 V.** At 24 A the contacts, the copper and the shunt can take up to 185 mV on the supply side, more than the 5 % tolerance of the rail (165 mV). At 8 A it is 62 mV. The wires of the jumper cable and the drop in the COM pins come on top.
- The current of +5 VSB is not measured. The +5 VSB supply also feeds this board.

## Connecting it

J1 and J2 are two identical 24-pin headers (Molex Mini-Fit Jr. 5566 series, 39-29-9247).

1. Plug the 24-pin cable of the power supply into **J1** (`ATX_IN`).
2. Connect **J2** (`ATX_OUT`) to the motherboard with a jumper cable. It is not part of the board and has to be made or bought:
   - two receptacle housings Molex 39-01-2240 (24 circuits) with 5556-series brass female terminals,
   - 24 wires, 18 AWG or thicker,
   - wired straight: cavity n to cavity n, all 24 positions.
3. Check the cable for continuity and for swapped wires before it carries power. A swapped wire puts a supply rail on the wrong motherboard pin.

Do not exchange J1 and J2. The current channels are laid out for current from J1 to J2.

The jumper cable adds two mated contacts to each wire. PS-5556-001 section 6.1 allows 10 mohm for each new contact pair, which is at most 120 mV for the two at 6 A.

USB carries data only and does not supply the board: without +5 VSB from the power supply the board is off, also when a USB cable is connected. The module sees whether a USB host is present: VBUS goes through a divider (R39, R40) to IO21.

## Main parts

| Function | Reference | Part |
|---|---|---|
| Connectors to the supply and the motherboard | J1, J2 | Molex 39-29-9247 (5566-24A2-210) |
| Shunts, +3.3 V and +5 V | R23, R24 | Isabellenhuette BVR-M-R001-1.0, 1 mohm 1 %, four terminals |
| Shunt, +12 V | R25 | Isabellenhuette BVR-I-R002-1.0, 2 mohm 1 %, four terminals |
| Shunt, -12 V | R14 | Vishay WSL2512R2000FEA, 0.2 ohm 1 %, 1 W |
| Current and voltage of the positive rails | U3, U4, U5 | Texas Instruments INA219AIDR |
| -12 V voltage and current | U7, U8 with Q2 | Microchip MCP6001T-I/OT, onsemi BSS138LT1G |
| Temperature | U6 | Texas Instruments TMP102AIDRLR |
| Microcontroller | U2 | Espressif ESP32-S3-WROOM-1-N8, 8 MB flash, PCB antenna |
| 3.3 V supply from +5 VSB | U1 | Diodes Incorporated AP2112K-3.3TRG1 |
| PS_ON# switch | Q1 | onsemi 2N3904TA |
| PWR_OK LED driver | Q3, D1 | onsemi BSS138LT1G, Lite-On LTST-C191KGKT |
| USB-C receptacle | J5 | GCT USB4105-GF-A |
| Boot and reset buttons | SW1, SW2 | C&K PTS810SJM250SMTRLFS |

The board has 77 fitted parts in 35 kinds, each with a manufacturer part number in the schematic, and 55 nets. The other 15 schematic symbols are eight test points, four mounting holes and three fiducials.

## Measurement channels

| Channel | Device | Range | One step |
|---|---|---|---|
| +3.3 V current | U3, I2C 0x44, shunt 1 mohm | +/-40 A | 10 mA |
| +5 V current | U4, I2C 0x41, shunt 1 mohm | +/-40 A | 10 mA |
| +12 V current | U5, I2C 0x40, shunt 2 mohm | +/-20 A | 5 mA |
| +3.3 V, +5 V, +12 V voltage | bus voltage of U3, U4, U5 | 0 to 16 V | 4 mV |
| +3.3 V voltage, second path | IO3, divider 100 k / 56 k | 0 to 4.4 V | 1.1 mV |
| +5 V voltage, second path | IO2, divider 100 k / 33 k | 0 to 6.4 V | 1.6 mV |
| +12 V voltage, second path | IO1, divider 100 k / 11 k | 0 to 16.1 V | 3.9 mV |
| -12 V voltage | IO5, U7, gain -0.1 | 0 to -16 V | 3.9 mV |
| -12 V current | IO6, U8 and Q2 | 0 to 1.0 A | 0.34 mA |
| Temperature | U6, I2C 0x48 | -40 to +125 C | 0.0625 C |

The INA219 figures are for gain /1 (+/-40 mV) and the 16 V bus range. The figures for the pins IO1 to IO6 are for the 12-bit converter of the ESP32-S3 with 6 dB attenuation (0 to 1600 mV).

The step is not the accuracy. The INA219A has an offset of up to 100 uV, which is 100 mA on a 1 mohm shunt and 50 mA on the 2 mohm shunt, and the shunts have a tolerance of 1 %. The -12 V channels need a zero reading in firmware. [docs/design-notes.md](docs/design-notes.md) has the error figures.

Voltages are measured on the motherboard side of the shunts.

Pin 13 of the ATX connector is also the +3.3 V remote sense of many supplies. On this board it joins +3.3 V ahead of the shunt, so the supply does not compensate the drop of the shunt, of the board and of the jumper cable. The 24 A on +3.3 V also need an 18 AWG power wire in cavity 13.

## Interfaces

| Connector | Pin | Signal |
|---|---|---|
| J3 UART | 1 | 3.3 V |
| | 2 | TX (output of the module) |
| | 3 | RX (input of the module) |
| | 4 | GND |
| J4 I2C | 1 | GND |
| | 2 | 3.3 V |
| | 3 | SCL |
| | 4 | SDA |
| J5 USB-C | | USB D+ and D- of the ESP32-S3 |

The signals are at 3.3 V level. The pull-ups of the I2C bus are 4.7 kohm (R2, R3).

To start the ROM loader, hold BOOT (SW1) and press RESET (SW2).

## The -12 V rail

An INA219 measures against its own ground and cannot read a negative rail. Two MCP6001 amplifiers do it instead:

- **Voltage.** U7 is an inverting amplifier with a gain of -0.1. It gives 1.20 V at -12.0 V.
- **Current.** U8 is supplied from the -12 V rail itself. With Q2 it turns the voltage of the 0.2 ohm shunt into a current that flows out of a divider on the 3.3 V supply. The converter sees 1.246 V at 0 A and 1.133 V less per ampere.

## Files

| File | Contents |
|---|---|
| `ATX.kicad_pro` | Project settings: ERC and DRC severities, board minimums, net classes |
| `ATX.kicad_sch` | Schematic, one sheet |
| `ATX.kicad_pcb` | The board, fully routed, zones filled |
| `ATX.pretty/`, `Connector_ATX.pretty/`, `fp-lib-table` | The 20 footprints of the board: KiCad 10 library footprints with legend lines of 0.15 mm. Adapted further: the ESP32-S3 module (antenna beyond the board edge, thermal vias), SOT-563, the USB-C receptacle, larger holes for Q1 (1.0 mm) and for J3 and J4 (1.1 mm), larger rings around the test points |
| `ATX.kicad_sym`, `sym-lib-table` | The two header symbols used in the schematic |
| `docs/ATX-schematic.pdf`, `docs/board-top.png` | The schematic as PDF, a rendering of the top side |
| `docs/design-notes.md` | Requirements, review of the first schematic, calculations, datasheet references |
| `fab/` | Fabrication and assembly data: two archives, the same files unpacked, and a [description](fab/README.md) |
| `overview.png` | Block diagram |
| `LICENSE` | MIT licence |

The two symbols in `ATX.kicad_sym` and the footprints in `ATX.pretty` and `Connector_ATX.pretty` are copies or adapted copies of items from the official KiCad libraries, the work of the KiCad library contributors. The KiCad libraries are licensed under CC-BY-SA 4.0 with an exception for designs that use them (https://www.kicad.org/libraries/license/); these copied items remain under that licence.

## Opening the project

Open `ATX.kicad_pro` with KiCad 10.0 or newer. All symbols and footprints are embedded in the schematic and board files, so no extra library is needed. The 3D view uses the model library of KiCad. It has no models for J1, J2, R23, R24 and R25, so these parts are missing there.

```bash
git clone https://github.com/KazmirFahrier/ATX-24-Pin-Inline-Power-Monitoring-Board.git
```

## Fabrication status

**The fabrication data is ready to send.** Upload [`fab/ATX-fabrication.zip`](fab/ATX-fabrication.zip) to the fabricator and, for assembly, [`fab/ATX-assembly.zip`](fab/ATX-assembly.zip). [fab/README.md](fab/README.md) lists the options to choose on the order form.

| | |
|---|---|
| Size | 105 mm x 60 mm, 105 mm x 66 mm with the module U2, which extends 6 mm beyond the edge |
| Layers | 4, 70 um (2 oz) copper on all layers, 1.6 mm |
| Surface finish | ENIG |
| Smallest track | 0.25 mm |
| Smallest gap | 0.20 mm between any two pieces of copper on a layer, of one net or of two |
| Special tolerance | +/-0.05 mm for the 48 pin holes and 4 peg holes of J1 and J2, see [fab/README.md](fab/README.md) |
| Smallest via | 0.30 mm hole in a 0.85 mm pad |
| Special processes | None: through vias only, not filled, no controlled impedance |

The checks below were run with KiCad 10.0.6 on 2026-12-22, with the zones refilled.

- **DRC:** 0 errors, 0 unconnected items, 0 warnings. No check is switched off or excluded.
- **Board against schematic:** 0 differences.
- **ERC:** 0 errors, 0 warnings. No check is switched off or excluded.
- **Nets rebuilt from the Gerber and drill files** against the IPC-D-356 netlist: 551 test points: 548 on 81 nets (the 55 nets of the schematic and 26 unconnected pads) and the 3 fiducials, which have no net. No net is split and no two nets are joined.
- **The checks a fabricator runs on incoming data** (gaps, copper width, annular rings, hole and edge clearances, solder mask, legend, paste): no gap between two pieces of copper below 0.20 mm and nothing else below the design minimums. Notches where a track meets a pad, a via or a filled area of its own net taper to zero.
- **Legend to solder mask openings,** measured on the Gerber files: 0.158 mm or more on the top, 0.45 mm or more on the bottom. KiCad's own check does not cover this distance.
- **Against a published capability table:** One item is outside the standard column and has to be confirmed by the fabricator: the hole tolerance of +/-0.05 mm at J1 and J2. The stack-up with 2 oz copper on all four layers is not a standard build and has to be confirmed too. No other value of the board is beyond a limit. Two are exactly on it: the solder mask web of 0.20 mm between the pads of U6 and J5, and the legend lines of 0.15 mm.

[fab/README.md](fab/README.md) describes the last three. No board has been built, so none of the electrical or thermal figures in this repository has been measured.

## Board revisions

No revision has been built.

| Revision | Data issue | Date | Changes |
|---|---|---|---|
| 1.0 | 1 | 2026-12-22 | First board |
| 1.1 | 2 | 2026-12-22 | J1, J2 and C4 changed to parts in production, larger holes for Q1, J3 and J4, legend and documents corrected |
| 1.1 | 3 | 2026-12-22 | Legend 0.15 mm or more from all solder mask openings |
| 1.2 | 4 | 2026-12-22 | Copper gaps inside a net opened or closed at J2 pins 5, 6 and 7 (0.125 mm and 0.013 mm before), three labels moved, sum limit of 48 A on the bottom legend, still-air limit lowered |
| 1.3 | 5 | 2026-12-22 | Two enclosed openings of 0.10 and 0.11 mm in the copper of layer 1 filled, labels R17, R21, R35 and C19 moved, values with units and full descriptions in schematic and BOM, order remark names the special holes |
| 1.3 | 6 | 2026-12-22 | Documents only: the points the fabricator has to confirm are the same in all documents, wording on fiducials and notches corrected. Board and production files unchanged |

## Changes from the first version

The repository first held a schematic without a board. A review before the layout found ten points. All are corrected.

| # | Found | Now |
|---|---|---|
| 1 | +3.3 V, +5 V and +12 V were not connected from input to output: there was no shunt | One four-terminal shunt per rail (R23, R24, R25) |
| 2 | The -12 V voltage amplifier had no feedback, so its output was always saturated | Inverting amplifier with R16 in the feedback path |
| 3 | The -12 V current amplifier had no feedback, and its inputs were outside their permitted range | Amplifier supplied from the -12 V rail, transistor Q2 as level shifter |
| 4 | The PWR_OK LED drew about 3 mA from a signal specified for 200 uA | LED supplied from +5 VSB and switched by Q3 |
| 5 | Converter inputs were between 1.4 V and 2.0 V while the module starts, which Espressif excludes | All five inputs stay below 1.4 V, with 0.1 uF at each |
| 6 | No delay capacitor at the EN pin, 1 uF at the module supply | C19 1 uF at EN, C4 22 uF at the supply |
| 7 | The base of Q1 floated while the module is in reset | Pull-down R36, 100 kohm |
| 8 | Pin 20 was not passed through | Connected from J1 to J2 |
| 9 | No access to reset and to the download mode | Buttons SW1 and SW2, pull-up R38 at IO0 |
| 10 | The README gave 62 parts and 62 A on +12 V. The schematic had 49 parts, and the two +12 V pins of the connector are rated for 12 A | Figures from the schematic and the connector specification |

The evidence for each point is in [docs/design-notes.md](docs/design-notes.md).

## Design decisions and assumptions

- **Two headers and a jumper cable.** A board that plugs straight onto the motherboard would need a blind-mate connector without a latch and would collide with neighbouring parts.
- **Four layers with 2 oz copper**, for the rail currents. Layer 2 is a ground plane.
- **Shunts sized for the +/-40 mV range of the INA219**, which has the smallest offset. The drop at design current is 24 mV on +3.3 V, 30 mV on +5 V and 24 mV on +12 V.
- **2.2 ohm input filter resistors** at the INA219 instead of the 10 ohm of the datasheet figure, because the bus voltage input loads them.
- **The supply for the electronics is +5 VSB only.** USB power is not used, so a USB host cannot feed the ATX rail.
- **The module is the N8 variant without PSRAM**, for operation up to 85 C ambient.
- **Mounting hole H2** is close to the antenna of the module: use a nylon screw there, and keep the cables of J1 away from the antenna if the radio is used.
- **Wi-Fi and Bluetooth** are not needed for the monitor. The antenna lies beyond the board edge, so they can be used. The regulator U1 is not sized for continuous transmission: at the 355 mA of continuous Wi-Fi transmission its calculated junction temperature passes 150 C above about 39 C ambient. See the design notes.
- **Not included:** ESD protection parts at the USB connector, fuses or any other protection of the rails. The board relies on the protection in the power supply.
- **Footprints compared with the makers' drawings.** J1 and J2 with Molex drawing SDA-5566-N\*2\*-\* rev. R5 (pitch, rows, pin and peg holes, position of circuit 1, latch side), J5 with GCT drawing USB4105 rev. B4, U2 with the module datasheet v1.8, figure 11-1, the shunts, semiconductors, buttons and pin headers with their datasheets. No difference in pin order or orientation was found. The fit of real parts has not been tried.
- **Availability, read from distributor pages on 2026-12-22:** the Vishay shunt WSL2512R2000FEA (R14) is active but was on long back order at one distributor. CC0603KRX7R8BB105 and CL31A226KAHNNNE were out of stock at one distributor and in stock at another.
- **References of the first schematic are kept.** R8, R9 and C12 no longer exist.

## Safety

The rails can deliver tens of amperes. Fit and remove the board only with the power supply disconnected from the mains. Do not short the shunts or connector pins with a probe. Build and test the first board with a load, not with a motherboard.

## Author

**Kazmir Fahrier** - [@KazmirFahrier](https://github.com/KazmirFahrier), [linkedin.com/in/kazmir-fahrier](https://www.linkedin.com/in/kazmir-fahrier)

## Licence

MIT, see [LICENSE](LICENSE).
