# Changelog

## 0.2.13 (23.12.2026)

- Behoben: Bist du vom Desktop zurück ins Spiel gewechselt, fehlte die Einblendung mit den Spielwerten. Sie kam nur beim ersten Betreten eines Spiels, jetzt kommt sie bei jedem Wechsel, bei dem sich DPI oder Hz ändern. (Fix)
- Geändert: In der Einblendung steht „Desktop“ bzw. „Vollbild“ jetzt ganz oben, darunter der Name der Maus, dann DPI und Hz.
- Geändert: DPI und Hz stehen mittig, und der farbige Balken am linken Rand ist breiter.

## 0.2.10 (01.12.2026)

- Behoben: Auf manchen Rechnern stockte die Maus und im Headset piepte es. Fand Mausi keine Maus oder blieb ein Empfänger ohne Maus, suchte es alle 30 Sekunden und bei jedem An- oder Abstecken neu und fragte dabei *alle* Logitech-Geräte ab, auch Headsets. Jetzt fragt Mausi nur Geräte ab, die Windows als Maus führt, sucht höchstens alle 10 Sekunden und wartet nach jeder vergeblichen Suche länger (bis 16 Minuten).
- Neu: Autoupdate. Mausi sieht einmal am Tag auf GitHub nach einer neuen Version, lädt sie und prüft die Prüfsumme. Installiert wird erst, wenn kein Spiel läuft und eine Minute lang niemand Maus oder Tastatur benutzt; danach zeigt Mausi kurz, was neu ist. Unter „Einstellungen“ gibt es „Nach Update suchen“ und den Haken „Autoupdate“ zum Abschalten. Einmalig: 0.2.10 muss noch von Hand geladen werden, ab dann geht es von selbst.

## 0.2.9 (23.11.2026)

- Behoben: Nach einem Klick auf einen DPI- oder Hz-Wert im Traymenü reagierten Maus und Tastatur nicht mehr, bis der PC ausgeschaltet wurde. Mausi stellte die Maus ein, während das Menü noch offen war. Das Menü hält Maus und Tastatur fest, und hing die Maus kurz, war das ganze System blockiert. Jetzt schließt sich das Menü erst, dann stellt Mausi den Wert ein. Schalter und Vollbild-Werte (ohne laufendes Spiel) bleiben wie bisher bei offenem Menü klickbar.
- Geändert: Traymenü und alle Untermenüs gehen nach oben und zur Bildschirmmitte hin auf, nicht mehr seitlich oder nach unten. Im dunklen Design steht der Untermenü-Pfeil auf der Seite, zu der das Untermenü aufgeht. Mit der Tastatur geöffnete Untermenüs legt weiter Windows hin.
- Geändert: Das Traymenü ist schmaler. Die Maus steht in zwei Zeilen: Name und Akku, darunter DPI und Hz. „Hz messen“ und „Mäuse neu suchen“ liegen jetzt unter „Einstellungen“. „Hz messen“ schaltet sich im offenen Menü ein und aus, das Menü bleibt dabei offen. „Vollbild (Spiel)“ heißt jetzt „Vollbild“.

## 0.2.8 (23.11.2026)

- Behoben: RGB-Beleuchtung anderer Geräte blitzte gelegentlich auf, z. B. die Gehäuselüfter am ASRock-Polychrome-Controller, die kurz weiß wurden. Bei jeder Suche nach Mäusen (alle 30 s, solange ein Empfänger ohne Maus steckt, und bei jedem An- oder Abstecken) las Mausi Name und Seriennummer *aller* HID-Geräte aus. Daran verschluckt sich so ein Controller ab und zu. Jetzt liest Mausi nur noch Logitech-Geräte und die Geräte aus, die Windows als Maus führt. Gemessen: alte Version 9 Blitze bei 106 Abfragen, neue Version 0 bei rund 240.

## 0.2.7 (12.11.2026)

