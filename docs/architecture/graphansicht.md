# Graphansicht im Serverclient

Die [Bedienanleitung](../user-guide/graphansicht.md) führt durch die drei Arbeitsabläufe. Die Graphansicht liest die lokale SQLite-Replik. Sie erzeugt weder neue Operationen noch Berichte oder Invalidierungen. Änderungen an Fachdaten bleiben in den bestehenden Dialogen.

## Datenstand und Vertrauensgrenzen

Nur Administratoren und Benutzer mit beiden Rechten `fmk.read` und `nv.read` sehen den Einstieg. Diese Prüfung gilt auch beim Datenzugriff und beim Rückweg. Der Editor für Freigabewerte behält seine eigenen Rechte. Wenn sich eine Fassung im zuständigen Dialog nicht exakt auswählen lässt, zeigt die Anwendung den Nachweis oder die schreibgeschützten Details.

Eine Versions-CID kann zu mehreren Änderungen gehören. Der Schlüssel einer Fassung enthält deshalb Datenbank, Generation, Typ, Objekt-ID und vollständige CID. Die Anwendung prüft die in der Replik ausgewählten Quellen gebündelt. Die Prüfung des Lesestempels erfasst auch lokale Änderungen bei unveränderter Logposition. Bei einem Wechsel verwirft der Client die Ergebnisse und wiederholt den Lesevorgang bis zu zweimal. Nach einem Sitzungswechsel, Rechteentzug oder Reset verfallen auch die Rücksprünge.

Die Auswahl im Graphen hat drei fachlich unterschiedliche Bedeutungen.

| Auswahl | Prüfumfang und Grenze |
| --- | --- |
| Diese Fassung | Die Fassung und ihre signierten Bindungen. Andere damalige Objekte lassen sich daraus nicht ableiten. |
| Logstand | Startbestand und Publikationen der aktiven Generation bis zum vertrauenswürdigen Endpunkt prüfen, anschließend den gewünschten Zwischenstand zeigen. Eine Position kann innerhalb eines Veröffentlichungspakets liegen. Das Protokoll enthält keine einheitliche Zeitangabe für das gesamte Paket. |
| Stand der Abrechnung | Auswahl, beobachtete und ausdrücklich gebundene Fassungen sowie die Zeilen des geprüften Snapshots nach dessen Schema. Bei einem fehlenden Nachweis bleibt die mögliche Auswirkung offen. |

Der Logstand zeigt belegte Beziehungen. Eine kalendarische Auswahl und eine Nachrechnung mit heutigen Regeln sind nicht Bestandteil dieser Ansicht. Für eine damalige offizielle Bewertung ist die geprüfte Abrechnung maßgeblich.

## Darstellungen im Client 2.15.2

### Vom Lesestand zur Zeichnung

1. `graphReader` prüft die für den Arbeitsablauf angeforderten Fassungen. Die fachlichen Funktionen erzeugen den Graphen. `window.ts` liefert bei großen Beständen nur Kandidaten zur Prüfung. `view.ts::visibleGraph` entscheidet über den Ausschnitt, einschließlich Filter, Richtung, Tiefe und ausgeblendeter Beziehungen. Beim Start gelten weiterhin 100 Knoten, 200 Kanten und bis zu zehn Einträge je ursprünglicher Spalte. **Weitere anzeigen** erhöht das Knotenlimit um 100. Ringe, Schichten und Spuren ändern diese Auswahl nicht.
2. `ServerGraphView.vue` wählt über `layouts/registry.ts` genau eine Funktion vom Typ `Layout`. Die Klassik gehört zum verzögert geladenen Graphmodul. Die sechs Ergänzungen werden erst bei Bedarf lokal importiert. Die Eingabe besteht aus den schreibgeschützten Knoten und Kanten des Ausschnitts sowie Auswahl, Fokus, Startpositionen, Pins, Zentrum und Faltungen. Keine Layoutfunktion erhält Zugriff auf die Replik, die Anmeldung oder die Berechnung.
3. `layouts/types.ts` beschreibt die Platzierung in Weltkoordinaten. Jede Karte hat ein eigenes Rechteck. `geometry.ts::shifted` wendet bereits zulässige Verschiebungen auf die letzte Platzierung an. Beim Ziehen werden weder der Sichtbarkeitsfilter noch die Anordnung erneut ausgeführt. `draw` ermittelt die Wege und die Gesamtgrenzen einschließlich Gruppenrahmen, Hilfslinien und außen geführter Pfeile. Die HTML-Schaltflächen und SVG-Pfade in `GraphCanvas.vue` verwenden dieselbe Geometrie, auch beim Einpassen und bei der Tastaturnavigation.
4. Eine Route bündelt gleichgerichtete Kanten derselben Nachweisart zwischen denselben gezeichneten Endpunkten. `edgeIndices` verweist nur auf die Kanten dieses Ausschnitts. Bei Faltung verweist `representedBy` auf den sichtbaren Kopf. Interne Bezüge bleiben in den Gruppendetails erreichbar. Der Inspector löst Bündel in Einzelbelege auf. Für den Rückweg speichert `view.edge` die vollständige Beziehung. Die Liste zeigt auch die durch eine Faltung verdeckten Einträge.

### Geometrie je Darstellung

Die Module liegen in `src/lib/serverSync/graph/layouts/`.

| Modul | Anordnung und Grenzen |
| --- | --- |
| `classic.ts` | Verwendet die bisherige Funktion `view.ts::layout` mit Spalten, Statuszeilen und Pins. Kartenbreite 170, Höhe 44 oder 64, horizontaler Schritt 232. Die Anschlusskoordinaten der klassischen Pfeile bleiben erhalten. |
| `hierarchy.ts`, `radial.ts` | Nur eindeutige gespeicherte Beziehungen mit passender Rolle und passendem Typ bilden Elternpfade. Die Typfolge schließt Kreise aus. Getrennte Wurzeln bleiben getrennt. Der Platzbedarf der Teilbäume bestimmt die Sektoren. Kollidierende Karten vergrößern den jeweiligen Ring. Beim Zentrieren eines Zweigs bleiben die Vorfahren und die übrigen Zweige wählbar. |
| `nested.ts` | Misst denselben Wald von unten nach oben und packt Geschwister zeilenweise. Rahmen und Kinder bewegen sich mit ihrem Kopf. Der Elternbezug ist an der Karte wählbar. Gemeinsame Quellen stehen einmal außerhalb der Gruppen. |
| `layered.ts` | Trennt zusammenhängende Komponenten. Stark zusammenhängende Komponenten zählen für die Rangberechnung als Einheit. Der längste gerichtete Weg ab einer Quelle bestimmt den Rang. Vorwärts- und Rückwärtsdurchläufe ordnen die Karten im Rang. Rückbezüge, lange Wege und Schleifen behalten ihre Richtung. |
| `force.ts` | Startet mit passenden Positionen oder den klassischen Koordinaten. Eine Feder je ungeordnetem Paar, Abstoßung, schwache Zentrierung je Komponente und Rechteckkollisionen bestimmen die Bewegung. Alle Einzelnachweise bleiben erhalten. Pins haben Vorrang. |
| `lineage.ts`, `lanes.ts` | Direkte Eltern und explizit aufgelöste Eltern desselben Fachobjekts bestimmen die Abstammung. Die Publikationsposition ordnet die Spalten. Startbestand, Lücken und Fassungen ohne Veröffentlichung werden kenntlich gemacht. Ein Zweig erhält eine eigene Spur. Die zentrale Fortsetzung wird bevorzugt, wenn sie belegt ist. |
| `tree.ts` | Legt jede Fassung eine Ebene unter ihren tiefsten belegten Vorgänger. Eine Zusammenführung belegt einmal Platz und hat einen Pfeil je Elternteil. Der Rang beschreibt die Abstammung innerhalb des Objekts, unabhängig von der Datenbankgeneration. |

