# BondTest72 — Mezzanine70

Replaceable adapter board for the [BondTest72](../BondTest72) test fixture. It plugs into the main board via two 41-pin connectors and exposes a 70-pin DUT connector on the top side. Because the DUT connector is the highest-wear part of the test system, housing it on this small board avoids discarding the main tester when the connector wears out.

![Board render](docs/board-render.png)

## Specifications

| Parameter | Value |
|-----------|-------|
| Revision | r2 |
| Board size | 50 × 40 mm |
| Layers | 2 (F.Cu / B.Cu) |
| Thickness | 1.6 mm FR4 |


## Files

| File | Description |
|------|-------------|
| `BondTest72-Mezzanine70.kicad_pro` | KiCad project |
| `BondTest72-Mezzanine70.kicad_sch` | Schematic |
| `BondTest72-Mezzanine70.kicad_pcb` | PCB layout |
| `docs/BondTest72-Mezzanine70-schematic.pdf` | Schematic PDF export |
| `lib.kicad_sym` | Project symbol library |
| `mezzanine.pretty/` | Project footprint library |
| `df9.pretty/` | Additional footprint library |
| `production/` | Gerber/fabrication outputs |
| `docs/` | Board renders and documentation images |