- Behoben: Im Spiel kam beim Umschalten der DPI-Stufe an der G400s oft keine Einblendung, dafür kam sie manchmal einfach so. Die Suche nach Mäusen (alle 30 s, solange ein Empfänger ohne Maus steckt) konnte die G400s nicht öffnen, weil WinUSB nur einen Zugriff zulässt und Mausi sie schon offen hält. Dadurch fiel die G400s jedes Mal aus der Liste und kam bei der nächsten Suche neu dazu. Jetzt bleibt sie, solange sie antwortet.
- Geändert: Beim Wechsel zwischen Desktop und Spiel kommt die Einblendung nur noch, wenn sich DPI oder Hz dabei wirklich ändern. Beim Betreten kommt sie nur einmal pro Spiel, nicht bei jedem Alt-Tab oder Overlay, das kurz den Fokus nimmt.

## 0.2.6 (12.11.2026)

- Behoben: Die Einblendung beim Umschalten der DPI-Stufe an der G400s kam oft verspätet oder gar nicht. Mausi fragte vorher alle Mäuse neu ab, eine schlafende Funkmaus hielt das sekundenlang auf. Jetzt blendet Mausi sofort ein.
- Neu (Fehlersuche): Mit `MAUS_DEBUG=1` schreibt der Tray jede G400s-Abfrage nach `%LOCALAPPDATA%\Mausi\g400s.txt`.

## 0.2.5 (12.11.2026)

- Geändert: Die G400s-Abfrage wartet jetzt schlafend auf die Antwort der Maus statt aktiv; das spart gut die Hälfte der CPU-Zeit. Mausi sieht alle 0,5 statt 0,3 Sekunden nach. `MAUS_G4_MS` ändert den Takt.
- Neu (Fehlersuche): `maus winusb lauschen [treiber]` zeigt 45 Sekunden lang, was die G400s von selbst meldet. Mausi muss dafür beendet sein.

## 0.2.4 (12.11.2026)

- Neu: Schaltest du an der G400s die DPI-Stufe mit der Taste um, erscheint die Einblendung am rechten Rand. Mausi sieht dafür alle 0,3 Sekunden die Stufe nach.

## 0.2.3 (12.11.2026)

- Neu: Die DPI der G400s lassen sich setzen. Dafür richtet Mausi den Windows-eigenen Treiber WinUSB an der Einstell-Schnittstelle der Maus ein; im Menü unter Desktop „DPI einstellbar machen …“ oder per `maus winusb ein`, rückgängig mit `maus winusb aus`.
- Neu: Die Hz der G400s gehen über WinUSB weiter wie bisher.
- Geändert: Bei der G400s zeigt das DPI-Menü nur ihre festen Stufen 400, 800, 2000 und 4000; „Eigener Wert …“ entfällt dort.

## 0.2.2 (12.11.2026)

- Geändert: Die Hz-Messung steht nur noch einmal im Menü, ganz oben als „Hz messen“ und nicht mehr in jedem Untermenü. Sie ist standardmäßig aus. Ein Klick schaltet sie ein, das Menü bleibt dabei offen. Gemessen wird jede Maus; angezeigt werden die Rate und der Name der Maus, die gerade bewegt wird. Beim nächsten Öffnen ist die Messung wieder aus.
- Geändert: Im Menü heißt „Abfragerate“ jetzt „Hz“.
- Entfernt: Die Untermenüs „… – nur messen“ für Mäuse, die Mausi nicht einstellen kann. Diese Mäuse misst jetzt die Zeile „Hz messen“.
- Entfernt: Das Tray-Symbol „Mausi mit Ohren“. War es fest gewählt, gilt wieder „Automatisch“.

## 0.2.1 (12.11.2026)

