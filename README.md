# Dialed In – Brühprotokoll (Prototyp)

Handyoptimierte Web-App, um jede Filterkaffee-Brühung zu dokumentieren und pro Brühung gezielt eine Variable zu verändern. Referenzgerät ist das iPhone 17. Jeder Schritt passt ohne Scrollen in den Bildschirm, die Bedienung klappt mit einer Hand.

Die Oberfläche ist auf Englisch.

## Ablauf
Die Schritte liegen untereinander. Vorwärts geht es über den Hauptknopf unten, zurück per Wischen nach unten am oberen Rand oder über den Pfeil oben.

0. **Start („Dialed in“):** Oben läuft eine kleine Animation, ein handgezeichneter V60, aus dem Kaffee tropft. Darunter liegen die Kacheln: „New Bean“ für eine neue Bohne und die bisherigen Bohnen in Korall mit weißer Schrift, zuletzt genutzte zuerst. Alle Kacheln erscheinen gleichzeitig und ohne Verzögerung, weil sie direkt aus dem lokalen Speicher kommen; die Rezepte laden parallel im Hintergrund. „New Bean“ steht allein zentriert in der ersten Reihe. Die Bohnen folgen darunter: bis zu 3 zentriert, ab der vierten wird ein 3er-Grid von links aufgefüllt. Protokolle gehören immer zu einer Bohne.
   - Langes Drücken auf eine Bohnen-Kachel startet den Bearbeiten-Modus wie auf dem iPhone-Homescreen: Die Bohnen wackeln und zeigen oben links ein X. Das X löscht die Bohne samt ihren Brühungen (mit Rückfrage). Ein Tipp außerhalb der Bohnen-Kacheln beendet den Modus.
1. **Setup:** Ein Tippen auf eine bestehende Bohne öffnet direkt das Setup, vorbefüllt mit der letzten Brühung dieser Bohne. Unter dem Bohnennamen stehen die Werte als Karte, ein Antippen öffnet ein Bottom Sheet.
   - Brewer wählst du über 4 Kacheln in einer Reihe, jede mit einer handgezeichneten Illustration (V60, V60 auf dem Switch, AeroPress, Siebträgermaschine) und dem Namen klein am unteren Rand. Rezept und Paper wählst du ebenfalls über Kacheln. Paper merkt sich früher genutzte Werte.
   - Dose, Ratio (mit Wassermenge), Grind size und Temperature stellst du mit runden +/−-Steppern ein. Neben der großen Zahl steht die Einheit (g, °C); Ratio erscheint als „1:X“, und der Stepper ändert nur die Zahl hinter dem Doppelpunkt. Eine neue Brühung startet bei allen Brühmethoden und Rezepten mit 93 °C und Grind size 1 Klick. Ein Rezeptwechsel ändert Dose und Ratio, die Temperatur bleibt.
   - Grind size wahlweise in **Clicks** (1–100) oder als **Number** (0–30 in 0,1er-Schritten). Die Einheit wird mit jeder Brühung gespeichert.
   - Das Rezept füllt die Werte vor und zeigt eine Mahlgrad-Empfehlung.
   - Bei einer bestehenden Bohne steht unter der Karte „Last brewed on 7 December. Overall rating: X/5“. Ältere Bewertungen auf der 10er-Skala werden dafür halbiert (7/10 → 3.5/5). Jeder geänderte Wert ist markiert, und statt dieser Zeile steht dann jede Änderung in einer eigenen Zeile. Bei mehr als einer Änderung kommt der Hinweis „Change only one variable per brew.“
   - Ebenfalls nur bei einer bestehenden Bohne: „Show brew diary“ klappt das Tagebuch mit allen Brühungen auf (langes Drücken auf einen Eintrag kopiert ihn als Text), und über das Mülleimer-Icon rechts neben dem Bohnennamen löschst du die Bohne (mit Rückfrage).
   - „Let's brew!“ führt zum Timer.
2. **Timer:** Oben stehen die Zeit und die aktuelle Anweisung (z. B. „Pour to 150 g“, darunter der Hinweis; alle Texte stehen wörtlich in der Rezeptdatei) mit Fortschrittsbalken, im unteren Drittel die Liste „Steps“.
   - Beim Schrittwechsel ertönt ein weicher Gong, das Handy vibriert und die Anweisung pulsiert kurz.
   - Unter dem letzten Schritt steht die Abschlusszeile des Rezepts, z. B. „Let drain (~3:30)“.
   - Wer vor dem Ablaufen stoppt, wird gefragt, ob wirklich gestoppt werden soll.
