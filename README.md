# HEEF HUNTER

Ein eigenständiger, responsiver Endless Runner im Dark-Trap-/Fußball-Nachtstadt-Look. Läuft ohne externe Bibliotheken direkt im Browser und ist für GitHub Pages vorbereitet.

## Starten

`index.html` direkt im Browser öffnen oder den Projektinhalt auf GitHub pushen und unter **Settings → Pages** den Branch `main` und Ordner `/ (root)` auswählen.

## Steuerung

- Desktop: `Leertaste`, `Pfeil hoch` oder `W` zum Springen
- Smartphone: Spielfeld antippen oder den **SPRING**-Button verwenden

## Spielmechanik

- Bier einsammeln: +100 Punkte, Bier-Zähler und Betrunkenheitsstufe steigen.
- Nach jedem fünften Bier erscheint für drei Sekunden „Der hat doch die Heef“.
- Goldener Pokal: Kollision beendet den Lauf.
- Drei Zigaretten: fünf Sekunden verstärkter Sprung.
- Geschwindigkeit steigt kontrolliert mit dem Score bis maximal 405.
- Bestwert wird lokal im Browser gespeichert.

## Dateien

- `index.html` – vollständiges Spiel (HTML, CSS, Canvas und JavaScript)
- `README.md` – diese Anleitung
- `.nojekyll` – verhindert Jekyll-Verarbeitung bei GitHub Pages

## GitHub Pages veröffentlichen

1. ZIP entpacken.
2. `index.html`, `README.md` und `.nojekyll` direkt ins Repository-Root hochladen (nicht den übergeordneten Ordner).
3. Committen und pushen.
4. In GitHub unter **Settings → Pages** `Deploy from a branch`, Branch `main`, Ordner `/ (root)` wählen.
5. Nach dem Deployment die angezeigte Pages-URL öffnen.

Das Spiel speichert Bestwerte per `localStorage` im jeweiligen Browser. Ein Bestwert wird daher nicht zwischen Geräten synchronisiert.