`versions.ts` schützt die ausgewählten und verglichenen Fassungen beim Gruppieren. Die Grenzen einer gefalteten Folge dienen nur dem Platzbedarf und der neutralen Klammer. Sie erzeugen keinen Vorgänger und zählen nicht als Belege. Geschwisteränderungen einer Sammeloperation stehen bei derselben Veröffentlichung. Ein Vergleich setzt dasselbe Objekt voraus. Bei einem fehlenden Nachweis bleibt die Lücke sichtbar.

### Standwechsel und Abbruch

`state.ts` speichert je Reiter die Darstellung und je Kombination den letzten passenden Ausschnitt mit Kamera, relativen oder freien Verschiebungen, Fixierungen, lokalem Zentrum und Faltungen. Die Rückkehr aus einem Detail übernimmt eine JSON-kompatible Kopie einschließlich Auswahl, Kante und Tastaturziel. Es werden keine Rohdaten, laufenden Simulationen oder DOM-Objekte gespeichert. **Als Liste** bleibt unabhängig von der gewählten Darstellung. Normales Schließen verwirft den Zustand.

Ein Wechsel des Reiters oder des Datenstands beendet die alte Zeichenfläche. Der Leseweg verwirft überholte Ergebnisse. Ein verspäteter Import wird ignoriert, sobald die Wahl oder Ansicht gewechselt hat. Bei Rechteverlust, Abmeldung, Replikwechsel und Reset verfallen die Rücksprünge. Bei Ladefehlern, unzulässigen Zyklen in den Vorgängern oder zu großen Simulationen erscheint ein Hinweis mit klassischer Ansicht. Ein unbekannter gespeicherter Wert fällt ebenfalls auf die Klassik zurück.

Die Simulation rechnet höchstens zehn Schritte je Bild mit einem Zeitbudget von 5 ms vor dem nächsten Schritt. Nach zwölf Schritten unter 0,25 Weltpixeln oder nach 240 Schritten löst sie die verbleibenden Kollisionen beweglicher Karten auf und endet. Bei reduzierter Bewegung wird nur das Ergebnis gezeichnet. **Anhalten**, Listenwechsel und Abbau der Ansicht beenden die angeforderten Animationsbilder. Es gibt keinen Worker. Für 101 bis 250 Karten begrenzt eine Sortierung entlang der x-Achse die Abstoßung auf Paare mit höchstens 600 Pixeln Abstand je Achse. Bei mehr als 250 Karten bleibt der vollständige freigegebene Ausschnitt klassisch verfügbar.

### Bindungsvergleich

Erst **Bindung im geprüften Log vergleichen** fordert in den Versionsspuren die geprüfte Historie an. `history.ts` verwendet den Lesestempel und die bereits nach Objekt geordneten Schritte. Die Abfrage berücksichtigt Änderungen der zentralen Messung und des jeweils gebundenen Gebindes. Sie baut nicht für jede Logposition den Gesamtbestand auf. `GraphBinding.vue` zeigt zentrale und gebundene Fassung, vergleicht die vollständigen Zielschlüssel und trennt Abschnitte bei einem Gebindewechsel. Die Vergleichsposition bleibt unabhängig von der Auswahl einer Version. Nur die ausdrückliche Navigation zum Logstand kann bis zum Ende eines Veröffentlichungspakets vorgehen. Die Anzeige nennt dieses Ziel.

| Logposition der signierten Testreihe für `m5` | Zentrale Gebindefassung | Durch die Messung gebunden | Ergebnis |
| --- | --- | --- | --- |
| 504 | 451 | 451 | gleich |
| 505 | 505 | 451 | abweichend |
| 508 | 507 | 507 | gleich |
| 522 und 530 | 522 | 507 | abweichend |

Auch rückwärts liefern die Positionen 505 und 504 dieselben Paare. Ein nicht prüfbarer Verlauf lässt den Einzelvergleich der nachgewiesenen Fassungen verfügbar. Eine abweichende Bindung entscheidet allein weder über die Gültigkeit noch über das Ergebnis einer Bewertung.

### Messung G07–G15

Die folgenden Messungen vom 17.12.2026 gelten für Chromium unter Debian 13 auf einem AMD Ryzen Threadripper PRO 3995WX. Vorher und nachher liefen auf demselben Rechner. Der Test verwendet den lokalen Vite-Server, Chrome for Testing 156.0.8078.4 ohne sichtbares Fenster, 1300 × 840 Pixel, eine Zeichenfläche von 930 × 454 Pixeln und normale Bewegung. Die Werte beschreiben den Wechsel der Zeichnung bei ruhendem Bestand. Sie enthalten keine Anmeldung, Datenabfrage oder Logprüfung. Desktopmessungen mit WebKitGTK aus G01–G06 stehen getrennt weiter unten.

Jeder Reiter verwendet denselben vorbereiteten synthetischen Ausschnitt mit 100 Karten und 200 Kanten je Wechsel. Nach einem Aufwärmdurchgang folgen 30 Wechsel je Darstellung. Die Messung reicht von der Ablösung der alten Zeichenfläche über den Wechsel der Layoutfunktion und das Einhängen der neuen Vue-Komponente bis zum nächsten Animationsbild. Der Test kontrolliert die Anzahl der gezeichneten Karten, die Kantenzahl und genau eine erfolgreiche Platzierung. Der Force-Graph beginnt für jeden Messwert neu. Das 95. Perzentil ist der 29. der 30 sortierten Werte.

| Darstellung | Erster zusätzlicher Import in ms | Platzierung in ms, Median / p95 | Erstes bedienbares Bild in ms, Median / p95 |
| --- | ---: | ---: | ---: |
| Fachgraph · Klassisch | entfällt | 0,1 / 0,3 | 19,7 / 31,8 |
| Radial Tree | 78,0 | 0,6 / 1,0 | 20,4 / 29,9 |
| Verschachtelte Gruppen | 9,2 | 0,3 / 1,1 | 22,1 / 37,5 |
| Abhängigkeiten · Klassisch | entfällt | 0,1 / 0,2 | 20,3 / 24,2 |
| Gerichtete Schichten | 4,7 | 0,6 / 0,8 | 18,7 / 21,6 |
| Force-Graph | 4,4 | 0,4 / 0,6 | 21,6 / 30,8 |
| Versionsfolge · Klassisch | entfällt | 0,1 / 0,2 | 16,8 / 21,0 |
| Gerichtete Versionsspuren | 11,0 | 0,3 / 0,5 | 19,0 / 23,9 |
| Verzweigter Versionsbaum | 3,4 | 0,2 / 0,4 | 17,8 / 23,9 |

