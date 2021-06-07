Da es teilweise schwer sein kann, das ganze System aufzubauen und zu implementieren, gibt es auch die Möglichkeit das Fahrerassistenzsystem im [Carla Simulator](https://carla.org) zu simulieren. 

![Simulator](uploads/392687e638e2d14a63f456683b4ae187/python_7lgWqbIL0d.png)


# Funktionsweise
Carla ist so aufgebaut, dass der simulierende Teil auf einem Server läuft, da dieser häufig größere Leistung besitzt und damit sich mehrere Clients verbinden können. 

Es kann sich dann ein Client mit dem Server verbinden und die verschiedensten Aktionen durchführen:
- Fahrzeug(e) spawnen
- Sensor(en) spawnen
- Fahrzeuge kontrollieren und Parameter setzen
- Daten über die Welt beziehen
- etc.

So kann man als Benutzer ein Fahrzeug mit Sensoren simulieren, ohne großen Rechenaufwand betreiben zu müssen. Dies kann über die von Carla bereitgestellte [Python API](https://carla.readthedocs.io/en/latest/python_api) geschehen.

Wenn man keinen Server zur Verfügung hat, kann man den Server auch lokal hosten, was im folgenden Abschnitt für Windowsrechner erklärt wird.

# Installation unter Windows

Um Carla benutzten zu können, muss natürlich das Programm [hier](https://github.com/carla-simulator/carla/releases) heruntergeladen werden. 

Die heruntergeladene ``.zip`` Datei muss entpackt werden. Anschließend muss die Carla Bibliothek installiert werden, um die API zu benutzen. Dazu wird in den Ordner ``WindowsNoEditor\PythonAPI\carla\dist`` navigiert. Anschließend kann die Bibliothek installiert werden. 

````cmd
cd WindowsNoEditor\PythonAPI\carla\dist
python -m easy_install carla-x.x.x-py3.7-win-amd64.egg
````

(Stand 13.02.2021) **Die Bibliothek funktioniert nicht mit Python > 3.7**


# Simulation

Um den Server dann zu Starten kann einfach die ``CarlaUE4.exe`` ausgeführt werden. Es erscheint ein Fenster, in der die Welt geladen wird und in welcher man sich frei bewegen kann durch die W, A, S, D Tasten und der Maus

Anschließend kann der Client initialisiert werden. Dazu muss das ``simulate_manual_control.py`` Skript ausgeführt werden. Es öffnet sich ein Fenster mit einem Tesla Model 3 in der 3ten Person und einem HUD an der linken Seite, in welchem alle wichtigen Informationen stehen:

![python_KU0yrIRlW3](uploads/682c9c431a27e421f0e89ee892cbab07/python_KU0yrIRlW3.png)

Es erscheint weiterhin eine Nachricht am unteren linken Rand des Fenster, die von dem Kollisionswarnsystem kommt. Folgende Nachrichten werden angezeigt:

| Nachricht| Bedeutung |
| ------ | ------ |
| Warning! | Kollision voraus, aber noch nicht kritisch|
| Brake! | Es sollte unbedingt gebremst werden |
| Too late! | Eine Kollision ist nicht mehr vermeidbar |


# Steuerung
Das Fahrzeug kann folgendermaßen gesteuert werden:

````
Use ARROWS or WASD keys for control.

    W            : throttle
    S            : brake
    A/D          : steer left/right
    Q            : toggle reverse
    Space        : hand-brake
    P            : toggle autopilot
    M            : toggle manual transmission
    ,/.          : gear up/down
    CTRL + W     : toggle constant velocity mode at 60 km/h

    L            : toggle next light type
    SHIFT + L    : toggle high beam
    Z/X          : toggle right/left blinker
    I            : toggle interior light

    TAB          : change sensor position
    ` or N       : next sensor
    [1-9]        : change to sensor [1-9]
    C            : change weather (Shift+C reverse)

    V            : Select next map layer (Shift+V reverse)
    B            : Load current selected map layer (Shift+B to unload)

    R            : toggle recording images to disk

    CTRL + R     : toggle recording of simulation (replacing any previous)
    CTRL + P     : start replaying last recorded simulation
    CTRL + +     : increments the start time of the replay by 1 second (+SHIFT = 10 seconds)
    CTRL + -     : decrements the start time of the replay by 1 second (+SHIFT = 10 seconds)

    F1           : toggle HUD
    H/?          : toggle help
    ESC          : quit
````





