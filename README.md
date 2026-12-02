# Grade Compass

Grade Compass ist eine kleine Web-Anwendung zur Verwaltung von Schulfächern und Noten (Modul 324, BBZW).
Aktuell können Fächer angelegt, angezeigt, bearbeitet und gelöscht werden. Noten sind im Backend in Arbeit.

## Architektur

Die Anwendung besteht aus drei Teilen: einem Angular-Frontend, einem Spring-Boot-Backend und einer PostgreSQL-Datenbank.

```
┌──────────────────┐   HTTP / JSON    ┌──────────────────┐   JDBC    ┌──────────────┐
│     Frontend     │ ───────────────▶│     Backend      │ ────────▶│  PostgreSQL  │
│  Angular (:4200) │   /api/...       │ Spring Boot      │           │   (:5432)    │
│                  │ ◀───────────────│      (:8080)     │ ◀────────│  Docker      │
└──────────────────┘                  └──────────────────┘           └──────────────┘
```

| Teil | Technologie | Ordner | Port |
|---|---|---|---|
| Frontend | Angular 22, Angular Material | [frontend/](frontend/) | 4200 |
| Backend | Java 25, Spring Boot 4 (Web MVC, Data JPA, Validation) | [backend/](backend/) | 8080 |
| Datenbank | PostgreSQL 18 (Docker) | [backend/compose.yaml](backend/compose.yaml) | 5432 |

### Backend

Das Backend ist nach Fachbereichen in Packages aufgeteilt (`subject`, `grade`). Innerhalb eines Packages gilt eine Schichtenarchitektur:

```
Controller  →  Service  →  Repository  →  Datenbank
(REST, Validierung)  (Logik)  (Spring Data JPA)
```

- **Controller**: nimmt HTTP-Requests entgegen und validiert die Eingabe.
- **Service**: enthält die Geschäftslogik (z. B. Duplikate prüfen).
- **Repository**: Zugriff auf die Datenbank via JPA. Die Tabellen werden beim Start automatisch erstellt (`ddl-auto=update`).
- **Request/Response-Records**: trennen die API-Objekte von den Entities.
- **CorsConfig**: erlaubt Anfragen von `http://localhost:4200` auf `/api/**`.

Weitere Details zum Package `subject` stehen in [backend/docs/subject-dokumentation.md](backend/docs/subject-dokumentation.md).

### REST-API

| Methode | Pfad | Beschreibung |
|---|---|---|
| `GET` | `/api/subjects` | Alle Fächer abrufen |
| `POST` | `/api/subjects` | Fach anlegen |
| `PUT` | `/api/subjects/{id}` | Fach ändern |
| `DELETE` | `/api/subjects/{id}` | Fach löschen |
| `GET` | `/api/grades` | Alle Noten abrufen (in Arbeit, noch nicht im Frontend) |
| `POST` | `/api/grades` | Note anlegen (in Arbeit, noch nicht im Frontend) |

### Frontend

Das Frontend ist eine Angular-App mit Standalone-Komponenten. Seiten:

| Route | Beschreibung |
|---|---|
| `/` | Startseite: Tabelle aller Fächer mit Notenschnitt, verlinkt auf Fächer und Noten |
| `/subjects` | Fächer anlegen, bearbeiten, löschen |
| `/grades` | Pro Fach mehrere Noten erfassen (Noten können nur angelegt werden, es gibt noch kein Update/Delete im Backend) |


Der `SubjectService` ([frontend/src/app/subjects/subject.service.ts](frontend/src/app/subjects/subject.service.ts)) spricht mit dem Backend.
Die Backend-URL steht in [frontend/src/environments/](frontend/src/environments/) (`apiUrl`, Standard: `http://localhost:8080`).

## Lokale Einrichtung und Start

### Voraussetzungen

- JDK 25. Mit `java -version` prüfst du die aktive Version.
- Node.js 26 mit npm. Prüfe die Installation mit `node --version` und `npm --version`.
- Docker mit Docker Compose v2. Starte unter Windows Docker Desktop und warte, bis Docker bereit ist. Mit `docker info` prüfst du die Verbindung.
- Git, wenn du das Repository klonen möchtest.

### 1. Projektordner öffnen

Wenn du das Repository noch nicht lokal hast, führe diese Befehle aus:

```powershell
git clone https://github.com/aaron-swiss/m324.git
cd m324
```

Wechsle vom Hauptverzeichnis des Repositorys aus in den Projektordner:

```powershell
cd m324-grade-compass-main
```

### 2. Datenbank und Backend starten

Führe im Projektordner in PowerShell aus:

```powershell
cd backend
docker compose up -d postgres
.\mvnw.cmd spring-boot:run
```

Unter macOS oder Linux lautet der letzte Befehl `./mvnw spring-boot:run`. Maven wird über den Wrapper eingerichtet. Beim ersten Start werden die Backend-Abhängigkeiten heruntergeladen.

PostgreSQL ist auf Port 5432 erreichbar. Das Backend verwendet lokal die Datenbank `gcdb`, den Benutzer `gcdbUser` und das in [backend/compose.yaml](backend/compose.yaml) hinterlegte Passwort. Für eine andere Datenbankverbindung kannst du `DB_URL`, `DB_USER` und `DB_PASSWORD` setzen.

Sobald Spring Boot gestartet ist, prüfe die API unter <http://localhost:8080/api/subjects>. Bei einer leeren Datenbank wird `[]` angezeigt. Lass das Terminal geöffnet.

### 3. Frontend starten

Öffne ein zweites Terminal im Projektordner `m324-grade-compass-main` und führe aus:

```powershell
cd frontend
npm ci
npm start
```

Öffne im Browser <http://localhost:4200>. Verwende `localhost`, da das Backend diese Adresse standardmässig für Frontend-Anfragen erlaubt.

## Tests

```bash
# Backend (nutzt eine In-Memory-H2-Datenbank, kein Docker nötig)
cd backend
./mvnw test

# Frontend (Vitest)
cd frontend
npm test

# Frontend Linting (ESLint, Warnungen brechen den Lauf nicht ab)
cd frontend
npm run lint
```

## Build

```bash
# Backend: ausführbares JAR in backend/target/
cd backend
./mvnw clean package

# Frontend: Build in frontend/dist/
cd frontend
npm run build
```

## SonarQube

Für die Code-Qualitätsanalyse gibt es einen lokalen SonarQube-Server (Community Edition). Er ist unabhängig von der
Anwendung und wird nur bei Bedarf gestartet:

```bash
docker compose -f local/compose.yaml up -d
```

SonarQube ist danach unter <http://localhost:9000> erreichbar (der erste Start dauert einen Moment).
Die Konfiguration steht in [local/compose.yaml](local/compose.yaml), die Daten liegen in Docker-Volumes.

> Das Projekt enthält bisher nur den SonarQube-Server. Eine Analyse-Konfiguration (Projekt, Token, Scanner)
> ist noch nicht eingerichtet.

## Anwendung stoppen

Beende Frontend und Backend in ihren Terminals mit `Ctrl+C`. Stoppe anschliessend PostgreSQL vom Projektordner `m324-grade-compass-main` aus:

```powershell
docker compose -f backend/compose.yaml down
```

Die Daten bleiben im Docker-Volume erhalten. Falls du SonarQube gestartet hast, kannst du es mit `docker compose -f local/compose.yaml down` stoppen.
