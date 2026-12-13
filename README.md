# MultiSensor

Projekt: Echtzeit-Datenerfassung und Multi-Sensor-Synchronisation auf einem STM32.

- Board:      STM32F303RE (Nucleo)
- Sensoren:   LSM6DSOX (IMU), FSR402 (Drucksensor)
- Display:    OLED (SSD1306)
- Werkzeuge:  STM32CubeMX, VS Code mit STM32Cube-Extension, Makefile, HAL


# Bauen und Flashen

make        baut build/MultiSensor.elf
make flash  flasht ueber ST-Link (OpenOCD, siehe GNUmakefile)


# Pinbelegung
- FSR        |   PA0   |   Spannungsteiler mit 10K Ohm Widerstand
- OLED SDA   |   PB9   |   
- OLED SCL   |   PB8   |   

<img width="473" height="720" alt="FSR" src="https://github.com/user-attachments/assets/68a4bae9-8903-4af7-9024-f8bfac18bad5" />
