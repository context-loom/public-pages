# Context Loom – Public Pages

Öffentliches **Ausgabe-/Deploy-Repository** für mehrere statische Demos und fachliche Viewer. Die einzelnen Quellprojekte bleiben in ihren Entwicklungs-Repositories; nur ausdrücklich geprüfte, veröffentlichungsfähige Artefakte dürfen hierhin.

## Verzeichnisstruktur

| Ordner | Öffentlicher Einstieg | Führende Quelle |
| --- | --- | --- |
| `nesting/fft-rastercheck/` | `/nesting/fft-rastercheck/` | Isolierter Rastercheck mit FFT-Kollisionsroutine aus `b1ec5f5` |
| `nesting/polycubes/` | `/nesting/polycubes/` | `context-loom/nesting-research/benchmarks/synthetic/polycubes/` → `build_viewer.py` |
| `lego/batmobil/` | `/lego/batmobil/` | Eigenes OpenSCAD-Modell, generierte STL und Vorschau | 
| `cheat-sheets/` | `/cheat-sheets/` | Eigenständige öffentliche Kurzreferenzen (tmux) |
| `/` | Öffentliche Startseite mit Projektlinks | Dieses Repository (`index.html`) |
| `formnext-2026/` | `/formnext-2026/` | `context-loom/_workbench/formnext-2026/` (Stelenreview 2025/2026) |
| `compliance-screening/` | `/compliance-screening/` | `context-loom/compliance-screening/gui/` → `node build.mjs` |
| `compliance-traceability/` | `/compliance-traceability/` | `context-loom/compliance-traceability/viewer/index.html` und `examples/trbs-1115-teil-1-2026.json` |

GitHub Pages veröffentlicht `main` aus `/(root)`. Die Startseite verlinkt die veröffentlichten statischen Anwendungen direkt. Die Anwendungen verwenden relative URL-Pfade.

## Verbindliche Veröffentlichungsvorgaben

1. **Quell-Repositories sind führend.**
2. **Deploy ausschließlich in den jeweiligen Unterordner.**

3. Vor Veröffentlichung öffentliche Inhalte auf Geheimnisse, personenbezogene Daten, Kunden-/Produktionsdaten und interne Konfigurationen prüfen. Keine gesamten privaten Repositories, `assessment`-Dateien oder unkontrolliert eingefügten Beispiele kopieren.
4. `compliance-traceability/` enthält nur den öffentlichen HTML-Viewer und den TRBS-1115-Teil-1-Datensatz (Originaltext + modellierte Anforderungen, noch ohne Anlagen-Assessments). Der HinSchG-Datensatz und alle sonstigen privaten Quelldateien bleiben ausgeschlossen.
5. Veröffentlichungen sind durch Commit und Quellrevision nachvollziehbar zu halten; spätere Automatisierungen müssen diese Ordnergrenzen technisch durchsetzen.

## GitHub Pages

Das Repository `context-loom/public-pages` veröffentlicht ausschließlich ausdrücklich für die Öffentlichkeit bestimmte, statische Artefakte. Einstieg und direkte Links:

