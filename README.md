# Gedächtnis-Trainer

Übungs-App für die 100er-Liste (mega memory nach Gregor Staub): Quiz, Karteikarten, Blitzrunde, Zahlen merken und Liste.

## Auf GitHub Pages veröffentlichen

1. Auf github.com ein neues Repository anlegen, z. B. `gedaechtnis-trainer`.
2. «Add file» → «Upload files» und alle Dateien aus diesem Ordner hochladen (nicht den Ordner selbst). «Commit changes».
3. «Settings» → «Pages» → bei «Branch» `main` und `/ (root)` wählen → «Save».
4. Nach ein bis zwei Minuten läuft die App unter `https://DEIN-NAME.github.io/gedaechtnis-trainer/`.

## Aufs Handy holen

- **iPhone (Safari):** Link öffnen → Teilen-Knopf → «Zum Home-Bildschirm».
- **Android (Chrome):** Link öffnen → Menü (drei Punkte) → «App installieren» bzw. «Zum Startbildschirm hinzufügen».

Danach startet die App wie eine normale App und funktioniert auch offline.

## Gut zu wissen

- Der Fortschritt wird auf dem jeweiligen Gerät gespeichert. Mit «Fortschritt sichern» und «Fortschritt laden» (unten in der App) nimmst du ihn auf ein anderes Gerät mit.
- Nach einer Änderung an `index.html` in `sw.js` die Zeile `const CACHE = "gedaechtnis-v1"` hochzählen (v2, v3 …), damit die Handys die neue Fassung holen.
