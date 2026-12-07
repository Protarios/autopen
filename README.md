# Tragbarer Autopen

Zwei Prototypen für eine eigene Unterschrift von etwa **150 × 20 mm**. Das Gerät wird auf einem flach liegenden Blatt positioniert. Die Außenmaße unten sind Entwurfsziele und müssen anhand der ausgewählten Bauteile geprüft werden.

## Gemeinsame Schnittstelle

- Nutzbarer Schreibbereich 150 × 20 mm, angestrebter Achshub 160 × 26 mm. Die Differenz lässt Reserve für Referenzfahrt und Toleranzen. Die vollständige Bahn inklusive Rückfahrt muss innerhalb des Hubs liegen.
- Eine offene Schreibseite mit Sichtmarken für Startpunkt und Unterschriftszeile. Rutschhemmende Füße stehen außerhalb des Schriftfelds.
- Kurze Mine in einer vertikal geführten, federnd gelagerten Aufnahme. Als erster Versuch dienen 2–3 mm Abhebehub. Die Feder nimmt Papier- und Auflagetoleranzen auf.
- Bahnformat als CSV mit `t_ms,x_mm,y_mm,pen_down`. X wächst nach rechts, Y nach oben, der Ursprung liegt links unten im Schriftfeld. Zeitstempel steigen streng an, `pen_down` ist 0 oder 1. Beim Zustandswechsel bleibt XY stehen, bis der Stift seine neue Position erreicht hat.

## Elektrisch

**Packmaß als Entwurfsziel etwa 205 × 65 × 45 mm.** Eine lange Führung trägt den X-Schlitten. Eine kurze Querführung auf dem Schlitten trägt den Stift. Ein kleiner Schrittmotor treibt X über einen Zahnriemen an. Der zweite Schrittmotor sitzt auf dem X-Schlitten und bewegt Y über eine kurze Spindel. Das vereinfacht den Aufbau. Motor, Kabel und Stiftlift bestimmen die bewegte Masse.

- Zwei kompakte Schrittmotoren mit passenden Treibern, Mikrocontroller, zwei Referenzschalter und ein Mikroservo für den Stiftlift.
- Bei 2-mm-Zahnriementeilung, 16 Zähnen und 200 Vollschritten pro Umdrehung bewegt sich X rechnerisch 0,16 mm pro Vollschritt. Mikroschritte können den Lauf glätten. Die erreichbare Genauigkeit wird auf Papier gemessen.
- Motorenversorgung und Servo anhand von Spitzenstrom und Spannung auslegen. Für den ersten Versuch eignet sich eine externe Versorgung. Für das Transportmaß anschließend Akku und Versorgung in das Layout aufnehmen.
- Ablauf: Stift heben, beide Achsen referenzieren, zum Anfang fahren, Punkte mit koordinierten Achsbewegungen abfahren und mit gehobenem Stift zurückkehren. Die Beschleunigung an engen Schleifen begrenzen.

## Rein mechanisch

**Packmaß als erstes Layoutziel etwa 220 × 100 × 65 mm mit eingeklappter Kurbel.** Eine Handkurbel treibt die X- und Y-Harmoniken sowie den Stiftlift an. Eine Kurbelumdrehung entspricht einem Schreibzyklus einschließlich Rückfahrt. Eine Nullmarke und ein Anschlag am Zyklusende helfen beim reproduzierbaren Start.

Für jede Achse die periodische Bahn als Summe aus einem konstanten Offset und Termen `A[n] · cos(n·θ + φ[n])` fitten. Jede Stufe setzt einen solchen Term um:

1. Ein Zahnradpaar erzeugt `n` Umdrehungen pro Kurbelumdrehung. Ein Zwischenrad kann den Drehsinn abstimmen. Referenzmarken machen die Phase reproduzierbar.
2. Ein Exzenter mit Rollenbolzen läuft in einer quer zur Bewegung ausgerichteten Kulisse. Der Versatz des Exzenters entspricht der Amplitude, geteilt durch den gesamten Übersetzungsfaktor vom Kulissenschieber zum Stift.
3. Gleicharmige Summierhebel liefern jeweils den Mittelwert ihrer Eingangswege. Zwei gleichartige Stufen können bis zu vier Beiträge mit je einem Viertel Gewicht zusammenführen. Ein ungenutzter Eingang bleibt in Mittellage. Eine nachgeschaltete Wegübersetzung legt den Achshub fest. Hebelgeometrie und Gelenkspiel am Prüfstand messen.
4. Eine Kurvenscheibe hebt den Stift in den Winkelfenstern für Leerwege. Im Bahnmodell für Hebe- und Senkrampen kurze Abschnitte mit ruhender XY-Position vorsehen.

Für die Bauraumstudie zuerst die X-Achse mit einer einzelnen Harmonischen aufbauen. Eine 10-mm-Exzentrizität liefert 20 mm Kulissenhub. Um daraus 150 mm Stifthub zu erzeugen, braucht ein Einzelfrequenz-Prüfstand eine Wegübersetzung von 7,5:1. Rückwirkung auf Kurbelkraft und Spiel am Stift messen. Dieses Verhältnis dient nur der Hubstudie. Bei der Mehrfrequenz-Auslegung bestimmen die gemessene Bahn und die Hebelkette die tatsächlichen Exzenterradien.

Die geschlossene Bahn enthält auch die Rückbewegung vom letzten Punkt zum Anfang. Für die Simulation die Winkelverteilung der Striche und Leerfahrten variieren und mit drei Harmonischen je Achse beginnen. Gezeichnete Abschnitte und Hubgrenzen der ganzen Bahn prüfen. Exzenterradien, Phasen und die Stiftlift-Kurve lassen sich erst aus dieser Auswertung ableiten.

## Nächste Schritte und Prüfung

1. Schreibbahn lokal mit einem Stiftgerät erfassen und geordnete Punkte einschließlich Stiftwechseln exportieren. Das Repository ist öffentlich. Für Tests dort eine künstliche Bahn mit Schleife und mindestens einem Stiftwechsel verwenden.
2. Elektrisches Layout anhand der realen Bauteilabmessungen prüfen. Insbesondere X-Enden, Y-Führung, Kabelbogen und Stifthöhe bemaßen.
3. Beide Varianten zunächst mit der künstlichen Bahn bewerten. Volle 150 × 20 mm erreichen, Leerfahrten ohne Tintenstrich ausführen und zehn Durchläufe auf demselben Papier vergleichen. Als erste Messziele gelten maximal 0,5 mm Bahnabweichung an markierten Prüfpunkten und maximal 0,3 mm Streuung des Startpunkts.
4. Für die mechanische Version zunächst die Fourier-Bahn samt Leerfahrten auswerten. Danach die X-Hubstudie bauen und gemessene Kurbelkraft, Spiel und Packmaß für die Wahl der Übersetzung verwenden.
