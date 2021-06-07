## [Garmin LIDAR-Lite v3](https://buy.garmin.com/de-DE/DE/p/557294)
[Datenblatt](https://gitlab.beuth-hochschule.de/autonomes-fahren-und-intelligente-sensoren/2020-wintersemester/acc/-/blob/f2cd3367a990fe930884d6bcbc9b5756b7085efb/docs/LIDAR_Lite_v3_Operation_Manual_and_Technical_Specifications.pdf)
### technische Daten
- Genauigkeit +/- 2,5 cm bei Distanzen über 1 m
- Reichweite 5 cm bis 40 m
- Aktualisierungsrate bis zu 500 Hz
- Schnittstelle I2C
- Betriebstemperatur -20 °C bis 60 °C

## Spezifikationen
- $`V_{dc}`$  5V (3.3V ungeeignet)
- $`V_{logic}`$  3.3V (SDA, SCL)
- I 105mA idle, 135mA konstante Messung
- Interne Pull UP Widerstände für SDA und SCL

## Hardware Verbindung

|   Pin     |   Kabel Farbe     | Kabel Funktion |
|-----------|-------------------|----------------|
|   2       |       Rot         |  $`V_{dc}`$    |
|   3       |       Blau        |      SDA       |
|   5       |       Grün        |      SCL       |
|   6       |       Schwarz     |      GND       |

_Es wird empfohlen ein 680uF Elektrolytkondensator zwischen $`V_{dc}`$ und GND zu packen, um Stromspitzen ausgleichen zu können_

### I2C Adresse und wichtige Befehle
**Standart I2C Adresse** 0x62

#### Standart Messung
| Resultat | Aufgabe |
| ------ | ------ |
| **Starte Messung** | in Register 0x00, 0x04 schreiben |
| **Messung abgeschlossen** | wenn Bit 0 vom Register 0x01 auf Null gesetzt wird |
| **Messdaten auslesen** | Register 0x0f (High Byte) und 0x10 (Low Byte) auslesen |
| **Abstand berechnen in cm** | High Byte um 8 shiften und mit Low Byte verodern |


## Raspberry Pi 4B
- Raspberry Pi OS
- Python-Interpreter
