# Grade Compass starten, stoppen und bereinigen

Die folgenden Befehle sind für PowerShell unter Windows gedacht. Als Ausgangspunkt wird das
Repository-Hauptverzeichnis `m324-grade-compass-main` verwendet.

## Voraussetzungen prüfen

Docker Desktop muss laufen. Zusätzlich werden JDK 25 und Node.js benötigt, wenn Backend oder
Frontend lokal gestartet werden.

```powershell
docker version
java -version
node --version
```

## Lokale Entwicklungsumgebung starten

### 1. PostgreSQL starten

```powershell
cd backend
docker compose up -d
docker compose ps
```

Die Datenbank ist danach unter `localhost:5432` erreichbar. Die Daten bleiben im Docker-Volume
`backend_pgdata` erhalten.

### 2. Backend lokal starten

In einem eigenen Terminal:

```powershell
cd backend
.\mvnw.cmd spring-boot:run
```

Das Backend ist unter <http://localhost:8080> erreichbar. API-Test:

```powershell
Invoke-RestMethod http://localhost:8080/api/subjects
```

Das Backend wird mit `Ctrl+C` gestoppt.

### 3. Frontend lokal starten

In einem weiteren Terminal:

```powershell
cd frontend
npm install
npm start
```

Das Frontend ist unter <http://localhost:4200> erreichbar und wird mit `Ctrl+C` gestoppt.

## SonarQube starten und stoppen

SonarQube wird unabhängig von der Anwendung nur bei Bedarf gestartet. Der folgende Befehl wird
im Repository-Hauptverzeichnis ausgeführt:

```powershell
docker compose -f local/compose.yaml up -d sonarqube
```

SonarQube ist nach dem Start unter <http://localhost:9000> erreichbar. Der erste Start kann etwas
länger dauern. Status und Logs lassen sich so prüfen:

```powershell
docker compose -f local/compose.yaml ps
docker compose -f local/compose.yaml logs -f sonarqube
```

Die Loganzeige wird mit `Ctrl+C` verlassen, ohne SonarQube zu stoppen. SonarQube stoppen, aber den
Container und seine Daten behalten:

```powershell
docker compose -f local/compose.yaml stop sonarqube
```

Den gestoppten Service erneut starten:

```powershell
docker compose -f local/compose.yaml start sonarqube
```

## Backend als Docker-Image bauen

```powershell
cd backend
docker build -t grade-compass-backend:2.0 .
```

Vorhandene Images anzeigen:

```powershell
docker images grade-compass-backend
```

## Version 1.0 und 2.0 gleichzeitig starten

Zuerst die Datenbank starten:

```powershell
cd backend
docker compose up -d
```

Danach beide Backend-Versionen starten. Beide greifen auf dieselbe PostgreSQL-Datenbank zu:

```powershell
docker run -d `
  --name grade-compass-v1 `
  -p 8080:8080 `
  -e DB_URL=jdbc:postgresql://host.docker.internal:5432/gcdb `
  -e DB_USER=gcdbUser `
  -e DB_PASSWORD=gcdbPassword123! `
  grade-compass-backend:1.0

docker run -d `
  --name grade-compass-v2 `
  -p 8081:8080 `
  -e DB_URL=jdbc:postgresql://host.docker.internal:5432/gcdb `
  -e DB_USER=gcdbUser `
  -e DB_PASSWORD=gcdbPassword123! `
  grade-compass-backend:2.0
```

Die APIs sind danach hier erreichbar:

- Version 1.0: <http://localhost:8080/api/subjects>
- Version 2.0: <http://localhost:8081/api/subjects>

## Status und Logs prüfen

Alle laufenden Container anzeigen:

```powershell
docker ps
```

Auch gestoppte Container anzeigen:

```powershell
docker ps -a
```

Logs verfolgen:

```powershell
docker logs -f grade-compass-v1
docker logs -f grade-compass-v2
docker logs -f grade-compass-postgres
```

Die Loganzeige wird mit `Ctrl+C` beendet, ohne den Container zu stoppen.

## Container stoppen und erneut starten

Nur die Backend-Versionen stoppen:

```powershell
docker stop grade-compass-v1 grade-compass-v2
```

Vorhandene Container erneut starten:

```powershell
docker start grade-compass-v1 grade-compass-v2
```

Die Datenbank stoppen, ohne ihre Daten zu löschen:

```powershell
cd backend
docker compose stop
```

Die Datenbank erneut starten:

```powershell
docker compose start
```

## Rollback von Version 2.0 auf Version 1.0

Wenn Version 1.0 bereits auf Port 8080 läuft, Version 2.0 stoppen und entfernen:

```powershell
docker stop grade-compass-v2
docker rm grade-compass-v2
```

Anschließend den Traffic wieder an Version 1.0 auf Port 8080 senden. Ein Image-Rollback macht
bereits ausgeführte Datenbankänderungen nicht automatisch rückgängig.

## Bereinigen

### Backend-Container entfernen, Daten behalten

```powershell
docker stop grade-compass-v1 grade-compass-v2
docker rm grade-compass-v1 grade-compass-v2
```

Falls die Container bereits gestoppt sind, reicht `docker rm`. Falls ein Container nicht existiert,
meldet Docker lediglich einen Fehler für diesen Namen.

### Datenbank-Container entfernen, Daten behalten

```powershell
cd backend
docker compose down
```

Das Volume mit den PostgreSQL-Daten bleibt dabei bestehen.

### Gebaute Backend-Images entfernen

Die zugehörigen Container müssen vorher entfernt worden sein:

```powershell
docker image rm grade-compass-backend:2.0
docker image rm grade-compass-backend:1.0
```

### Maven-Builddateien entfernen

```powershell
cd backend
.\mvnw.cmd clean
```

### Frontend-Builddateien entfernen

```powershell
cd frontend
Remove-Item -Recurse -Force dist -ErrorAction SilentlyContinue
```

`node_modules` sollte nur entfernt werden, wenn die Abhängigkeiten vollständig neu installiert
werden sollen:

```powershell
Remove-Item -Recurse -Force node_modules
npm install
```

### Datenbank vollständig zurücksetzen

> **Achtung:** Der folgende Befehl löscht das PostgreSQL-Volume und damit alle gespeicherten
> Fächer und Noten dauerhaft.

```powershell
cd backend
docker compose down -v
```

Beim nächsten `docker compose up -d` wird eine leere Datenbank angelegt.

### SonarQube bereinigen

SonarQube-Container und Netzwerk entfernen, die Analyse-Daten in den Volumes aber behalten:

```powershell
docker compose -f local/compose.yaml down
```

> **Achtung:** Mit `-v` werden zusätzlich die SonarQube-Volumes und damit alle lokalen
> SonarQube-Daten dauerhaft gelöscht.

```powershell
docker compose -f local/compose.yaml down -v
```

## Typische Portprobleme

Prüfen, welcher Prozess einen Port belegt:

```powershell
Get-NetTCPConnection -LocalPort 8080,8081,4200,5432,9000 -ErrorAction SilentlyContinue |
  Select-Object LocalAddress,LocalPort,State,OwningProcess
```

Wenn Port 8080 bereits durch ein lokal gestartetes Backend belegt ist, dieses zuerst im zugehörigen
Terminal mit `Ctrl+C` beenden, bevor `grade-compass-v1` gestartet wird.