- Neu: Der Tooltip über dem Tray-Symbol zeigt in der ersten Zeile die Version (z. B. „Mausi 0.2.1“).
- Geändert: Die Einstellungen liegen jetzt unter `%LOCALAPPDATA%\Mausi` statt `%LOCALAPPDATA%\maus`. Der alte Ordner wird beim ersten Start übernommen. Als Programmordner empfiehlt das README jetzt `%LOCALAPPDATA%\Programs\Mausi`.
- Verbessert: Wird `Mausi.exe` verschoben, zeigen Autostart und Startmenü-Verknüpfung beim nächsten Start von selbst auf den neuen Ort.

## 0.2.0 (12.11.2026)

- Neu: Überarbeitete Icons. Das Tray-Symbol folgt der Windows-Taskleiste: Auf dunkler Taskleiste ist es cyan, auf heller schwarz, ohne erreichbare Maus hellgrau. Es passt sich der Bildschirmskalierung an. Das Programm-Icon (Startmenü, Fenster) ist hellgrau.
- Neu: Menüpunkt „Tray-Symbol“. Dort lässt sich das Symbol fest wählen, Standard ist „Automatisch“.
- Neu: Mehrere Mäuse. Jede einstellbare Maus bekommt im Tray-Menü ein eigenes Untermenü mit Live-Messung, Desktop- und Vollbild-Werten. Mäuse, die Mausi nicht einstellen kann, erscheinen mit eigener Hz-Messung. Bei nur einer Maus bleibt das Menü wie bisher.
- Neu: Mausi sucht Mäuse im Hintergrund und erneut, wenn ein Gerät angesteckt oder abgezogen wird. Der Kommandozeilenbefehl `maus geraete` listet alle gefundenen Mäuse.
- Behoben: Leere Menüeinträge und ein winziges leeres Untermenü, wenn während des Öffnens erneut auf das Tray-Symbol geklickt wurde.
- Neu: Logitech G400s. Mausi stellt ihre Abfragerate ein (125, 250, 500, 1000 Hz) und zeigt die DPI-Stufe an. Die DPI lassen sich bei ihr nur mit den Tasten an der Maus umschalten, weil Windows den nötigen USB-Befehl nicht durchlässt.
- Behoben: Eine schlafende Funkmaus am Empfänger wurde oft nicht gefunden, weil sie erst nach etwa einer Sekunde antwortet. Die Suche pingt jetzt alle Empfänger-Plätze zugleich an und dauert 2–4 s statt bis zu 14 s.
- Behoben: Die Live-Messung zählte alle Mäuse zusammen, jetzt misst sie jede Maus einzeln.
- Behoben: Schlief die Funkmaus beim Start von Mausi zu tief, fehlte sie, solange eine andere Maus angeschlossen war. Mausi sucht jetzt alle 30 s weiter, solange ein Empfänger ohne Maus da ist.
- Verbessert: Das Tray-Menü öffnet sofort. Mausi merkt sich die Werte der Mäuse und liest beim Öffnen nur die DPI kurz nach.
- Neu: Wird die DPI an der Maus umgeschaltet (z. B. DPI-Tasten der G400s), zeigt das offene Menü den neuen Wert innerhalb einer halben Sekunde.
- Verbessert: Das offene Menü flackert nicht mehr. Neu gezeichnet werden nur Zeilen, die sich ändern. Die gemessene Rate wird auf die übliche Stufe gerundet (z. B. 1000 Hz statt 996–1003 Hz).
- Behoben: „Maus meldet Fehler 2“ beim Ändern der Abfragerate. Die Maus meldet im Onboard-Modus auch Code 2, Mausi schaltet jetzt auch dann auf Host-Modus um.

## 0.1.1 (08.11.2026)

- Neu: Haken „Im Startmenü anzeigen“ im Tray-Menü. Er legt die Verknüpfung im Startmenü an oder entfernt sie.

## 0.1.0 (08.11.2026)

- Erste Veröffentlichung: DPI und Abfragerate von Logitech-Mäusen ohne G HUB.
