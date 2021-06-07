## Ablaufdiagramm
```mermaid
graph TD
    a[LiDAR Initilasieren] --> b
    b(LiDAR Messung starten) --> c(LiDAR Register auslesen)
    c --> B
    B(Zeitdifferenz und Streckendifferenz berechnen)
    B --> C(Zeit bis zur Kollision berechnen)
    C -->|> t_erstewarnung| E(Alles gut)
    C -->|<= t_erstewarnung | F(gelbe LED)
    C -->|<= t_zweitewarnung| G(rote LED)
    E --> H
    F --> H
    G --> H
    H[alle 100ms wiederholen] --> b
```

# Time-to-Collision Schwellwerte

Als Grundlage der Schwellwerte wurden, die Schwellwerte von Mercedes-Benz adaptiert. Diese lassen sich in der [Diplomarbeit Systematische Untersuchung von
experimentellen Methoden zur Beurteilung der
Funktion von (teil-)automatisierten
Bremsassistenten von Martin Mellberg](https://diglib.tugraz.at/download.php?id=576a802fd924e&location=browse) (Abbildung 2.13 – Warnkaskade der „pre safe“ Bremse von Mercedes Benz [Mer12] - Seite 30) wiederfinden und setzten sich folgendermaßen zusammen:

|         Name          |  Schwellwert  | Kommentar |
|-----------------------|---------------|-----------|
| $`t_{erstewarnung}`$  |     2.6       |           |
| $`t_{zweitewarnung}`$ |     1.6       |           |
| $`t_{notbremsung}`$   |     0.6       | Hier muss ein vollautomatisches System mit maximaler Bremskraft bremsen |

_Da unser System nicht vollautomatisch Bremsen kann, wurde ein Reaktionspuffer von 0.5s zu den jeweiligen Schwellwerten addiert_

[137502_mellberg_martin_2012.pdf](uploads/a73378d12735b840d4482067108e5b97/137502_mellberg_martin_2012.pdf)