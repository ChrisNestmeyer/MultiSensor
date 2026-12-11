# MultiSensor

Lernprojekt: Echtzeit-Datenerfassung und Multi-Sensor-Synchronisation auf einem STM32.

- **Board:** STM32F303RE (Nucleo)
- **Sensoren:** LSM6DSOX (IMU, 6 DoF), FSR402 (Drucksensor am ADC)
- **Werkzeuge:** STM32CubeMX, VS Code mit STM32Cube-Extension, Makefile, HAL, spaeter FreeRTOS

## Bauen und Flashen

```
make            # baut build/MultiSensor.elf
make flash      # flasht ueber ST-Link (OpenOCD, siehe GNUmakefile)
```

## Aktueller Stand

- Taster an PB5 (Pull-Up, 100 nF zum Entprellen) toggelt die gruene LED an PA8 (220 Ohm).
