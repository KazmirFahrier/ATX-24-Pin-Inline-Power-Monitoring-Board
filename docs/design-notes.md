# Design notes

ATX 24-Pin Inline Power Monitoring Board, revision 1.3. All figures are calculated from the schematic and the datasheets in section 10. Nothing has been measured: no board has been built.

## 1. Requirements

| Requirement | Met by |
|---|---|
| All 24 pins pass through 1:1 | J1 to J2 pin by pin. The rails +3.3 V, +5 V, +12 V and -12 V pass through R23, R24, R25 and R14, all other pins are joined directly. Pin 20 included |
| Voltage and current of +3.3 V, +5 V, +12 V | U3, U4, U5 (INA219) with four-terminal shunts. Second voltage path to the ADC |
| Voltage and current of -12 V | U7 for the voltage; R14, U8 and Q2 for the current |
| Board temperature | U6 (TMP102) |
| UART, I2C and USB | J3, J4, J5 |
| Works in standby | U1 regulates 3.3 V from +5 VSB (pin 9) |
| PS_ON# control | IO4, R6, Q1, open collector on pin 16 |
| PWR_OK indication | Q3 and D1 |

## 2. Review of the first schematic

The netlist was exported with KiCad 10.0.6 from the first published schematic (49 parts, 0 ERC errors, 2 ERC warnings). The ERC does not find these points: each one is a valid connection that does not do what is needed.

| # | Finding | Evidence | Fix |
|---|---|---|---|
| 1 | Input and output of +3.3 V, +5 V and +12 V are separate nets, joined only by the inputs of the INA219 | `ATX_3V3` and `ATX_3V3_OUT` meet only at U3 pins 8 and 7; the same at U4 and U5 | R23, R24, R25 between the nets, sensed at their own terminals |
| 2 | The output of U7 goes to the ADC only. Its inverting input is at -2.55 V | Net `VMON_N12V_RAW`: R15, R16, U7 pin 4. R16 goes to ground | Non-inverting input at ground, R16 from the output to the inverting input |
| 3 | U8 has no feedback (R9 goes to the reference), and its inputs are at -5.2 V. The MCP6001 allows VSS - 0.3 V | Net at U8 pin 4: R9, R11. DS20001733L, table 1 | U8 supplied from the -12 V rail, Q2 in the feedback loop |
| 4 | LED and 1 kohm load PWR_OK with about 3 mA. The signal is specified for 200 uA source current | ATX12V Design Guide 2.2, table 15 | Q3 switches the LED from +5 VSB |
| 5 | ADC inputs rest at 1.65 V. Espressif asks for 1.4 V or less, or 2.0 V or more, for 5 ms after CHIP_PU rises | ESP32-S3 Hardware Design Guidelines, schematic checklist, ADC | New dividers, 0.1 uF at each input, section 6 |
| 6 | EN has a pull-up but no capacitor. The module supply has 1 uF and 0.1 uF | Module datasheet v1.8, section 9 and figure 9-1: 10 kohm with 1 uF, and 22 uF with 0.1 uF | C19 1 uF, C4 22 uF |
| 7 | The base of Q1 floats while IO4 has high impedance | Net `PS_ON_CTRL` has no pull resistor | R36, 100 kohm to ground |
| 8 | Pin 20 ends at J1 | No-connect net at J1 pin 20 | J1 pin 20 to J2 pin 20 |
| 9 | IO0 and EN cannot be operated | Netlist | SW1 and SW2, R38 as pull-up at IO0 |
| 10 | The README gave 62 parts and 62 A on +12 V | BOM export: 49 parts. PS-5556-001, table 3: 6 A per pin, two +12 V pins | README rewritten |

Checked and found correct in the first schematic: pin assignments of the INA219, TMP102, AP2112K, MCP6001, ESP32-S3-WROOM-1 and 2N3904, the I2C addresses, the USB, UART and I2C pins of the module, the strapping pins, and the 5.1 kohm resistors on CC1 and CC2.

## 3. Current per pin and per rail

Molex PS-5556-001 rev. E1, section 4.3, table 3, 12 to 24 circuits:

