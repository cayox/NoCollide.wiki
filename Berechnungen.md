# Berechnungen des Systems
In der Regel wird bei einem Kollsionswarnsystemen die TTC-Time to Collision (Zeit bis zum Aufprall) berechnet.  
Wir haben in unseren Fall eine Vereinfachung angenommen, wir berechnen alles relativ zu unserem Fahrzeug.


$`\Large t_{tc} \equiv`$ Time to Collision  
$`\Large \Delta{t} \equiv`$ Zeit zwischen zwei Messwerten  
$`\Large \Delta{s} \equiv`$ Streckendifferenz der zwei Messerte    
$`\Large s_{mess} \equiv`$ Aktuell gemessene Strecke  
$`\Large a_{brems} \equiv`$ Nötige Bremsbeschleunigung  

$`\Large v = \frac{\Delta{s}}{\Delta{t}}`$ Geschwindigkeitsdifferenz der Messwerte  
$`\Large t_{tc} = \frac{s_{mess}}{v} = \frac{s_{mess}} {\frac{\Delta{s}}{\Delta{t}}}`$  
$`\Large {a_{brems} = \frac{v^2}{s_{mess}}}`$

# Berechnung Hardwarebefestigung
Wenn wir den LiDAR im Fahrzeug montieren, sollten wir den Winkel der Montage beachten.

**Wenn wir davon ausgehen, dass unsere LiDAR bei einer Distanz über 40m _einen_ stabilen Wert ausgibt, sodass wir wissen er außerhalb der Reichweite ist.**  
Dann folge für die Rechnung des Winkel:  
$`\Large \alpha_{sensor} \equiv`$ Anstellwinkel des Sensor  
$`\Large h_{sensor} \equiv`$ Höhe des Sensors  
$`\Large h_{messhöhe} \equiv`$ Höhe wo gemessen werden soll (bzw. auf Stoßenstangenhöhe)  
$`\Large s_{max,mess} \equiv`$ Maximal Messreichweite des Sensor in unserem Fall 40m   

$`\Large \alpha_{sensor} = arcsin(\frac{h_{sensor}-h_{messhöhe}}{s_{max,mess}})`$  

**Wenn wir davon ausgehen, dass der LiDAR bei einer Distanz über 40m _keinen_ stabilen Wert ausgibt, dann sollten wir dafür sorgen, dass er nur maximal 40m misst. Das können wir erreichen indem wir ihn bei 40m den Boden messen lassen.**  
Dann folge für die Rechnung des Winkels:  
$`\Large \alpha_{sensor} \equiv`$ Anstellwinkel des Sensor  
$`\Large h_{sensor} \equiv`$ Höhe des Sensors  
$`\Large s_{max,mess} \equiv`$ Maximale Messreichweite des Sensors in unserem Fall: 40m   

$`\Large \alpha_{sensor} = arcsin(\frac{h_{sensor}}{s_{max,mess} - 3})`$  
Minus 3 damit nicht an die maximale Grenze gegangen wird.