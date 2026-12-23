# Solar Panel Monitoring

Arduino UNO that measures the voltage, current, power and energy of a solar panel. It shows the values on a 16x2 LCD and saves them to a microSD card as CSV, so you can open it later in Excel or Python.

## Wiring

| Component | Connection |
|---|---|
| INA219 (voltage and current) | I2C, 0x40 |
| DS3231 (clock) | I2C, 0x68 |
| LCD 16x2 I2C | I2C, 0x27 (some are 0x3F) |
| microSD module | CS 10, MOSI 11, MISO 12, SCK 13 |

I2C is on A4 (SDA) and A5 (SCL). Use a microSD module that has a 3.3V regulator, otherwise you can damage the card.

## How to use

1. Install Adafruit INA219, RTClib and LiquidCrystal_I2C in Arduino IDE.
2. Connect everything like the table above.
3. Put in a microSD card formatted as FAT32.
4. Upload `Solar_Panel_Monitoring.ino`.

The log looks like this:

```
timestamp,voltage_V,current_A,power_W,energy_Wh
2025-11-20 14:02:33,12.487,0.113,1.407,0.0041
2025-11-20 14:02:34,12.489,0.115,1.436,0.0045
```

New data is always added at the end, and it's written to the card every 5 rows. It still runs without the RTC (it logs the uptime instead) or without the SD card (it only shows the LCD).

There's also a KiCad schematic, and a Proteus file if you want to simulate it first.

## Known issues

- The EMA smoothing doesn't do anything right now, the old value gets overwritten before it's used.
- Energy is calculated as if every loop takes 1 second, but the LCD delays make it longer, so the Wh value is lower than it should be.
- `panelsurya_log.csv` is longer than the 8.3 file names the Arduino SD library supports. If the file doesn't show up, use a shorter name.

This is a learning project, feel free to open an issue or a pull request.
