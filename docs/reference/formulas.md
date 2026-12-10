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

Eine Messung besteht für einen Pfad, wenn:

$$
OG_{\mathrm{eff}} \le FGW_{\mathrm{eff}}
$$

## 4) Einheit/Umrechnung

Umrechnungen zwischen Bq/g und Bq/cm² benötigen eine Umrechnung g/cm² (z. B. aus Flächenmasse).

## 5) Messobjekt und automatische Pfadwahl

Die zulässigen Pfade des Messobjekts sind die Schnittmenge der zulässigen Hauptpfade seiner Gebinde. Für jeden Kandidaten müssen sämtliche gültigen Messungen jedes Gebindes die Primär- und Zusatzprüfung bestehen. Massenpfade werden vor Flächenpfaden geprüft; innerhalb einer Einheit gilt aufsteigend:

$$
S(p) = \min_m \left(FGW_{NV(m),p} \cdot SW_{Jahr(m),Gerät(m),p}\right)
$$

Das manuelle Messdatum hat Vorrang. KF bleibt Bestandteil des Bestehensvergleichs und gehört nicht zum Sortierwert. Der erste gemeinsam bestandene Pfad gilt für alle Mitglieder.

## 6) Maßgebliche Messungen und Gesamtaktivität

In der Tagesabrechnung werden die Messungen mit der höchsten massen- und flächenspezifischen Ausschöpfung getrennt bestimmt. Fallen beide Maxima auf dieselbe Messung, wird diese einmal angezeigt. Die Gesamtaktivität verwendet weiterhin die Messung mit der höchsten **Massenausschöpfung**:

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

Seit Berichtssnapshot v8 sind die für die GS-Prüfung benötigten Originalprotokolle innerhalb der bestehenden Größenbegrenzung enthalten. Neue Serverabrechnungen verwenden Berichtssnapshot v11. Bei bestätigtem GS-Nullbefund wird die Co-60-NWG jedes RPT-Abschnitts in der Bezugsgröße des Originalprotokolls bewertet. Die Schwelle beträgt bei Massenmessungen 0,01 Bq/g und bei Oberflächenmessungen 0,1 Bq/cm². Für diesen Vergleich wird ausschließlich die Einheit innerhalb derselben Dimension normiert. Gleichheit erfüllt die Anforderung. Die Schwellen sind unabhängig von FGW und SW. Überschreitet die Co-60-NWG die Schwelle, genügt bei einem bestätigten Nullbefund eine Live-time von mehr als 9000 s im betreffenden Spektrum. Maßgeblich sind alle für Nuklidvektoren verfügbaren Nuklide und die im Original-RPT ausgewiesene Live-time. Bereits ausgestellte Abrechnungen bis v10 bleiben mit ihren damaligen Rechenregeln prüfbar. Beim Rollout zuerst die Clients mit v11-Leseunterstützung aktualisieren, anschließend den Server. Offene ältere Abrechnungsvorbereitungen müssen neu erstellt werden.


## Entnahmefaktor bei GS-Wischtests und GS-Kratzproben

Sofern der Entnahmefaktor $f_E$ noch nicht in der gammaspektrometrischen Auswertung berücksichtigt wurde, gilt für UG, OG, ME, BS, EKG und NWG:

$$
x_{\mathrm{korr}} = \frac{x}{f_E}, \qquad 0 < f_E \le 1
$$

Für die feste Co-60-Schwelle beim bestätigten GS-Nullbefund gilt die NWG des Originalprotokolls ohne zusätzliche Entnahme- oder Flächenkorrektur.

Die Standardwerte sind **0,1** für Wischtests, **0,8** für Kratzproben auf glatten und **0,6** auf rauen Oberflächen. Die Werte sind editierbar. Bei aktivierter Checkbox zur bereits erfolgten Berücksichtigung entfällt diese zusätzliche Division. Fehlende Werte bleiben fehlend und Null bleibt Null. Die bestehende Behandlung negativer ME-Werte erfolgt vor der Entnahmekorrektur.

Flächenskalierung, Entnahmefaktor und FMK-Korrekturfaktor wirken jeweils einmal auf die Auswertung. Freigabewerte werden durch den Entnahmefaktor nicht verändert. Rohwerte und Originaldateien werden nicht überschrieben. Aktuelle Berechnungen verwenden die Standardwerte auch für bekannte Wischtests/Kratzproben ohne gespeicherte Entnahmeangaben; unbekannte Probenahmeverfahren werden nicht automatisch zugeordnet.

Berichtssnapshots ab Version 9 enthalten die Entnahmekorrektur. Ältere Berichte werden weiterhin mit der damaligen Berechnung geprüft und behalten ihren Status.
