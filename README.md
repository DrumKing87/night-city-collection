# Night City Collection

Inoffizieller Sammelkatalog für das Cyberpunk TCG: alle bekannten Kartendrucke mit Bild, Cardmarket-Trendpreis und eigenem Bestand.

**Katalog:** https://drumking87.github.io/night-city-collection/

## Aufbau

| Pfad | Inhalt |
|---|---|
| `index.html` | Die ganze Webseite samt Kartendaten |
| `data/prices.json` | Aktuelle Trendpreise, täglich neu |
| `data/cardmarket-product-overrides.json` | Bestätigte Zuordnungen von Karten zu Cardmarket-Produkten |
| `data/cardmarket-diagnostics.json` | Warum welche Karte keinen Preis hat |
| `data/artwork-manifest.json` | Welche Bilder vorhanden sind |
| `assets/cards/` | Kartenbilder, Vorschaubilder unter `thumbs/` |
| `scripts/` | Skripte für Preise und Bilder |

## Automatische Läufe

| Workflow | Aufgabe |
|---|---|
| `update-prices.yml` | Preise, morgens |
| `night-city-cardmarket-only-v2.yml` | Preise, zweiter Abgleich am Abend |
| `fetch-artworks.yml` | Fehlende Bilder laden, Vorschaubilder erzeugen |

Alle anderen Workflows waren einmalige Umbauten oder Prüfungen und laufen nicht nach Zeitplan.

## Regeln

- Preise kommen nur aus dem offiziellen Cardmarket-Export, und nur als Trendpreis.
- Karten ohne eindeutige Zuordnung bleiben ohne Preis.
- Die Skripte lesen die Kartendaten aus `index.html`. Die Zeile, die mit `const DB=` beginnt, und die Zeile `const CARDS` direkt danach müssen so stehen bleiben.

## Bestand

Der Bestand liegt nur im Browser, nicht in diesem Repository. „Sammlung sichern“ erstellt eine JSON-Datei. Sie ist die einzige Sicherung und der Weg auf ein anderes Gerät. Eigene Kartenbilder sind darin nicht enthalten.
