# Personal OS · Kommandozentrale

Eine Oberfläche für den Tagesstart, die Aufgabenliste und ein Netz aus verknüpften Markdown-Notizen. In meinem lokalen System liegen die Inhalte in einfachen Textdateien. Für diese öffentliche Vorschau habe ich die Datenquelle durch fiktive Einträge im Arbeitsspeicher ersetzt.

**[Demo.html öffnen](Demo.html)** → auf GitHub „Download raw file“ wählen und die heruntergeladene Datei im Browser öffnen. Es werden weder ein Konto noch ein Server benötigt.

### Ein Rundgang

1. **Heute** – Eine Priorität abhaken und die Fortschrittsringe beobachten.
2. **Projekte** – Den Stadtatlas auswählen und die Projektseite öffnen.
3. **Gehirn** – Einen Knoten anklicken und einer Verbindung folgen. Die Positionen berechnet die Oberfläche aus den Beziehungen zwischen den Notizen.
4. **Aufgaben** – Einen Eintrag hinzufügen und über die Navigation zurück zur Tagesübersicht wechseln.

### Was im Code steckt

Die HTML-, CSS- und JavaScript-Oberfläche stammt aus der Kommandozentrale. Sie enthält die animierten Ansichten, die Themenauswahl und den Markdown-Renderer. In der Demo ersetzt ein kleiner Adapter die Serveranfragen. Aufgaben und Eingang lassen sich ausprobieren. Ein Neuladen stellt den Ausgangszustand wieder her.

Chat und KI-Routinen sind als Vorschau sichtbar und abgeschaltet. Die Demo liest keine lokalen Dateien. Sie enthält weder den privaten Notizbestand noch eine KI-Anbindung. Die Oberfläche und die öffentliche Fassung entstanden mit KI-Unterstützung.
