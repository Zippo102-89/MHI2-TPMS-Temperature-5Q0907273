# RDKS tyre temperature patch

[Инструкция на русском](README.md)

This release has two independent parts:

1. `FL_5Q0907273___0011_temp.odx` — temperature-enabled firmware for the `5Q0 907 273` RDKS antenna, firmware `0011`. Flash it to the antenna ECU with a **diagnostic flashing tool** (VCTool/ODIS). The M.I.B. script does not flash the antenna.
2. `MIB2_Individual_Script.zip` — temperature display for MHI2_ER_VWG13_K4525 / MU1367. Install through the **M.I.B. green menu → Advanced Settings → Run Custom Script**; older M.I.B. versions call it **Run individual script**.

The stock antenna firmware sends tyre pressures to the head unit but does not provide tyre temperatures in the form this display patch needs. Firmware `0011` enables temperature transmission. Without it, pressure remains available but the display patch has no temperature to show and displays `—°C`. Installing only the head-unit archive will not fix that.

## Compatibility

- Antenna: verify part number `5Q0 907 273` in diagnostics before flashing. The current software version may differ; flashing installs `0011`. Do not use this ODX on another unit.
- Head unit: `MHI2_ER_VWG13_K4525`, MU1367, `/ifs/lsd.jxe` size `55,840,541` bytes. The installer rejects other sizes.
- Requires direct TPMS sensors that transmit temperature and an installed M.I.B. with a working custom-script menu item.
- This patch does not change the instrument cluster.

## Install

1. Confirm the antenna part number in diagnostics. Save the original firmware/backup. Flash `FL_5Q0907273___0011_temp.odx` with VCTool or ODIS. Check faults and pressure/temperature data afterward. The flashing steps depend on the diagnostic tool.
2. Extract `MIB2_Individual_Script.zip` to the root of an existing M.I.B. SD card (FAT32, SD1). The card must contain `mod/custom.sh`, `mod/command.sh`, `rdks/run.sh`, `rdks/install.sh`, `rdks/rollback.sh`, and `rdks/MHI2TpmsTemperature.jar`; keep the existing M.I.B. files.
3. Turn on the ignition, insert the card in SD1, and open **M.I.B. → Advanced Settings → Run Custom Script** in the green menu. If your M.I.B. version shows **Run individual script** instead, select that entry. Success: `RDKS INSTALLATION SUCCESS. Reboot the head unit.` On failure, the script prints `RDKS INSTALLATION FAILED`; read the on-screen error and do not reboot.
4. Reboot the head unit by holding its power button. Check the full tyre pressure screen and the home-screen tyre tile. A sensor without current data shows a grey `—°C`; readings may appear after driving.

## Roll back the head-unit display patch

Create an empty file `rdks/ROLLBACK` on the SD card and run **Run Custom Script** again (or **Run individual script** on older M.I.B.). Success: `RDKS ROLLBACK SUCCESS. Reboot the head unit.` On failure, the script prints `RDKS ROLLBACK FAILED`; read the on-screen error and do not reboot. After a successful rollback, reboot and remove `rdks/ROLLBACK` from the card. Rollback removes only this JAR and its `lsd.sh` entry; it does not reflash the antenna.

## SHA-256

- `FL_5Q0907273___0011_temp.odx`: `4145662B7FEA37C764C6059C53860D799674041259C0718DE23423245B8A0BDC`
- `MHI2TpmsTemperature.jar`: `584F3DAEA0D23385E9A5FF42F2431C2563A3463EAE71C9EA5C61F600030E4A10`

## Screenshots

On the full tyre-pressure screen and the tyre tile, each wheel's temperature updates when new sensor data arrives:

- below `0 °C`: blue;
- from `0` through `10 °C`: yellow;
- above `10 °C`: green;
- without a current reading: grey `—°C`.

![Full tyre pressure screen](full-screen.png)

![Home-screen tyre tile](home-tile.png)

Back up existing `mod/custom.sh` and `mod/command.sh` on the SD card before extraction: the archive replaces these files.
