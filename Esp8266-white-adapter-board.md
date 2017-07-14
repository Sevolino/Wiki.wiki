http://esp8266-server.de/Tipps.html

# Adapter Plate With IO Lead Out For ESP-07 ESP-08 ESP-12

Adapter Platine bei DX.com gekauft und mein ESP-Modul angebraten. Denn die haben falsche Beschaltung vom Spannungsregler in der Platine. Dabei war ein LM1117 Spannungsregler. In der Beschaltung bekam ESP-07 +5V. Auf dem Bild sehen Sie richtige Beschaltung vom Spannungsregler. Außerdem fehlt auf der Platine ein Puffer Kondensator an 3,3V –Seite. Es muss mindestens 100uF sein, denn ESP8266 Modul erzeugt kurzzeitig die Strompiks von 400mA.

![](http://esp8266-server.de/dateien/Tipps/reg_gr.JPG)


# AMS1117-3.3V	HT7333
![](http://karuppuswamy.com/wordpress/wp-content/uploads/2015/03/AMS1117.png)
	
Vorteile / Nachteile 
+ Kann 700mA liefern 
+ Kann vom 12V gespeist werden 
+ Leicht zu beschaffen 
- Mindestspannung ist 3,3V+1,25V=4,55V 
- Eigenverbrauch 5mA (würde jede Batterie entleeren)
- Passt nicht auf die ESP-07 Adapterplatine
- 100uF Siebkondensator laut Datenblatt 

![](http://esp8266-server.de/dateien/Tipps/AMS1117_Bild.png)

# 5V to 3,3V

The 0 Ohm resistor is a bypass for the SOT-89 voltage regulator. Some boards come with a higher resistance, which I've just left in place. I've soldered in an HT7333 linear regulator and removed the 0 Ohm resistor. Works fine from a 5V supply now. I soldered a 22uF tantalum cap across the regulator's Vin and GND lines. Not sure if the ESP8266 module has input decoupling capacitors (eliminating the need for a tantalum cap across Vout and GND), but it should. - See more at: http://www.esp8266.com/viewtopic.php?f=11&t=3089&sid=ea3f5f8dc4277b96f0fa30647174f4c2&start=4#sthash.53jt7yMD.dpuf

eine Lochraster Platine
3 Stk. 10k Widerstände (oder höherohmig, es müssen nur drei gleiche sein)
1 Stk Elektrolytkondesator (> 500 uF)
1 Stk. Transistor (z.B. BC547C)
1 Stk 3,3K Widerstand
eine Steckerleiste (2 pins)
einen Jumper
und einen Lötkolben.

![](http://i1.wp.com/www.c-rust.net/stromspielplatz/wp-content/uploads/2015/12/Prototype.png)



# # Problem 1 – die Reset-Leitung ist ein Sensibelchen
Die Reset Leitung des ESP ist ungewöhnlich sensibel. Man sollte die Reset Leitung des ESP auf jeden Fall über einen Widerstand (z.B. 10kOhm) auf 3.3V ziehen. Das langt aber nicht immer. Es hängt von der konkreten Boardversion ab, wie der ESP sich verhält. Insbesondere die etwas älteren Module sind sehr empfindlich, weil hier offenbar keine Stützkondensatoren für die Resetleitung auf den Boards eingebaut sind. Der Test ist einfach: Mit einem Schraubenzieher oder Stück Draht einfach mal an die Reset Leitung gehen, während der ESP läuft. Wenn ein instabiles Board vorliegt, kann man so einen Neustart auslösen – auch wenn man die Reset Leitung mit 10k an 3.3V gelegt hat. Klingt ungewöhnlich, liegt aber daran, dass der ESP sehr hochohmige Eingänge hat und auf sehr kurze Pulse mit geringer Amplitude reagiert.
Die Lösung ist ein 100nF Stützkondensator, der möglichst nahe am Reset-Eingang angelötet wird in Kombination mit 10k auf 3.3 Volt. Minimale Kabellängen zum Kondensator sind Pflicht, weil der ESP „nervig“ sensibel ist. Das folgende Bild zeigt als Beispiel zwei 100nF Kondensatoren, die direkt an einem ESP8266-12 angelötet sind. Die Metallabschirmung liegt auf Masse. Der linke Kondensator stützt die Reset Leitung. Der rechte die 3.3V Versorgungsspannung.

![](https://blog.thesen.eu/wp-content/uploads/2016/08/ESP12_stabilized-300x300.jpg)

Mit den Stützkondensatoren sollte die Sensitivität der Reset-Leitung auf Berühungen behoben sein.

Problem 2 – instabile Versorgungsspannung
Der ESP8266 hat recht hohe Anforderungen an die Versorgungsspannung. Im Mittel werden 80mA benötigt, kurzfristig zieht der ESP aber bis zu 250mA. Deshalb sollte die 3.3V Versorgungsspannung mit einem großen Elko gestützt werden. Ich nehme mindestens 470 Mikrofarad, meistens aber 3300 Mikrofarad. Ich habe mit einen Satz Elkos mit 3300Mikrofarad für maximal 6.3V besorgt. Diese sind noch relativ klein und günstig zu bekommen.
Mit einem solchen Elko und einen zusätzlichen 100nF Stützkondensator direkt am 3.3V Eingang des ESP, ist ein Spannung bei einem typischen Handynetzteil (5V) und einem LM1117-3.3 als Spannungsregler stabil genug.

Problem 3 – Relaisboard stabil schalten
Genau wie oft im Netz beschrieben hatte auch ich das Problem, dass das Schalten von 230V über ein Relaisboard den ESP ziemlich zuverlässig gecrasht oder neu gestartet hat. Dabei habe ich über ein übliches Relaisboard mit Optokoppler einen Klingeltrafo geschaltet.

![](https://blog.thesen.eu/wp-content/uploads/2015/05/Markise_Relaisboard.jpg)

# # Markise_Relaisboard

Das Problem läßt sich lösen, wenn man einen Entstörkondensator parallel zum Verbraucher schaltet. Wichtig: Der Kondensator muss mit dem Verbraucher verbunden bleiben, auch wenn das Relais abschaltet. Sonst wirkt der Kondensator nicht.

![](https://blog.thesen.eu/wp-content/uploads/2016/08/Relais_supp-624x244.png)

# # relais_supp

Ohne Kondensator entstehen beim Abschalten von induktiven Lasten leicht einige tausend Volt. Diese hohe Spannung sorgt in Kombination mit den sehr hochohmigen Eingängen des ESP für die Probleme. In der Praxis scheinen schon sehr kleine Induktivitäten auszureichen, um den ESP zu „ärgern“.

![](https://blog.thesen.eu/wp-content/uploads/2016/08/x2_capacitor-300x217.jpg)

Bitte keinen einfachen Kondensator von der Stange nehmen, sondern einen sogenannten X2 oder FX2 Kondensator (EN132400). Diese sind zur Entstörung geeignet und bis zu einigen kV durchschlagsfest. Ein geeigneter 0.47 Mikrofarad FX2 Kondensator ist im folgenden Foto abgebildet. Mit einem solchen Kondensator konnte ich bisher alle Probleme lösen.

Hallo Stefan,

nochmal zu den 3300 Mikrofarad Elko der die Versorgungspannung stabilisiern soll,
der kommt vor dem VCC Pin in Reihe?
https://github.com/NemoN/esp8266-wifi-relay/blob/master/pics/schema.png?raw=true
In der Schaltung gibt es ja schon einen Stützkondensator (C1). Sollte ich diesen gegen einen mit 100nF ersetzen?

Hallo Thomas,

der C1 ist ein Elko. Dieser bleibt drin. ggf kannst Du den Wert erhöhen. Es macht Sinn, sehr nahe am Esp8226 noch einen 100nF Keramikkondensator einzubauen.
Grund: Elkos haben eine nicht zu vernachlässigende Induktivität und sind deshalb nicht sehr „schnell“. Diese Störungen erwischst Du am besten mit dem zusätzlichen Keramikkondensator. Der Kondensator soll nahe am Esp sitzen, damit auf der Strecke zwischen Kondensator und Esp nichts einkoppeln kann.