Vor G07 lagen die Zeiten bis zum ersten Bild der Klassik bei 18,3 / 33,4 ms für den Fachgraphen, 16,8 / 33,9 ms für die Abhängigkeiten und 16,7 / 24,2 ms für die Versionsfolge. Der einmalige lokale Modulimport in der Tabelle hängt vom Vite-Cache und der Reihenfolge ab. Gemeinsam verwendete Module werden beim ersten Bedarf geladen. Im Produktionsbuild ist die Graphansicht ein eigenes JavaScript-Paket mit 113,77 kB, komprimiert mit gzip 38,90 kB. Die sechs zusätzlich geladenen Layoutdateien umfassen jeweils 1,79 bis 2,72 kB vor Kompression.

Die isolierte Auswahl des Fensters mit `visibleGraph` benötigte 0,08 / 0,22 ms, 0,12 / 0,15 ms und 0,10 / 0,12 ms in derselben Reiterreihenfolge. Jede Stichprobe ist der Mittelwert aus zehn Aufrufen. Beim reinen Darstellungswechsel entfällt dieser Schritt. `performance.ts` trennt die anonymen Messungen für Fenster, Import, Platzierung, erstes Bild und Bewegung. Es werden keine Fachnummern oder Inhaltskennungen protokolliert.

Bis zum Stillstand des Force-Graphen vergingen **403,3 / 442,7 ms** ab Beginn des Wechsels. Bei 250 Karten sank die mittlere Dauer eines Rechenschritts durch die räumliche Begrenzung von 0,427 ms auf 0,244 ms. Die Ziele von 100 ms zum ersten Bild und 1.500 ms bis zum Stillstand bei 100 Karten und 200 Kanten wurden jeweils im p95 erreicht. Das sind lokale Messwerte und keine Zeitgarantie für andere Rechner oder Bestände.

### Abnahme und Übergabe G07–G15

Die Umsetzung baut auf `0a00d72` auf. Die folgende Übersicht beschreibt die geänderten Dateien. Die vollständige Liste einschließlich der Versionsdateien lässt sich mit `git diff --name-status 0a00d72 client-v2.15.2` reproduzieren.

| Bereich | Geänderte Dateien und Prüfung |
| --- | --- |
| G07 und G08 | `layouts/registry.ts`, `state.ts`, `types.ts`, `geometry.ts` und `classic.ts` sowie `graph/view.ts`, `graph/types.ts`, `graph/neighbours.ts` und `serverSync/performance.ts`. Die vorhandene Navigation übernimmt den erweiterten Zustand. |
| G09 bis G12 | `layouts/hierarchy.ts`, `radial.ts`, `nested.ts`, `layered.ts`, `force.ts` und die Anzeige der Anzahl in `graph/dependencies.ts`. Die Bewertungsregeln bleiben unverändert. |
| G13 und G14 | `graph/versions.ts`, `graph/history.ts`, `layouts/lineage.ts`, `lanes.ts` und `tree.ts`. |
| Oberfläche | `src/components/server/ServerGraphAccordion.vue` und in `graph/` die Komponenten `ServerGraphView.vue`, `GraphCanvas.vue`, `GraphInspector.vue`, `GraphComparison.vue` und `GraphBinding.vue`. |
| Modul- und Komponententests | Unter `src/lib/serverSync/__tests__/graph/` die Hilfsdaten in `campaign.ts` sowie `classic.test.ts`, `hierarchy.test.ts`, `layered.test.ts`, `force.test.ts`, `history.test.ts`, `versions.test.ts` und `scale.test.ts`. Unter `src/components/server/__tests__/` die Tests `ServerGraphAccordion.test.ts` und `ServerGraphMotion.test.ts`. |
| Integration und Browser | `server/test/businessReplica.ts` und `businessAudit.test.ts` sowie unter `e2e/` die Dateien `server-ux-fixture.ts`, `server-graph.spec.ts`, `graph-conflict.ts`, `graph-layout-fixture.ts` und `graph-layouts.spec.ts`. Die Änderungen unter `server/` betreffen ausschließlich die Tests. |
| Dokumentation und Version | `docs/user-guide/graphansicht.md`, `docs/architecture/graphansicht.md`, neun Abbildungen unter `docs/screenshots/graph-*.png` sowie `package.json`, `src-tauri/tauri.conf.json`, `src-tauri/Cargo.toml` und `src-tauri/Cargo.lock`. |

| Fälle | Geprüftes Ergebnis |
| --- | --- |
| F1 bis F4 | Jeweils Knoten / Kanten von 22 / 21, 24 / 26, 27 / 46 und 19 / 18. Sieben ältere Gebindebindungen bleiben zuordenbar. Im Fall mit zwei und drei Gebinden bleiben nach dem Schließen von O-2 acht Karten und elf eingeklappte Objekte. Alle 19 stehen in der Liste. |
| A1 und A2 | Vor der Prüfung fünf bzw. zwei offene Messobjekte mit möglichem Bezug zur FMK. Der Browser prüft zusätzlich die bewusste Auswertung und die Wiederverwendung einer bereits berechneten Entscheidung. |
| V1 bis V3 | Die signierte Messreihe hat drei Revisionsnummern bei 58 Fassungen. Gefaltet erscheinen drei Knoten ohne direkte Verbindung, offen 58 mit 57 Kanten. Position 438 enthält drei Änderungen, 445 zwei. Der Konflikt mit fünf Fassungen hat fünf Elternbezüge einschließlich der beiden wählbaren Eltern der Auflösung. |
| Rückkehr und Abbruch | 18 gerichtete Wechselpaare, Liste und Rücksprung zum m5-Beleg. Bei unverändertem Stand keine zusätzlichen fachlichen Lesezugriffe, Originalabrufe, Bewertungen oder Logprüfungen. Nach 20 Öffnungen keine verbliebenen Ereignisbehandler, Größenbeobachter oder Animationsbilder. Ein verspäteter oder fehlerhafter Import ersetzt keine neuere Wahl. |
| Last und Zugriffsgrenzen | 1.000 und 10.000 Messungen ohne Erzeugung der möglichen 520.000 Punktkarten beim Öffnen. Suchtreffer außerhalb des Fensters bleiben erreichbar. Tastatur, Kontrast, Rechteentzug und Bestandsreset sind in Chromium geprüft. Die Layoutprüfungen decken Hell und Dunkel bei 800 × 980, 1300 × 840 und 1920 × 1080 Pixeln ab. |

