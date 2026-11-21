# Mitwirken und Releases

## Fehler und Wünsche

Bitte als [GitHub-Issue](https://github.com/Gorthian/FoundryVTT-NoReturn2E/issues) melden: Foundry-Version, Systemversion, Schritte zum Nachstellen, ggf. Fehlermeldung aus der Browser-Konsole (F12).

## Aufbau des Repositorys

| Ordner | Inhalt |
|---|---|
| `noreturn.mjs` | Einstiegspunkt (Hooks, Einstellungen, `game.noreturn`) |
| `module/` | Code: `documents/` (Actor, Item), `data/` (DataModels), `sheets/`, `dice/`, `apps/` (Charaktergenerator, Verlags-Import, Zeit-HUD), `combat.mjs`, `psi.mjs`, `status.mjs` (Zustände, Gefahren), `disease.mjs`, `time.mjs` (Kalender, Zeitsteuerung), `timed.mjs` (zeitliche Effekte), `sync.mjs` (Kompendium-Abgleich), `config.mjs` |
| `templates/` | Handlebars-Vorlagen (Bögen, Chat-Karten, Dialoge) |
| `lang/` | `de.json`, `en.json` (Deutsch ist Hauptsprache) |
| `styles/` | `noreturn.css` |
| `packs-src/` | Compendium-Quellen als JSON (das wird gepflegt) |
| `packs/` | Gebaute LevelDB-Compendien; **nicht im Repo**, entsteht beim Bauen (`.gitignore`) |
| `tools/` | Build- und Prüfskripte; Python-Hilfsskripte (`tools/src`), gegenüber `packs-src` nicht mehr maßgeblich |

## Compendien neu bauen

Im Repository liegen nur die Quellen (`packs-src/*.json`). Die LevelDB-Packs in `packs/` werden mit dem offiziellen `@foundryvtt/foundryvtt-cli` gebaut und sind nicht eingecheckt. Voraussetzung ist Node.js 20 oder neuer; Foundry sollte dabei geschlossen sein, falls das System dort installiert ist.

```
npm install              # einmalig
npm run validate:packs   # prüft packs-src gegen die DataModels
npm run build:packs      # schreibt packs/<name>
npm run build            # beides nacheinander
```

Unter Windows startet `tools\build-packs.cmd` dasselbe. Wer Compendien ändert, bearbeitet `packs-src/*.json` direkt und committet nur die JSON-Dateien, nie `packs/`. Die Python-Quellen in `tools/src` sind nicht mehr auf dem Stand der JSON-Dateien; ein Neuerzeugen kann neuere Einträge überschreiben.

## Continuous Integration

Bei jedem Push auf `main` und jedem Pull Request prüft `ci.yml`: Pflichtfelder und Verweise in `system.json`, JavaScript-Syntax, ob `packs-src` zu den DataModels passt (`npm run validate:packs`) und ob sich die Packs bauen lassen.

## Release veröffentlichen

Foundry und The Forge installieren und aktualisieren das System über die Manifest-URL:

```
https://github.com/Gorthian/FoundryVTT-NoReturn2E/releases/latest/download/system.json
```

**Mit dem Release-Workflow:**

1. Auf GitHub *Actions → Release → Run workflow*.
2. Versionssprung (patch/minor/major) oder genaue Version wählen.
3. Optional den Haken **dry_run** setzen: Dann wird nur gebaut und geprüft (das ZIP liegt als Artefakt am Lauf), ohne PR, Tag oder Release.

Da `main` nur per Pull Request änderbar ist, legt der Workflow einen Branch `release/vX.Y.Z` mit der Versionsänderung in `system.json` an, öffnet einen PR und mergt ihn per Squash. Danach baut er die Compendien aus `packs-src` und `noreturn.zip`, setzt den Tag `vX.Y.Z` und legt den Release an.

Verlangt die Branch-Regel von `main` Pflicht-Reviews oder -Checks, bricht der Lauf sauber ab: Der PR wird geschlossen, der Branch gelöscht, es entstehen weder Tag noch Release.

Einmalig nötig: *Settings → Actions → General → Workflow permissions → „Allow GitHub Actions to create and approve pull requests“*.

Alternativ löst auch das Pushen eines Tags `vX.Y.Z` den Build aus.

Nach dem Release erscheint in Foundry bzw. The Forge unter *Spielsysteme* ein **Update**-Button.

## Konventionen

- Foundry-Entwicklung nach den offiziellen Richtlinien: [System-Entwicklung](https://foundryvtt.com/article/system-development/), [API](https://foundryvtt.com/api/).
- Neue Texte kommen in beide Sprachdateien, Deutsch zuerst.
- **Keine wörtlichen Regeltexte** aus dem Corebook in Code, Compendien oder Wiki: eigene Kurzfassungen mit Seitenverweis.

## Lizenz

Code: MIT (gilt nur für den Code, nicht für Regelinhalte). NoReturn ist eine eingetragene Marke von Manfred Altenschmidt / Mannifest Games; alle Rechte an Setting und Regelwerk verbleiben dort.
