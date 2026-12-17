# Technische Dokumentation

## Laufzeit und gemeinsame Module

FMB-Log Server verwendet Node.js 24, TypeScript/Fastify und den PostgreSQL-Treiber `pg`. Die Desktop-Anwendung verwendet Tauri, Vue und lokale SQLite-Repliken. `packages/protocol` definiert kanonische DAG-CBOR-Daten, IPLD-Verweise, CIDs und Signaturprüfung. Berechnung und PDF-Erzeugung werden gemeinsam genutzt; der Rust-TSA-Prüfer wird als Bestandteil des Dienstpakets ausgeliefert.

## Daten am Arbeitsplatz

Im lokalen Anwendungsdatenverzeichnis liegen:

| Verzeichnis | Inhalt |
| --- | --- |
| `server-replicas/` | SQLite-Repliken je Datenbank/Nutzer mit Originalen, Ansichten, Outbox und lokalem Objektbestand |
| `server-security/` | `connection.json`, `credentials.sqlite` und `checkpoints.sqlite` |
| `server-vaults/` | Lokale Stronghold-Vaults |

Das Verzeichnis hängt von Betriebssystem, Nutzer und Anwendungskennung ab. Eine getrennte Abnahmeinstallation verwendet eine eigene Kennung und damit einen eigenen Datenbestand. Replikdateien dürfen nicht als beliebig löschbarer Cache behandelt werden: Sie können noch unbestätigte Arbeit enthalten. Die dafür vorgesehene Protokoll-Bereinigung schützt diese Originale.

## Daten auf dem Server

PostgreSQL speichert kanonische Originaloperationen und Objekte sowie relationale Ansichten. Das Runtime-Paket liegt unter `/usr/lib/fmblog`, die Dienst-/Archivkonfiguration unter `/etc/fmblog`; geprüfte Reset-Archive werden standardmäßig unter `/var/lib/fmblog/archives` abgelegt. Laufzeit, Migration und Archivierung besitzen getrennte Konten und Datenbankrechte.

Schemaänderungen des Dienstes stehen in `server/migrations/` und werden ausdrücklich über die CLI angewendet. Die bisherigen CR-SQLite-Migrationsdateien sind keine Quelle für das neue zentrale Schema. Die neuen Clienttabellen werden durch die Module unter `src/lib/serverSync/` verwaltet.

## Transport und Formatversionen

`server-security/connection.json` verwendet `fmblog-server-connection/v3` und speichert die WSS-Adresse, das TLS-Zertifikat, die Datenbank- und Dienstidentität sowie den öffentlichen Root-Schlüssel. Der Updater verwendet den Hostnamen oder die IP-Adresse aus dieser WSS-Adresse.

Die Anwendung verbindet sich über WSS mit dem FMBlog-Dienst. Für Updates benötigt sie zusätzlich HTTP-Zugriff auf Port 80 des im Profil hinterlegten Hosts.

Neue Fachoperationen verwenden `fmblog-operation/v3` mit Schema 3 (historische v2-Vorgänge bleiben lesbar), CIDv1/BLAKE3 und kanonischem DAG-CBOR. Originalprotokolle und PDFs erhalten `raw`-CIDs über ihre Originalbytes. Historische TSA-/SHA-256-Nachweise werden nicht umgeschrieben. Details stehen in [ADR-007](../architecture/adr-007-server-ipld.md), [Datenmodell](../reference/data-model.md) und [Sicherheitsarchitektur](./security.md).

## Installation und Diagnose

Die vollständige Debian-Anleitung steht im Repository unter `server/debian/INSTALL.md`. Sie beschreibt Paketbau, PostgreSQL-17-Rollen und Peer-Zuordnung, Bootstrap, Hostschlüssel, systemd, Upgrade und Wiederanlauf. `server/README.md` dokumentiert Implementierung und konkrete Abnahmebelege einschließlich ihrer Grenzen.

Der native Client und der Dienst werden getrennt ausgeliefert. Im Desktop-Client zeigt die Seite **Updates** die installierte Version an und erlaubt die manuelle Updateprüfung.

## 10) Auto‑Update (Tauri Updater)

FMB Log nutzt den **Tauri Updater** für In‑App‑Updates. Im Unterschied zum „Installer herunterladen und manuell ausführen“ kann die App Updates direkt finden, herunterladen und installieren.

### 10.1 Getrennte Schlüssel und Installationen

Client v2 wird als **FMB Log v2** mit eigener App-ID und eigenem Datenverzeichnis
parallel zu v1 installiert. Der neue Update-Signierschlüssel und der separate
Verschlüsselungsschlüssel gehören ausschließlich zu v2. Alte v1-Schlüssel und
GitLab-Variablen bleiben erhalten; es gibt keinen Schlüssel-Fallback.

Die neuen geschützten GitLab-Variablen heißen `FMB_CLIENT_V2_SIGNING_PRIVATE_KEY`,
`FMB_CLIENT_V2_SIGNING_PRIVATE_KEY_PASSWORD` und `FMB_CLIENT_V2_UPDATER_KEK_B64`.
Private Schlüssel gehören weder ins Repository noch in Logs oder Release-Artefakte.
Der öffentliche Schlüssel ist in der App eingebettet. Die Verschlüsselung der
Update-Dateien ersetzt nicht deren Signaturprüfung.

### 10.2 Release-Artefakte und Hosting