Die [neun Abbildungen mit Testdaten](../user-guide/graphansicht.md) entstehen im Browserlauf unter `test-results/*/graph-*.png`. Der Force-Graph wird erst nach Ende der Bewegung aufgenommen. Beim erneuten Browserlauf waren acht Bilder pixelgleich. Im Force-Graphen unterschieden sich vier von 1.478.428 Pixeln um höchstens eine Farbstufe von 255. Für beide verzweigten Versionsbilder erzeugt der Playwright-Prozess denselben signierten Konflikt wie der Integrationstest in einer eigenen SQLite-Replik. Nur die geprüften Leseergebnisse gehen an die Seite. Für die lange Browserfolge stehen die Positionen 430 bis 530 als Testdaten bereit. Die unabhängige Prüfung der signierten Kampagne verwendet `signedCampaign.ts`.

Die folgenden Befehle laufen vom Repository-Stamm. Die Adapter werden nach der Projektanleitung gebaut. Für die Serverfälle sind die Testreferenz aus der Git-Historie und eine isolierte PostgreSQL-Instanz nötig. Die Serverbefehle liefen unter Node 24.22.1, die Clientbefehle unter Node 26.8.1 mit pnpm 12.3.4.

```sh
export FMBLOG_DEVICE_ADAPTER="$PWD/packages/domain/target/debug/examples/device_adapter"
export FMBLOG_TEST_ADAPTER="$PWD/src-tauri/target/debug/examples/test_adapter"
pnpm lint
pnpm exec vitest run src/lib/serverSync/__tests__/graph src/components/server/__tests__/ServerGraph src/__tests__/ServerApp.test.ts
pnpm exec playwright test e2e/server-graph.spec.ts e2e/server-navigation.spec.ts e2e/server-keyboard-contrast.spec.ts e2e/server-performance.spec.ts e2e/csp.spec.ts e2e/graph-layouts.spec.ts
FMBLOG_GRAPH_TIMINGS=1 pnpm exec playwright test e2e/graph-layouts.spec.ts --workers=1
(cd server && npm run test:client -- businessAudit.test.ts replicaBatch.test.ts)
pnpm build
pnpm run docs:build
```

### Ergebnisse der lokalen Prüfungen

Die Teilmengen sind in den vollständigen Läufen enthalten. Die Ergebnisse beziehen sich auf G07–G15.

| Prüfung | Ergebnis |
| --- | --- |
| Gezielte Graph-, Komponenten- und ServerApp-Tests | 120 Vitest-Fälle, 32 Chromium-Fälle mit Navigation, Kontrast, Performance, CSP und Layoutmessung sowie 31 Integrationsfälle bestanden |
| Vitest im Projektstamm mit beiden nativen Adaptern | 2.240 Tests in 250 Dateien bestanden |
| Gemeinsame Vertragstests und Clientintegration mit PostgreSQL 17 | 277 und 471 bestanden, fünf optionale Fälle ausgelassen |
| Vollständiger Playwright-Lauf | 120 bestanden. Ein abgebrochener Wiederholungslauf wurde vollständig neu ausgeführt. |
| Zusammengeführte Client-Abdeckung | 90,93 % der Zeilen, 31.657 von 34.813 |
| Rust-Abdeckung des Clients | 90,64 % der Zeilen, 10.108 von 11.152 |
| Geräteadapter, Tauri-Testadapter, TSA- und Vault-Testwerkzeuge, Tauri-Typen und SQLite-Plugin | Builds und Typabgleich bestanden. Zehn Plugin-Tests und ein Dokumentationstest bestanden. |
| Release-Werkzeuge und Referenzdaten | 57 Skripttests bestanden. Referenzdaten für Protokoll, Operationen, Berechnungen und Berichte stimmen überein. |
| Biome, Client- und Server-Typprüfung, Vite und VitePress | Bestanden. Der Produktionsbuild weist auf große JavaScript-Pakete für ServerApp, Rastermodell und PDF hin. |
| Cargo Audit und Prüfung der Sicherheitspatches | Beide Client-Lockdateien bestehen die Prüfung mit neun bzw. vier zugelassenen Warnungen zu nicht mehr gepflegten oder zurückgezogenen Paketversionen. Die Prüfung der vorhandenen IOTA-Patches fand keinen kompatiblen offiziellen Ersatz. |

Für die Abdeckung liefen `pnpm exec vitest run --coverage`, die Suiten `shared` und `client` mit `server/vitest.client.config.ts`, `pnpm exec playwright test`, `node scripts/check_coverage.mjs` mit den jeweiligen Teilberichten und `bash scripts/rust_coverage.sh client`. Hinzu kamen `pnpm run tauri:types:check`, die Cargo-Builds mit `--locked` und Plugin-Tests aus der Client-Pipeline, `node --test scripts/*.test.mjs`, `cargo audit` und `node scripts/check_security_patches.mjs`. Die Server-Typprüfung lief über `node test/reference.ts` und `node node_modules/typescript/bin/tsc --noEmit` im Serververzeichnis, da der lokale Startlink für `tsc` nicht ausführbar war.

Die Prüfungen für den Client-Tag liefen lokal. Die lokale Versionsprüfung vergleicht den Commit-Titel, den annotierten Tag und die vier Versionsdateien. Der Schutz des Tags in GitLab lässt sich damit nicht prüfen. Es gab keinen entfernten GitLab-Lauf, keine Veröffentlichung und keine Paketierung oder Signierung für Linux oder Windows. Die vier optionalen Server-Leistungsmatrizen und der Aufruf eines echten externen Zeitstempeldienstes waren deaktiviert. Die beiden als ignoriert aufgeführten Rust-Hilfstests für Snapshots sind für Kindprozesse vorgesehen. Separate Server-Release- und Installationsjobs gehören zum Server-Tag.

Für die Auslieferung genügt ein neuer Client-Build. Weder Server-Build noch Migration, Protokolländerung oder Neuberechnung vorhandener Daten sind erforderlich.

## Frühere Abnahme G01–G06

Die Ergebnisse ab hier stammen aus der ersten Umsetzung. Ausgangspunkt war `9bb4cce`. Die Graphmodule liegen unter `src/lib/serverSync/graph/`, die Komponenten unter `src/components/server/`. Die genannten Commits enthalten jeweils die vollständige Dateiliste und die Prüfungen des betreffenden Stands. Mit `git show --stat <Commit>` lässt sich ein Änderungssatz einzeln einsehen.