| Wire | Brass terminals | Phosphor bronze terminals |
|---|---|---|
| 16 AWG | 6 A | 5 A |
| 18 AWG | 6 A | 5 A |
| 20 AWG | 5 A | 4 A |
| 22 AWG | 4 A | 3 A |

The operating range of -40 to +105 C includes 30 C terminal temperature rise at rated current (section 4.4). The rated voltage is 600 V (section 4.1). The specification notes that the board layout may greatly affect the temperature rise.

The ATX12V Design Guide 2.2, section 4.5.1, names the housing 39-01-2240 with the terminal 44476-1112 and 18 AWG wire for the 24-pin connector.

The design current is 6 A times the number of pins: +3.3 V 4 pins, 24 A; +5 V 5 pins, 30 A; +12 V 2 pins, 12 A; +5 VSB 1 pin, 6 A; COM 8 pins, 48 A. For -12 V the measuring range sets the limit at 1 A. The rails add up to 72 A, but all of them return through the COM pins: the sum of the rail currents must not exceed 48 A. The design current of a rail is therefore a limit for that rail alone.

Note 10 of Molex drawing SDA-5566-N\*2\*-\* says that the parts are not designed for current sharing. The ATX connector puts several pins in parallel for each rail; an even division is assumed here and not proven.

## 4. Shunts

| Rail | Shunt | Current | Drop | Share of the rail voltage | Power |
|---|---|---|---|---|---|
| +3.3 V | R23, 1 mohm | 24 A | 24 mV | 0.73 % | 0.58 W |
| +5 V | R24, 1 mohm | 30 A | 30 mV | 0.60 % | 0.90 W |
| +12 V | R25, 2 mohm | 12 A | 24 mV | 0.20 % | 0.29 W |
| -12 V | R14, 0.2 ohm | 0.3 A | 60 mV | 0.50 % | 0.018 W |
| -12 V | R14, 0.2 ohm | 1 A | 200 mV | 1.7 % | 0.20 W |

Ratings: BVR-M-R001 7 W and BVR-I-R002 6 W at a terminal temperature of 70 C (Isabellenhuette BVR datasheet, issue 12 September 2024, page 2). WSL2512 1 W (Vishay WSL datasheet, page 1). At design current every shunt runs at 20 % of its rating or less.

The BVR has separate sense terminals, so the solder joints and the copper of the current path are outside the measurement.

The contacts and copper add to the drop. PS-5556-001 section 6.1 allows 10 mohm for a new contact pair: 60 mV at 6 A. The board and its jumper cable put two more contact pairs into each wire.

## 5. Positive rails: INA219

Data from SBOS448G, section 7.5, INA219A.

| | +3.3 V, +5 V | +12 V |
|---|---|---|
| Shunt | 1 mohm | 2 mohm |
| Range at gain /1 (+/-40 mV) | +/-40 A | +/-20 A |
| One step (10 uV) | 10 mA | 5 mA |
| Offset, typical / maximum (10 / 100 uV) | 10 / 100 mA | 5 / 50 mA |
| Design current / full scale | 60 %, 75 % | 60 % |
| Bus voltage step | 4 mV | 4 mV |

- The current measurement error is 0.5 % maximum at 25 C and 1 % from -25 to 85 C. The shunt tolerance of 1 % comes on top and can be removed by calibration.
- The bus voltage error is 0.5 % maximum at 25 C. The bus voltage is measured at IN-, the motherboard side.
- Addresses, SBOS448G table 1: U3 has A1 at VS and A0 at ground, 0x44. U4 has A1 at ground and A0 at VS, 0x41. U5 has both at ground, 0x40.

**Input filter** (R26 to R31, C13 to C15), after SBOS448G section 8.4.1. 2 x 2.2 ohm and 1 uF have a corner frequency of 1 / (2 pi x 4.4 ohm x 1 uF) = 36 kHz.

In the active mode the bus voltage divider loads IN- with 320 kohm. The current through the resistor in the IN- line adds an apparent shunt voltage of V x R / 320 kohm:

