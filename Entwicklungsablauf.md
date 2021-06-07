# Phase 1: Anforderungsdefinition
*November 2020*

1. Anforderungen wurden definiert und sind im unteren Teil der [Anforderungen](https://gitlab.beuth-hochschule.de/autonomes-fahren-und-intelligente-sensoren/2020-wintersemester/acc/-/wikis/anforderungen#alte-version-aus-dem-readme) festgehalten
2. Überlegungen über ein geeignetes System für den Raspberry Pi &rarr; Am Ende Raspberry Pi OS gewählt, da es am einfachsten zu benutzen ist und unsere Anforderung erfüllt.  

# Phase 2: Inbetriebnahme der Hardware
*November 2020*

1. Script um die [aktuelle Python Version auf dem Raspberry Pi zu installieren ](https://gitlab.beuth-hochschule.de/autonomes-fahren-und-intelligente-sensoren/2020-wintersemester/acc/-/commit/393cd7685f4391c04170aab37ccb2d03f7f680a0) wurde recherchiert und implementiert
&rarr; kurze Anleitung wurde entworfen
2. Erster Entwurf des mathematischen Algorithmus wurde ausgearbeitet 
3. [Inbetriebnahme des Sensors und des Pis](https://gitlab.beuth-hochschule.de/autonomes-fahren-und-intelligente-sensoren/2020-wintersemester/acc/-/commit/0e8ab86ac3a5fa9e6f3137f4321f3f00b80710a5)
4. [Anleitung der Inbetriebnahme wurde ausgearbeitet](https://gitlab.beuth-hochschule.de/autonomes-fahren-und-intelligente-sensoren/2020-wintersemester/acc/-/commit/d6fa178100d993032f8f7b8b46a33fef159386c8)
5. [Erweiterung der Architektur und Funktionalität der API der Sensorklasse](https://gitlab.beuth-hochschule.de/autonomes-fahren-und-intelligente-sensoren/2020-wintersemester/acc/-/commit/b073754f23718bd80b15f4c94227f34d26d19d0d)

# Phase 3: Ausarbeitung und Implementierung einer Testumgebung; Weiterentwicklung der Logik
*Januar 2021*

1. [Implemntierung mehrer Sensoren; Interface für CanBus](https://gitlab.beuth-hochschule.de/autonomes-fahren-und-intelligente-sensoren/2020-wintersemester/acc/-/commit/befec963f8fcbbce6c0c1590d166006997b3113c)
2. [Erster Test in dem Carla Simulator](https://gitlab.beuth-hochschule.de/autonomes-fahren-und-intelligente-sensoren/2020-wintersemester/acc/-/commit/746e8097bb72ff407d1c547aaddf3927479743ab)
3. Weiterentwicklung/Restrukturierung der mathematischen Logik
4. [Vollständige Implementierung in die Simulationsumgebung](https://gitlab.beuth-hochschule.de/autonomes-fahren-und-intelligente-sensoren/2020-wintersemester/acc/-/commit/fead7eb2776828331caf12d7c04b8247b3db18de)

# Phase 4: Finalisierung
*Februar 2021*

1. Rücksprache mit [Herrn Georg Duschl-Graw](https://lms.beuth-hochschule.de/user/view.php?id=4015&course=20533) bezüglich der Berechnung in Fahrzeugen auf dem Markt  
2. [Restrukturierung der API; Implementierung der manuellen Steuerung innerhalb des Simulators](https://gitlab.beuth-hochschule.de/autonomes-fahren-und-intelligente-sensoren/2020-wintersemester/acc/-/commit/d28a9deede371c7c844c37b46d2da247904595cc)
3. [Entwurf der Projektdokumentation](https://gitlab.beuth-hochschule.de/autonomes-fahren-und-intelligente-sensoren/2020-wintersemester/acc/-/wikis/home)
4. [Untersuchung des Sensorverhaltens bei maximaler Reichweite](https://gitlab.beuth-hochschule.de/autonomes-fahren-und-intelligente-sensoren/2020-wintersemester/acc/-/commit/ba2861ec9f892a06624477932c1e0db6194aa05d) _Messbedingung: Dunkle Nacht nach Schneefall_
5. Upload der finalen Code Dokumentation in [HTML](https://gitlab.beuth-hochschule.de/autonomes-fahren-und-intelligente-sensoren/2020-wintersemester/acc/-/blob/master/docs/build/html/index.html) und [PDF](https://gitlab.beuth-hochschule.de/autonomes-fahren-und-intelligente-sensoren/2020-wintersemester/acc/-/blob/master/docs/build/latex/nocollide.pdf) Form
6. Finalisierung des [Wikis](https://gitlab.beuth-hochschule.de/autonomes-fahren-und-intelligente-sensoren/2020-wintersemester/acc/-/wikis/home)
7. *~~Planung~~ 15.02.2021:* Validierung der Messung in einem geschlossenem Raum (Joyson Safety Systems &#169; Crashtest-Versuchsanlage) [Messdaten](https://gitlab.beuth-hochschule.de/autonomes-fahren-und-intelligente-sensoren/2020-wintersemester/acc/-/commit/ac480d65d720f960a9d60171d7a73f6454e489b0)