| Plan | Geänderte Bereiche | Nachweis |
| --- | --- | --- |
| G01 · `e7ba2ba` | `types.ts`, `identity.ts`, `neighbours.ts`, `read.ts`, `auth.ts`, `calculationInputs.ts` | `read.test.ts` prüft getrennte Schlüssel trotz gemeinsamer CID, Berechtigungen, Wechsel des Lesestempels, Abbruch und Wiederholung. |
| G02 · `210ceb1`, `2f14d6c`, `4b327a7` | `ServerApp.vue`, `workspaceView.ts`, `ServerGraphAccordion.vue`, `ServerGraphLink.vue`, `ServerGraphView.vue`, `GraphCanvas.vue`, `GraphList.vue`, `GraphInspector.vue`, `view.ts` und Einstiege in Suche, FMK, Messobjekt, Gebinde, Messung und Abrechnung | T01–T03, T12–T13. Komponententests und Chromium prüfen den geschlossenen Start, den Rollenwechsel, die exakte Rückkehr und die Bedienung bei blockiertem Graphmodul. |
| G03 · `d5553cf`, `d37e31b`, `218c85e` | `fachgraph.ts`, `graph/raster.ts`, `serverSync/raster.ts` und die Testkampagne | T04–T06. `fachgraph.test.ts` und `history.test.ts` prüfen die Bindungen, Zellzuordnungen und Nachmessungen. Die Zellmaxima und fehlenden Werte des fünften Gebindes stimmen in beiden Einheiten mit der Rasteransicht überein. |
| G04 · `dbf7daf`, `1a28cef` | `dependencies.ts`, `reportLinks.ts`, `calculationInputs.ts`, `releaseAssessments.ts`, `releaseAssessment.ts`, `releaseEval.ts`, `calculations/release.ts`, `reportCoverage.ts` und die gemeinsame Faktorauswahl und Überwachung in `packages/reports` | T07–T10, T14. `dependencies.test.ts`, `objectMembership.test.ts`, `reports.test.ts`, `reportInvalidationConfirmation.test.ts` und `sharedCalculation.test.ts` prüfen Pfade, verwendete Quellen, Überwachung, Ersatzberichte und den Umgang mit fehlenden Originalen. |
| G05 · `8a4efbb`, `2528b7c` | `versions.ts`, `history.ts`, `replica.ts`, `businessAudit.ts`, `reportAudit.ts`, `reset.ts`, `GraphTimeline.vue`, `GraphComparison.vue` | T10–T12. `history.test.ts`, `businessAudit.test.ts` und `reportAudit.test.ts` prüfen Sammeloperationen, Köpfe, Auflösung, Löschung, Invalidierung und Loglücken. |
| G06 · `6709722`, `ba00ea9`, `299f1c0`, `68eacd9`, `ce47083`, `7d4c684` | `performance.ts`, `replica.ts`, `window.ts`, Anordnung und Filter, `scale.test.ts`, `replicaBatch.test.ts`, `ServerGraphAccordion.test.ts`, `e2e/server-graph.spec.ts`, Kontrasttests und Dokumentation | T01–T14. Geprüft sind auch 20 Öffnungen ohne wachsende Anzahl von Ereignisbehandlern, Abbruch, der große Bestand und beide Farbschemata bei 1300 × 840 und 1920 × 1080 Pixeln. |

### Reproduzierbare Testkampagne

`src/lib/serverSync/__tests__/graph/signedCampaign.ts` erzeugt den Testbestand mit eigenen Testschlüsseln. Die zugehörigen fachlichen Testdaten stehen in `campaign.ts`. Die Tests benötigen weder ein fremdes Archiv noch produktive Benutzer- oder Sitzungsdaten. Es wurde keine produktive Datenbank wiederhergestellt oder migriert.

- Die Generation 3 beginnt mit dem Reset an Position 430 und 226 Stammdaten aus einem Manifest. Bis 530 folgen 99 angenommene Operationen und ein Sicherheitsereignis. Die Tests prüfen 102 neue Objektfassungen und 22 aktuelle Fachdatensätze.
- Die kompakte Anzeige besteht aus 22 Knoten und 21 Kanten. Sieben von zehn Messungen binden eine ältere Gebindefassung. Sechs Messungen gehören zum fünften Gebinde. Der Basisvektor hat das Jahr 2030, die Jahresauswahl liefert 2026.
- Fünf MC2-Reihen mit je 52 Punkten und vier zusätzliche GS-Zuordnungen belegen 260 Zellen mit 264 Zuordnungen. Eine GS-Messung hat keine Zellzuordnung. Eine Kontrollmessung verdrängt keinen Beitrag.
- Die lange Reihe enthält 58 Fassungen und 57 direkte Elternbeziehungen. Bei Position 504 bindet die Messung die Gebindefassung von 451. Bei 505 bleibt diese Bindung erhalten. Bei 508 bindet sie 507. Bei 522 weicht der aktuelle Stand wieder ab. Das Sicherheitsereignis bei 518 lässt die Beziehungen unverändert.

### Ausführung

Der native Geräteadapter wird gemäß der Projektanleitung gebaut. Die folgenden Befehle laufen vom Repository-Stamm aus.

```sh
export FMBLOG_DEVICE_ADAPTER="$PWD/packages/domain/target/debug/examples/device_adapter"
pnpm lint
pnpm exec vitest run src/lib/serverSync/__tests__/graph src/components/server/__tests__/ServerGraph src/__tests__/ServerApp.test.ts
pnpm exec playwright test e2e/server-graph.spec.ts e2e/server-navigation.spec.ts e2e/server-keyboard-contrast.spec.ts e2e/server-performance.spec.ts e2e/csp.spec.ts
pnpm build
pnpm run docs:build
```

Alle 81 ausgewählten Vitest-Fälle und 23 Chromium-Fälle bestanden. Diese Zahlen sind in den vollständigen Läufen enthalten.

| Prüfung | Ergebnis |
| --- | --- |
| Vitest im Projektstamm mit nativem Geräte- und Tauri-Testadapter | 2.201 bestanden |
| Gemeinsame Vertragstests und Integrationstests des Clients mit PostgreSQL 17 in einer leeren Testinstanz | 277 und 471 bestanden, fünf optionale Fälle ausgelassen |
| Playwright mit Chromium | 111 bestanden |
| Gemeinsame Client-Abdeckung aus Unit-, Integrations-, Vertrags- und Browsertests | 90,60 % der Zeilen |
| Biome, Typprüfungen für Client und Server, Vite und VitePress | bestanden |

Vier optionale Leistungsmatrizen des Servers und der Test mit einem echten externen Zeitstempeldienst waren nicht aktiviert. Die Desktopmessung verwendete eigene Testdaten. Die Größenwarnung beim Produktionsbuild betrifft bestehende Pakete. Der Client lädt den separaten JavaScript-Code der Graphansicht beim ersten Öffnen (85,65 kB, mit gzip 29,40 kB).

## Frühere Desktopmessung G01–G06

Bei der Testkampagne dauerte das erste Öffnen in 95 % der Fälle höchstens **152 ms**, das erneute Laden höchstens **29 ms**. Bei 1.000 und 10.000 Messungen lag das 95. Perzentil (p95) für das Öffnen bei 375 bzw. 496 ms. Über alle drei Bestandsgrößen betrug der höchste p95-Wert für lokale Fokus- und Filterwechsel 57 ms. Diese Wechsel lösten keine SQL-Abfragen aus. Die vollständige Logprüfung bis Position 530 benötigte bei der Kampagne 983 ms, der anschließende Wechsel zu Position 505 im Speicher 35 ms (jeweils p95).

Bei geschlossener Ansicht wurden in beiden Varianten gleich viele SQL-Abfragen und keine graphbedingten Netzabrufe gemessen. In acht abwechselnd ausgeführten Laufpaaren mit je 30 Durchgängen betrug der p95-Wert bei der Anmeldung 460 ms ohne und 461 ms mit Graph. Bei der Rückkehr zur Übersicht waren es 156 und 166 ms (+6,4 %). Zwei der acht Laufpaare überschritten dabei die Schwelle von 5 %.

