# Graphansicht

Öffnen Sie auf der **Übersicht** unter **Synchronisationsdetails** die **Graphansicht**. Wenn Sie eine Messung oder ein Gebinde bereits gefunden haben, wählen Sie in der Suche oder im Fachdialog **Im Graphen zeigen**. Der Graph öffnet sich am ausgewählten Eintrag.

Sie benötigen Leserechte für FMK und Nuklidvektoren oder ein Administratorkonto. Die Ansicht dient zum Lesen. Zum Bearbeiten öffnen Sie den zuständigen Fachdialog. Dort gelten dessen eigene Rechte.

## Eine Darstellung wählen

Wählen Sie neben der Graphart die **Darstellung**. Beim ersten Öffnen ist **Klassisch** eingestellt. Jeder Reiter merkt sich seine Wahl, solange Sie in diesem Arbeitsablauf bleiben. Beim Wechsel bleiben der Ausschnitt, die ausgewählte Beziehung, Filter und Vergleichspartner erhalten. Der Wechsel löst weder eine Berechnung noch eine Prüfung des Logs aus.

| Reiter | Klassisch | Weitere Darstellungen |
| --- | --- | --- |
| Fachgraph | Spalten nach Objekttyp | **Radial Tree** zeigt die Hierarchie um ein Zentrum. In **Verschachtelte Gruppen** erkennen Sie, welche Karten zusammengehören. |
| Abhängigkeitsgraph | Spalten nach Objekttyp | **Gerichtete Schichten** zeigen die Schritte vom Ergebnis zur Eingabe. Im **Force-Graph** sehen Sie gemeinsam genutzte Quellen. |
| Versionsgraph | Versionsfolge mit festen Statuszeilen | **Gerichtete Versionsspuren** ordnen nach Veröffentlichung. Der **Verzweigte Versionsbaum** zeigt die Abstammung. |

Mit **Als Liste** lesen Sie dieselben Einzelbelege als Tabelle. Die Wahl der Darstellung ist so lange gesperrt. **Als Grafik** führt zur letzten Zeichnung zurück. Falls eine Darstellung nicht geladen werden kann, bleibt die klassische Ansicht mit allen Belegen des Ausschnitts verfügbar.

## 1. Von der Messung zur gebundenen Gebindefassung

1. Suchen Sie im **Fachgraphen** nach der Messnummer. Wählen Sie den passenden Treffer. **Umgebung** zeigt die direkten Nachbarn. Erhöhen Sie die Tiefe, um über das Gebinde bis zum Messobjekt und zur Freimesskampagne (FMK) zu gelangen.
2. Wählen Sie den Pfeil **gemessen an**. Die Details zeigen die Messfassung als Quelle und die Gebindefassung, die beim Speichern der Messung gebunden wurde. Die CID ist die vollständige Inhaltskennung der Fassung.
3. Bei **ältere Gebindefassung gebunden** können Sie die gebundene Fassung öffnen und mit der Fassung der Ansicht vergleichen. Das Gebinde bleibt dasselbe. Der Hinweis allein macht die Messung nicht ungültig.
4. Über **Raster einblenden** am Gebinde gelangen Sie zu den Flächen und Zellen. Wählen Sie eine Fläche aus. **Messpunkte und Zuordnungen** an der Messung zeigt auch Punkte ohne Zelle. Bei aufgeteilten MC2-Dateien kann die Punktnummer im Original von der Nummer innerhalb der Messung abweichen.

Zwei Beiträge auf derselben Zelle können gleichzeitig gelten. Eine MC2-Nachmessung löst einen ausdrücklich bezeichneten älteren Punkt nur auf der jeweiligen Zelle ab. Bleibt er auf einer anderen Zelle wirksam, kann er weiter in die Bewertung eingehen. Bei einer ungültig gewordenen Nachmessung prüfen Sie die Wirkung erneut. Ein GS-Beitrag bezieht sich auf die ganze Messung.

Mit **Rasterwerte berechnen** sehen Sie für jede Zelle die Maxima, die maßgeblichen Beiträge und die Zahl der fehlenden Werte. Wenn sich eine Messfassung nicht prüfen lässt, kann auch ihre Zuordnung zum Gebinde offen sein. Dann bleiben die belegten Zuordnungen sichtbar. Die Ansicht zeigt **Wirkung ungeklärt** und setzt die Berechnung der Maxima aus.

### Eine Gruppe untersuchen

Im **Radial Tree** lesen Sie die Hierarchie von der FMK über Messobjekte und Gebinde bis zu den Messungen. Wählen Sie ein Gebinde und **Als Zentrum**. Sein Zweig rückt in die Mitte. Über **Zum Ausgangspunkt** gelangen Sie zurück. Winkel und Entfernungen sagen nichts über die Messwerte aus. Die Pfeile zeigen immer zum Bezug.