| Rail | With 2.2 ohm | With 10 ohm (datasheet figure) |
|---|---|---|
| +3.3 V | 23 uV, 23 mA | 103 uV, 103 mA |
| +5 V | 34 uV, 34 mA | 156 uV, 156 mA |
| +12 V | 82 uV, 41 mA | 375 uV, 188 mA |

The rail voltage is known, so firmware can subtract this term. The bias currents of the two inputs (20 uA each) flow through equal resistors and cancel to first order.

The inputs tolerate 26 V. The datasheet warns that removing a short circuit from the load side can produce an inductive voltage above this. The board has no clamp for this case.

## 6. ADC inputs of the ESP32-S3

Condition: 1.4 V or less, or 2.0 V or more, for 5 ms after CHIP_PU rises. The board uses the first. Range with 6 dB attenuation: 0 to 1600 mV, error +/-10 mV (Espressif).

| Pin | Signal | Circuit | Nominal | Highest in normal use |
|---|---|---|---|---|
| IO3 | +3.3 V | R17 100 k, R18 56 k | 1.185 V | 1.244 V at +5 % |
| IO2 | +5 V | R19 100 k, R20 33 k | 1.241 V | 1.303 V at +5 % |
| IO1 | +12 V | R21 100 k, R22 11 k | 1.189 V | 1.249 V at +5 % |
| IO5 | -12 V voltage | U7, R32 1 k | 1.200 V | 1.320 V at -13.2 V |
| IO6 | -12 V current | R13 15 k, R12 9.1 k | 1.246 V at 0 A | 1.246 V, falls with the current |

The four rail inputs start at 0 V when only +5 VSB is present. IO6 is at 1.246 V. All meet the condition in standby and with the rails on.

Each input has 0.1 uF. With the source resistance this gives time constants of 3.6 ms (IO3), 2.5 ms (IO2), 1.0 ms (IO1), 0.1 ms (IO5) and about 0.5 ms (IO6).

Other pins at reset: R1 and C19 delay EN with 10 kohm x 1 uF = 10 ms. IO0 has a 10 kohm pull-up (R38) and SW1. IO45 and IO46 are open and have internal pull-downs. IO3 is a strapping pin as well, but is ignored with the default eFuses (module datasheet v1.8, section 4).

## 7. -12 V rail

### Voltage (U7)

V(ADC) = -V(rail) x R16 / R15 = -V(rail) x 10 k / 100 k.

- 1.20 V at -12.0 V and 1.32 V at -13.2 V. Both inputs of U7 are at ground, inside the range of VSS - 0.3 V to VDD + 0.3 V.
- One 12-bit step of 0.39 mV is 3.9 mV on the rail.
- The offset of U7 (4.5 mV maximum, DS20001733L table 1) appears at the output with a gain of 1.1 and is 50 mV on the rail. The ADC error of 10 mV is 100 mV on the rail.

### Current (U8, Q2)

U8 works between the -12 V rail and a supply 5.1 V above it (D2, R33, C10). It drives Q2 until the voltage across R11 equals the voltage across the shunt R14. The drain current is then

I(drain) = I(rail) x R14 / R11 = I(rail) x 0.2 ohm / 1 kohm, 200 uA per ampere.

It flows out of the divider R13 / R12 on the 3.3 V supply, whose source resistance is 15 k || 9.1 k = 5.66 kohm:

V(ADC) = 3.3 V x 9.1 / 24.1 - I(rail) x 0.0002 x 5664 ohm = 1.246 V - 1.133 V/A x I(rail).

| Rail current | V(ADC) |
|---|---|
| 0 A | 1.246 V |
| 0.3 A | 0.906 V |
| 1.0 A | 0.113 V |

- The reading reaches 0 V at 1.1 A. The stated range is 1.0 A.
- One 12-bit step is 0.34 mA. The ADC error of 10 mV is 9 mA.
- The offset of U8 (4.5 mV maximum) is 22.5 mA. It is constant, so firmware can remove it with a zero reading. The reading also follows the 3.3 V supply, which IO6 sees through the divider.
- Supply of U8: R33 carries (12 - 5.1) V / 6.8 kohm = 1.0 mA, 0.84 mA at -10.8 V. U8 takes 170 uA at most, the rest flows through D2.
- **Overload.** If Q2 is fully on, R35 (51 kohm) and R11 limit the current. The ADC pin then goes to -0.06 V at -12.0 V and to -0.17 V at -13.2 V, inside the limit of -0.3 V.

