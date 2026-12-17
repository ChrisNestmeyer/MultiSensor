# MultiSensor

Projekt: Echtzeit-Datenerfassung und Multi-Sensor-Synchronisation auf einem STM32.

- Board:      STM32F303RE (Nucleo)
- Sensoren:   LSM6DSOX (IMU), FSR402 (Drucksensor)
- Display:    OLED (SSD1306)
- Werkzeuge:  STM32CubeMX, VS Code mit STM32Cube-Extension, Makefile, HAL, PulseView



# Bauen und Flashen

mingw32-make        baut build/MultiSensor.elf
mingw32-make flash  flasht ueber ST-Link (OpenOCD)



# Pinbelegung
FSR: 
- ADC   |   PA0   |   Spannungsteiler mit 10K Ohm Widerstand ; 100 nF Kondensator zum Entkoppeln
- LED Rot   |   PA8   |   220 Ohm Vorwiderstand ; geht an, wenn ERROR_Handler aktiv wird

OLED:
- OLED SDA   |   PB9   |   Daten-Leitung
- OLED SCL   |   PB8   |   Clock-Leitung

Log-Analyzer:
- CHA1   |   PA6   |   Debugging ADC
- CHA2   |   PA7   |   Debugging OLED & UART

<img width="693" height="723" alt="Unbenannt" src="https://github.com/user-attachments/assets/5a215dca-fd79-4bad-b418-83d698d27c4f" />



# Jitter und Drift
Zwei Debug-Pins (PA6 & PA7) werden für die Dauer des jeweiligen Tasks auf HIGH gesetzt und mit dem Logic-Analyzer aufgezeichnet


<img width="987" height="268" alt="jitter" src="https://github.com/user-attachments/assets/86a3d2e5-0d7e-4af0-aba9-ffcd75d728a2" />

<img width="890" height="286" alt="jitter2" src="https://github.com/user-attachments/assets/03e3b106-6e25-41a8-8807-a936ed8a878f" />

Messungen:

ADC:
Der ADC wird alle 10 ms gelesen
- Dauer ADC-Puls: 9 µs
- Abstand zwischen zwei ADC-Pulsen: 10,029 ms

Updating:
OLED und UART werden alle 200 ms geupdated
- Dauer Update-Puls: 32,4 ms
- Abstand zwischen zwei Update-Pulsen: 200,560


Ergebnisse:

- Updating blockiert die CPU 32,4 ms lang
- Während dieser Zeit wird nicht gemessen
- Die drei fälligen Messungen werden danach im Abstand von 10 µs nachgeholt
- Das erste ADC-Lesen ist damit ca. 22 ms zu spät
- Die Anzahl stimmt, die Zeitpunkte nicht
- Nebenbefund: Der gesamte Takt läuft etwas zu langsam -> Drift

Maßnahme gegen Drift: HSE statt HSI als Taktquelle
- Abstand zwischen zwei ADC-Pulsen: 10,001 ms
- Abstand zwischen zwei Update-Pulsen: 200,015 ms

Maßnahme gegen Jitter: Timer + DMA
