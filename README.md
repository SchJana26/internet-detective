# Internet Detective

Eine kleine, browserbasierte Lernsimulation für die 7. Schulstufe. Die Schüler:innen rekonstruieren den Ablauf eines Webseitenaufrufs und untersuchen danach einen DNS-Ausfall.

## Auf GitHub veröffentlichen

1. Erstelle auf GitHub ein neues Repository.
2. Lade `index.html` und `README.md` in das Repository hoch (oder ziehe den Ordnerinhalt auf die GitHub-Seite).
3. Öffne im Repository **Settings → Pages**.
4. Wähle als Quelle **Deploy from a branch**, dann den Branch `main` und den Ordner `/ (root)`. Speichere.
5. Öffne nach dem Veröffentlichen die angezeigte GitHub-Pages-Adresse. Die Startseite ist `index.html`.

Es werden keine Bibliotheken, Konten, API-Schlüssel oder Server benötigt. Die Simulation führt keine echten DNS-Abfragen aus und kontaktiert keine externen Server.

## Lernablauf

- **Mission 1:** Browser, DNS-Server, IP-Adresse und Webserver auf eine Zeichenfläche ziehen und verbinden. Die richtigen Pfeile bleiben beim Prüfen erhalten; falsche werden entfernt. Eine eigene Erklärung in einem Textfeld ist freiwillig; zum Abschluss reichen die korrekt aufgebauten Verbindungen und die drei richtigen Verständnisantworten.
- **Mission 2:** Drei Störungen untersuchen. Pro Fall wählen die Schüler:innen Ursache, eine von fünf Erklärungen und beantworten eine fallbezogene Frage. Die Auswahlreihenfolge wird beim erneuten Besuch gemischt; die Position der richtigen Antwort ändert sich gegenüber dem letzten Besuch.
- **Abschluss:** Eine kurze Zusammenfassung der Rollen von DNS, IP-Adresse und HTTP.

## Bearbeiten

Die ganze Anwendung steckt in `index.html`. Du kannst den Text und die Gestaltung dort direkt ändern. GitHub Pages veröffentlicht die Änderungen nach dem Speichern im Repository.