## 8. Other circuits

**3.3 V supply (U1).** The AP2112K delivers 600 mA or more. At 355 mA, the peak current of the module when it transmits (module datasheet, table 6-4), its loss is (5 - 3.3) V x 0.355 A = 0.60 W. With 184 C/W (DS39724, SOT25, no heatsink) that would be a rise of 111 C if it were continuous. Transmit bursts are short, but do not run the radio in continuous transmission. With the receiver on (97 mA) the loss is 0.16 W and the rise 30 C. On this board the ground pin has a solid connection to the top ground area and eight ground vias beside the package, which lowers the thermal resistance; the figures above do not count on it.

**PWR_OK (Q3).** The gate takes no steady current from the signal. The BSS138 has a threshold of 0.85 to 1.5 V, so it switches at the lowest high level of 2.4 V. D1 gets about 3 mA through R7.

**PS_ON# (Q1).** R6 gives (3.3 - 0.7) V / 4.7 kohm = 0.55 mA of base current. R36 keeps Q1 off during reset. Q1 can only pull the line low, as the motherboard does.

**I2C.** Four devices, addresses 0x40, 0x41, 0x44 and 0x48, pull-ups 4.7 kohm.

**USB.** CC1 and CC2 have 5.1 kohm to ground, which marks a device. VBUS goes to test point TP8 and through R39 and R40 (100 kohm each) to IO21, which reads 2.5 V when a host is connected. IO21 is not an ADC1 input and no strapping pin.

## 9. Copper, voltage drop and heat

Four layers with 70 um (2 oz) copper. Layer 2 is a ground plane, interrupted only by holes. All figures of this section are calculated. None is measured.

### Loss and drop in the copper

The filled areas of the final board file were solved as resistive sheets on a 0.2 mm grid, all four layers together with the plated holes and vias, with copper at 60 C (0.28 mohm per square), 6 A in every connector pin and 1 A on -12 V. The rows for the rails are for one rail at a time; the row for COM is for the limit of 48 A in total.

| Path | Current | Layers | Loss | Mean drop | Drop to the farthest pin |
|---|---|---|---|---|---|
| +3.3 V, J1 to R23 | 24 A | 1, 4 | 0.27 W | 11 mV | 17 mV (pin 12) |
| +3.3 V, R23 to J2 | 24 A | 1, 4 | 0.22 W | 9 mV | 24 mV (pin 12) |
| +5 V, J1 to R24 | 30 A | 1 | 0.31 W | 10 mV | 11 mV |
| +5 V, R24 to J2 | 30 A | 1, 3 | 0.25 W | 8 mV | 10 mV |
| +12 V, J1 to R25 | 12 A | 3, 4, then 1 | 0.09 W | 7 mV | 7 mV |
| +12 V, R25 to J2 | 12 A | 1 | 0.04 W | 3 mV | 4 mV |
| -12 V, J1 to J2 without R14 | 1 A | 1, 4 | 0.01 W | 8 mV | 8 mV |
| +5 VSB, J1 to J2 | 6 A | 4 | 0.11 W | 18 mV | 18 mV |
| COM, J2 to J1 | 48 A | 2, 3, with 1 and 4 | 0.36 W | 7 mV | 10 mV |

### Narrowest sections

One formula for the whole table, IPC-2221: dT = (I / S)^(1/0.44), where S is the sum of k x A^0.725 over the conductors that share the current, A is the cross-section in square mils, k = 0.048 on layers 1 and 4 and k = 0.024 on layers 2 and 3. It assumes a long conductor and ignores the ground plane 0.2 mm below. The sections beside the shunt pads are 1 to 3 mm long between wide areas, so their local rise is lower. The rise is above the temperature of the board around them.

