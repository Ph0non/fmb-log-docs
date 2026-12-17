# Ersteinrichtung

FMB Log und FMB-Log Server werden getrennt installiert. Der Betreiber richtet den zentralen Dienst ein; die Arbeitsplatzanwendung verbindet sich anschließend mit ihm. Der gemeinsame Bestand liegt in PostgreSQL auf dem Serverdatenträger. Arbeitsplätze erhalten keine SQL-Zugangsdaten.

## Dienst bereitstellen

Die vollständigen Paket-, Rollen-, Migrations- und systemd-Befehle stehen in `server/debian/INSTALL.md` im Repository beziehungsweise in der mitgelieferten Debian-Installationsanleitung. Voraussetzungen sind Debian 13 und PostgreSQL 17. Das Dienstpaket enthält Node.js 24, die Anwendung und den Rust-TSA-Prüfer.

Der Betreiber richtet ein:

1. PostgreSQL-Datenbank und getrennte Laufzeit-, Migrations- und Archivrechte über den Unix-Socket.
2. Dienstadresse und freien TCP-Port sowie die Freigabe für das vorgesehene LAN.
3. Ein dauerhaftes selbstsigniertes ECDSA-P-256-Zertifikat unter `/etc/fmblog/tls/` und dessen vertrauenswürdig verteilte v3-Autoconf.
4. Den öffentlichen Integritäts-Root und das genehmigte kanonische DAG-CBOR-Stub-Manifest.
5. Den ersten Administrator über die CLI `fmblog-server bootstrap` mit einem vorbereiteten, geprüften Nutzerschlüssel und verschlüsselten Vault.
6. Archivhelfer, Diagnose und ausdrücklich aktivierten systemd-Dienst.

Die Bootstrap-Datei enthält Zugangsdaten, muss geschützt sein und wird nach der Einrichtung entfernt. Der private Root-Schlüssel verbleibt am Signierarbeitsplatz. Er gehört weder auf den Server noch in die Arbeitsplatzkonfiguration.

Port 80 ist möglich, wenn dieselbe Server-IP dort noch keinen Listener besitzt. Der Port ist konfigurierbar. Der administrative SSH-Zugang auf Port 22 bleibt davon unabhängig. Die Arbeitsplatzverbindung verwendet direkt WSS/TLS 1.3; prüfen Sie die Freigabe im Zielnetz.

Der Dienst lässt 32 gleichzeitige TCP-Verbindungen je Quell-IP und 64 insgesamt zu; acht API-Aufrufe je Verbindung und höchstens 32 insgesamt werden gleichzeitig bearbeitet. Auch 20 Clients hinter derselben NAT-/VPN-Adresse oder auf einem Terminalserver können dadurch arbeiten. Fachliche Anfragen sind auf 120 je Minute pro geprüfter vollständiger Sitzung begrenzt. Anonyme Anfragen, Anmeldung und Sicherheitsänderungen teilen weiterhin 120 Anfragen je Minute und Quell-IP; Passwortanmeldungen sind zusätzlich auf zehn je Minute und Nutzername begrenzt. Prüfen Sie die tatsächliche Netzstruktur bei der Mehrplatzabnahme.

## Debian-Client installieren oder aktualisieren

Für Debian 13 auf amd64 verwenden Sie die veröffentlichte **Clientversion**.
Beenden Sie FMB Log vor einem manuellen Update. Das Paket `fmblog-client`
enthält die Desktop-Anwendung. Die Serverinstallation bleibt unabhängig davon.

Für den HTTP-Download benötigen Sie `curl` und zur Signaturprüfung `minisign`
(`sudo apt install curl minisign`). Gleichen Sie den öffentlichen Schlüssel vor
der ersten Installation mit Ihrer Administration über einen vertrauenswürdigen Weg ab.

```bash
(
set -eu
VERSION="2.15.1"  # Beispiel, veröffentlichte Clientversion einsetzen
HOST="fmblog.example"  # Hostname oder IP des internen Download-Dienstes
PAKET="fmblog-client_${VERSION}-1_amd64.deb"
URL="http://${HOST}/gitlab/fmblog-downloads/client/${VERSION}/${PAKET}"
SCHLUESSEL="RWRDeyRLd8W0Y7XnitJKTQtDAgrxxAsjMflUP7jYFECInKAkTPGmoOmP"
mkdir -p "$HOME/Downloads"
cd "$HOME/Downloads"
curl -fSL --retry 3 "$URL" -o "$PAKET"
curl -fSL --retry 3 "$URL.sig" -o "$PAKET.sig"
base64 -d "$PAKET.sig" > "$PAKET.minisig"
minisign -Vm "$PAKET" -P "$SCHLUESSEL" -x "$PAKET.minisig"
test "$(dpkg-deb -f "$PAKET" Package)" = "fmblog-client"
test "$(dpkg-deb -f "$PAKET" Version)" = "$VERSION-1"
sudo apt install "./$PAKET"
)
```

