# singleline

Webapp, die ein Bild (JPG, PNG oder SVG) in **eine einzige durchgehende Linie ohne Absetzen** umwandelt und als SVG ausgibt – gedacht für Stickmaschinen, Plotter oder Lasergravur. Zwei Modi:

- **Strichzeichnung → eine Linie:** zeichnet die Linien einer Schwarzweiß-Grafik in einem Zug nach.
- **Graustufen → Schleifen:** zeichnet ein Graustufenbild mit Schleifen nach, die in dunklen Bereichen dichter laufen. Aus der Nähe sieht man nur Schleifen, aus der Ferne das Bild. Zwei Stile:
  - *kreuzungsfrei wachsend* – eine geschlossene Linie, die sich nie kreuzt (für die Stickmaschine),
  - *überschneidend* – schwungvolle, sich überlagernde Stiftschleifen mit mehr Kontrast (für Stiftplotter und Laser).

Alles läuft lokal im Browser, es gibt keinen Server und keine Abhängigkeiten. Einfach `index.html` öffnen (oder per GitHub Pages ausliefern).

## Ablauf: Strichzeichnung → eine Linie

1. **Schwarzweiß** – Bild auf Arbeitsauflösung skalieren, weichzeichnen, per Schwellwert binarisieren (Schwellwert wird beim Laden automatisch nach Otsu gesetzt), Lücken schließen (morphologisches Closing), kleine Flecken entfernen.
2. **Skelett** – Zhang-Suen-Ausdünnung auf eine 1 px breite Mittellinie, alternativ auf den Umriss gefüllter Flächen.
3. **Graph** – Endpunkte und Kreuzungen werden Knoten, die Striche dazwischen Kanten. Kurze Stummel werden entfernt. Kreuzungen, die beim Ausdünnen in zwei nahe Gabelungen zerfallen, werden wieder zu einem Knoten zusammengefasst. Flache Kreuzungen, bei denen zwei Stränge ein längeres Stück übereinanderlaufen, werden an ihrer Form („>-<“: an beiden Enden zeigen die übrigen Äste vom Verbindungsstück weg) erkannt; die Stränge laufen dann gerade durch die Kreuzungsmitte, und die Feinanpassung lässt diesen Bereich aus.
4. **Brücken** – getrennte Teile werden über einen minimalen Spannbaum mit den kürzesten Geraden verbunden (Anschluss auch mitten auf einer Linie).
5. **Eulerweg** – ungerade Knoten werden über kürzeste Wege (Dijkstra) gepaart, Paarung greedy plus 2-opt; diese Wege werden doppelt gefahren. Alternativ wird jede Linie doppelt gefahren (Redwork). Danach werden an jedem Knoten die Kantenenden so gepaart, dass der Weg möglichst geradeaus weiterläuft (minimale Richtungsänderung). Die so entstehenden Teilschleifen werden an den Knoten mit den geringsten Zusatzkosten zu einem einzigen Weg verschmolzen. So werden Schlaufen abgefahren statt vor und zurück zu springen.
6. **Glätten** – der fertige Weg wird als Ganzes entlang der Linie mit einem Gauß-Filter geglättet (Endpunkte und Kehrtwenden bleiben fest). Das entfernt die Treppenstufen aus dem Pixelraster, auch bei kleinen, hochskalierten Bildern.
7. **Iterative Feinanpassung** – eine aktive Kontur: In jedem Durchgang wird jeder Punkt quer zur Laufrichtung zur Mitte des gezeichneten Strichs gezogen (dunkelgewichteter Schwerpunkt im Helligkeitsprofil), danach glättet ein Laplace-Schritt die Linie. Stellen, an denen das Profil eine Kreuzung oder Fläche trifft, werden ausgelassen. So bekommen kleine Schlaufen, die beim Ausdünnen und Glätten geschrumpft sind, wieder ihre Form. Die Abweichung (95. Perzentil) wird je Durchgang angezeigt.
8. **Ausgabe** – SVG in Millimetern mit genau einem Pfad: mit Douglas-Peucker vereinfacht und als Bézier-Kurven (Catmull-Rom) oder als Polylinie mit gleichmäßiger Stichlänge.

## Ablauf: Graustufen → Schleifen, Stil „kreuzungsfrei“

Differential Growth in einem Web Worker, alle Maße in Millimetern:

