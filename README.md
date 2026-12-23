# Solar Panel Monitoring

An Arduino UNO that watches a solar panel, so you do not have to stand outside with a multimeter. It measures voltage, current, power and energy, shows them on a small LCD and writes them to a microSD card.

## Parts

| Part | Job | Connection |
|---|---|---|
| Arduino UNO | Does the thinking | |
| INA219 | Voltage and current | I2C, 0x40 |
| DS3231 | Knows what time it is, unlike me | I2C, 0x68 |
| LCD 16x2 with I2C backpack | Shows the numbers | I2C, 0x27 (some have 0x3F) |
| microSD module | Keeps the log | SPI, CS on pin 10 |

I2C on the UNO is A4 (SDA) and A5 (SCL). SPI is 11 (MOSI), 12 (MISO) and 13 (SCK).

SD cards run on 3.3 V. Use a module with a regulator, or say goodbye to the card.

## What it does

1. Reads the INA219 in the 32 V, 2 A range.
2. Calculates power, and adds it up to energy in Wh.
3. Shows the values on the LCD, then the clock for a moment.
4. Appends a line to a CSV file, and flushes every 5 lines so the card lives longer.

```
timestamp,voltage_V,current_A,power_W,energy_Wh
2025-11-20 14:02:33,12.487,0.113,1.407,0.0041
2025-11-20 14:02:34,12.489,0.115,1.436,0.0045
```

If the clock is missing it logs the time since start. If the card is missing it keeps measuring and simply does not write it down. If the INA219 is missing, well, then you own a clock.

## Build it

1. Open `Solar_Panel_Monitoring.ino` in the Arduino IDE.
2. Install Adafruit INA219, RTClib and LiquidCrystal I2C.
3. Wire it like the table, put in a FAT32 card and upload.

The KiCad files are here, and `Solar_Panel_Monitoring.pdsprj` is the simulation for Proteus.

## Known issues

- The moving average does nothing yet. The new reading overwrites the old average one line before the formula, so the values are honest but not smooth.
- The energy counts one second per round, while the LCD pauses make a round longer than that. The Wh come out too low.
- The Arduino SD library wants short 8.3 file names, and `panelsurya_log.csv` is not short. If the file does not show up, rename it first.

Made for learning. Use it for anything you like.
