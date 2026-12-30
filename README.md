# DAQ Main and TC Remote

A two-board data acquisition system for a static rocket motor test stand. It measures thrust, pressure and temperature across 16 channels.

- **DAQ Main** is a 6-layer board based on the ESP32-S3. It reads two load cells and two 4-20 mA pressure sensors, logs data to microSD and streams measurements over Ethernet.
- **TC Remote** is a 2-layer board with 12 Type K thermocouple inputs. It sits near the motor to keep the thermocouple leads short.

The boards share a CAT5e cable for RS-485 data and 6.4 V power. **The TC Link port uses an RJ45 connector but is not Ethernet.**

## KiCad projects

Open either project in KiCad 10. Keep the folder structure intact so KiCad can find the project libraries and 3D models.

| Board | KiCad project | Assembly guide | 3D model |
| --- | --- | --- | --- |
| DAQ Main | [Open project](DAQ_Main.kicad_pro) | [HTML](docs/Assembly/DAQ_Main-assembly-guide.html) | [STEP](docs/DAQ_Main.step) |
| TC Remote | [Open project](TC_Remote/TC_Remote.kicad_pro) | [HTML](docs/Assembly/TC_Remote-assembly-guide.html) | [STEP](docs/TC_Remote.step) |

## Assembly

The **ASSEMBLY** QR codes on the front of DAQ Main and the back of TC Remote both open the [shared assembly folder on Google Drive](https://drive.google.com/drive/folders/1Oa87ldJ48nHG8VJ12_Hh5wUnd6AWKtcN?usp=sharing).

- [Top-side assembly drawing for both boards (PNG)](docs/Assembly/DAQ_MAIN%2BTC_REMOTE%20Assembly.png)
- [LCSC parts list for one of each board (CSV)](LCSC%20-%20DAQ_Main%201pcs%20%2B%20TC_Remote%201pcs.csv). The `DAQ_` and `TC_` prefixes identify the board for each reference designator.

To use the interactive guides offline, open the HTML files from a local copy of the repository in a browser.

## System overview

![Test stand sensors, DAQ Main, TC Remote and operator PC](docs/Test%20Stand%20block%20diagram.png)

[Editable draw.io diagram](docs/Test%20Stand%20block%20diagram.drawio)