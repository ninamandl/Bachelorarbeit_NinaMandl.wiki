Welcome to the Bachelorarbeit_NinaMandl wiki!


- Zur Programmierung des Protoyps wurde Visual Studio Code verwendet, es empfiehlt sich daher ebenfalls VS Code zu nutzen und die entsprechenden Flutter und Dart Erweiterungen zu installieren.
- Die .dart Dateien befindet sich im Ordner lib, über das main.dart File kann das Programm gestartet werden.
- Zum Wechsel zwischen Dark und Light Mode in main.dart line 43 / 44 anpassen. (aktuell wird der Light Mode gestartet, um den Dark Mode zu starten in Line 43 "//" entfernen und Line 44 mit "//" auskommentieren)

--------------------------------------------------

- Terminal 1 öffnen
- “serve .” → IP Adresse rausfinden
- IP Adresse in dark und light anpassen (Line 41) → speichern
- IP Adresse in build/web/server/server/index.js Datei anpassen (Line 5) → speichern
- flutter build web
- Terminal 2 öffnen
- cd … /build/web/server/server
- “node index.js > test.log 2> test.err.log”
- Terminal 1 öffnen
- cd …/build/web
- “serve .”
- click auf Link: On Your Network
- gegebenenfalls öffnen im  Browser genehmigen

Zum Wechsel zwischen Dark und Light Mode in main.dart line 43 / 44 anpassen

→ flutter build web und wie oben beschrieben weiter fortfahren

