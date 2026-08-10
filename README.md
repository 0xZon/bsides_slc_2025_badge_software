# BSides SLC 2025 Badge: Meshtastic 2.7.26

Unofficial firmware for the 2025 BSides SLC LoRa badge, updated from the stock 2.5.12 build to Meshtastic 2.7.26.

**This is for the BSides SLC 2025 badge only.** It will not work on other ESP32 hardware.

## What's fixed

* Bluetooth connectivity issues
* Updated from Meshtastic 2.5.12 to 2.7.26
* Display, keypad, and LEDs all still working

## Flashing

Set the power switch to USB and connect via micro USB. Find your COM port in
Device Manager under Ports. If none appears, install the CH340 or CP210x USB
serial driver.

**Before each command below: hold FLASH, tap RESET, release FLASH.**

```
pip install esptool

python -m esptool --chip esp32s3 --port COM4 erase-flash
python -m esptool --chip esp32s3 --port COM4 --baud 115200 write-flash 0x0 firmware-utah_bsides-2.7.26.54e0d8d.factory.bin
```

Replace `COM4` with your port. Erasing wipes your existing config.

You can also flash from a browser at flasher.meshtastic.org using theb"upload your own firmware" option. Choose full erase and install.

## Verify the download

SHA256: `298E032AADFD28F5D0E02E71DAF59B95FEAF98FE1A22A8B2C42ED1425DB4A836`    

## Source

If you would like the build code please reach out

Licensed GPL-3.0, derived from meshtastic/firmware and distinctm1nd/2025_utahtastic_bsides_badge.
