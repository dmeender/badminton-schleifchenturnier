# Badminton-Schleifchenturnier

Offline nutzbare Turnierleitung für wechselnde Badminton-Doppel. Die gesamte Anwendung steckt in einer einzigen HTML-Datei.

## Starten

`index.html` auf einem Handy oder Laptop in einem Browser öffnen. Ein Webserver, eine Installation und eine Internetverbindung sind nicht erforderlich.

## Kurzanleitung

1. Unter **Vorbereitung → Turnier festlegen** Namen und Felderzahl eingeben. **Pausen als Freilos werten** ist standardmäßig aktiv und kann bis zum ersten Rundenabschluss ausgeschaltet werden. Mit aktiver Option erhält jede pausierende Person beim Abschluss der Runde ein Schleifchen.
2. Unter **Teilnehmende eintragen** Namen und Spielstärken erfassen. Ohne Auswahl gilt „Mittel“. Bei langen Listen zeigt **Alle Teilnehmenden anzeigen** sämtliche Namen.
3. Optional Rundenzeit, Beamer-Flyer und Nachrichtenlaufband einrichten.
4. Runde auslosen, die Uhr manuell starten, für jedes Feld den Sieger eintragen und die Runde abschließen. Erst dann werden Freilose gewertet. Eine abgebrochene Runde vergibt keine Freilose.
5. Nach jeder Runde **Backup sichern**. Ein Backup lässt sich unter **Vorbereitung → Daten & Sicherung → Backup importieren** wiederherstellen.

Die [Karteikarte im Querformat](karteikarte-schleifchenturnier.png) fasst diese Schritte mit QR-Code zur Turnierseite zusammen.

## Funktionen