3. **Result:** Erfasst werden die Gesamtbrühzeit (vorausgefüllt und editierbar, z. B. „330“ wird zu 3:30), Overall (1–5 in 0,25er-Schritten) sowie Acidity, Sweetness, Bitterness und Body (1–5) per Slider. Ältere Einträge mit Overall auf der 10er-Skala bleiben unverändert und werden als „x/10“ angezeigt. Über „Add notes“ lässt sich optional eine Notiz ergänzen. Beim Wiederholen sind die Werte der letzten Brühung vorbelegt.
   - Weicht die Gesamtbrühzeit um mehr als 10 % von der Rezeptzeit ab, steht unter „Total brew time“ z. B. „19% longer than the recipe (3:30).“ Die Erklärung (was das bedeutet und was zu tun ist) folgt im Schritt „Next brew“.
   - Darunter fragt „What should be better next time?“ optional nach genau einem Ziel als Chip: *Less sour, Less bitter, Sweeter, More body, Lighter body, Happy as is*. Nochmal tippen hebt die Auswahl auf.
4. **Next brew (Vorschlag):** Nur wenn ein Ziel außer „Happy as is“ gewählt wurde. Die App schlägt genau eine Änderung um genau einen Stepper-Schritt vor, z. B. „Grind size: 18 clicks → 17 clicks“, mit kurzem Grund. „Apply next time“ nimmt den Vorschlag an, „No thanks“ verwirft ihn; beides führt zur Startseite.
   - Regeln (1. Wahl, sonst 2. Wahl): Less sour → Grind finer, sonst Temp +1 °C. Less bitter → Grind coarser, sonst Temp −1 °C. Sweeter → wie Less sour, wenn Acidity ≥ Bitterness, sonst wie Less bitter. More body → Ratio −1 (Espresso −0,1), sonst Grind finer. Lighter body → Ratio +1 (Espresso +0,1), sonst Grind coarser.
   - Schrittweiten: Mahlgrad 1 Klick bzw. 0,1 bei „Number“ (höhere Zahl = gröber), Temperatur 1 °C (max. 100 °C), Ratio 1 (Espresso 0,1).
   - **Zeit hat Vorrang:** Weicht die Brühzeit um mehr als 10 % ab, schlägt die App zuerst den Mahlgrad Richtung Rezeptzeit vor (zu schnell → feiner, zu langsam → gröber), auch ohne gewähltes Ziel. Die Erklärung sagt, was die Zeit bedeutet: zu schnell heißt meist zu wenig extrahiert (sauer, dünn), zu langsam meist zu viel (bitter, trocken). Bei „Happy as is“ gibt es nur die Erklärung, keinen Vorschlag.
   - Die 2. Wahl kommt, wenn die 1. an eine Grenze stößt, oder wenn direkt nach einem angenommenen Vorschlag dasselbe Ziel wieder gewählt wird und Overall nicht gestiegen ist. Ist gar kein Schritt möglich, steht dort „No suggestion“.
   - Beim nächsten Brew derselben Bohne ist ein angenommener Vorschlag im Setup schon eingesetzt: der Chip ist markiert („· suggested“), und unter der Karte steht „Suggested (less sour): …“. Wird der Wert zurückgedreht oder Brewer, Rezept bzw. Mahlgrad-Einheit gewechselt, verfällt die Markierung.
   - Gespeichert wird pro Brühung `result.goal`, `suggestion` (`field`, `from`, `to`, `accepted`) und in der Folgebrühung `appliedSuggestion` (`kept`: Vorschlag beibehalten ja/nein). Das Tagebuch zeigt Ziel und Vorschlag.

## Rezepte
Jedes Rezept ist eine eigene Markdown-Datei in `recipes/`. Die App lädt beim Start alle Dateien, die in `recipes/index.md` stehen. Aktuell gibt es für den V60:
- Tetsu Kasuya 4:6
- James Hoffmann (Ultimate V60)
- Double Bloom

Wie man ein Rezept anpasst oder neu anlegt (Vorlage: `recipes/_template.md`), steht in [`recipes/README.md`](recipes/README.md). Eine fehlerhafte Rezeptdatei wird übersprungen, und die Startseite nennt Datei und Grund.

## Daten
- Alle Brühungen liegen ausschließlich im `localStorage` des Browsers auf dem Gerät. Es gibt keinen Server, keine Cloud und kein Tracking.
- Browserdaten löschen entfernt auch die Brühungen.
- Export und Import als Datei sind im Code vorhanden, aber vorerst auskommentiert. Damit gibt es im Moment kein Backup und kein Teilen. Zum Reaktivieren die Kommentare in `index.html` und `app.js` entfernen.

## Technik
- Reines HTML + JavaScript (`index.html`, `app.js`), kein Build, keine Abhängigkeiten.
- UI-Elemente sind als feste Klassen in `index.html` definiert (Block „UI-Elemente (Standard)“): `.btn-primary`, `.btn-secondary`, `.btn-text`, `.page-title`, `.h1`, `.h2`, `.h3`, `.text`, `.text-light`, `.caption`. Farben, Radius und Höhe der Buttons stehen als Variablen in `:root`. Neue Elemente nutzen nur diese Klassen.
- Läuft statisch, z. B. über GitHub Pages.
- Homescreen-Icon und Favicon: `apple-touch-icon.png`, `favicon.svg`, `favicon-32.png`.

## Lokal starten
`python3 -m http.server` im Ordner ausführen und `http://localhost:8000` öffnen. Direkt als Datei geöffnet kann der Browser die Rezeptdateien nicht laden.