In der Darstellung **Verschachtelte Gruppen** markiert ein Rahmen die Zugehörigkeit. Über den kleinen Pfeil **↖** neben der Karte sehen Sie den Elternbezug und können die **Quellfassung** oder die **gebundene Fassung** öffnen. Das ist besonders wichtig, wenn die Messung noch eine ältere Fassung des Gebindes verwendet.

**Gruppe schließen** blendet die zugehörigen Karten aus. Der Gruppenkopf zeigt weiterhin die Beziehungen des Zweigs. Wählen Sie bei einem Pfeil mit Anzahl einen Einzelbeleg, um die beteiligten Karten zu sehen. **Gruppe öffnen** stellt den Zweig wieder her. Das Aufklappen lädt keine weiteren Daten.

::: details Beispiel mit fünf Gebinden in allen drei Darstellungen

![Klassische Spalten mit dem ausgewählten Gebinde G-5](../screenshots/graph-fach-classic.png)

![G-5 im Zentrum des Radial Tree mit sechs Messungen](../screenshots/graph-fach-radial.png)

![Verschachtelte Gruppen mit aufgeklapptem Gebinde G-5 und den Messungen von O-2](../screenshots/graph-fach-nested.png)

:::

## 2. Eine Bewertung oder die Folgen einer Änderung prüfen

Wählen Sie ein Gebinde und **Woraus berechnet?**. Kontrollieren Sie das **Rechendatum**. Im **Abhängigkeitsgraphen** führen die Pfeile von der Bewertung zu ihren Eingaben. Auch ausgeblendete Geschwistergebinde können den gemeinsamen Freigabepfad des Messobjekts bestimmen. Filter und Tiefe ändern nur den Ausschnitt.

- Die FMK kann beispielsweise einen Basisvektor für 2030 binden, während bei einer Messung von 2026 der Jahresvektor für 2026 maßgeblich ist. Prüfen Sie beim Ergebnis die Jahresauswahl, die Bestätigung für Gerät und Pfad sowie die Herkunft von SW und KF.
- Öffnen Sie die Erklärung eines Ergebnisses, um den maßgeblichen Messpunkt oder das verwendete GS-Original zu finden. **Quelle öffnen** führt zum Nachweis. Das Maximum in einer Rasterzelle und der maßgebliche Beitrag zur Bewertung können verschieden sein.
- Wählen Sie an einer Eingabe **Was wäre betroffen?**. Bei offenen Kandidaten können Sie **Bewertungen prüfen**. Ein überwachter Freigabewert kann bei einer Änderung eine Prüfung auslösen, auch wenn er bei der Berechnung nicht verwendet wurde.

| Anzeige | Was sie belegt |
| --- | --- |
| Für die Bewertung verwendet | Der Rechenweg hat diese Eingabe herangezogen. |
| Im Bericht enthalten | Der geprüfte Bericht enthält die Fassung, gegebenenfalls nur im mitgeführten Katalog. |
| Bei Änderung möglicherweise betroffen | Eine Auswahl- oder Überwachungsregel trifft zu. Die tatsächliche Auswirkung kann noch offen sein. |
| Ungültig seit Veröffentlichung … | Eine bestätigte Invalidierung liegt vor. Prüfen Sie Position, Ursache und gegebenenfalls die ersetzende Abrechnung. |

Bei einer Abrechnung öffnet **Stand der Abrechnung** die im Bericht gesicherte Auswahl. Eine ältere Abrechnung wird nach dem damaligen Berichtsschema gelesen. Für die verbindliche Bewertung ist der [geprüfte Bericht](./reports.md) maßgeblich.

### Gemeinsame Quellen finden

Wählen Sie unter **Darstellung** **Gerichtete Schichten**. Folgen Sie vom Ergebnis den Pfeilen zu seinen Eingaben. **Pfade im Ausschnitt** hebt die ein- und ausgehenden Wege der Auswahl hervor. Bei **Was wäre betroffen?** lesen Sie die eingehenden Pfeile zur gewählten Quelle in Gegenrichtung. Schon berechnete Abhängigkeiten bleiben erkennbar. Offene Kandidaten werden erst mit **Bewertungen prüfen** neu untersucht.

Im **Force-Graph** bewegen sich die Karten nur während der Anordnung. Ob zwei benachbarte Karten tatsächlich zusammenhängen, erkennen Sie an den Pfeilen. Wählen Sie **Anhalten**, um die Zeichnung sofort anzuhalten. Verschieben Sie zum Beispiel den Jahresvektor und wählen Sie **Fixieren**. **Neu anordnen** startet die Bewegung unter Beibehaltung der Fixierungen. Bei reduzierter Bewegung sehen Sie direkt das Ergebnis. Ab 251 Karten öffnet sich derselbe Ausschnitt klassisch.

