# Gebindeabrechnung

Die Gebindeabrechnung erzeugt ein PDF im A4-Querformat mit **Tagesabrechnung – Maximalwerte** und anschließend **Gebindeabrechnung – Details**. Vorschau und PDF verwenden denselben eingefrorenen Datenstand.

## Auswahl und zentraler Abschluss

Neue offizielle Abrechnungen erfordern das Recht **Abrechnungen erzeugen** (`reports.create`), eine Online-Anmeldung und einen erreichbaren Dienst. Gleichen Sie lokale Änderungen vorher ab und klären Sie konkurrierende Versionen.

1. Unter **Tagesabrechnung** optional nach FMK filtern und vollständige Messobjekte sowie das Abrechnungsdatum wählen. **Alle vollständigen Messobjekte auswählen** hebt den FMK-Filter auf. Vor dem Signieren werden sämtliche enthaltenen Gebinde angezeigt. Einzelne Mitglieder können nicht ausgelassen werden; fehlende Messungen oder unvollständige Gebinde verhindern den endgültigen Abschluss.
2. **Vorschau erstellen** und beide Teile einschließlich der Hinweise prüfen. Der Dienst erfasst dafür konkrete zentrale Datenversionen.
3. Optional **PDF-Vorschau exportieren** wählen. Der Speicherdialog schlägt `Tagesabrechnung_<Datum>_<FMK>_Vorschau.pdf` vor. Das gemeinsame PDF enthält alle Tagesmaxima und Gebindedetails mit einem diagonalen Wasserzeichen „Vorschau“ auf jeder Seite. Sie können denselben Stand mehrfach exportieren. Dabei erfolgen weder Autorisierung noch Signatur oder Zeitstempelung. Historie, Exportstatus und vorhandene Abrechnungen bleiben unverändert.
4. Für den verbindlichen Abschluss die Autorisierung genau dieser Vorschau bestätigen und **Abrechnung abschließen** wählen.
5. Nach zentralem Abschluss das PDF ausgeben beziehungsweise unter **Historie → PDF prüfen und speichern** exportieren.

Einbezogen werden die aktuellen gültigen Messversionen aller Gebinde der ausgewählten Messobjekte, auch bereits abgerechnete Messungen. Der Dienst prüft Ausgangsstand und Rechte vor Veröffentlichung erneut. Hat sich der Stand geändert, muss eine neue Vorschau geprüft werden.

Sind Gebinde bereits als freigabefähig in einer gültigen Abrechnung enthalten, zeigt die Vorschau die betroffenen Gebinde und Abrechnungen. Bestätigen Sie den vollständigen Ersatz ausdrücklich. Erst beim erfolgreichen zentralen Abschluss werden die früheren Abrechnungen vollständig ungültig, auch wenn nur einzelne ihrer Gebinde erneut abgerechnet werden. Ein Abbruch lässt sie gültig. Das erneute Herunterladen eines vorhandenen PDFs erzeugt keine neue Abrechnung.

Wurde ein Messobjekt mit seinen Gebinden als **nicht freigabefähig** exportiert, bleibt diese Abrechnung bei späteren Änderungen am Objekt, seinen Gebinden oder seinen Messungen gültig. Wird das Objekt nach Maßnahmen und neuen Messungen freigabefähig, kann es erneut abgerechnet werden. Beide Abrechnungen bleiben gültig, sofern kein anderes, damals freigabefähiges Gebinde den Ersatz auslöst. Für Änderungen an übergreifenden Berechnungsgrundlagen wie FMK, Nuklidvektoren oder Freigabewerten gelten weiterhin die bisherigen Invalidierungsregeln.

Gebinde und Messungen zeigen ihren Exportstatus einschließlich Exportdatum oder **Früherer Export ungültig**. Fehlende lokale Nachweise werden als unbekannter Status ausgewiesen.

Bei unterbrochener Abschlussantwort bleibt die autorisierte Anfrage lokal erhalten. **Abschluss erneut abfragen** setzt denselben Vorgang fort, auch nach einem Neustart; eine bereits gespeicherte Abrechnung wird nicht erneut erzeugt. Die Ausgabe erfolgt erst nach zentraler Bestätigung. Eine neue Abrechnung kann offline nicht verbindlich abgeschlossen werden.

Die folgenden Abbildungen zeigen die fachliche Darstellung; ältere Aufnahmen enthalten noch die frühere Exportbeschriftung.

![Vorschau einer Gebindeabrechnung](../screenshots/gebindeabrechnung-vorschau.png)

Die gemeinsame Pfadentscheidung berücksichtigt sämtliche Mitglieder eines Messobjekts. Unterschiedliche Stoffklassen beziehungsweise SON-/NEM-Unterteilungen bleiben auf ihren bisherigen Einzelblättern. Ein zusätzliches oder umgeordnetes Gebinde kann die gemeinsame Pfadwahl ändern und bestehende Abrechnungen ungültig machen. Historische PDFs werden dadurch nicht verändert.

