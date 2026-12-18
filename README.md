# singleline

Webapp, die ein Schwarzweiß-Bild (JPG, PNG oder SVG) in **eine einzige durchgehende Linie ohne Absetzen** umwandelt und als SVG ausgibt – gedacht für Stickmaschinen, Plotter oder Lasergravur.

Alles läuft lokal im Browser, es gibt keinen Server und keine Abhängigkeiten. Einfach `index.html` öffnen (oder per GitHub Pages ausliefern).

## Ablauf

1. **Schwarzweiß** – Bild auf Arbeitsauflösung skalieren, weichzeichnen, per Schwellwert (optional automatisch nach Otsu) binarisieren, Lücken schließen (morphologisches Closing), kleine Flecken entfernen.
2. **Skelett** – Zhang-Suen-Ausdünnung auf eine 1 px breite Mittellinie, alternativ auf den Umriss gefüllter Flächen.
3. **Graph** – Endpunkte und Kreuzungen werden Knoten, die Striche dazwischen Kanten. Kurze Stummel werden entfernt, Linien mit Douglas-Peucker vereinfacht und mit Chaikin geglättet.
4. **Brücken** – getrennte Teile werden über einen minimalen Spannbaum mit den kürzesten Geraden verbunden (Anschluss auch mitten auf einer Linie).
5. **Eulerweg** – ungerade Knoten werden über kürzeste Wege (Dijkstra) gepaart, Paarung greedy plus 2-opt; diese Wege werden doppelt gefahren. Alternativ wird jede Linie doppelt gefahren (Redwork). Hierholzer liefert den durchgehenden Weg.
6. **Ausgabe** – SVG in Millimetern mit genau einem Pfad, optional mit gleichmäßiger Stichlänge.

## Parameter

| Bereich | Parameter |
| --- | --- |
| Bild erfassen | Arbeitsauflösung, Weichzeichnen, Schwellwert, Invertieren, Lücken schließen, Flecken entfernen |
| Linien finden | Mittellinie / Umriss, kurze Ästchen entfernen, Vereinfachen, Glätten |
| Verbinden | Brücken an/aus, minimal nachsticken / jede Linie doppelt, Ende am Startpunkt |
| Ausgabe | Breite in mm, Stichlänge in mm |

Die Vorschau markiert Rückwege orange und Brücken blau; „Stickweg abspielen“ zeigt die Reihenfolge der Nadel.

## Weiterverarbeitung für die Stickmaschine

SVG in Inkscape öffnen, mit der Erweiterung [Ink/Stitch](https://inkstitch.org/) als Laufstich (oder Dreifachstich) einstellen und als PES, DST, JEF usw. exportieren.