::: details Beispiel für eine Bewertung mit gemeinsamem Freigabepfad

![Klassische Spalten mit zwei Gebinden und gemeinsamem Pfad 2a](../screenshots/graph-dependencies-classic.png)

![Gerichtete Schichten mit hervorgehobenen Pfaden zu Eingaben](../screenshots/graph-dependencies-layered.png)

![Force-Graph nach Ende der Bewegung mit ausgewähltem Jahresvektor für 2026](../screenshots/graph-dependencies-force.png)

:::

## 3. Änderungen und frühere Stände verfolgen

Wechseln Sie am ausgewählten Objekt zum **Versionsgraphen**. In der klassischen Versionsfolge stehen ältere Veröffentlichungen links, neuere rechts. Abstände stellen keine Zeitdauer dar. Pfeile zeigen von einer Fassung zu ihren direkten Vorgängern. Mehrere Vorgänger können eine Konfliktlösung belegen.

Öffnen Sie eine zusammengefasste Folge oder wählen Sie die Fassung direkt aus. **Mit Vorgänger vergleichen** zeigt die geänderten Felder. Sie können auch zwei Fassungen desselben Objekts frei wählen. Eine Sammeloperation kann mehrere Objekte betreffen. Die fachliche Revisionsnummer allein kennzeichnet eine Fassung nicht eindeutig.

| Auswahl | Geltungsbereich |
| --- | --- |
| **Diese Fassung** | Dieses Objekt mit den damals gebundenen Verweisen. |
| **Stand bei Position …** | Der rekonstruierte Bestand an einer geprüften Publikationsposition der aktiven Generation. |
| **Stand der Abrechnung** | Die im betreffenden Bericht belegten Eingaben und Ergebnisse. |
| **Aktuell** | Die vorherige aktuelle Ansicht nach erneuter Prüfung des lokalen Lesestands. |

Für den **Logstand** wählen Sie eine Position über das Zahlenfeld, den Schieberegler oder die vorherige bzw. nächste Änderung. Ein Sicherheitsereignis kann die Position erhöhen, ohne Fachbeziehungen zu verändern. Auch innerhalb eines zusammengehörigen Veröffentlichungsvorgangs kann es mehrere Positionen geben. Die Position belegt keine genaue Uhrzeit. Eine später ungültig gewordene Abrechnung kann am gewählten Stand noch gültig gewesen sein.

### Verzweigung oder Veröffentlichung lesen

In der Darstellung **Gerichtete Versionsspuren** stehen frühere Veröffentlichungen links. Eine neue Spur kann eine konkurrierende Änderung zeigen. Prüfen Sie deren Status an der Karte. Lücken sind verkürzt, Fassungen ohne Veröffentlichung haben einen eigenen Bereich. Eine Klammer **Folge aufklappen** fasst einen längeren Abschnitt zusammen. Sie belegt keine direkte Beziehung zwischen den Enden.

Im **Verzweigten Versionsbaum** liegt der Ursprung oben. Zwei Änderungen mit demselben Vorgänger stehen nebeneinander. An der gemeinsamen Auflösung können Sie unter **Vorgänger zum Vergleich wählen** jeden nachgewiesenen Elternstand einzeln vergleichen. **Pfade im Ausschnitt** zeigt die Wege zu Vorgängern und Nachfolgern. Eine Löschung bleibt in der Historie sichtbar.

::: details Beispiel einer Veröffentlichungsfolge und einer Konfliktauflösung

![Klassische Versionsfolge einer Messung mit zwei Fassungen](../screenshots/graph-versions-classic.png)

![Versionsspuren mit konkurrierenden Änderungen an Position 2 und 3 und der gemeinsamen Auflösung bei Position 4](../screenshots/graph-versions-lanes.png)

![Versionsbaum eines Nuklidvektors mit zwei konkurrierenden Änderungen, Auflösung und Löschung](../screenshots/graph-versions-tree.png)

:::

### Gebindebindung an einer Logposition prüfen

1. Wählen Sie eine Messfassung mit Gebindeverweis und **Gerichtete Versionsspuren**. Wählen Sie **Bindung im geprüften Log vergleichen**. Erst jetzt prüft die Anwendung den lokal verfügbaren Verlauf.
2. Geben Sie die **Vergleichsposition** ein oder wählen Sie eine der angezeigten Änderungen. Oben sehen Sie die damalige zentrale Gebindefassung, darunter die von der damaligen Messung gebundene Fassung. Unter **Fassungen bei Position …** stehen die vollständigen CIDs. Bei einem Gebindewechsel beginnt ein eigener Abschnitt.
3. **Abweichend gebunden** zeigt, dass sich die Fassungen unterscheiden. Daraus allein folgt keine Ungültigkeit. Beachten Sie Hinweise zu fehlenden Nachweisen, Konflikten oder Löschungen. Bei unvollständigem Log können Sie die nachgewiesenen Einzelfassungen weiterhin öffnen.
4. Zum Prüfen des gesamten Bestands wählen Sie **Stand bei Position …**. Der Bindungsvergleich bleibt positionsgenau. Der vollständige Logstand kann bis zum angezeigten Paketende reichen. Über **Aktuell** kehren Sie zur Messfassung und zum bisherigen Vergleich zurück.