- Teilnehmende einzeln erfassen und ihre Spielstärke einschätzen
- Vorbereitung in drei einzeln aufklappbaren Schritten durchgehen; nach Turnierangaben und Teilnehmerliste jeweils bewusst zum nächsten Schritt wechseln
- In der Vorbereitung zunächst die zehn zuletzt eingetragenen Teilnehmenden anzeigen; der Knopf „Alle Teilnehmenden anzeigen“ steht über der Liste. Nach dem Hinzufügen wird ein aktiver Suchfilter geleert. Suche und Bearbeitung erfassen weiterhin die gesamte Liste.
- Auf Handys über die feste Navigation unten zwischen den Bereichen wechseln; Backup oben sichern
- Anzahl der Felder einstellen
- Anzahl der Felder zwischen Runden ändern; während einer offenen Runde bleibt sie gesperrt
- Doppel und Pausen für jede Runde auslosen
- In „Vorbereitung → Turnier festlegen“ die standardmäßig aktive Option „Pausen als Freilos werten“ bei Bedarf ausschalten. Bei aktiver Option erhält jede pausierende Person erst beim Rundenabschluss ein Schleifchen; die Rangliste trennt Siege und Freilose. Nach der ersten abgeschlossenen Runde ist die Option gesperrt. Ältere abgeschlossene Runden ohne gespeicherte Freilos-Wertung werden nicht rückwirkend verändert.
- Ab Runde 3 auf Wunsch bisherige Siege pro gespieltem Spiel für ausgeglichenere Doppel berücksichtigen
- Personen in der aktuellen Aufstellung tauschen; nach Rundenstart werden dabei Ergebnisse gelöscht und die Zeit neu gestartet
- Noch offene Spiele in der aktuellen Runde anzeigen; Sieger erfassen, eine versehentliche Eingabe kurz rückgängig machen und Ergebnisse später korrigieren
- Eine offene Runde nach Bestätigung abbrechen; abgeschlossene Runden bleiben erhalten
- Nach der ersten Auslosung Personen über **Vorbereitung → Teilnehmende → Ausscheiden** aus künftigen Auslosungen nehmen und bei Bedarf reaktivieren. Vor dem Rundenstart wird die Aufstellung mit den verbleibenden Personen neu ausgelost; während einer laufenden Runde wird ein noch offenes Spiel der Person als Aufgabe gewertet. Bereits erfasste Ergebnisse bleiben bestehen.
- Ein einzelnes laufendes Spiel über **Aufgabe dieses Spiels erfassen** auf der Feldkarte beenden. Das gegnerische Doppel erhält die Schleifchen; die restliche Runde läuft weiter. Die Aufgabe erscheint im Verlauf und kann über die Ergebniswahl korrigiert werden.
- Rundenzeit nach der Auslosung manuell starten, pausieren und fortsetzen; Pausenzeit zählt weder für die Runde noch für einzelne Spiele
- Optionaler Zeitmodus mit 8 Minuten Standard und eigener Dauer je Runde; Countdown gilt für alle Felder, stoppt bei null und lässt sich verlängern
- Bei Zeitablauf bleiben Ergebnisse manuell erfassbar; Hallenansicht zeigt „Zeit abgelaufen“ und kann nach Aktivierung einen Signalton ausgeben
- Hallenansicht in einem zweiten Tab öffnen, auf einen großen Monitor ziehen und dort in Vollbild schalten; Status vor dem Start und bei Pause als Band über sichtbaren Feldern zeigen; fehlende Runde und Zeitablauf groß einblenden
- Auf dem Beamer zwischen Flyer, Spielplan und Rangliste wechseln; der Ranglistenknopf öffnet bei Bedarf den Hallen-Tab, zeigt zehn Personen pro Seite und berücksichtigt nur abgeschlossene Runden
- In der Hallenansicht bleibt Vollbild direkt erreichbar; Anzeigewechsel, Signalton, Backup und Schließen liegen im Menü „Weitere Optionen“
- Beamer-Flyer vor der ersten Auslosung und zwischen Runden anzeigen; optional ein PNG-, JPG- oder WebP-Bild bis 1,5 MB wählen und zwischen Flyer und Spielplan überblenden
- Unter „Vorbereitung → Daten & Sicherung“ ein offline eingebautes Demo-Turnier mit 50 benannten Personen und 12 Feldern laden; vor dem Ersetzen des aktuellen Stands kann ein Backup gesichert werden
- In der Vorbereitung bis zu acht kurze Nachrichten für ein zuschaltbares Laufband der Hallenansicht speichern; das Band erscheint über Flyer, Spielplan und Rangliste und wird im Backup mitgesichert
- Beamer-Flyer und Nachrichtenlaufband in Schritt 1 bei Bedarf aufklappen; die geschlossenen Zeilen zeigen Bild- und Nachrichtenstatus
- Ohne Flyerbild zeigt die Hallenansicht zwei stilisierte Schläger und einen Federball mit wechselnden Flugbahnen. Eine Klapptafel unter dem Spielfeld zeigt Namen, laufende Punkte, gewonnene Sätze und bisherige Satzergebnisse. Zwei zufällige Teilnehmende spielen dekorativ, bis eine Person zwei Sätze gewonnen hat: 21 Punkte, ab 20:20 zwei Punkte Vorsprung, bei 29:29 entscheidet Punkt 30. Nach zufällig 4 bis 9 Schlägen wird ein Punkt gezählt. Das Spiel beeinflusst das Turnier nicht. Bei reduzierter Bewegung bleibt die Grafik stehen.
- Auf GitHub Pages halten sich zwei Tabs im selben Browser auf demselben Gerät automatisch aktuell; mehrere Leitungstabs werden gewarnt und veraltete Änderungen beim Speichern abgefangen
- Schleifchen und Rangliste automatisch berechnen; Gesamtspielzeit und Durchschnitt je Person auswerten
- Im Reiter Spieler eine Person suchen und ihren Rundenverlauf mit Partnern, Gegnern, Ergebnissen, Pausen und Spielzeiten ansehen
- Turnierstand lokal speichern, letzte erfolgreiche Speicherzeit anzeigen sowie als JSON-Backup exportieren und importieren
- Rangliste und Turnierverlauf drucken oder als PDF sichern

## Datensicherung

Der Browser speichert den Turnierstand lokal auf dem jeweiligen Gerät. Über **Backup sichern** in der oberen Leiste kann die Turnierleitung jederzeit eine JSON-Datei herunterladen, auch während einer laufenden Runde. Die Hallenansicht bietet denselben Knopf. Das Backup enthält auch bereits eingetragene Ergebnisse der aktuellen Runde, deren manuell gesetzte Startzeit und das ausgewählte Flyerbild. Die Datei kann über **Vorbereitung → Daten & Sicherung → Backup importieren** wieder geladen werden.

## Dateien

- `index.html` – vollständige Anwendung ohne externe Abhängigkeiten