Ab Client 2.12.2 bestimmt der Host im aktiven FMBlog-Serverprofil die Updatequelle.
Ohne eingerichtetes Profil pausiert die Updateprüfung. Unter
`http://<Host>/gitlab/fmblog-downloads/client/stable/` liest Windows
`update.json` und Debian 13 (amd64) `update-deb.json`. Beide prüfen das
signierte Manifest, den versionsgebundenen Pfad und die SHA-256-Prüfsumme.
Windows prüft nach dem Entschlüsseln die Signatur des NSIS-Installers.
Debian prüft die Signatur des vollständigen Pakets einschließlich der
signierten Clientversion. Tauri führt die Installation mit Systemfreigabe
über `dpkg` aus und FMB Log startet anschließend neu.

Windows-Installer stehen in den Releases von `Phonon/fmblog`. Für die manuelle
Installation lautet der anonyme Downloadpfad `/gitlab/fmblog-downloads/client/<Version>/setup.exe`.
Debian-Pakete erscheinen in der Generic Package Registry desselben Projekts
als `fmblog-client` und `fmblog-server`. Die [Anleitung für Debian](./setup.md#debian-client-installieren-oder-aktualisieren)
beschreibt den manuellen Download und die Signaturprüfung.
Ältere v2-Clients erreichen das einmalige Übergangsupdate
2.12.2 über ihren bisherigen GitHub-Kanal `client-v2-updates`.

Vollständige Einrichtung und Fehlerbehandlung stehen in `ci/RELEASES.md` im Repository.

### 10.3 Client‑Verhalten (UI)

- Beim Start (Release‑Build) prüft FMB Log optional automatisch auf Updates.
- Wenn ein Update verfügbar ist, erscheint ein Dialog mit:
  - **Jetzt installieren**
  - **Beim nächsten Start erinnern**
  - **Nicht mehr erinnern** (ignoriert die gefundene Version lokal)
- Einstellungen: Benutzer‑Menü → **Updates**
  - Auto‑Check beim Start aktivieren/deaktivieren
  - manuell prüfen
  - ignorierte Version zurücksetzen

Update‑Einstellungen werden **nur lokal** gespeichert. Client v2 speichert sie unabhängig von der fachlichen Datenbank im eigenen App-Verzeichnis.

::: info Zusammenfassung (Updater)
- Signierung: Private Key nur im Build/CI, Public Key in der App.
- Windows verwendet ein verschlüsseltes Archiv, Debian ein signiertes DEB-Paket.
- Nutzer: Start‑Check + Dialog + manuelle Prüfung in **Updates**.
:::

## 11) GitLab CI – optimiertes Build‑Image

Auf Build‑Runnern mit begrenztem Speicherplatz (z. B. ~15 GB) ist es sinnvoll, ein eigenes Docker‑Image zu verwenden, das die nötigen System‑Pakete bereits enthält. Dadurch muss GitLab CI nicht in jedem Job große `apt-get install` Schritte ausführen.

### 11.1 Repository‑Dateien

- Dockerfile: `ci/Dockerfile`
- Anleitung: `ci/README.md`

### 11.2 Verwendung in GitLab CI

Die Pipeline kann über eine Variable auf ein eigenes Image umgestellt werden:

- `FMB_CI_NODE_IMAGE = $CI_REGISTRY_IMAGE/ci-node:node22-bookworm` (lint/tests/docs)
- `FMB_CI_IMAGE = $CI_REGISTRY_IMAGE/ci:bookworm-22-nightly` (Rust/Tauri/Release)

Wenn die Images existieren, kann `.gitlab-ci.yml` deutlich schlanker bleiben, weil:

- Build‑Tools (cmake/ninja/clang/llvm/nsis …) bereits im Image vorhanden sind.
- pnpm bereits verfügbar ist (oder schnell via corepack aktiviert werden kann).

::: tip Hinweis
Für spätere Playwright‑Tests (B1) ist meist ein separates Image sinnvoll (Browser + deps). Das kann als eigener Job‑Image‑Override umgesetzt werden, ohne das Build‑Image unnötig aufzublähen.
:::


## 12) Git LFS beim Release-Push

PNG-Dateien und die über `.gitattributes` erfassten DLLs liegen in Git LFS. GitLab
akzeptiert einen Release-Tag nur, wenn auch dessen LFS-Objekte hochgeladen sind.
Git LFS muss daher auf dem Rechner installiert sein, der den Push ausführt.

**Entscheidung:** Der aktive Husky-Hook `.husky/pre-push` ruft zuerst
`git lfs pre-push "$@"` auf. Ein LFS-Hook unter `.git/hooks` reicht nicht aus,
weil `core.hooksPath` auf `.husky/_` zeigt. Bei einem fehlgeschlagenen Upload
bricht der Push ab.

Der automatische Release-Tag-Push in `scripts/release_push_tag_pre_push.mjs`
verwendet weiterhin `--no-verify`, um eine rekursive Hook-Ausführung zu vermeiden.
Deshalb lädt er zuvor mit `git lfs push --all <Remote> <Tag>` ausdrücklich alle
vom Tag erreichbaren LFS-Objekte hoch. Die Einschränkung auf diesen Tag vermeidet
den Upload von Objekten aus anderen lokalen Zweigen.

Wurde ein Tag bereits mit „LFS objects are missing“ abgelehnt, lassen sich die
Objekte vor dem erneuten Push manuell nachladen, beispielsweise für `v1.10.0`:

```bash
git lfs push --all origin v1.10.0
git push origin refs/tags/v1.10.0
```

Ein Verschieben des Tags oder Umschreiben der Git-Historie ist dafür nicht nötig.
