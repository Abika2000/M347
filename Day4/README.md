# Day 4: Container-Sicherheit lernen

Dieses eigenständige Labor setzt die Themen der Aufgabe praktisch um:
Schwachstellen in Images, minimale Images und Hardening, Qualitätssicherung
sowie ein Logging- und Monitoring-Konzept. Es verwendet eine einfache
nginx-Testseite, nicht die Anwendung aus Day 2. Die Umgebung ist nur für
lokale Übungen gedacht, nicht für den produktiven Einsatz.

## 1. Starten

Voraussetzung: Docker Desktop mit laufender Linux-Container-Engine und
Docker Compose. In PowerShell:

```powershell
cd C:\M347\Day4
docker compose config
docker compose pull
docker compose up -d
docker compose ps
```

Öffne <http://localhost:8082>. Die nginx-Willkommensseite sollte erscheinen.
Der Healthcheck kann zunächst `starting` anzeigen; nach kurzer Zeit sollte
`docker compose ps` den Zustand `healthy` anzeigen. Falls Port 8082 bereits
belegt ist, ändere nur die Host-Portnummer in `compose.yaml`, z. B. zu
`127.0.0.1:8083:8080`. Verwende dann auch 8083 in den Browser- und
PowerShell-Aufrufen. Der interne Container-Port bleibt 8080.

## 2. Image und Schwachstellen untersuchen

Ein **Image** ist die Vorlage für einen Container. Ein kleines Image enthält
oft weniger Pakete und damit potenziell weniger Angriffsfläche. Alpine ist
jedoch nicht automatisch sicher: Auch nginx und die vorhandenen Bibliotheken
können Schwachstellen enthalten.

1. Zeige das verwendete Image und seine Größe:

   ```powershell
   docker image ls nginx/nginx-unprivileged
   docker compose images
   ```

2. Installiere optional [Trivy](https://trivy.dev/latest/getting-started/installation/)
   nach dessen offizieller Anleitung. Scanne das Image des laufenden
   Containers anhand seiner ID:

   ```powershell
   $containerId = docker compose ps -q web
   $imageId = docker inspect --format '{{.Image}}' $containerId
   trivy image $imageId
   ```

   Trivy benötigt Zugriff auf seine Schwachstellen-Datenbank. Notiere für
   einige Funde Paket, CVE, Schweregrad und verfügbare korrigierte Version.
   Prüfe anschließend, ob der betroffene Code tatsächlich verwendet wird.
   Ein Fund ist ein Hinweis zur Bewertung, nicht automatisch ein erfolgreicher
   Angriff. Kein Fund beweist vollständige Sicherheit.

3. Optional: Vergleiche mit `docker pull nginx:stable` und
   `trivy image nginx:stable`. Vergleiche Größe und Funde, beachte aber, dass
   es unterschiedliche Images mit unterschiedlichen Paketen sind. Eine
   kleinere Zahl von Funden allein beweist nicht, dass ein Image sicher ist.

Das Tag `stable-alpine-slim` ist **veränderlich**: Ein späterer Pull kann eine
andere Version laden. Für reproduzierbare Deployments ein geprüftes
Image-Digest festschreiben, regelmäßig nach Updates suchen, das neue Image
scannen und getestet aktualisieren. Ein festes Digest erhält selbst keine
Sicherheitsupdates.

## 3. Hardening verstehen und überprüfen

In `compose.yaml` schützen mehrere Einstellungen unterschiedliche Bereiche:

| Einstellung | Zweck und Grenze |
| --- | --- |
| `nginx-unprivileged` | Läuft standardmäßig ohne root und lauscht im Container auf Port 8080. |
| `127.0.0.1:8082:8080` | Veröffentlicht den Port nur auf dem lokalen Rechner, nicht absichtlich im Netzwerk. |
| `read_only` und `tmpfs` | Das Container-Dateisystem ist schreibgeschützt; `/tmp` bleibt für temporäre nginx-Dateien beschreibbar. |
| `cap_drop: ALL` | Entfernt Linux-Capabilities, die der Dienst hier nicht benötigt. |
| `no-new-privileges` | Verhindert zusätzliche Rechte durch Programme wie setuid-Binaries. |
| CPU-, Speicher- und PID-Limits | Begrenzen Ressourcenverbrauch, verhindern aber nicht jeden Denial-of-Service. |

Prüfe Benutzer und Schreibschutz:

```powershell
docker compose exec -T web id
docker compose exec -T web sh -c 'touch /etc/nginx/security-test'
docker compose exec -T web sh -c 'touch /tmp/security-test && rm /tmp/security-test'
```

`id` sollte eine UID ungleich 0 anzeigen. Der zweite Befehl muss mit einem
Fehler wegen des schreibgeschützten Dateisystems scheitern; der dritte muss
erfolgreich sein. Nicht jeder Container funktioniert mit diesen Einschränkungen:
Schreibpfade und benötigte Rechte müssen je Anwendung überprüft werden.
Docker-Daemon und Host bleiben zusätzliche Sicherheitsgrenzen.

## 4. Qualitätssicherung

Nach Änderungen Konfiguration, nginx und Erreichbarkeit prüfen:

```powershell
docker compose config -q
docker compose exec -T web nginx -t
$response = Invoke-WebRequest http://localhost:8082/ -UseBasicParsing
$response.StatusCode
docker compose ps
```

Erwartet werden eine gültige Compose-Konfiguration, ein erfolgreicher
nginx-Konfigurationstest, HTTP `200` und ein `healthy`-Container. Ergänze
einen erneuten Image-Scan nach Updates. In einer CI-Pipeline könnten diese
Schritte automatisiert und festgelegte Schwachstellen-Schwellwerte geprüft
werden; dieses Labor richtet keine CI-Pipeline ein.

Übung: Ändere die Portfreigabe versehentlich auf einen belegten Port und
beobachte die Fehlermeldung beim Start. Stelle die ursprüngliche Einstellung
anschließend wieder her. Teste solche Änderungen nur lokal.

## 5. Logging und Monitoring

nginx schreibt Zugriffe und Fehler auf stdout/stderr. Docker speichert diese
mit dem `json-file`-Treiber; die Rotation begrenzt die Logs auf bis zu drei
Dateien von jeweils ungefähr 10 MB pro Container.

```powershell
docker compose logs --tail 20 web
docker compose logs -f web
```

Rufe die Seite erneut auf, um einen Zugriff zu erzeugen. `Ctrl+C` beendet
nur die Loganzeige. Logs können IP-Adressen und angefragte URLs enthalten:
keine Geheimnisse in URLs schreiben und Aufbewahrung sowie Zugriff begrenzen.
Lokale Logs sind keine dauerhafte, zentrale Ablage.

Der Healthcheck fragt die Seite regelmäßig innerhalb des Containers ab und
erzeugt dabei ebenfalls Zugriffslogs.
`docker compose ps` zeigt den Zustand; ein `unhealthy`-Zustand startet den
Container nicht automatisch neu. Für einen echten Betrieb wären zusätzlich
ein externes Monitoring mit Alarmierung bei längerer Nichterreichbarkeit,
Ressourcen- und Fehlerraten sowie eine zentrale, geschützte Logsammlung mit
Aufbewahrungsregeln sinnvoll. Diese Werkzeuge sind hier nicht eingerichtet.
Der interne Healthcheck ersetzt keinen externen Erreichbarkeitstest.

## 6. Aufräumen

```powershell
docker compose down
```

Das entfernt die Container und das Compose-Netzwerk, aber nicht das
heruntergeladene Image. Dieses Labor verwendet keine persistenten Volumes.
