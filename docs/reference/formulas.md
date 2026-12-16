# Rechner & Formeln

## 1) Freigabewert für einen Nuklidvektor

Für einen NV und einen Pfad gilt (vereinfachte Darstellung):

$$
FGW_{NV} = \frac{1}{\sum_i \frac{p_i}{f_{i,p}}}
$$

- $p_i$: Anteil des Nuklids $i$ im NV (0…1)
- $f_{i,p}$: Freigabewert aus FGW für Nuklid $i$ und Pfad $p$

## 2) SW/KF

- **SW** reduziert den Freigabewert: $FGW_{\mathrm{eff}} = FGW_{NV} \cdot SW$
- **KF** erhöht die Aktivität: $OG_{\mathrm{eff}} = OG / KF$

## 3) Bestehenslogik (OG)

Der Aktivitätsvergleich einer Messung für einen Pfad ist bestanden, wenn folgende Bedingung erfüllt ist.

$$
OG_{\mathrm{eff}} \le FGW_{\mathrm{eff}}
$$

## 4) Einheit/Umrechnung

Umrechnungen zwischen Bq/g und Bq/cm² benötigen eine Umrechnung g/cm² (z. B. aus Flächenmasse).

## 5) Messobjekt und automatische Pfadwahl

Die zulässigen Pfade des Messobjekts sind die Schnittmenge der zulässigen Hauptpfade seiner Gebinde. Jedes Gebinde muss den gemeinsamen Pfad nach allen erforderlichen Dimensions- und Eignungsprüfungen bestehen. Ab v14 kann dabei die [OFK-Ausnahme](#ofk-ausnahme) greifen. Massenpfade werden vor Flächenpfaden geprüft; innerhalb einer Einheit gilt aufsteigend:

$$
S(p) = \min_m \left(FGW_{NV(m),p} \cdot SW_{Jahr(m),Gerät(m),p}\right)
$$

Das manuelle Messdatum hat Vorrang. KF bleibt Bestandteil des Bestehensvergleichs und gehört nicht zum Sortierwert. Der erste gemeinsam bestandene Pfad gilt für alle Mitglieder.

## 6) Maßgebliche Messungen und Gesamtaktivität

Ab Berichtssnapshot v15 geht jede gültige Messung in den Massen- und den Flächenvergleich ein. Das gilt auch für gemischte Gebinde und bereits vor Abschluss eines Gebindes. Bei MC2, CoMo und LB124 mit einer Oberflächenmessung wird die massenspezifische OG aus der flächenspezifischen OG berechnet. Die Umrechnung verwendet den Faktor der Messung, ersatzweise den aus Masse und wirksamer Fläche berechneten Faktor und zuletzt den FMK-Standardwert.

$$
A_{eff}=\min(A_{wahr}, A_{max}),\quad c=\frac{m_{kg}}{10 A_{eff}},\quad X_A=X_M c,\quad X_M=X_A/c
$$

Für die Umrechnung der OG werden Flächen in m² eingesetzt. Ohne Begrenzung gilt die wahre Fläche. Bei einem Pfadpaar wird jede OG mit dem FGW ihrer Einheit verglichen. KF und SW gelten jeweils für den zugehörigen Pfad. Bei einem Einzelpfad werden OG und FGW in beiden Einheiten ausgegeben. Nur der konfigurierte Vergleich entscheidet. Fehlt der Umrechnungsfaktor, bleibt ein davon abhängiger Vergleich offen. Für die Co-60-NWG eines GS-Nullbefunds zählt weiterhin die ursprüngliche Messdimension. Bei positivem Befund wird die Nuklid-NWG in die jeweilige Vergleichseinheit umgerechnet.

In der Tagesabrechnung werden die Messungen mit der höchsten massen- und flächenspezifischen Ausschöpfung getrennt bestimmt. Direkte und umgerechnete Werte zählen gleichermaßen. Fallen beide Maxima auf dieselbe Messung, wird diese einmal angezeigt. Die Gesamtaktivität folgt aus der höchsten **Massenausschöpfung**.

$$
m^* = \operatorname{argmax}_m \frac{OG_{M,m}}{FGW_{M,m}}, \qquad
A[\mathrm{Bq}] = OG_{M,m^*}[\mathrm{Bq/g}] \cdot m_{\mathrm{Reststoff}}[\mathrm{kg}] \cdot 1000
$$

Die angezeigten OG enthalten bereits KF, die FGW bereits SW. Vergleiche und Summen verwenden ungerundete Werte.

Die erfassten Stoffklassenmassen sind bereits Reststoffmassen (Nettomasse ReVK abzüglich Innentara, soweit vorhanden). Die Auswertung zieht keine Innentara erneut ab. Bei Mischgebinden werden nur die Massen der zum jeweiligen Blatt gehörenden Klassen verwendet. Aktivitätssummen entstehen vor Anzeigerundung; fehlende Werte ergeben keine Nullaktivität.

Details und Beispiel: [Gebindeabrechnung](../user-guide/reports.md). Entscheidungen: [ADR-005](../architecture/adr-005-gebindeabrechnung.md).

## 7) MC2-Messhilfe

Für eine angenommene Bruttoimpulsrate wird der Nulleffekt abgezogen und mit der bestehenden MC2-Auswertung die obere Vertrauensgrenze berechnet. Die MC2-Messhilfe verwendet ausschließlich Oberflächen-Freigabewerte in Bq/cm² aus Haupt- und Zusatzpfad (OF, 3a, 4a, 5b). Massenbezogene Freigabewerte werden weder umgerechnet noch für die Impulsratengrenze verwendet. Die Nachweisgrenze muss kleiner als `NV-Freigabewert × SW` sein. Die zulässige unkorrigierte OG entspricht je Oberflächenprüfung `NV-Freigabewert × SW × KF`. Die engste Oberflächengrenze bestimmt die zulässige Rate; die Anzeige wird auf 0,01 Ips abgerundet.

Standardwerte: Nulleffekt 5 Ips, Nulleffektmesszeit 100 s, Messzeit 10 s. Die Detektorfläche beträgt 177 cm². Ohne Oberflächen-Freigabewert wird keine Impulsratengrenze angegeben. Bezugsmasse und Umrechnungsfaktor sind für die MC2-Messhilfe nicht erforderlich.

## 8) Negative Nettoeffekte

Für aktuelle Auswertungen gilt bei MC2 und Gammaspektrometrie gleichermaßen: Ein negativer Nettoeffekt geht effektiv als 0 ein. Das gilt unabhängig vom Importdatum.

Bei MC2 wird die effektive Nettoimpulsrate auf mindestens 0 begrenzt. Die statistische Unsicherheit verwendet weiterhin die gemessenen Brutto- und Hintergrundzählraten; Nachweisgrenzen und Konfidenzgrenzen werden weiterhin berechnet. Bei GS wird jeder negative ME-Wert im Originalprotokoll vor der Summenbildung auf 0 begrenzt. UG, OG und BS bleiben unverändert. Originalprotokolle und signierte Messdaten werden nicht überschrieben. Fehlt ein benötigtes Original, wird die Auswertung als nicht verfügbar angezeigt.

### MC2-Nachmessungen ab Berichtssnapshot v16

Eine [Nachmessung](../user-guide/containers.md#einzelne-flachen-mit-dem-microcont-2-nachmessen)
löst den ausdrücklich verknüpften älteren Punkt auf derselben Rasterfläche ab.
Für die Gebindewertung entfällt der Punkt erst, wenn alle seine Zuordnungen
abgelöst sind. Punkte ohne Zuordnung bleiben aktiv. Für die OG zählt je Messreihe
das Maximum der aktiven Punkte ab der Erkennungsgrenze. Liegen alle aktiven
Punkte darunter, beträgt die OG für die Freigabe 0. Die NWG-Prüfung umfasst
alle aktiven Punkte, auch diejenigen unter der Erkennungsgrenze. Sind keine
Punkte mehr aktiv, entfällt die Messreihe für beide Prüfungen.

## 9) Gammaspektrometrie ab Berichtssnapshot v13

Für die Gammasumme zählen die mit `+` markierten ISO-Zeilen von **Mn-54, Co-57, Co-60, Zn-65, Nb-94, Ru-106, Ag-108m, Ag-110m, Sb-125, Cs-134, Cs-137, Ba-133, Ce-144, Eu-152, Eu-154 und Eu-155**. Das gilt auch für identifizierte Nuklide ohne Eintrag im gewählten Vektor. Ohne solche Zeilen liegt ein Nullbefund vor. UG, OG, ME und BS werden jeweils getrennt summiert.

Für die Bewertung ist die obere Grenze maßgeblich. Mit dem Anteil $p_i$ als Bruchteil der Gesamtaktivität im Jahresvektor gilt vor weiteren Korrekturen

$$
OG_{\mathrm{gesamt}} = \frac{\sum_{\mathrm{identifizierte\ Gammazeilen}} OG_i}{\sum_{\mathrm{16\ Gammanuklide}} p_i}.
$$

Ein fehlender oder verschwindender Gammaanteil verhindert die Hochrechnung. In **Historie → Verwendete Daten → Ergebnis** basiert die Gesamtaktivität der GS-Probe in Bq auf der hochgerechneten OG und der Bezugsmasse bzw. wirksamen Fläche. BS bleibt separat verfügbar. Die Berechnung der Gebindeaktivität nach Abschnitt 6 bleibt unverändert.

**Nullbefund.** Die Aktivität beträgt 0. Die Co-60-NWG wird in der ursprünglichen Messdimension geprüft. Es gilt ≤ 0,01 Bq/g bzw. ≤ 0,1 Bq/cm². Die Anwendung normiert die Einheit innerhalb derselben Dimension. Bei höherer NWG muss die Live-time desselben Spektrums mehr als 9000 s betragen. Eine fehlende, ungültige oder widersprüchliche NWG bleibt offen. FGW, SW, KF, Entnahmefaktor und Flächenkorrektur ändern diese Prüfung nicht. Bei Überschreitung und fehlender Live-time bleibt die Prüfung offen. Bis einschließlich 9.000 s ist sie bei Überschreitung nicht bestanden.

**Positiver Befund.** Nach der Entnahme- und Flächenkorrektur muss $OG_{korr}/KF \le FGW_{NV}\cdot SW$ gelten. Dann wird für jedes identifizierte Gammanuklid die Spalte **Nuklid-NWG** desselben Spektrums ausgewertet. Für $p_\gamma=\sum_{i\in\mathrm{Gamma}}p_i$ gilt

$$
NWG_i \le \begin{cases}
p_i\cdot FGW_{NV} & p_i>0 \quad (\mathrm{Fall\ 1})\\
p_\gamma\cdot FGW_{NV} & p_i=0\text{ oder Nuklid fehlt im NV} \quad (\mathrm{Fall\ 2}).
\end{cases}
$$

Die Linien-NWG ist kein Ersatz. Weder Messzeit noch SW, KF, Entnahmefaktor oder Flächenskalierung verändern diese NWG-Prüfung. Bei mehreren betroffenen Nukliden nennt die Anwendung jedes einmal.

Seit v8 enthalten die Snapshots die benötigten GS-Originale innerhalb der bestehenden Größenbegrenzung. Bereits ausgestellte Abrechnungen bleiben mit ihren damaligen Regeln prüfbar. In v13 und v14 wurden bei gemischten Gebinden nur die direkten Messgrößen verglichen. Beim Rollout zuerst die Clients mit v15-Leseunterstützung aktualisieren, anschließend den Server. Offene ältere Vorbereitungen müssen neu erstellt werden.


## Gebindebezogene OFK-Ausnahme ab v14 {#ofk-ausnahme}

Historische Snapshots bis einschließlich v13 werden weiterhin ohne diese Ausnahme geprüft. Die Software prüft zuerst alle Einzelmessungen und die Eignung der Verfahren. Nur bei einem vollständigen Gebinde mit direkten Massen- und Flächenmessungen kommt die Ausnahme infrage. Mindestens eine gültige GS-Analyse muss vorliegen. Sämtliche gültigen GS-Analysen müssen auswertbar sein, einen Nullbefund ergeben und die Co-60-Prüfung einschließlich der Messzeitregel bestehen. Eine Probe genügt unabhängig von der Zuordnung zu auffälligen Rasterzellen.

Bei einer direkten OFK-Überschreitung mit MC2, CoMo oder LB124 am Pfad `OF` kann das Gebinde den geprüften Pfad trotzdem bestehen. Das gilt auch, wenn erst SW oder KF die Überschreitung im Vergleich $OG/KF > FGW_{NV} \cdot SW$ bewirkt.

**Ab v15** kann die Ausnahme zusätzlich die umgerechnete Massenüberschreitung **derselben Messung im selben Pfadpaar** abdecken. Überschreitet die Messung nur den Massen-FGW, bleibt der Pfad ausgeschlossen. Auch eine direkte OF-Überschreitung einer anderen Messung ändert daran nichts. Alle übrigen Prüfungen müssen bestanden sein. Fehlende Nachweise, ungeeignete Verfahren, verletzte NWG und manuelle Nichtfreigaben bleiben wirksam. Für das Messobjekt müssen alle Mitglieder denselben Hauptpfad einschließlich seines Zusatzpfads bestehen.

Die Ausnahme beruht auf der Annahme natürlicher Beiträge. Bei einem anthropogenen GS-Befund bleibt die reguläre Bewertung bestehen. Es erfolgt kein rechnerischer Abzug natürlicher Strahler. Messpunkte, Rastermarkierungen, OG, Grenzwerte und Ausschöpfungen bleiben sichtbar. Die Gesamtaktivität ergibt sich weiterhin aus dem Massenmaximum. Die Softwareprüfung ersetzt keine fachliche oder regulatorische Beurteilung dieser Annahme.

## Entnahmefaktor bei GS-Wischtests und GS-Kratzproben

Sofern der Entnahmefaktor $f_E$ noch nicht in der gammaspektrometrischen Auswertung berücksichtigt wurde, gilt für UG, OG, ME, BS und EKG:

$$
x_{\mathrm{korr}} = \frac{x}{f_E}, \qquad 0 < f_E \le 1
$$

Für alle GS-Prüfungen gilt die NWG des Originalprotokolls ohne zusätzliche Entnahme- oder Flächenkorrektur.

Die Standardwerte sind **0,1** für Wischtests, **0,8** für Kratzproben auf glatten und **0,6** auf rauen Oberflächen. Die Werte sind editierbar. Bei aktivierter Checkbox zur bereits erfolgten Berücksichtigung entfällt diese zusätzliche Division. Fehlende Werte bleiben fehlend und Null bleibt Null. Die bestehende Behandlung negativer ME-Werte erfolgt vor der Entnahmekorrektur.

Flächenskalierung, Entnahmefaktor und FMK-Korrekturfaktor wirken jeweils einmal auf die Auswertung. Freigabewerte werden durch den Entnahmefaktor nicht verändert. Rohwerte und Originaldateien werden nicht überschrieben. Aktuelle Berechnungen verwenden die Standardwerte auch für bekannte Wischtests/Kratzproben ohne gespeicherte Entnahmeangaben; unbekannte Probenahmeverfahren werden nicht automatisch zugeordnet.

Berichtssnapshots ab Version 9 enthalten die Entnahmekorrektur. Ältere Berichte werden weiterhin mit der damaligen Berechnung geprüft und behalten ihren Status.
