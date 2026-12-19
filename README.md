# singleline

Webapp, die ein Schwarzweiß-Bild (JPG, PNG oder SVG) in **eine einzige durchgehende Linie ohne Absetzen** umwandelt und als SVG ausgibt – gedacht für Stickmaschinen, Plotter oder Lasergravur.

Alles läuft lokal im Browser, es gibt keinen Server und keine Abhängigkeiten. Einfach `index.html` öffnen (oder per GitHub Pages ausliefern).

## Ablauf

1. **Schwarzweiß** – Bild auf Arbeitsauflösung skalieren, weichzeichnen, per Schwellwert binarisieren (Schwellwert wird beim Laden automatisch nach Otsu gesetzt), Lücken schließen (morphologisches Closing), kleine Flecken entfernen.
2. **Skelett** – Zhang-Suen-Ausdünnung auf eine 1 px breite Mittellinie, alternativ auf den Umriss gefüllter Flächen.
3. **Graph** – Endpunkte und Kreuzungen werden Knoten, die Striche dazwischen Kanten. Kurze Stummel werden entfernt. Kreuzungen, die beim Ausdünnen in zwei nahe Gabelungen zerfallen, werden wieder zu einem Knoten zusammengefasst. Flache Kreuzungen, bei denen zwei Stränge ein längeres Stück übereinanderlaufen, werden an ihrer Form („>-<“: an beiden Enden zeigen die übrigen Äste vom Verbindungsstück weg) erkannt; die Stränge laufen dann gerade durch die Kreuzungsmitte, und die Feinanpassung lässt diesen Bereich aus.
4. **Brücken** – getrennte Teile werden über einen minimalen Spannbaum mit den kürzesten Geraden verbunden (Anschluss auch mitten auf einer Linie).
5. **Eulerweg** – ungerade Knoten werden über kürzeste Wege (Dijkstra) gepaart, Paarung greedy plus 2-opt; diese Wege werden doppelt gefahren. Alternativ wird jede Linie doppelt gefahren (Redwork). Danach werden an jedem Knoten die Kantenenden so gepaart, dass der Weg möglichst geradeaus weiterläuft (minimale Richtungsänderung). Die so entstehenden Teilschleifen werden an den Knoten mit den geringsten Zusatzkosten zu einem einzigen Weg verschmolzen. So werden Schlaufen abgefahren statt vor und zurück zu springen.
6. **Glätten** – der fertige Weg wird als Ganzes entlang der Linie mit einem Gauß-Filter geglättet (Endpunkte und Kehrtwenden bleiben fest). Das entfernt die Treppenstufen aus dem Pixelraster, auch bei kleinen, hochskalierten Bildern.
7. **Iterative Feinanpassung** – eine aktive Kontur: In jedem Durchgang wird jeder Punkt quer zur Laufrichtung zur Mitte des gezeichneten Strichs gezogen (dunkelgewichteter Schwerpunkt im Helligkeitsprofil), danach glättet ein Laplace-Schritt die Linie. Stellen, an denen das Profil eine Kreuzung oder Fläche trifft, werden ausgelassen. So bekommen kleine Schlaufen, die beim Ausdünnen und Glätten geschrumpft sind, wieder ihre Form. Die Abweichung (95. Perzentil) wird je Durchgang angezeigt.
8. **Ausgabe** – SVG in Millimetern mit genau einem Pfad: mit Douglas-Peucker vereinfacht und als Bézier-Kurven (Catmull-Rom) oder als Polylinie mit gleichmäßiger Stichlänge.

## Parameter

| Bereich | Parameter |
| --- | --- |
| Bild erfassen | Arbeitsauflösung, Weichzeichnen, Schwellwert, Invertieren, Lücken schließen, Flecken entfernen |
| Linien finden | Mittellinie / Umriss, kurze Ästchen entfernen, Kreuzungen zusammenfassen, Glätten, Vereinfachen |
| An Vorlage anpassen | Durchgänge, Anziehung zur Vorlage, Steifigkeit, Linie vor der Anpassung zeigen |
| Verbinden | Brücken an/aus, minimal nachsticken / jede Linie doppelt, Ende am Startpunkt |
| Ausgabe | Bézier-Kurven an/aus, Breite in mm, Stichlänge in mm |

Die Vorschau markiert Rückwege orange und Brücken blau; „Stickweg abspielen“ zeigt die Reihenfolge der Nadel.

## Weiterverarbeitung für die Stickmaschine

SVG in Inkscape öffnen, mit der Erweiterung [Ink/Stitch](https://inkstitch.org/) als Laufstich (oder Dreifachstich) einstellen und als PES, DST, JEF usw. exportieren.