Zur Kontrolle wechselte derselbe Desktopprozess für 240 Paare die Reihenfolge mit und ohne montierten Akkordeonkopf. Dabei wurden die Anmeldung und die Rückkehr zur Übersicht jeweils identisch ausgelöst. Bis zum nächsten Bildaufbau vergingen ohne und mit Kopf bei der Anmeldung 519 und 479 ms, bei der Rückkehr 204 und 170 ms (p95). Der Median der paarweisen Differenzen war in beiden Fällen 0 ms. Ein DOM-Beobachter maß bei der Rückkehr 199 und 165 ms bis zur Bedienbarkeit (p95). Für den Ladevorgang der Übersicht allein lagen die p95-Werte bei 188 und 154 ms. Die Zeit vom Ende dieses Vorgangs bis zur Bedienbarkeit betrug in beiden Varianten 11 ms (p95). Der Aufschlag aus dem Vergleich getrennter Builds ließ sich so nicht reproduzieren.

### Messbedingungen

Die Messung lief unter Debian 13 auf einem AMD Ryzen Threadripper PRO 3995WX mit WebKitGTK 2.54.3 und einem virtuellen Bildschirm. Der gebaute Tauri-Client verwendete ein Fenster von 1300 × 840 Pixeln, das native SQLite-Plugin, eine eigene Testreplik, einen geprüften Checkpoint und Testschlüssel. Ein temporärer Testeinstieg ersetzte die Anmeldung und lieferte angeforderte Originale aus lokalen Testdateien. Er lief mit optimiertem Frontend im Vite-Modus `test` und mit einem Rust-Release-Build. Die Messung erfasst weder eine echte Netzlaufzeit noch den Start des Betriebssystems oder der WebView.

- **Übersicht** misst nach dem Absenden der vorbereiteten Anmeldung bis zu bedienbaren Kennzahlen und Aktivitäten. Warm bedeutet Rückkehr aus der Suche. Für die getrennten Builds basiert die Kontrollfassung auf `9bb4cce` mit derselben optimierten SQLite-Abfrage. In der zweiten Messreihe wechselte die Anwendung im selben Prozess zwischen ausgeblendetem und montiertem Akkordeonkopf. Die geschlossene Graphansicht lädt kein Graphmodul und führt keine Graphabfrage aus.
- **Öffnen** beginnt beim Betätigen des Schalters. Das Ende ist die bedienbare Zeichnung. Kalt bedeutet eine frisch montierte Ansicht bei offener Replik. Der erste Durchgang enthält zusätzlich den Modulabruf. Warm bedeutet **Neu laden** bei unverändertem Lesestempel. Der Datenbestand liegt bereits lokal vor.
- **Fokus und Filter** bezeichnen die erste und die wiederholte lokale Bedienung nach dem Aufbau des Index. Bei der Kampagne wurde das fünfte Gebinde mit sechs Messungen gewählt, bei den Lasttests die FMK. **Nachbarschaft** misst gesondert die Prüfung eines zurückgestellten Teilbaums und die Wiederholung im selben Ausschnitt.
- **Fassungen** prüft bei der Kampagne die lange Messreihe. Bei den größeren Beständen wurde ein einzelnes Gebinde aus dem geladenen Teilbaum gewählt. Warm bedeutet jeweils erneutes Laden derselben Versionsansicht. **Log** umfasst die Prüfung der Publikationsfolge 430 bis 530 und anschließend die Auswahl von Position 505 im Speicher. **GS** misst den Abruf eines bewusst aus der Testreplik entfernten Originals über den simulierten Transport und den folgenden lokalen Treffer.
- Die beiden größeren Repliken erzeugt `server/test/performanceFixture.ts` mit 100 bzw. 1.000 Gebinden und je zehn Messungen. Der zusätzliche Vitest-Lastfall prüft 1.000 und 10.000 Messungen mit je 52 MC2-Punkten.

### Auswahl und Kosten

Die erste Ansicht liest bei großen Beständen die Hierarchie aus der lokalen Projektion und prüft die ausgewählten Fassungen samt Eltern. Erst nach dieser Prüfung erscheinen die fachlichen Angaben. Die Anfangsansicht bündelt überzählige Elemente und zeigt höchstens 100 Knoten und 200 Kanten. Raster und aktuelle Bewertungen prüfen weiterhin das vollständige Inventar. Diese Prüfung umfasst auch ausgeblendete Geschwistergebinde und kann in großen Beständen deutlich länger dauern als der lokale Fokuswechsel.

Ein Vergleich derselben 100 Versionsschlüssel über 30 Wiederholungen zeigte im SQLite-Abfrageplan, dass der frühere Join die JSON-Liste für viele gespeicherte Fassungen erneut durchlief. Mit `CROSS JOIN` beginnt die Suche bei der kleinen Liste. Der vorhandene Schlüssel wird mit Datenbank, Generation, Typ, Objekt-ID und CID vollständig genutzt. Bei 1.000 Messungen sank der p95-Wert der isolierten Abfrage von 245,0 auf 0,62 ms, bei 10.000 von 2.328,7 auf 0,56 ms. Ein neuer Datenbankindex und ein Layout-Worker waren für die gemessenen Bestände nicht erforderlich.

Der erste Wechsel zur Historie eines Gebindes im Bestand mit 10.000 Messungen beanspruchte in einer Vorprobe 16.568 ms. Davon entfielen 16.100 ms auf die Prüfung aller aktuellen Fassungen. Die Versionsansicht liest jetzt nur die Zweigenden und die zentrale Fassung des betreffenden Objekts und prüft dessen Historie. In 30 Wiederholungen lag der Median bei 55 ms, das 95. Perzentil bei 71 ms. Ein solcher Teilbestand darf später keine vollständige Abfrage ersetzen. Dies prüft `server/test/replicaBatch.test.ts` auch beim Wechsel zum lokalen Modus.

### Messprotokoll

Die Tabelle umfasst 960 Graphmessungen und 1.920 Aufrufe der Übersicht. Alle Zeiten sind Millisekunden. Für p50 und p95 wurde in der sortierten Stichprobe jeweils der Messwert am aufgerundeten Rang für 50 bzw. 95 % gewählt. Aufrufe, SQL-Lesezugriffe und Originalabrufe gelten je Durchgang, Fehler sind Summen. Ein Wert von 0 ms liegt unter der zeitlichen Auflösung. Der Messpunkt `graph-display` umfasst die erste Anzeige bis zum nächsten Bildaufbau, `graph-history` liegt innerhalb der Beziehungsermittlung. Die Phasen überlappen sich und lassen sich daher nicht addieren. Die Reihenfolge der Diagnoseereignisse ordnet SQL-Lesezugriffe den jeweiligen Phasen zu. Die Diagnostik speichert keine SQL-Texte, Benutzernamen oder Originaldaten.