## Stand und fehlende Belege

**Bestätigt** zeigt den letzten lokal abgeglichenen zentralen Stand. Offline kann der Server inzwischen weitere Änderungen enthalten. **Mit eigenen lokalen Änderungen** zeigt eine vorläufige Sicht. Achten Sie auf Konflikte, abgelehnte Arbeit, Löschungen und den Gültigkeitsstatus der einzelnen Messung.

Fehlt ein Original oder der Berichtssnapshot, bleibt die betroffene Aussage offen. Wählen Sie bei bestehender Verbindung **Nachweise online laden**. Bei Lücken im Log können Sie die **Publikationsfolge online nachprüfen**. Bei fehlenden Prüfschlüsseln oder fehlerhaften Signaturen prüfen Sie den Abgleich und den [Nachweis im Audit](./search.md). Eine unbekannte Auswirkung lässt sich nicht als Entwarnung lesen.

## Ausschnitt und Bedienung

**Filter und Legende** schaltet Typen, Beziehungen und Zustände getrennt. Dort finden Sie auch Originalprotokolle, Gerätestände, direkte FMK-Verweise und Pfadbestätigungen, sofern diese im Bestand vorliegen. Eine durchgezogene Linie steht für einen gespeicherten Bezug, eine gestrichelte für eine berechnete Abhängigkeit und eine gepunktete für eine mögliche Auswirkung. Über **Eingehend** verfolgen Sie die Verwendung einer Quelle in Gegenrichtung.

Bei großen Beständen zeigt die Startansicht bis zu zehn Einträge je Spalte und die Zahl der zurückgestellten Einträge. **Weitere anzeigen** erweitert den Ausschnitt. Über **Fachnummer im gesamten Bestand suchen** können Sie gezielt Einträge außerhalb des bereits geprüften Ausschnitts laden. Die Auswahl einer Beziehung zeigt bei gebündelten Pfeilen auch die einzelnen Bezüge.

Lange Reihen öffnen sich um die Auswahl herum. Mit **Einpassen** sehen Sie alle eingeblendeten Knoten auf einmal. Wechseln Sie zu **Als Liste**, wenn die Beschriftungen in der Gesamtansicht zu klein sind.

| Aktion | Bedienung |
| --- | --- |
| Werkzeuge, Zeichnung und Details erreichen | Tab oder Umschalt + Tab |
| Benachbarten Knoten wählen | Pfeiltasten |
| Knoten verschieben | Ziehen oder Umschalt + Pfeiltasten |
| Gruppe öffnen oder schließen | G im Radial Tree oder in verschachtelten Gruppen |
| Zentrum setzen oder zurückkehren | Z oder Umschalt + Z im Radial Tree |
| Position fixieren oder lösen | F oder die Schaltfläche in den Details |
| Details oder Erklärung öffnen | Eingabetaste oder Doppelklick |
| Ausschnitt verschieben und zoomen | Freie Fläche ziehen, Strg + Mausrad oder die Zoomschaltflächen |
| Gesamten Ausschnitt sehen | **Einpassen** |
| Mehr Platz für die Zeichnung erhalten | **Vergrößern** |
| Geöffnete Filter bzw. Suche schließen, danach Vergrößerung verlassen | Escape |
| Beziehungen als Text prüfen | **Als Liste** |
| Zum Ausschnitt zurückkehren | Im Fachdialog **Zurück zur Graphansicht** |

**Neu anordnen** entfernt freie Verschiebungen und behält fixierte Positionen bei. **Alle lösen** betrifft nur die gewählte Darstellung. Bei Ringen, Gruppen, Schichten und Spuren können Sie Karten innerhalb ihres Bereichs verschieben. Das Ziehen ändert die Zugehörigkeit eines Objekts nicht. Bei überlappenden Fixierungen können Sie die hervorgehobenen Pins einzeln lösen oder **Überschneidungen lösen** wählen.

**Zurücksetzen** behält die Darstellung und die Fixierungen bei und öffnet geschlossene Gruppen. Über **Zurück zur Graphansicht** im Fachdialog gelangen Sie zur ausgewählten Karte oder Beziehung und zur bisherigen Vergrößerung. Schließen Sie die Graphansicht, beginnt der nächste Aufruf wieder klassisch. Bei Abmeldung, Rechteverlust oder Zurücksetzen des Datenbestands verfällt auch der Rücksprung.
