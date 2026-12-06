# Sonderschule — English Club

Eine deutschsprachige, offline-first Englisch-Lern-App für die Grundlagen der Klassen 5 bis 10. Das dunkle, responsive Interface läuft direkt im Browser; Lernstand, XP, Lernserie, gespeicherte Wörter und bereits verwendete Fragen bleiben lokal auf diesem Gerät gespeichert.

## Starten

`index.html` in einem aktuellen Browser öffnen. Es werden keine Pakete installiert. Für die PWA-Installation und Benachrichtigungen muss die App über HTTPS bereitgestellt werden (localhost ist zum Entwickeln ebenfalls sicher). Google Fonts verbessern die Darstellung, wenn eine Internetverbindung besteht; mit den System-Fallbacks funktioniert die App auch offline.

## PWA und Benachrichtigungen

Die App enthält Manifest, Icons und Service Worker für Installation und Offline-Nutzung. Auf iPhone und iPad muss man sie über Safari → Teilen → „Zum Home-Bildschirm“ hinzufügen und aus dem Home-Bildschirm öffnen. Web Push wird von iOS/iPadOS ab 16.4 für Home-Screen-Web-Apps unterstützt. Die Schaltfläche „Aktivieren“ fragt freiwillig die Mitteilungs-Erlaubnis an; danach sendet „Test senden“ sofort eine Beispiel-Mitteilung: **„Naim, du solltest weiterlernen.“**

Eine tägliche Erinnerung, die auch ankommt, wenn die App geschlossen ist, benötigt zusätzlich einen Push-Server, der die Geräte-Anmeldung speichert und Web-Push-Nachrichten zu gewünschten Zeiten versendet. Dieser Server ist noch nicht eingerichtet. Der Service Worker kann Push-Nachrichten anzeigen, sobald ein solcher Dienst angeschlossen wird.

## Kursinhalte

18 aufeinander aufbauende Lektionen behandeln Vorstellungen, Pronomen, Artikel, Simple Present, Fragen, Present Progressive, Simple Past, unregelmäßige Verben, Zukunft, Vergleiche, Modalverben, Present Perfect, First Conditional, Passiv, Past Progressive, Relativsätze, indirekte Rede sowie Schreiben und Lesestrategien.

Jede Lektion hat eine deutsche Regel-Erklärung, vier englische Beispielsätze mit Übersetzung, fünf Vokabeln und eine Übung mit zehn Fragen. Zum Bestehen sind mindestens acht richtige Antworten nötig. Der Fragenpool erstellt pro Thema viele unterschiedlich formulierte Aufgaben und merkt sich verbrauchte Fragen. Nach einem vollständigen Fragenzyklus startet ein neuer. Die Wortliste ist durchsuchbar und erlaubt, Wörter zu speichern.

## Lernplan

Für eine intensive Wiederholung der Grundlagen: täglich ein oder zwei Themen bearbeiten, Beispielsätze laut lesen, bei schwierigen Themen die Erklärung am Folgetag nochmals ansehen und Wörter regelmäßig wiederholen. 2–4 Wochen sind ein ambitionierter Übungszeitraum und kein Versprechen auf vollständige Sprachbeherrschung; Wiederholung und eigenes Sprechen bleiben wichtig.

## Datenschutz

Der Lernstand wird im `localStorage` dieses Browsers abgelegt. Es gibt kein Konto und keinen Server-Sync. Der Browser-Speicher kann über die Website-Daten des Browsers zurückgesetzt werden.
