# TR4org-ROM

Standalone KiCad 10 project for the external ROM board used with the TR4org
TD4 4-bit CPU reproduction. The schematic implements a jumper-programmed
16 x 8 diode-matrix ROM.

The circuit is reproduced from the original TD4 design by M. Yamamoto
(`xyama.sakura.ne.jp`). See the schematic title block for the source
attribution.

## Project layout

| Path | Purpose |
| --- | --- |
| `TR4org-ROM.kicad_pro` | KiCad project settings |
| `TR4org-ROM.kicad_sch` | ROM schematic |
| `TR4org-ROM.kicad_pcb` | PCB layout |
| `lib/TD4.kicad_sym` | Project-local custom symbol library |
| `sym-lib-table` | Library table using `${KIPRJMOD}`-relative paths |
| `manufacturing/jlcpcb/gerber/` | Gerber and drill files for fabrication |
| `manufacturing/jlcpcb/production_files/` | JLCPCB BOM, CPL, and ready-to-upload Gerber archive |

`TR4org-ROM-backups/`, `*.kicad_prl`, and
`manufacturing/jlcpcb/project.db` are local KiCad/tool state and are not
intended for version control.

## Main-board connection

`J2` is the ROM-board interface: a vertical 1 x 15, 2.54 mm pin header. It
mates with the 1 x 15, 2.54 mm pin socket labelled `EX CONN (ROM)` on the
TR4org main board.

## Opening the project

Open `TR4org-ROM.kicad_pro` with KiCad 10. The custom `TD4` library resolves
from `lib/TD4.kicad_sym`; no absolute library paths are required.

## Fabrication data

The JLCPCB fabrication package is kept under `manufacturing/jlcpcb/`. Before
placing an order, regenerate it from the current PCB after running ERC and DRC,
then review the BOM, CPL, and Gerber archive.

## License

No license has been selected for this repository yet. Choose and add an
appropriate license before making the project public.