## Blattaufteilung und Kopfzeilen

Im PDF stehen Logo, mittiger Titelblock und Angaben zu Datum/Prüfung/Seite nebeneinander mit gemeinsamem oberen Abstand. Die Fingerprints erscheinen ausschließlich in der Kurzform `XXX-YYY-ZZZ`. Der vollständige Datenstand des QR-Codes ist in Vorschau und Historie direkt beim Fingerprint aufklappbar. Im PDF stehen die Fingerprints im rechten Fußbereich untereinander unmittelbar links vom QR-Code; die Fußnoten stehen links.

Die Hauptüberschriften lauten **Tagesabrechnung** und **Gebindeabrechnung**, ohne Teilnummer oder Datum im Titel. Darunter stehen Blattzuordnung, Freigabepfad, Messzeitraum und NV. Das Erstellungsdatum bleibt im bisherigen Kopfzeilenblock neben „Geprüft“. Beide Abrechnungen haben eine eigene Seitennummerierung `1/N`, die jeweils über alle zugehörigen Blätter läuft.

Die Blätter werden nach FMK, Charge und Freigabepfad aufgeteilt. **SON und NEM werden zusätzlich nach Stoffklasse getrennt.** Beispiele:

| Blattüberschrift | Umfang |
| --- | --- |
| `F050.01 \| CST` | Alle CST-Stoffklassen dieser Charge |
| `F152.01 \| SON \| SON13` | Nur SON13 |
| `F152.02 \| NEM \| NEM02` | Nur NEM02 |

Pro FMK ist eine Charge je Stoffart erforderlich. Mehrere Chargen derselben Stoffart müssen vor der Abrechnung korrigiert werden. Bestandsdaten bleiben hierfür bearbeitbar.

„Nicht freigabefähig“ bleibt ein eigener Abschnitt; danach folgen die Abschnitte der Freigabepfade. Jeder Abschnitt beginnt auf einer neuen Seite. PDF und Vorschau enthalten zuerst alle Tagesabrechnungsabschnitte mit Maximalwerten, danach alle Gebindeabrechnungsabschnitte mit Details in derselben Blattreihenfolge.

**Mischgebinde** erscheinen auf jedem betroffenen Blatt. Die Messwerte bleiben gleich, Reststoffmasse und Gesamtaktivität beziehen sich jeweils ausschließlich auf die zugehörigen Stoffanteile. Die Gebindeanzahlen unterschiedlicher Materialblätter dürfen deshalb nicht zu einer eindeutigen Gesamtgebindeanzahl addiert werden.

## Gebindeabrechnung – Details

Dieser Teil enthält jede ausgewertete Messung. **Masse in g und Fläche in cm² gehören zur Messung**, nicht zum gesamten Gebinde. Die gemeinsame Fußnote trägt die Nummer **2**:

> Masse und Fläche: gemessene/beprobte Mittelungsgröße, ggf. umgerechnet.

Die in die Tagesabrechnung übernommenen Messungen sind jeweils in der gesamten Zeile kursiv gesetzt. Oberhalb der Tabelle steht dazu:

> Messungen mit höchster massen- und/oder flächenspezifischer Ausschöpfung des jeweiligen Freigabewertes für ein Gebinde sind kursiv hervorgehoben.

Die Gebindeabrechnung enthält keine Summenzeile.

## Tagesabrechnung – Maximalwerte

