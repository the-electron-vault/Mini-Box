# picoUPS-120-ATV 12V DC Micro UPS
![picoUPS-120-ATV](assets/Render-View.png)

![picoUPS-120-ATV - Layout](assets/Layout.png)

![picoUPS-120-ATV - Top Layer](assets/Layout-TL.png)

![picoUPS-120-ATV - Bottom Layer](assets/Layout-BL.png)

## Overview
This is an open-source, KiCad-based picoUPS-120-ATV PCBA that has been reverse-engineered from images of a physical board.

## Disclaimer
The information contained in this repository has been generated via reverse-engineering of publicly available material, and is provided without warranty or guarantee of accuracy. [The Electron Vault](https://www.theelectronvault.com/) is not responsible for any losses or damages caused to equipment as a consequence of the information contained in this repository or associated documents.

## Setup
### Database Library
This project uses a local database library for all components. As the library is linked to the project through relative pathing, it should just work once the ODBC driver is installed.
1) Install an ODBC driver. I use this one http://www.ch-werner.de/sqliteodbc/
2) [Optional] Install an SQLite database editor. I use SQLiteStudio https://sqlitestudio.pl

### Theme
This KiCad project has a number of thematic customisations. These are however completely optional and everything *should* work fine with the default theme. If you however wish to install the theme, here is the procedure:
1) Install KiCad as normal.
2) Copy PREF/color/Black and White.json from the repo into the corresponding folder in your KiCad preferences.
3) Launch KiCad and open Preferences -> Colors.
4) The Black and White theme should now be available in Schematic Editor -> Colors and PCB Editor -> Colors.
5) Schematic font: Arial

## Known Limitations
As this is a reverse-engineered design, there are several limitations potentially affecting accuracy that must be acknowledged:
- **This board is not ready for production.** The intent was to make it visually accurate enough to assist with troubleshooting, repair, or as a reference design to facilitate the design of drop-in replacements or other similar projects. OpenBoardView (Landrex-BRD) compatible files (generated using [kicad-boardview](https://github.com/whitequark/kicad-boardview) exporter) are provided in the repo along with PDF schematics.
- Component placement is only photographically accurate - there may be mechanical interferences.
- The routing is *in theory* complete but some areas of the images were obscured by components or labels. Thus trackwork may not be exactly representative in these areas and provided without warranty.
- Trace widths are purely photographically scaled.
- MLCC values are missing/estimated as there was no physical access to a board to measure them.
- Exact component part numbers are best effort. Some parts were straightforward to identify given recognisable manufacturers, however others such as the input TVS diode, LED, 50mOhm current shunt, and fuse holder were not able to be exactly identified, and thus, presumed equivalent substitutes were used. Provided as-is without guarantee.