# WetterWelt

WetterWelt ist eine Wetter-App für den Browser. Sie zeigt das aktuelle Wetter und eine 5-Tage-Vorhersage, funktioniert auf PC und Handy und lässt sich als App installieren (PWA).

## Schnellstart

Die App braucht einen lokalen Webserver. Ein Doppelklick auf `index.html` reicht nicht, weil der Offline-Modus und die Installation dann nicht funktionieren.

Zuerst die ZIP-Datei vollständig entpacken. Danach **eine** der beiden Varianten verwenden.

### Variante A: Visual Studio Code mit Live Server

1. Visual Studio Code öffnen.
2. Links auf **Erweiterungen** klicken, nach **Live Server** (Ritwick Dey) suchen und installieren.
3. **Datei > Ordner öffnen** wählen und den Ordner `WetterWelt` öffnen.
4. Rechtsklick auf `index.html` und **Open with Live Server** wählen.
5. Der Browser öffnet die App, normalerweise unter <http://127.0.0.1:5500/index.html>.

Server beenden: unten rechts in der Statusleiste auf **Port: 5500** klicken.

### Variante B: Node.js

Voraussetzung ist [Node.js](https://nodejs.org).

1. Ein Terminal im Ordner `WetterWelt` öffnen (dort, wo `index.html` liegt).
2. Diesen Befehl ausführen:

   ```
   npx --yes http-server -p 8080 -c-1
   ```

   Beim ersten Start wird `http-server` aus dem Internet geladen.
3. Im Browser <http://localhost:8080> öffnen.

Server beenden: im Terminal `Strg + C` drücken.

Falls PowerShell meldet, dass die Ausführung von Skripts deaktiviert ist, `npx.cmd` statt `npx` schreiben.

## Funktionen

- Aktuelles Wetter mit Temperatur, gefühlter Temperatur und Luftfeuchtigkeit
- Suche nach Städten und Orten
- Wetter am eigenen Standort
- Lieblingsstädte speichern und löschen
- Kleidungsempfehlung passend zum Wetter
- Regenprognose für die nächsten Stunden
- Aktivitäten-Check für Spazierengehen, Joggen, Fahrradfahren und Picknick
- Diagramm mit dem Temperaturverlauf
- Wettervorhersage für 5 Tage
- Hell- und Dunkelmodus
- Offline-Modus mit gespeicherten Wetterdaten für bis zu 15 Städte

## App ausprobieren

1. Eine Stadt eingeben und auf **Suchen** klicken.
2. Die Stadt mit **Als Favorit speichern** merken.
3. **Meinen Standort verwenden** anklicken und die Abfrage im Browser erlauben.
4. Oben rechts zwischen Hell- und Dunkelmodus wechseln.

**Offline-Modus testen:** Die App mit Internet öffnen, eine Stadt suchen und die Seite einmal neu laden. Dann in den Entwicklertools des Browsers (`F12`) unter **Netzwerk** die Einstellung **Offline** wählen und die Seite neu laden. Offline sind nur Städte verfügbar, die vorher mit Internet geladen wurden.

## Projektstruktur

| Datei | Aufgabe |
|---|---|
| `index.html` | Aufbau der Seite |
| `style.css` | Gestaltung, Handy-Ansicht und Dunkelmodus |
| `script.js` | Logik der App und Abruf der Wetterdaten |
| `service-worker.js` | Speichert die App-Dateien für den Offline-Modus |
| `manifest.json` | Angaben für die Installation als App |
| `chart.umd.js` | Bibliothek Chart.js für das Diagramm |
| `favicon/` | Logo und App-Icons |

## Technik und Datenquellen

- HTML, CSS und JavaScript ohne Framework
- [Chart.js](https://www.chartjs.org) für das Diagramm (MIT-Lizenz, liegt dem Projekt bei)
- [Open-Meteo](https://open-meteo.com) für Wetterdaten und Städtesuche
- [Nominatim / OpenStreetMap](https://nominatim.openstreetmap.org) für den Ortsnamen zum Standort, Geodaten © OpenStreetMap-Mitwirkende

Ein API-Schlüssel ist nicht nötig. Favoriten, Einstellungen und Wetterdaten werden nur lokal im Browser gespeichert (`localStorage`). Für die Wetterabfrage werden die Koordinaten des Ortes an Open-Meteo gesendet, beim eigenen Standort zusätzlich an Nominatim.

## Hilfe bei Problemen

| Problem | Lösung |
|---|---|
| Es wird kein Wetter angezeigt | Internetverbindung prüfen |
| Der Standort funktioniert nicht | Standortzugriff im Browser erlauben und die App über `localhost`, `127.0.0.1` oder HTTPS öffnen |
| Eine alte Version wird angezeigt | In den Entwicklertools (`F12`) unter **Anwendung > Speicher** die Websitedaten löschen und neu laden |
| Port 8080 ist belegt | Einen anderen Port verwenden, zum Beispiel `-p 8081` |
