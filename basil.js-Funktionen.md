Auf dieser Seite sind alle basil.js-Funktionen gesammelt, die wir schon kennengelernt haben. Legt euch bitte auch ein Bookmark für die [Liste aller basil.js-Befehle](http://basiljs.ch/reference) an. Die untenstehenden Funktionen beinhalten auch gleichzeitig Links zu den Erklärungen in der basil.js-Referenz.

### Form
* [`b.rect(x, y, w, h)`](http://basiljs.ch/reference/#rect) // Zeichnet ein Rechteck.

* [`b.ellipse(x, y, w, h)`](http://basiljs.ch/reference/#ellipse) // Zeichnet eine Ellipse.

* [`b.line(x1, y1, x2, y2)`](http://basiljs.ch/reference/#line) // Zeichnet eine Linie.

* [`b.strokeWeight(weight)`](http://basiljs.ch/reference/#strokeWeight) // Legt eine neue Konturstärke fest.

### Farbe
* [`b.color(r, g, b)`](http://basiljs.ch/reference/#color) // Erzeugt eine Farbe mit den angegebenen RGB-Werten.

* [`b.fill(fillColor)`](http://basiljs.ch/reference/#fill) // Legt die angegebene Farbe als neue Füllfarbe fest.

* [`b.stroke(strokeColor)`](http://basiljs.ch/reference/#stroke) // Legt die angegebene Farbe als neue Konturfarbe fest.

* [`b.noFill()`](http://basiljs.ch/reference/#noFill) // Formen werden ohne Füllung gezeichnet.

### Text
* [`b.text(txt, x, y, w, h)`](http://basiljs.ch/reference/#text) // Erstellt einen Textrahmen mit dem angegebenen Text.

### Zufall
* [`b.random([low], [high])`](http://basiljs.ch/reference/#random) // Gibt eine zufällige Zahl zurück.

### Dokument
* [`b.clear(container)`](http://basiljs.ch/reference/#clear) // Leert den angegebenen Container (z.B. ein Dokument oder eine Seite).

* [`b.doc([doc])`](http://basiljs.ch/reference/#doc) // Gibt das aktuelle Dokument zurück, wenn kein Dokument in Klammern angegeben wird.

* [`b.width`](http://basiljs.ch/reference/#width) // Gibt die Breite der aktuellen Seite zurück. Achtung: Schreibweise ohne Klammern.

* [`b.height`](http://basiljs.ch/reference/#height) // Gibt die Höhe der aktuellen Seite zurück. Achtung: Schreibweise ohne Klammern.

### Einheiten
* [`b.units([units])`](http://basiljs.ch/reference/#units) // Stellt die Einheiten im Dokument auf die in Klammern angegebene Einheit um (z.B. `b.MM`, `b.PT`, `b.CM` usw.).

### Datum
* [`b.weekday()`](http://basiljs.ch/reference/#weekday) // Gibt den aktuellen Wochentag als String zurück.

### Konsole
* [`b.println(msg)`](http://basiljs.ch/reference/#println) // Schreibt den angegebenen Text in die Konsole im ExtendScript Toolkit.