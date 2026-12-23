# ATX 24-Pin Inline Power Monitoring Board: fabrication and assembly data

Data issue 6, generated on 2026-12-22 with KiCad 10.0.6 from `ATX.kicad_pcb` and `ATX.kicad_sch` in this repository.

Status: ready to fabricate, not yet built or tested.

## Ordering

**Bare boards.** Upload [`ATX-fabrication.zip`](ATX-fabrication.zip) as it is. It holds the Gerber and drill files, the netlist, and the fabrication notes as text and as a drawing.

On the order form, choose:

| Option | Value |
|---|---|
| Layers | 4 |
| Size | 105 mm x 60 mm (with the module U2 fitted: 105 mm x 66 mm) |
| Thickness | 1.6 mm |
| Material | FR-4, Tg 150 C or higher |
| Delivery | Single boards, no panel |
| Workmanship | IPC-A-600 class 2 |
| Copper | **2 oz outer, 2 oz inner**. The default is usually 1 oz outer and 0.5 oz inner: change both |
| Smallest track and gap | 0.25 mm and 0.20 mm |
| Hole tolerance, special | **+/-0.05 mm for the 48 plated holes of 1.40 mm and the 4 non-plated holes of 3.00 mm (J1, J2).** Ask the fabricator to confirm it. JLCPCB publishes +/-0.05 mm as its press-fit tolerance for holes of 0.55 to 2.0 mm on multilayer boards with ENIG, which covers the plated ones |
| Smallest hole | 0.3 mm |
| Via process | Tented |
| Surface finish | ENIG |
| Solder mask, legend | green, white |
| Impedance control | No |
| Electrical test | 100 % |

**In the remark field, write:**

> 48 plated holes of 1.40 mm (J1, J2): finished size +/-0.05 mm, press-fit tolerance. 4 non-plated holes of 3.00 mm (J1, J2): +/-0.05 mm. 4 layers with 2 oz copper on all layers: stack-up as in ATX-fab-notes.txt. Please confirm the hole tolerances and the stack-up before production. See ATX-fab-notes.txt in the archive.

If they are not confirmed, do not release the order. JLCPCB applies the press-fit tolerance only to holes that are named in the remark, and its capabilities page gives no stack-up for 2 oz inner copper.

**Assembly.** Send [`ATX-assembly.zip`](ATX-assembly.zip) as well. It holds the BOM, the placement files, the paste layers, the assembly drawing and the assembly notes. J1 to J4 and Q1 are through-hole parts: ask for through-hole assembly, or solder them yourself.

The jumper cable from J2 to the motherboard is not in the BOM. The [main README](../README.md) describes it.

## Contents

The two folders hold the files of the two archives, unpacked. The assembly archive also holds copies of `ATX-F_Paste.gtp`, `ATX-B_Paste.gbp` and `ATX-Edge_Cuts.gm1`, which are in `fabrication/`.

| Path | Content |
|---|---|
| `fabrication/ATX-*_Cu.*` | The 4 copper layers. `.gtl` is layer 1, `.g1` is layer 2, `.g2` is layer 3, `.gbl` is layer 4 |
| `fabrication/ATX-*_Mask.*`, `ATX-*_Silkscreen.*`, `ATX-*_Paste.*` | Solder mask openings, legend and paste, top and bottom |
| `fabrication/ATX-Edge_Cuts.gm1` | Board outline |
| `fabrication/ATX-PTH.drl`, `ATX-NPTH.drl` | Plated and non-plated holes |
| `fabrication/ATX-drill-report.txt` | Hole counts by size |
| `fabrication/ATX.d356` | IPC-D-356 netlist for the electrical test |
| `fabrication/ATX-job.gbrjob` | Gerber job file: layer list and stackup. It gives the size as 105.1 mm x 60.1 mm, because KiCad adds the width of the outline. The board is 105 mm x 60 mm |
| `fabrication/ATX-fab-notes.txt` | **Fabrication notes**: requirements, stackup, holes, answers to the usual questions |
| `fabrication/ATX-fab-drawing.pdf` | The notes and the drill maps as a drawing |
| `assembly/ATX-bom.csv` | Bill of materials: 35 lines, 77 parts, each with a manufacturer part number |
| `assembly/ATX-top-pos.csv`, `ATX-bottom-pos.csv` | Component placement. All parts are on the top |
| `assembly/ATX-assembly-notes.txt` | Assembly notes |
| `assembly/ATX-assembly-drawing.pdf` | Reference designators and the notes |

The Gerber files are RS-274X in mm. Their attributes are written as comments, so the files hold no X2 commands. Slots are G85 commands in the drill file. Gerber, drill and placement files share one origin, the bottom left corner of the board.

## How the data was checked

**1. Design rules.** KiCad 10.0.6 with the zones refilled: 0 errors, 0 unconnected items, 0 differences between board and schematic. Second refill: board file unchanged. There are no warnings, and no check is switched off or excluded.

**2. The Gerber files carry the netlist.** The nets were rebuilt from the 4 copper Gerber files and the plated drill file alone, with a Gerber reader that is independent of KiCad, and compared with the IPC-D-356 netlist: 551 test points: 548 on 81 nets and the 3 fiducials, which have no net.

