# DAQ Main

A two-board data acquisition system for a static rocket motor test stand. It measures thrust, pressure and temperature across 16 channels.

- **DAQ Main** is a 6-layer board based on the ESP32-S3. It reads two load cells and two 4-20 mA pressure sensors, logs data to microSD and streams measurements over Ethernet.
- **TC Remote** is a 2-layer board with 12 Type K thermocouple inputs. It sits near the motor to keep the thermocouple leads short.

The boards share a CAT5e cable for RS-485 data and 6.4 V power. **The TC Link port uses an RJ45 connector but is not Ethernet.**

## Getting started

Open [DAQ Main](DAQ_Main.kicad_pro) or [TC Remote](TC_Remote/TC_Remote.kicad_pro) in KiCad 10. Keep the folder structure intact so KiCad can find the project libraries and 3D models.

## Documentation

- [System diagram](docs/Test%20Stand%20block%20diagram.png) ([draw.io source](docs/Test%20Stand%20block%20diagram.drawio))
- [DAQ Main assembly drawings](docs/Assembly/)
- [DAQ Main 3D model](docs/DAQ_Main.step)
- [LCSC parts list for one of each board](LCSC%20-%20DAQ_Main%201pcs%20%2B%20TC_Remote%201pcs.csv)