# Proteus Display Code (Arduino)

An Arduino sketch for a **20x4 I2C LCD and relay**, written to run in the **Proteus** circuit simulator.

---

## What it does

Drives a 20x4 character LCD over I2C and switches a relay — a display/output sketch set up for the I2C address Proteus uses (0x20), so it can be tested in simulation before hardware.

## Tech stack

| | |
|---|---|
| MCU | Arduino |
| Display | 20x4 I2C LCD (`LiquidCrystal_I2C`, 0x20) |
| Output | Relay (pin 7) |
| Tooling | Proteus simulation |

## Project structure

```
Proteus_Display_Code.ino   20x4 LCD + relay (Proteus-ready)
```

## Getting started

1. Open in Arduino IDE; install `LiquidCrystal_I2C`.
2. Load into Proteus (or real hardware); confirm the LCD I2C address matches your module.

---

© MwarandusLab. All rights reserved.