| Path | Current | Narrowest section | dT |
|---|---|---|---|
| +3.3 V, J1 to R23 | 24 A | 6.4 mm on layer 1, at the shunt pad | 28 C |
| +3.3 V, R23 to J2 | 24 A | 8.9 mm on layer 1, at the shunt pad | 16 C |
| +3.3 V, branch to pin 12 of J2 | 6 A | 2.0 mm on layer 4 | 8 C |
| +5 V, J1 to R24 | 30 A | 8.7 mm on layer 1, at the shunt pad | 28 C |
| +5 V, R24 to J2 | 30 A | 7.1 mm on layer 1, at the shunt pad | 40 C |
| +12 V, J1 to R25 | 12 A | 3.0 mm on layer 3 with 2.0 mm on layer 4, between the pins of J1 | 12 C |
| +12 V, R25 to J2 | 12 A | 5.3 mm on layer 1 | 8 C |
| +5 VSB | 6 A | 2.0 mm on layer 4, between the pins of J1 | 8 C |
| -12 V | 1 A | 1.0 mm on layer 4 | below 1 C |

**Vias.** Where a rail changes layers it uses vias with a 0.5 mm hole in a 1.1 mm pad: 12 on +3.3 V ahead of R23, 5 behind it, 8 on +5 V behind R24, 8 on +12 V ahead of R25, 2 on -12 V behind R14. The highest current in one of them is 2.7 A (+5 V behind R24): 15 C by the same formula with k = 0.048 and 20 um of copper in the hole, 10 C with 25 um. The connector pins themselves join all layers.

**Connector pins.** The pins of J1 and J2 have thermal reliefs so that they can be soldered: spokes of 1.5 mm in the rail areas and of 1.0 mm in the ground areas. Pin 9 has a solid connection on layer 4. Five ground pins of J2 (5, 7, 17, 18, 19) join the ground on layer 2 only.

**Gaps inside one net.** On layer 1 two short tracks, at pin 5 of U1 and pin 3 of U7, fill openings that were 0.11 and 0.10 mm wide. On layers 2 and 4 pin 6 of J2 is joined with the two +5 V vias beside it. On layer 2 three small areas without copper, between +5 V vias and the ground pins 5 and 7 of J2, keep the ground copper from ending in points that almost touch.

### Voltage drop on +3.3 V

Worst case at 24 A, with the maximum of 10 mohm that PS-5556-001 allows for a new contact pair:

| Part | Drop |
|---|---|
| Contact pairs at J1 and J2, 6 A each | 120 mV |
| Copper, pin 12 | 17 + 24 = 41 mV |
| Shunt R23 | 24 mV |
| Supply side of the board | **185 mV** |

- The tolerance of the +3.3 V rail is 5 %, 165 mV. The board alone can use all of it at 24 A, before the wires of the jumper cable and the drop on the COM side are counted. Pin 13 does not correct this, see the README.
- The COM side comes on top. Its drop follows the sum of all rail currents, not the current of +3.3 V: 120 mV in the contacts and 10 mV in the copper at 48 A, half of that at 24 A.
- The drop is proportional to the current: 62 mV at one third of the design current (8 A).
- On +5 V the same sum at 30 A is 120 + 21 + 30 = 171 mV of 250 mV. On +12 V at 12 A it is 120 + 11 + 24 = 155 mV of 600 mV.

### Heat

The calculation takes the current of the COM pins from the sum of the rail currents, because all rails return through the same eight pins: I(COM pin) = (I(3.3 V) + I(5 V) + I(12 V) + I(5 VSB)) / 8. The current of -12 V flows the other way in the COM pins and is left out. Contacts have the maximum of 10 mohm that the specification allows, two loaded contacts for each pin (J1 and J2).