- [FFT-Nesting – Rastercheck zur Schichtbelegung](https://context-loom.github.io/public-pages/nesting/fft-rastercheck/)
- [Polycubes – synthetische Nesting-Prüfkörper](https://context-loom.github.io/public-pages/nesting/polycubes/)
- [Batmobil – Batwing-Heckspoiler](https://context-loom.github.io/public-pages/lego/batmobil/)
- [Cheat Sheets](https://context-loom.github.io/public-pages/cheat-sheets/)
- [tmux Cheat Sheet](https://context-loom.github.io/public-pages/cheat-sheets/tmux/)
- [Startseite](https://context-loom.github.io/public-pages/)
- [TRBS 1115 Teil 1](https://context-loom.github.io/public-pages/compliance-traceability/)
- [Formnext 2026 – Stelenreview](https://context-loom.github.io/public-pages/formnext-2026/)

Die Publishing-Konfiguration unter **Settings → Pages** verwendet `main` aus `/(root)`.

Es gibt keine Linkverschleierung, Eingabecodes oder clientseitige Zugriffskontrolle. Die Anwendungen sind öffentlich und direkt erreichbar. Vertrauliche Daten gehören nicht in dieses Repository.

## Veröffentlichungsprüfung

- TRBS-Viewer muss `./data/trbs-1115-teil-1-2026.json` laden und Quelltext sowie die abgeleiteten Anforderungen anzeigen.
- Nach jedem Release stichprobenartig mindestens einen Originaltextabschnitt mit verknüpften Anforderungen öffnen.


## Fachliches Informationsmodell

[Informationsmodell öffnen](https://context-loom.github.io/public-pages/informationsmodell/).
Führende Quelle: `context-loom/pdf-review`, Branch `refactor/vue-frontend`,
`docs/informationsmodell/README.md`. Generator: `scripts/build-information-model.mjs`.
Veröffentlicht aus Quellcommit `308d75541980ca8cc63c68a28d1ae7ff1eb17b1e`.
Reproduktion im Quellrepository: `node scripts/build-information-model.mjs`;
`dist-information-model/index.html` sowie `dist-information-model/data/` nach
`informationsmodell/` übernehmen; andere Anwendungsordner nicht verändern.

Veröffentlicht wird eine konzeptionelle Arbeitsfassung mit generischen Beispielen,
keine realen GOM-Messdaten, Kundenunterlagen oder Zugangsdaten.
HTML/SVG/CSS und Tabellenfilter sind eigenständig; keine externen Skripte oder Fonts.
Arbeitsfassung 0.3.0 gliedert Produktkontext, geometrischen Kern, zugeordnete Aspekte
und Herkunft. Enthalten sind JSON Schema Draft 2020-12, drei synthetische Ausprägungen
und ein QIF-/AQDEF-Vergleich. Zehn Schema-/Semantikprüfungen im Quellrepository bestanden.
Syntax, Navigationsanker und eindeutige SVG-Referenzen wurden geprüft; die vier
neuen Diagramme wurden als SVG gerendert und visuell geprüft. Ein vollständiger
Browserlauf war mangels installiertem Chromium nicht ausführbar.

## Polycubes

Drehbare SVG-Ansichten von zehn eigenen synthetischen Würfelbausteinen mit
Beschreibungen, zwei illustrierten Referenzfüllungen, Katalog und Benchmarkfällen
als JSON sowie zehn kleinen ASCII-STL-Downloads (Rastermaß 20 mm).
Ohne JavaScript bleiben die SVG-Bilder und Downloads nutzbar.
Keine externen Skripte, Fonts, produktiven Bauteile oder vertraulichen Daten.

Führende Quellen: `context-loom/nesting-research/benchmarks/synthetic/polycubes/`.
Quellrevision: `1dff79d8c9a6175fd15a053c7d2e78ed490e9f24`.
Im Quellrepository `build_viewer.py --output /tmp/polycubes-public --source-revision <commit>`
ausführen und ausschließlich die erzeugten Dateien nach `nesting/polycubes/`
übernehmen. Viewer und Modelle nicht in diesem Ausgabe-Repository weiterentwickeln.

## LEGO-Batmobil: Batwing-Heckspoiler

Öffentlicher Modell-Prototyp mit 78 × 26 × 4,4 mm, 2×2-LEGO-Noppenraster
(8 mm Abstand) und vier Steckaufnahmen, noch nicht praktisch getestet.
Gedruckt werden soll auf dem Bambu Lab A1 mit 0,2-mm-Düse (PLA,
0,10-mm-Schichthöhe). Das eigenständige parametrische Modell liegt als
`lego/batmobil/batwing_spoiler.scad` (CC0); STL und PNG-Vorschau werden
mittels GitHub Actions aus dieser Datei erzeugt. Das Repository enthält
keine LEGO- oder Batman-Markengrafiken oder Fremdmodelle.

## Compliance Screening

[Interaktive Demo öffnen](https://context-loom.github.io/public-pages/compliance-screening/)

Führende Quelle ist `context-loom/compliance-screening`, Revision `efaaccd66a75f9843e0ff3c8c73d2afbe15040fa`. In `gui/` mit Node 24.24.0 `node build.mjs` ausführen und ausschließlich `dist/index.html` nach `compliance-screening/index.html` übernehmen. Die Datei enthält Vue 3.5.47 mit MIT-Lizenz.

Nur fiktive Daten eingeben. Die Einzelprüfung vergleicht Eingaben lokal mit Testeinträgen. „Marta Velorin“ liefert zwei Kandidaten, „Mara Quenel“ einen Alias. Bei veraltetem DE-Stand bleibt die Gesamtprüfung unvollständig. „Demo zurücksetzen“ löscht auch übernommene Eingaben. Die Demo arbeitet lokal im Browser und führt keine Sanktionslistenprüfung durch. Nach dem Deployment im Clearing die unterschiedlichen Registernummern vergleichen, eine Testbewertung begründen und den Verlauf öffnen. Beim Fall mit veraltetem Quellenstand muss die Bewertung gesperrt bleiben.

Der Listen-Explorer zeigt sechs Quellen mit fiktiven Listungen unabhängig von den Prüffällen. Die Rechtsverweise und JSON-Daten sind erfunden. Zum Test im Versionsvergleich nach „York“ suchen und die Änderung zu Leeds öffnen. Der DE-Stand bleibt als veraltet markiert und ist von der Einzelprüfung ausgeschlossen.
