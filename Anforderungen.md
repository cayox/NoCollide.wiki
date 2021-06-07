### Minimal Viable Product
- [x] Das System muss Objekte frontal mit einem LiDAR erkennen.
- [x] Das System muss die Entfernung zu Objekte abschätzen/berechnen können.
- [x] Das System ist auf einem Raspberry 3B oder neuer lauffähig
- [x] Es gibt eine visuelle Warnung bei einem vordefinierten Abstand

### Teilschritte
- [x] Kommunikationsschnittstelle zwischen LiDAR und Pi herstellen
- [x] LiDAR auslesen
- [x] Entfernung berechnen

### Ausbaustufen
- [ ] Das System liest die Geschwindigkeit über CAN oder OBD2 ein. 
- [ ] Das System muss basierend auf der Entfernung und momentan Geschwindigkeit, eine Geschwindigkeitsempfehlung abgeben. 
- [ ] Das System muss eine CAN-Schnittstelle haben(Universell Nutzbar/Einsetzbar).
- [ ] Mehrere angewinkelte LiDAR Sensoren anbringen um auch Objekte seitlich/frontal erkennen zu können.

# Testumgebung
- [x] Das System wird von einem Objekt entfernt aufgestellt. Das Objekt wird auf das System hinzu bewegt. Die Angezeigte Entfernung muss mit der realen Entfernung übereinstimmen.
- [ ] Es werden verschieden dünne Objekte ausprobiert





# **Alte Version aus dem Readme**
## Eingangssignale
- Mindestens ein Signal von einem LiDAR Sensor für die Messung des Abstand zu einem Objekt.
- Geschwindigkeit des Fahrzeugs, via CAN bzw. OBD2.

## Ausgangssignale
- Bremswarnung bei bevorstehender Kollision.


## Aufgabenpaket
- [ ] Geeignetes System für BCM2711 finden und installieren(ggf. ein ROS Linux oder rtos System).
- [ ] LiDAR Sensor auf Hardware-Ebene ordentlich mit dem BCM2711 Verbinden.
- [ ] LiDAR Sensor auf Software-Ebene mit dem BCM2711 Verbinden und die Register auslesen.
- [ ] Aus den Registern des LiDAR einen Abstand berechnen.
- [ ] Modelle für Abstands/Geschwindigkeits abschätzung entwickeln/finden.
- [ ] Modelle als Simulation entwerfen.

## Bis zum 11.11.2020
- [ ] Linux für BCM2711 ist gefgunden und installiert.
- [ ] LiDAR Konnektivität zum BCM2711 ist hergestellt.