| | One third of the design currents | 40 % | Two thirds, the limit of the COM pins | +5 V, +12 V, +5 VSB at the design current, +3.3 V at 0 |
|---|---|---|---|---|
| +3.3 V / +5 V / +12 V / +5 VSB | 8 / 10 / 4 / 2 A | 9.6 / 12 / 4.8 / 2.4 A | 16 / 20 / 8 / 4 A | 0 / 30 / 12 / 6 A |
| Sum, return through COM | 24 A | 28.8 A | 48 A | 48 A |
| Current per rail pin / per COM pin | 2.0 / 3.0 A | 2.4 / 3.6 A | 4.0 / 6.0 A | 6.0 / 6.0 A |
| Rail contacts, sum of 2 x I^2 x 10 mohm | 0.96 W | 1.38 W | 3.84 W | 5.76 W |
| COM contacts, 16 x I^2 x 10 mohm | 1.44 W | 2.07 W | 5.76 W | 5.76 W |
| Shunts R23, R24, R25 | 0.20 W | 0.28 W | 0.78 W | 1.19 W |
| Copper of the board | 0.23 W | 0.34 W | 0.93 W | 1.16 W |
| Electronics, estimate | 0.5 W | 0.5 W | 0.5 W | 0.5 W |
| **Total** | **3.3 W** | **4.6 W** | **11.8 W** | **14.4 W** |
| Mean rise of the board in still air | 26 to 38 C | 36 to 52 C | 94 to 134 C | 114 to 163 C |
| Rise at the hottest connector pin in still air | 29 to 40 C | 40 to 56 C | 106 to 146 C | 127 to 176 C |

The design currents of all rails at the same time (72 A, 9 A in each COM pin) are above the 6 A of a pin and are not allowed. At most two thirds of them can flow together.

- **Mean rise:** the board has 126 cm2 of surface on its two sides. With 7 to 10 W per square metre and kelvin in still air it gives off 0.09 to 0.13 W per kelvin.
- **Hottest pin:** the same losses put in where they arise, at the pins, shunts, regulator and module, on a 1 mm grid of the board with the heat spreading of four copper layers (90 % filled). All heat is taken to leave through the board, none through the wires.

**Limit for the board temperature: 75 C at J1 and J2.** The operating range of the connector ends at 105 C and includes 30 C of terminal rise (section 3). The module U2 allows 85 C.

- **Still air: one third of the design currents on all rails together, up to 30 C ambient.** The hottest pin is then at 70 C at most by this calculation. At 40 % the same limit would allow 19 C ambient only.
- **Above that: forced air,** up to 48 A in total. At two thirds of the design currents and 35 C ambient the air has to carry off about 32 W per square metre and kelvin on both sides to keep the hottest pin at 75 C, three to five times what still air does. For +5 V, +12 V and +5 VSB at their design currents it is about 40 W. Measure the temperature at J1 and J2 and keep it at or below 75 C.
- **Other mixtures of currents:** the losses of a pin grow with the square of its current. In still air keep each rail at or below its one-third value.
- **Current sharing:** the calculation divides the current of a rail evenly over its pins. The Molex drawing says that the parts are not designed for current sharing. The ATX connector uses them in parallel all the same, and the pins of one rail share through their wires and contacts, so single pins can carry more than the average. This is one more reason to measure.
- The TMP102 reads the temperature of the board near the +12 V shunt, not of the air and not at the connector pins.

## 10. Sources

| Document | Used for |
|---|---|
| Molex PS-5556-001 rev. E1, Mini-Fit Jr. | Current per pin, contact resistance, temperature |
| Molex SDA-5566-N\*2\*-\* rev. R5, vertical headers | Land pattern and hole sizes of J1 and J2 |
| ATX12V Power Supply Design Guide 2.2 | Pin assignment, rail currents, PWR_OK, connector |
| TI SBOS448G, INA219 | Ranges, offset, addresses, filter |
| TI SBOS397I, TMP102 | Address, pinout, resolution |
| Microchip DS20001733L, MCP6001 | Input range, offset, supply current |
| Espressif ESP32-S3-WROOM-1 datasheet v1.8 | Pins, supply, reset, currents, variants |
| Espressif ESP32-S3 Hardware Design Guidelines | ADC conditions, antenna |
| Diodes Incorporated DS39724 rev. 2-2, AP2112 | Current, thermal resistance |
| onsemi BSS138LT1/D rev. 15 | Threshold voltage |
| onsemi MMSZ52xxB datasheet | 5.1 V zener D2 |
| IPC-2221B, section 6.2 | Current and temperature rise of conductors |
| Isabellenhuette BVR, 12 September 2024 | Shunts R23 to R25 |
| Vishay WSL | Shunt R14 |
