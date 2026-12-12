<div align="center">

<img src="docs/banner.png" alt="Portable Media Player" width="100%"/>

**Portable media player with FM radio, SD card, LCD and headphone output. A 6-layer, 109 × 60 mm PCB layout with 284 parts and 212 nets, placed and routed in Siemens PADS Professional.**

![layers](https://img.shields.io/badge/layers-6-a855f7?style=for-the-badge)
![parts](https://img.shields.io/badge/parts-284-3b82f6?style=for-the-badge)
![nets routed](https://img.shields.io/badge/nets%20routed-212%2F212-22c55e?style=for-the-badge)
![vias](https://img.shields.io/badge/vias-623-f97316?style=for-the-badge)
![PADS](https://img.shields.io/badge/PADS-Professional-0F4C81?style=for-the-badge)

</div>

---

<img src="docs/screenshots/all.png" alt="PADS Professional screenshot, all layers" width="100%"/>
<sub>Screenshot from PADS Professional with all layers shown.</sub>

## Highlights

- Six layers with parts on **both sides**: 155 on top and 129 underneath.
- A fine-pitch BGA in the middle of the board, escaped through the inner layers.
- 5.5 m of traces in 4,209 segments, from 5.9 mil at fine-pitch pins up to 19.7 mil for power.

> **About this repo.** This is a layout portfolio piece, placed and routed by me in PADS Professional. The design belongs to its owner and is shared with their permission: screenshots from PADS, images drawn from the board geometry, the numbers behind them, and the full PADS project under [Design files](#design-files). The other boards are collected in [pads-professional-pcb-layouts](https://github.com/Prateek-elec/pads-professional-pcb-layouts).

## Design files

The full PADS Professional project for this board: **[`portable-media-player-fm-radio-pads-project.zip`](design-files/portable-media-player-fm-radio-pads-project.zip)** (3.4 MB).

Unzip it and open `PCB/R100.pcb` in PADS Professional Layout (VX.2.12 or newer).

| Folder | What it holds |
|---|---|
| `PCB/Layout/` | Layout database: placement, traces, vias, planes, padstacks, cells |
| `PCB/Logic/` | Netlist and logic database |
| `PCB/Config/` | Design rules, DRC and plane settings |
| `CES/` | Constraint Editor data: net classes and clearances |
| `PCB/Work/` | PADS working copy, needed for the project to open |
| `*.prj` | Project file |

Log files were removed, and machine-specific user and computer names were replaced with neutral ones. The project was test-opened in PADS after cleaning.

Shared with the permission of the design's owner, who keeps all rights to it. You may open and study it, but do not manufacture or sell this board without the owner's permission.

## Screenshots from PADS Professional

These are screenshots of the finished layout, taken in PADS Professional. The image at the top shows all layers together.

<table>
<tr><td align="center" width="50%"><img src="docs/screenshots/L1.png" alt="Top layer"/><br/><sub>Top layer</sub></td><td align="center" width="50%"><img src="docs/screenshots/L2.png" alt="Layer 2"/><br/><sub>Layer 2</sub></td></tr>
<tr><td align="center" width="50%"><img src="docs/screenshots/L3.png" alt="Layer 3"/><br/><sub>Layer 3</sub></td><td align="center" width="50%"><img src="docs/screenshots/L4.png" alt="Layer 4"/><br/><sub>Layer 4</sub></td></tr>
<tr><td align="center" width="50%"><img src="docs/screenshots/L6.png" alt="Layer 6 (bottom)"/><br/><sub>Layer 6 (bottom)</sub></td></tr>
</table>

## At a glance

| | |
|---|---|
| Layers | 6 |
| Size | 109 × 60 mm |
| Area | 65.5 cm² |
| Parts | 284 (155 top, 129 bottom) |
| Pins | 934 SMD, 11 through-hole |
| Nets | 212 (212 fully routed) |
| Trace length | 5.48 m in 4,209 segments |
| Vias | 623 |
| Density | 4.33 parts/cm², 14.42 pins/cm², 9.51 vias/cm² |

## Layer stackup

| Layer | Role | Traces | Main direction | Widths | Copper areas |
|---|---|---|---|---|---|
| L1 (top) | Signal | 1.63 m, 1,666 segments | horizontal (44% H / 24% V / 32% 45°) | 5.9–19.7 mil | – |
| L2 (inner) | Signal | 0.04 m, 78 segments | 45° (31% H / 28% V / 41% 45°) | 5.9–15.7 mil | 1 ground plane |
| L3 (inner) | Signal | 1.31 m, 814 segments | 45° (31% H / 27% V / 42% 45°) | 5.9–15.7 mil | – |
| L4 (inner) | Signal | 0.83 m, 483 segments | 45° (35% H / 28% V / 37% 45°) | 5.9–15.7 mil | 1 ground plane |
| L5 (inner) | Plane | – | – | – | 1 power plane |
| L6 (bottom) | Signal | 1.67 m, 1,168 segments | 45° (36% H / 23% V / 40% 45°) | 5.9–19.7 mil | – |

## Routing analysis

<img src="docs/charts.png" alt="Trace width and per-layer direction charts" width="100%"/>

| Width class | Share of trace length |
|---|---|
| Fine (under 8 mil), for fine-pitch pins and escapes | 73% |
| Signal (8–20 mil) | 27% |
| Power (20 mil and up) | 0% |

The most-used width is **5.9 mil**. On the outer layers, L1 runs mostly horizontal and L6 mostly 45°. Of the 2,825 trace corners, **84% are 45° bends**, 400 are 90° and 47 are sharper than 90°.

## Vias

| | |
|---|---|
| Total | 623 |
| Padstacks | `BGA_0.5-1-2` × 365, `BGA_0.8` × 221, `BGA_0.5-1-3` × 34, `VIA_0.40_0.20` × 3 |
| Spans | L1–L6 × 229, L1–L3 × 150, L3–L4 × 74, L1–L4 × 63, L4–L6 × 55, L1–L2 × 36, L3–L6 × 15, L2–L6 × 1 |
| Density | 9.51 per cm² |

## Design rules

| Rule | Value |
|---|---|
| Minimum trace width | 5.9 mil |
| Typical trace width (net class) | 5.9 mil |
| Maximum trace width | 78.7 mil |
| Board keep-outs | 4 |

## Placement

<img src="docs/placement.png" alt="Placement by side" width="100%"/>

155 parts on the top side and 129 on the bottom, 4.33 parts per cm².

## Every layer (rendered from exported data)

<table>
<tr>
<td width="50%"><img src="docs/layer_L1.png" alt="Layer L1"/><br/><sub><b>L1</b> (top)</sub></td>
<td width="50%"><img src="docs/layer_L2.png" alt="Layer L2"/><br/><sub><b>L2</b> (inner)</sub></td>
</tr>
<tr>
<td width="50%"><img src="docs/layer_L3.png" alt="Layer L3"/><br/><sub><b>L3</b> (inner)</sub></td>
<td width="50%"><img src="docs/layer_L4.png" alt="Layer L4"/><br/><sub><b>L4</b> (inner)</sub></td>
</tr>
<tr>
<td width="50%"><img src="docs/layer_L5.png" alt="Layer L5"/><br/><sub><b>L5</b> (inner)</sub></td>
<td width="50%"><img src="docs/layer_L6.png" alt="Layer L6"/><br/><sub><b>L6</b> (bottom)</sub></td>
</tr>
</table>

## How the images were made

The board was opened read-only in PADS Professional through its automation interface. Traces, vias, pads, plane outlines and part outlines were exported, then drawn and measured with Python and matplotlib. Nothing was changed or saved in the board. The screenshots in this README come straight from PADS Professional; any silkscreen text that names the client's product was blacked out.

## Applications

- Reference for routing a compact handheld audio product
- Example of BGA fan-out on a 6-layer stack
- Mixed-signal layout: audio, RF (FM) and digital on one small board

## FAQ

<details><summary><b>Why 6 layers?</b></summary>

An 81-ball BGA, SD, LCD and audio in 109 x 60 mm need inner layers for escape routing and clean audio grounds.

</details>

## Related searches

If you were looking for any of these, you are in the right place: **MP3 player PCB layout** · **FM radio PCB** · **6 layer PCB example** · **BGA fanout PADS** · **portable media player PCB** · **handheld audio PCB design**.


## More layouts

<table>
<tr>
<td width="33%" align="center"><a href="https://github.com/Prateek-elec/pads-professional-pcb-layouts"><img src="https://raw.githubusercontent.com/Prateek-elec/pads-professional-pcb-layouts/main/docs/banner.png" alt="All PADS layouts"/></a><br/><sub><b><a href="https://github.com/Prateek-elec/pads-professional-pcb-layouts">All 17 PADS layouts</a></b></sub></td>
<td width="33%" align="center"><a href="https://github.com/Prateek-elec/fpga-ddr2-sodimm-board"><img src="https://raw.githubusercontent.com/Prateek-elec/fpga-ddr2-sodimm-board/main/docs/banner.png" alt="FPGA + dual DDR2 board"/></a><br/><sub><b><a href="https://github.com/Prateek-elec/fpga-ddr2-sodimm-board">14-layer FPGA + DDR2 board</a></b></sub></td>
<td width="33%" align="center"><a href="https://github.com/Prateek-elec/pcbly-toolkit"><img src="https://raw.githubusercontent.com/Prateek-elec/pcbly-toolkit/main/docs/banner.png" alt="PCBly PCB calculator"/></a><br/><sub><b><a href="https://github.com/Prateek-elec/pcbly-toolkit">PCBly PCB calculator</a></b></sub></td>
</tr>
</table>

---

<div align="center">

**If this layout helped you, drop a ⭐.**

[![Follow](https://img.shields.io/badge/follow-@Prateek--elec-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Prateek-elec)

</div>