Starten Sie **FMB Log v2** im Anwendungsmenü oder mit `fmb-log-v2`.
Bei einem eingerichteten Serverprofil können Sie künftig unter **Updates**
automatisch oder manuell suchen. **Jetzt installieren** benötigt eine
administrative Freigabe. Nach erfolgreicher Installation startet die App neu.
Falls die Freigabe oder die Installation fehlschlägt, verwenden Sie den
obigen Ablauf. Dabei löst `apt` auch neue Abhängigkeiten auf.

## Arbeitsplatz verbinden

Die Administration übergibt die unsignierte v3-Autoconf vertrauenswürdig. In FMB Log wählen Sie **Serververbindung einrichten → Autoconf-Datei auswählen** und bestätigen **Prüfen und verwenden**. Ein Zertifikatswechsel erfolgt ausschließlich mit `sudo fmblog-server rotate-tls-certificate` und verlangt einen erneuten Import auf allen Clients; Neustarts und Updates ersetzen das Zertifikat nicht.

Danach erfolgt die Anmeldung mit Benutzername und Passwort. Ein neuer Arbeitsplatz benötigt weder eine gemeinsam geöffnete SQLite-Datei noch einen kopierten Vault-Ordner. Nach der ersten erfolgreichen Anmeldung kann der Nutzer diesen Arbeitsplatz auch offline entsperren. Siehe [Schnellstart](../user-guide/quickstart.md).

## Gruppen, Rechte und Nutzer

Melden Sie sich als Administrator online an und öffnen Sie **Administration → Benutzer und Rechte**. Legen Sie zuerst die benötigten Gruppen mit ihren Berechtigungen an, dann die Nutzer und Gruppenzuordnungen. Für neu gesetzte Passwörter gelten mindestens acht Zeichen.

Bei der Nutzeranlage erzeugt der Client den Schlüssel und den verschlüsselten Vault lokal. Der Server speichert den verschlüsselten Vault und den Passwort-Prüfwert. Einzelheiten stehen unter [Benutzer](./users.md) und [Gruppen & Rechte](./groups-permissions.md).

## Einführung von MC2-Messzeiten und abgeleiteten Gebindemassen

Aktualisieren Sie zuerst den Server, danach alle Arbeitsplätze. Neue MC2-Importe speichern die Messdauern im MC2-Datenformat Version 2; ältere Clients können diese Daten nicht auswerten. Beginnen Sie solche Importe erst nach der Client-Aktualisierung. Die bisherigen Audit- und Nachweisendpunkte bleiben kompatibel.

Die Gebindemasse ergibt sich bei neuen Schreibvorgängen ausschließlich aus der Summe der Stoffklassenmassen. Sie ist kein unabhängiges Eingabefeld und keine Messungsbezugsgröße. Historische Fassungen bleiben lesbar.

Ein online angemeldeter Administrator kann unter **Gebinde → Gebindemassen im Bestand korrigieren → Bestand prüfen** die bisherigen und abgeleiteten Massen vergleichen. **Korrekturen signieren und speichern** legt anschließend neue, vom Administrator signierte Fassungen an. Konflikte, lokale Änderungen, fehlende Stoffmassen und inzwischen geänderte Fassungen werden ausgelassen. Der Lauf ist wiederholbar und wird weder bei der Anmeldung noch durch das Serverupdate automatisch ausgeführt. Kontrollieren Sie die Ergebnisspalte und gegebenenfalls die noch ausstehende Serverübernahme.

## Ausgangsbestand und bisherige Testdaten

Ein Reset übernimmt ausschließlich den ausdrücklich genehmigten Stub. Dessen Stammdaten werden als **Root-autorisierter Ausgangsbestand** ausgewiesen; sie erhalten keine vorgetäuschten Nutzersignaturen. Erst eine spätere Bearbeitung erzeugt eine nutzersignierte Folgeversion.

Für bisherige Testdaten gibt es eine einmalige Übernahme in das neue IPLD-Modell. Historische Originale und bekannte Signaturfehler müssen dabei sichtbar erhalten bleiben. Alte Clients und CR-SQLite dürfen nicht parallel in den neuen zentralen Bestand schreiben. Ein Server-Reset ist kein Migrationsverfahren; Ablauf und Schutzumfang stehen unter [Betrieb & Datenbank](./database.md).