| Fall | n | p50 | p95 | Max. | SELECTs | Abrufe | Fehler |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Ohne Graph · kalt | 240 | 394 | 460 | 653 | 62 | 0 | 0 |
| Geschlossen · kalt | 240 | 400 | 461 | 652 | 62 | 0 | 0 |
| Ohne Graph · warm | 240 | 134 | 156 | 221 | 26 | 0 | 0 |
| Geschlossen · warm | 240 | 136 | 166 | 298 | 26 | 0 | 0 |
| Im selben Prozess ohne Kopf · kalt | 240 | 411 | 519 | 821 | 62 | 0 | 0 |
| Im selben Prozess mit Kopf · kalt | 240 | 410 | 479 | 855 | 62 | 0 | 0 |
| Im selben Prozess ohne Kopf · warm | 240 | 135 | 204 | 288 | 26 | 0 | 0 |
| Im selben Prozess mit Kopf · warm | 240 | 136 | 170 | 278 | 26 | 0 | 0 |
| Kampagne Öffnen kalt | 30 | 137 | 152 | 405 | 16 | 0 | 0 |
| Kampagne Öffnen warm | 30 | 24 | 29 | 30 | 6 | 0 | 0 |
| Kampagne Fokus kalt | 30 | 10 | 39 | 112 | 0 | 0 | 0 |
| Kampagne Filter kalt | 30 | 8 | 12 | 16 | 0 | 0 | 0 |
| Kampagne Fokus warm | 30 | 7 | 10 | 12 | 0 | 0 | 0 |
| Kampagne Filter warm | 30 | 8 | 11 | 12 | 0 | 0 | 0 |
| Kampagne Fassungen kalt | 30 | 339 | 428 | 582 | 14 | 0 | 0 |
| Kampagne Fassungen warm | 30 | 18 | 46 | 52 | 6 | 0 | 0 |
| Kampagne Log kalt | 30 | 810 | 983 | 1243 | 118 | 0 | 0 |
| Kampagne Log warm | 30 | 20 | 35 | 45 | 6 | 0 | 0 |
| Kampagne GS kalt | 30 | 5 | 10 | 10 | 6 | 1 | 0 |
| Kampagne GS warm | 30 | 2 | 3 | 3 | 4 | 0 | 0 |
| 1.000 Öffnen kalt | 30 | 336 | 375 | 474 | 16 | 0 | 0 |
| 1.000 Öffnen warm | 30 | 29 | 33 | 34 | 6 | 0 | 0 |
| 1.000 Fokus kalt | 30 | 5 | 7 | 8 | 0 | 0 | 0 |
| 1.000 Filter kalt | 30 | 55 | 57 | 64 | 0 | 0 | 0 |
| 1.000 Fokus warm | 30 | 4 | 5 | 5 | 0 | 0 | 0 |
| 1.000 Filter warm | 30 | 53 | 56 | 57 | 0 | 0 | 0 |
| 1.000 Nachbarschaft kalt | 30 | 200 | 226 | 274 | 16 | 0 | 0 |
| 1.000 Nachbarschaft warm | 30 | 20 | 42 | 52 | 6 | 0 | 0 |
| 1.000 Fassungen kalt | 30 | 43 | 68 | 151 | 23 | 0 | 0 |
| 1.000 Fassungen warm | 30 | 20 | 25 | 25 | 6 | 0 | 0 |
| 10.000 Öffnen kalt | 30 | 446 | 496 | 580 | 16 | 0 | 0 |
| 10.000 Öffnen warm | 30 | 27 | 28 | 30 | 6 | 0 | 0 |
| 10.000 Fokus kalt | 30 | 42 | 51 | 51 | 0 | 0 | 0 |
| 10.000 Filter kalt | 30 | 7 | 9 | 35 | 0 | 0 | 0 |
| 10.000 Fokus warm | 30 | 41 | 45 | 45 | 0 | 0 | 0 |
| 10.000 Filter warm | 30 | 7 | 9 | 29 | 0 | 0 | 0 |
| 10.000 Nachbarschaft kalt | 30 | 373 | 391 | 395 | 16 | 0 | 0 |
| 10.000 Nachbarschaft warm | 30 | 21 | 33 | 34 | 6 | 0 | 0 |
| 10.000 Fassungen kalt | 30 | 55 | 71 | 170 | 23 | 0 | 0 |
| 10.000 Fassungen warm | 30 | 20 | 25 | 38 | 6 | 0 | 0 |

<details>
<summary>Einzelphasen der Graphansicht je 30 Durchgänge</summary>

