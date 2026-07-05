# TAKTGEBER · Cron-Builder

Cron-Ausdrücke visuell zusammenbauen und wirklich verstehen: deutsche Klartext-Erklärung, echte Berechnung der nächsten fünf Ausführungszeitpunkte, Presets für den Alltag. Eine HTML-Datei, null Abhängigkeiten.

## Warum

Ein falscher Cron-Ausdruck fällt oft erst auf, wenn das nächtliche Backup drei Wochen lang nicht gelaufen ist. TAKTGEBER macht Zeitpläne vor dem Deployment überprüfbar – als Werkzeug für Admins und als einbettbarer Baustein für interne Entwicklerportale oder Hosting-Panels.

## Features

- **Riesige Live-Anzeige** des Ausdrucks – jedes der fünf Segmente ist anklickbar und mit seinem Feld-Editor verknüpft
- **Fünf Feld-Editoren** mit Freitext und Schnellwahl-Chips, Validierung mit präzisen Fehlermeldungen pro Feld
- **Volle Cron-Syntax:** `*`, `*/n`, `a`, `a-b`, `a,b,c`, `a-b/n`, Monats- und Wochentagsnamen (`JAN`–`DEC`, `SUN`–`SAT`), `7` wird zu Sonntag normalisiert
- **Deutsche Erklärung in Klartext** – aus `0 9 * * 1-5` wird „Läuft um 09:00 Uhr, werktags.“
- **Nächste 5 Ausführungen werden echt berechnet** (Datums-Leiter mit Sprung-Optimierung statt Minuten-Brute-Force), inklusive Relativangaben wie „in 34 Min.“
- **ODER-Logik korrekt:** Sind Monatstag *und* Wochentag eingeschränkt, rechnet TAKTGEBER wie klassisches Cron (ODER) und warnt sichtbar
- **Presets** (tägliches Backup, werktags 9:00, alle 15 Minuten, Quartalsbeginn …) und Copy-Button

## Nutzung

1. `index.html` im Browser öffnen (Doppelklick genügt).
2. Preset wählen oder Felder anpassen → Erklärung und nächste Termine erscheinen live, „Ausdruck kopieren“ für die Crontab.

## Tech-Stack

Vanilla HTML, CSS und JavaScript in einer Datei. Eigener Cron-Parser und Terminberechnung, keine Bibliotheken, kein Build-Schritt.

## Screenshot

*(Screenshot hier einfügen: `docs/screenshot.png`)*

## Roadmap

- [ ] Umgekehrter Modus: bestehende Crontab einfügen und alle Jobs erklären lassen
- [ ] Zeitzonen-Umschalter (Server- vs. lokale Zeit)
- [ ] Export als kommentierte Crontab-Zeile mit Log-Umleitung

## GitHub-Setup

**Description:** `Cron-Ausdrücke visuell bauen und verstehen: deutsche Erklärung, nächste Ausführungen, Presets – eine Datei, null Abhängigkeiten.`

**Topics:** `cron` `crontab` `scheduler` `devops` `sysadmin` `developer-tools` `single-file` `vanilla-js`

## Lizenz

MIT – frei nutzbar, auch kommerziell. (LICENSE-Datei beim Upload ergänzen.)