1. **Start** – eine grobe geschlossene Schlangenlinie über die ganze Fläche (oder ein kleiner Kreis an der angetippten Stelle).
2. **Kräfte** – Federn halten die Glieder auf ihrer Sollänge, ein Laplace-Term glättet, Stränge stoßen sich innerhalb ihres Sollabstands ab.
3. **Sollabstand** – hängt vom Grauwert ab (dunkel = „Abstand im Dunkeln“, hell = „Abstand im Hellen“, mit Gamma). An scharfen Kanten (Sobel, absolut statt normiert, damit weiche Verläufe nicht zählen) wird er kleiner, so dass Umrisse hervortreten.
4. **Wachsen und Schrumpfen** – wo kein gefalteter Nachbar näher als der Sollabstand ist, werden Punkte eingefügt; wo es enger ist, werden welche entfernt. So regelt sich die Dichte auf den Grauwert ein.
5. **Kreuzungsschutz** – Bewegungen, Einfüge- und Löschschritte, die zwei Glieder zum Schneiden bringen würden, werden zurückgenommen. Die Linie bleibt eine einfache geschlossene Kurve.
6. **Ausgabe** – zweimal Chaikin-geglättet, als geschlossener Pfad, optional mit gleichmäßiger Stichlänge.

## Ablauf: Graustufen → Schleifen, Stil „überschneidend“

Ein simulierter Stift, ebenfalls im Web Worker:

1. **Tintenbedarf** – auf einem 1-mm-Raster wird aus Grauwert (mit Gamma), Konturen und „Tintenmenge“ berechnet, wie viel Linie (in mm) jede Zelle braucht; die Stiftbreite bestimmt, wie viel Linie volle Deckung bedeutet.
2. **Schleifen** – der Stift kreist um einen Mittelpunkt (Trochoide), der sich langsam vorwärts bewegt. Nach jeder Umdrehung wird die nächste Schleifengröße log-gleichverteilt zwischen „kleinste“ und „größte Schleife“ gewählt; mit „Von groß nach klein“ verschiebt sich dieser Bereich mit dem Fortschritt (Anteil der schon verteilten Tinte) von weiten Schwüngen zu feinen Kringeln. Zusätzlich schwanken Größe und Vorschub sanft (überlagerte Sinusschwingungen mit Zufallsphasen), im Dunkeln werden die Schleifen kleiner, und am Blattrand schrumpfen sie, statt anzustoßen.
3. **Lenkung** – fünf Fühler vor dem Mittelpunkt messen den verbleibenden Tintenmangel; der Stift dreht begrenzt in Richtung des größten Mangels, mit etwas Zufall. Ist in der Nähe nichts mehr zu tun, fährt er mit kleinen, gestreckten Schleifen zur nächsten Zelle mit Bedarf.
4. **Ende** – wenn keine Zelle mehr deutlich Tinte braucht oder die Höchstlänge erreicht ist. Ausgabe als ein offener Pfad.

## Parameter (Strichzeichnung)

| Bereich | Parameter |
| --- | --- |
| Bild erfassen | Arbeitsauflösung, Weichzeichnen, Schwellwert, Invertieren, Lücken schließen, Flecken entfernen |
| Linien finden | Mittellinie / Umriss, kurze Ästchen entfernen, Kreuzungen zusammenfassen, Glätten, Vereinfachen |
| An Vorlage anpassen | Durchgänge, Anziehung zur Vorlage, Steifigkeit, Linie vor der Anpassung zeigen |
| Verbinden | Brücken an/aus, minimal nachsticken / jede Linie doppelt, Ende am Startpunkt |
| Ausgabe | Bézier-Kurven an/aus, Breite in mm, Stichlänge in mm |

## Parameter (Schleifen)

Gemeinsam: Kontrast (Gamma), Konturen betonen, helle Flächen frei lassen, Invertieren, Faden- oder Stiftbreite.

- *kreuzungsfrei:* Abstand im Dunkeln / im Hellen (mm), Wachstum, Ruhe der Linie, Durchgänge, Höchstzahl Punkte – die Regler wirken live auf die wachsende Linie.
- *überschneidend:* kleinste und größte Schleife, von groß nach klein, Vorschub je Schleife, Lebendigkeit, Tintenmenge, Lenkung zu dunklen Stellen, Unruhe, Höchstlänge – jede Änderung zeichnet sofort neu. „Entstehung abspielen“ zeigt, in welcher Reihenfolge der Plotter zeichnet.

Die Vorschau markiert Rückwege orange und Brücken blau; „Stickweg abspielen“ zeigt die Reihenfolge der Nadel.

## Weiterverarbeitung für die Stickmaschine

SVG in Inkscape öffnen, mit der Erweiterung [Ink/Stitch](https://inkstitch.org/) als Laufstich (oder Dreifachstich) einstellen und als PES, DST, JEF usw. exportieren.