| Fall | Phase | p50 | p95 | Max. | Aufrufe | SELECTs | Fehler |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Kampagne Öffnen kalt | Lesen | 22 | 33 | 66 | 2 | 11 | 0 |
| Kampagne Öffnen kalt | Prüfen | 64 | 77 | 133 | 1 | 5 | 0 |
| Kampagne Öffnen kalt | Beziehungen | 0 | 1 | 2 | 1 | 0 | 0 |
| Kampagne Öffnen kalt | Anordnen | 0 | 1 | 2 | 4 | 0 | 0 |
| Kampagne Öffnen kalt | Erstanzeige | 104 | 119 | 358 | 1 | 16 | 0 |
| Kampagne Öffnen warm | Lesen | 10 | 15 | 15 | 2 | 6 | 0 |
| Kampagne Öffnen warm | Beziehungen | 0 | 1 | 1 | 1 | 0 | 0 |
| Kampagne Öffnen warm | Anordnen | 0 | 1 | 1 | 2 | 0 | 0 |
| Kampagne Fokus kalt | Anordnen | 0 | 1 | 1 | 2 | 0 | 0 |
| Kampagne Filter kalt | Anordnen | 0 | 1 | 1 | 2 | 0 | 0 |
| Kampagne Fokus warm | Anordnen | 0 | 1 | 1 | 2 | 0 | 0 |
| Kampagne Filter warm | Anordnen | 0 | 1 | 1 | 2 | 0 | 0 |
| Kampagne Fassungen kalt | Lesen | 16 | 34 | 43 | 2 | 6 | 0 |
| Kampagne Fassungen kalt | Beziehungen | 309 | 396 | 521 | 1 | 8 | 0 |
| Kampagne Fassungen kalt | Anordnen | 0 | 1 | 2 | 4 | 0 | 0 |
| Kampagne Fassungen warm | Lesen | 11 | 39 | 45 | 2 | 6 | 0 |
| Kampagne Fassungen warm | Beziehungen | 1 | 1 | 3 | 1 | 0 | 0 |
| Kampagne Fassungen warm | Anordnen | 0 | 1 | 1 | 2 | 0 | 0 |
| Kampagne Log kalt | Lesen | 9 | 22 | 37 | 2 | 6 | 0 |
| Kampagne Log kalt | Beziehungen | 791 | 956 | 1213 | 1 | 112 | 0 |
| Kampagne Log kalt | Logprüfung | 790 | 954 | 1212 | 1 | 112 | 0 |
| Kampagne Log kalt | Anordnen | 0 | 1 | 1 | 2 | 0 | 0 |
| Kampagne Log warm | Lesen | 13 | 27 | 28 | 2 | 6 | 0 |
| Kampagne Log warm | Beziehungen | 1 | 1 | 8 | 1 | 0 | 0 |
| Kampagne Log warm | Anordnen | 0 | 1 | 1 | 2 | 0 | 0 |
| 1.000 Öffnen kalt | Lesen | 36 | 53 | 80 | 2 | 11 | 0 |
| 1.000 Öffnen kalt | Prüfen | 124 | 138 | 185 | 1 | 5 | 0 |
| 1.000 Öffnen kalt | Beziehungen | 0 | 1 | 2 | 1 | 0 | 0 |
| 1.000 Öffnen kalt | Anordnen | 0 | 1 | 3 | 4 | 0 | 0 |
| 1.000 Öffnen kalt | Erstanzeige | 180 | 200 | 426 | 1 | 16 | 0 |
| 1.000 Öffnen warm | Lesen | 17 | 19 | 19 | 2 | 6 | 0 |
| 1.000 Öffnen warm | Beziehungen | 0 | 1 | 1 | 1 | 0 | 0 |
| 1.000 Öffnen warm | Anordnen | 0 | 1 | 1 | 2 | 0 | 0 |
| 1.000 Fokus kalt | Anordnen | 0 | 1 | 1 | 2 | 0 | 0 |
| 1.000 Filter kalt | Anordnen | 0 | 1 | 1 | 2 | 0 | 0 |
| 1.000 Fokus warm | Anordnen | 0 | 1 | 1 | 2 | 0 | 0 |
| 1.000 Filter warm | Anordnen | 0 | 1 | 1 | 2 | 0 | 0 |
| 1.000 Nachbarschaft kalt | Lesen | 36 | 57 | 58 | 2 | 11 | 0 |
| 1.000 Nachbarschaft kalt | Prüfen | 146 | 172 | 174 | 1 | 5 | 0 |
| 1.000 Nachbarschaft kalt | Beziehungen | 0 | 1 | 1 | 1 | 0 | 0 |
| 1.000 Nachbarschaft kalt | Anordnen | 0 | 1 | 1 | 2 | 0 | 0 |
| 1.000 Nachbarschaft warm | Lesen | 9 | 28 | 31 | 2 | 6 | 0 |
| 1.000 Nachbarschaft warm | Beziehungen | 0 | 1 | 2 | 1 | 0 | 0 |
| 1.000 Nachbarschaft warm | Anordnen | 0 | 1 | 1 | 2 | 0 | 0 |
| 1.000 Fassungen kalt | Lesen | 17 | 32 | 42 | 2 | 10 | 0 |
| 1.000 Fassungen kalt | Prüfen | 6 | 15 | 28 | 1 | 5 | 0 |
| 1.000 Fassungen kalt | Beziehungen | 13 | 15 | 34 | 1 | 8 | 0 |
| 1.000 Fassungen kalt | Anordnen | 0 | 0 | 0 | 2 | 0 | 0 |
| 1.000 Fassungen warm | Lesen | 10 | 18 | 19 | 2 | 6 | 0 |
| 1.000 Fassungen warm | Beziehungen | 0 | 1 | 1 | 1 | 0 | 0 |
| 1.000 Fassungen warm | Anordnen | 0 | 0 | 1 | 2 | 0 | 0 |
| 10.000 Öffnen kalt | Lesen | 200 | 224 | 254 | 2 | 11 | 0 |
| 10.000 Öffnen kalt | Prüfen | 120 | 161 | 167 | 1 | 5 | 0 |
| 10.000 Öffnen kalt | Beziehungen | 0 | 1 | 2 | 1 | 0 | 0 |
| 10.000 Öffnen kalt | Anordnen | 0 | 2 | 2 | 4 | 0 | 0 |
| 10.000 Öffnen kalt | Erstanzeige | 336 | 385 | 547 | 1 | 16 | 0 |
| 10.000 Öffnen warm | Lesen | 17 | 18 | 18 | 2 | 6 | 0 |
| 10.000 Öffnen warm | Beziehungen | 0 | 1 | 1 | 1 | 0 | 0 |
| 10.000 Öffnen warm | Anordnen | 0 | 1 | 1 | 2 | 0 | 0 |
| 10.000 Fokus kalt | Anordnen | 0 | 1 | 1 | 2 | 0 | 0 |
| 10.000 Filter kalt | Anordnen | 0 | 1 | 1 | 2 | 0 | 0 |
| 10.000 Fokus warm | Anordnen | 0 | 1 | 1 | 2 | 0 | 0 |
| 10.000 Filter warm | Anordnen | 0 | 1 | 2 | 2 | 0 | 0 |
| 10.000 Nachbarschaft kalt | Lesen | 203 | 213 | 214 | 2 | 11 | 0 |
| 10.000 Nachbarschaft kalt | Prüfen | 155 | 177 | 179 | 1 | 5 | 0 |
| 10.000 Nachbarschaft kalt | Beziehungen | 0 | 1 | 1 | 1 | 0 | 0 |
| 10.000 Nachbarschaft kalt | Anordnen | 0 | 1 | 1 | 2 | 0 | 0 |
| 10.000 Nachbarschaft warm | Lesen | 9 | 22 | 22 | 2 | 6 | 0 |
| 10.000 Nachbarschaft warm | Beziehungen | 1 | 1 | 1 | 1 | 0 | 0 |
| 10.000 Nachbarschaft warm | Anordnen | 0 | 1 | 1 | 2 | 0 | 0 |
| 10.000 Fassungen kalt | Lesen | 23 | 32 | 34 | 2 | 10 | 0 |
| 10.000 Fassungen kalt | Prüfen | 11 | 15 | 25 | 1 | 5 | 0 |
| 10.000 Fassungen kalt | Beziehungen | 12 | 17 | 20 | 1 | 8 | 0 |
| 10.000 Fassungen kalt | Anordnen | 0 | 0 | 0 | 2 | 0 | 0 |
| 10.000 Fassungen warm | Lesen | 10 | 20 | 32 | 2 | 6 | 0 |
| 10.000 Fassungen warm | Beziehungen | 0 | 1 | 1 | 1 | 0 | 0 |
| 10.000 Fassungen warm | Anordnen | 0 | 0 | 1 | 2 | 0 | 0 |

</details>

## Rücknahme

Um eine einzelne Zusatzdarstellung auszublenden, genügt es, ihren Eintrag aus `options` in `layouts/registry.ts` zu entfernen. Die Klassik bleibt jeweils als erster Eintrag erhalten. `choice` und `normalize` fangen auch ältere Zustände ohne gültige Auswahl ab. Die Rücknahme ändert keine gespeicherten Fachdaten.

Für eine Rücknahme der gesamten Graphansicht die Einbindung in `ServerApp.vue`, die Kontextaktionen einschließlich Suche und die Wiederherstellung des Graphzustands gemeinsam zurücknehmen. Die bestehenden Dialoge, Synchronisation, Audit und Abrechnung funktionieren auch bei fehlendem Graphmodul. Die Änderungen erfordern weder eine Datenbankmigration noch neue signierte Felder oder ein geändertes API-Protokoll.
