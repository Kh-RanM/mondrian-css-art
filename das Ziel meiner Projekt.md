# Mondrian-Projekt
In diesem Projekt habe ich das Gemälde „Composition A“ von
Piet Mondrian mit HTML und CSS nachgebaut.


### Ziel:
Mein Ziel war es, meine Kenntnisse in **CSS Grid und Flexbox** zu verbessern und neue Möglichkeiten für responsives Design
kennenzulernen:

- `min()`: flexible Breite mit einer Obergrenze
- `clamp()`: anpassbare Schriftgrößen innerhalb fester Grenzen
- `aspect-ratio`: festes Verhältnis zwischen Breite und Höhe

### Umsetzung
Zuerst habe ich die HTML-Struktur mit Überschrift, Werktitel und Jahreszahl erstellt. Danach habe ich ein Raster mit
**sieben Spalten und neun Zeilen** aufgebaut.

Mit `grid-column`, `grid-row` und `grid-area` habe ich die Position und Ausdehnung der Farbflächen festgelegt.
Ein schwarzer Hintergrund und **`gap`** bilden die schwarzen Linien zwischen den Flächen.

Mit Flexbox habe ich die Inhalte der Seite untereinander angeordnet und zentriert. Die Texte im Footer habe ich nebeneinander platziert. Zum Schluss habe ich meinen Namen
und einen Link zum Originalbild ergänzt.

### Herausforderung und Lösung
Die größte Herausforderung war das responsive Design.
Anfangs hatten die Spalten und Zeilen feste Größen in `px`.
Ich habe diese durch `fr` ersetzt, damit sich der verfügbare
Platz proportional verteilt. Zusätzlich habe ich mit `min()` eine flexible Gesamtbreite festgelegt und mit `aspect-ratio` das Seitenverhältnis beibehalten.

### Was ich gelernt habe
Ich habe gelernt, ein Layout mit Grid aufzubauen, Elemente mit Flexbox anzuordnen und feste sowie flexible Größen gezielt einzusetzen.