Ab Berichtssnapshot v14 kann die [gebindebezogene OFK-Ausnahme](../reference/formulas.md#ofk-ausnahme) eine Überschreitung am Pfad OF bei ausschließlich negativen, geeigneten GS-Befunden zulassen. Je betroffenem Abschnitt erläutert ein gemeinsamer Hinweis die Annahme mit den tatsächlichen Gebindenummern und Probenarten. Er benennt auch ausschließlich faktorbedingte Überschreitungen. Die gemessenen OG, die Freigabewerte und beide Maxima bleiben erhalten. Historische Berichte bis v13 behalten ihre ursprüngliche Entscheidung.

Ab Berichtssnapshot v13 vergleicht FMB Log Masse und Fläche direkt, wenn beide Arten gültiger Messungen vorliegen. MC2 zählt zur Fläche. Nur bei vollständigen Gebinden mit einer einzigen Messdimension rechnet FMB Log für einen erforderlichen zweiten Vergleich um. Die Herkunft des Faktors steht in der Bemerkung und unter **Historie → Verwendete Daten**. Bei einem einzelnen Pfad bleiben andere Messungen sichtbar. Nicht erforderliche Vergleiche zählen weder als Null noch als fehlendes Ergebnis.

Solange das Gebinde unvollständig ist, bleiben fehlende Dimensionen offen und festgestellte Überschreitungen sichtbar. Die Freigabe erfordert Vollständigkeit, einen gemeinsamen bestandenen Pfad des Messobjekts und das Fehlen einer manuellen Sperre.

Pro Gebinde und Blattabschnitt erscheinen die **maßgeblichen Messungen für Masse und Fläche**. Beide können aus derselben Messung stammen. Je Dimension wird die höchste Ausschöpfung ausgewählt:

$$
q_M = \frac{OG_M}{FGW_M},\qquad q_A = \frac{OG_A}{FGW_A}
$$

Verwendet werden die bereits um KF beziehungsweise SW angepassten, ungerundeten Werte. Die maßgebliche OG ist je Dimension fett hervorgehoben; FGW, SW und KF gehören zur jeweils ausgewählten Messung. Mess-ID, Messverfahren, Messdatum und Mittelungsmasse stehen bei zwei unterschiedlichen Messungen untereinander. Die Auswahlregel mit der Formulierung **„massen- und/oder flächenspezifischen Ausschöpfung“** steht als unnummerierter Hinweis **„Auswahl je Gebinde“** direkt unter Zeitraum und NV oberhalb der Tabelle. Bei Gleichstand entscheiden aufsteigend Messzeitpunkt, Mess-ID und Revisionskennung.

Der Untertitel beider Abrechnungen nennt den Zeitraum vom frühesten bis zum spätesten enthaltenen Messdatum sowie die verwendeten Nuklidvektoren. Der Zeitraum umfasst **alle Messungen des Abschnitts**, nicht nur die ausgewählten Maximalwertmessungen. Fehlende Messdaten werden als unvollständiger Zeitraum gekennzeichnet.

Die NV-Angabe im Untertitel beider Abrechnungen nennt nur die Namen (zum Beispiel `NV: A01`), ohne Jahreszusatz. Mehrere Jahresversionen desselben NV werden einmal aufgeführt. Der Messzeitraum enthält weiterhin vollständige Datumsangaben; die tatsächlichen NV-Jahresversionen bleiben in den gespeicherten Daten nachvollziehbar.

### Reststoffmasse und Gesamtaktivität

Die gespeicherten Stoffklassenmassen sind bereits Reststoffmassen nach Abzug der Innentara. Pro Blatt werden nur die zugehörigen Stoffklassenmassen summiert. Es erfolgt kein weiterer Taraabzug und es werden keine zusätzlichen ReVK-Felder benötigt.

Die Fußnote zur Reststoffmasse lautet:

> Reststoffmasse = Nettomasse (Nettomasse ReVK) - Innentara (= Innentara ReVK, wenn vorhanden)

Die zusätzliche Gesamtaktivität wird aus der **angezeigten OG<sub>M</sub> mit der höchsten massenspezifischen Ausschöpfung einschließlich KF-Anpassung** berechnet. Die Berechnung verwendet den Wert vor Anzeigerundung:

$$
A_{\mathrm{Gebindeanteil}}[\mathrm{Bq}] = OG_M[\mathrm{Bq/g}] \cdot m_{\mathrm{Reststoffanteil}}[\mathrm{kg}] \cdot 1000
$$

Die Zeile am Abschnittsende zeigt **Summe** links, die **Gebindeanzahl** in der Gebindespalte und die **Gesamtaktivität** in ihrer eigenen Spalte. In der Vorschau bleiben diese Abschnittssummen auch bei aktiven Tabellenfiltern erhalten. Die Aktivitätssumme wird aus ungerundeten Zahlen gebildet. Die Tagesabrechnung zeigt die Reststoffmasse in kg und nach der Gesamtaktivität die Mittelungsmasse jeder ausgewählten Messung in g. Die Mittelungsmassen werden nicht summiert. Die Überschrift wird als „Mittelungs-“ / „masse“ umgebrochen; Fußnote 4 erläutert: „Mittelungsmasse: direkt gewogen oder berechnet.“

### Beispiel einer Mischgebindeabrechnung

Ein Gebinde enthält 10 kg CST und 20 kg SON13. Messung A schöpft massenspezifisch 80 % und flächenspezifisch 20 % aus. Messung B erreicht 50 % beziehungsweise 90 %. **Messung A ist für Masse, Messung B für Fläche maßgeblich.** Beide Messzeilen sind in der Gebindeabrechnung kursiv hervorgehoben.

Bei einer angezeigten OG<sub>M</sub> der Messung A von 0,5 Bq/g ergeben sich auf dem CST-Blatt 5.000 Bq und auf dem SON13-Blatt 10.000 Bq. Die beiden Anteile ergeben zusammen 15.000 Bq; die volle Gebindemasse wird nicht auf jedem Blatt erneut angesetzt.

![Maximalwerte im PDF](../screenshots/gebindeabrechnung-pdf.png)

### Fehlende Grundlagen

Nicht berechenbare Werte bleiben als solche gekennzeichnet und werden nicht durch Null ersetzt. Fehlen erforderliche Vergleichswerte einer Messung, wird das ermittelte Maximum als **unvollständig** markiert. Fehlende massenspezifische OG oder eine nicht verfügbare Umrechnung können die Gesamtaktivitätsberechnung verhindern. Betroffene Aktivitätssummen sind als unvollständig gekennzeichnet; ein angezeigter Zahlenwert ist dann nur die Summe der berechenbaren Anteile. Fehlende Messdaten machen auch den Zeitraum unvollständig.

## Indizes und Fußnoten

Die nummerierten Fußnoten beginnen je Abrechnung bei 1 und werden auf Folgeseiten mit derselben Zuordnung wiederholt. Die Markierungen im Tabellenkopf sind kleiner und hochgestellt.

| Abrechnung | Fußnote 1 | Fußnote 2 | Fußnote 3 | Fußnote 4 | Fußnote 5 |
| --- | --- | --- | --- | --- | --- |
| Gebindeabrechnung | Messverfahren | Masse und Fläche | OG | — | — |
| Tagesabrechnung | Messverfahren | Reststoffmasse | Gesamtaktivität | Mittelungsmasse | OG |

Die Messverfahren-Fußnote erläutert für W und K: **Messfläche ≥ Mittelungsfläche = 300 cm²**. Die Fußnoten folgen der ersten Verwendung von links nach rechts. Historische Darstellungen ohne Mittelungsmassenspalte behalten eine lückenlose Nummerierung.

- **M**: massenspezifisch; **A**: flächenspezifisch. OG, FGW, SW und KF tragen diese Indizes.
- **OG** (Fußnote 3 in der Gebindeabrechnung, Fußnote 5 in der Tagesabrechnung): „Obere Grenze Überdeckungsintervall der spez. Aktivität nach DIN 11929“.
- **\***: unter Berücksichtigung des Korrekturfaktors (KF).
- **\*\***: unter Berücksichtigung des Schwellenwertes (SW).
- Die Maximalwertauswahl, Aktivitätsformel und anteilige Behandlung von Mischgebinden werden unmittelbar auf der Abrechnung erläutert.

## Historie und Verifikation

Der zentrale Abschluss speichert PDF, Snapshot, Nutzerautorisierung, TSA-Nachweis und die Zuordnung zu den verwendeten Versionen gemeinsam. Der Snapshot enthält die eindeutige Messliste, Berechnungsgrundlagen, Blattzuordnungen, Maximalwerte und verwendeten Jahresentscheidungen. Mehrfachdarstellungen eines Mischgebindes erzeugen keine doppelten Messverknüpfungen. Tagesabrechnung und Gebindeabrechnung bleiben eine gemeinsame PDF-Datei mit identischen DATA- und TSA-Fingerprints auf allen Seiten.

Unter **Historie** öffnen Sie **Daten und Nachweise prüfen** oder **PDF prüfen und speichern**. Bereits lokal vorhandene Dokumente und Nachweise können auch offline geprüft und gespeichert werden. Fehlende Dateien benötigen einen Online-Abruf. Historische Originalnachweise werden nicht durch neue Signaturen oder umgeschriebene Hashverfahren ersetzt.

Änderungen an gebundenen Daten können eine bestehende Abrechnung invalidieren. Würde eine konkrete Operation eine noch gültige Abrechnung ungültig machen, ist zusätzlich zu den Bearbeitungsrechten `reports.create` erforderlich; andernfalls wird die gesamte Operation abgelehnt. Eine Revision einer noch nicht abgerechneten Messung ohne solche Auswirkungen bleibt mit den bisherigen Änderungsrechten zulässig. Mit `reports.create` können Sie sie außerdem mit Begründung manuell ungültig machen. Die Invalidierung wird signiert und vorgemerkt; ihre zentrale Wirkung folgt nach Übernahme. Die Originalabrechnung bleibt als Nachweis erhalten.

Die PDF-Prüfung gilt für die unveränderte Originaldatei. Neu gespeicherte oder eingescannte PDFs besitzen eine andere Inhaltsadresse beziehungsweise Prüfsumme.

Die fachlichen Entscheidungen stehen in [ADR-005: Gebindeabrechnung](../architecture/adr-005-gebindeabrechnung.md), der zentrale Ablauf in [ADR-007](../architecture/adr-007-server-ipld.md). Jahresbezogene Ausnahmen erläutert [FMK – Pfadprüfung je Messjahr](fmk.md#pfadprufung-je-messjahr).