- Split nets: none.
- Joined nets: none. The schematic intends none.
- Copper that belongs to no net: the 3 fiducials only.

**3. Checks a fabricator runs on incoming data**, made on the Gerber and drill files at 0.011 mm per pixel.

| Check | Result |
|---|---|
| Gap between different nets | nothing below 0.17 mm; the design rule is 0.20 mm |
| Copper width | nothing narrower than 0.22 mm; the narrowest track is 0.25 mm |
| Annular ring | nothing below 0.25 mm; the smallest ring is 0.275 mm |
| Hole wall to copper of another net | 0.46 mm or more |
| Non-plated hole to copper | 0.21 mm on the raster; the design value is 0.22 mm |
| Hole to hole, wall to wall | 0.69 mm or more |
| Copper to board edge | nothing closer than 0.37 mm |
| Solder mask | no opening exposes two nets; no web below 0.17 mm, the design value is 0.20 mm |
| Legend | smallest distance to a solder mask opening 0.158 mm on the top (at 120 pixels per mm; 0.164 mm calculated from the coordinates) and 0.45 mm on the bottom, test-point rings included; nothing outside the board; no line thinner than 0.15 mm |
| Paste | nothing beside copper or outside a mask opening |

**4. Plot variants.** Plotted without aperture macros: same image on all layers. Plotted with X2 attributes: same drawing commands, line for line.

## Against a published capability table

The limits were read from the page of the fabricator on 2026-12-22. They are those JLCPCB publishes for multilayer boards with 2 oz copper ([capabilities page](https://jlcpcb.com/capabilities/pcb-capabilities)). Limits without a copper weight on that page are marked (1). The figures of this board come from KiCad's rule checker, those for solder mask and legend from the Gerber files. The smallest gap between different nets was checked in two ways: with a clearance rule of 0.20 mm the checker finds nothing, and the board statistics of KiCad give 0.203 mm as the smallest clearance of a track. KiCad does not check gaps inside one net. Those were searched on the Gerber files without regard to nets, between separate pieces of copper and in enclosed openings. Notches where a track meets a pad, a via or a filled area of its own net taper to zero. The fabricator may fill them.

| Feature | Published limit | This board |
|---|---|---|
| Copper weight | 2 oz outer, 2 oz inner available | 2 oz on all layers |
| Track, 2 oz | 0.15 mm | 0.25 mm |
| Gap between different nets, 2 oz | 0.15 mm | 0.20 mm |
| Two tracks of one net side by side (1) | 0.25 mm | met: no two tracks run closer |
| Gap between two pieces of copper of one net, at pads and filled areas | no limit published | 0.200 mm or more on layers 1, 2 and 3, 0.211 mm or more on layer 4; no enclosed opening narrower than 0.25 mm |
| Annular ring of plated holes, 2 oz | 0.254 mm | 0.275 mm |
| Hole size tolerance (1) | +0.13/-0.08 mm for plated holes; +/-0.05 mm for press-fit holes, 0.55 to 2.0 mm | +/-0.05 mm for the 48 pin holes and the 4 peg holes of J1 and J2 (Molex drawing SDA-5566-N\*2\*-\*): **special, to be confirmed.** Standard for all others |
| Via hole (1) | 0.15 mm | 0.30 mm |
| Via hole to hole (1) | 0.2 mm | more than 0.60 mm |
| Pad hole to hole (1) | 0.45 mm | 0.69 mm |
| Via hole to track, outer and inner (1) | 0.2 mm | 0.44 mm |
| Plated component hole to track (1) | 0.28 mm, 0.35 mm recommended | 0.47 mm |
| Inner layer, plated component hole to copper (1) | 0.3 mm | 0.47 mm or more |
| Non-plated hole to copper (1) | 0.2 mm | 0.22 mm |
| Smallest non-plated hole (1) | 0.5 mm | 0.65 mm |
| Plated slot (1) | 0.35 mm wide, 0.5 mm in another place of the page, length at least twice the width | 0.60 mm wide, 1.40 mm and 1.70 mm long |
| Copper to routed edge (1) | 0.2 mm | 0.40 mm |
| Pad to track, 1 oz figure | 0.1 mm | 0.20 mm |
| SMD pad to pad (1) | 0.15 mm | 0.20 mm |
| Solder mask opening to neighbouring track (1) | 0.09 mm | 0.20 mm |
| Smallest SMD pad (1) | 0.25 mm x 0.25 mm | 0.30 mm wide (J5, U6) |
| Solder mask web, 2 oz | 0.20 mm | 0.20 mm |
| Legend to pad (1) | 0.15 mm | 0.158 mm. Measured to the solder mask openings, which are drawn 1:1 with the pads |
| Legend (1) | lines 0.15 mm, text 1.0 mm high | lines 0.15 mm, text 1.0 mm high |

One item is outside the standard column and has to be confirmed: the hole tolerance of J1 and J2. The stack-up with 2 oz copper on all four layers is not a standard build and has to be confirmed too. No other value of the board is beyond a limit of this table. Two are exactly on it: the solder mask web of 0.20 mm between the pads of U6 and J5, and the legend lines of 0.15 mm.
