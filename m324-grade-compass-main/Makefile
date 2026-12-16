# Hier erstellt ihr alle Befehle damit die komplette Entwicklungsumgebung, installiert und gestartet werden kann
# Die einzelnen Schrite um die Anwedungen zu starten findet ihr im README.md
SONAR_HOST_URL ?= http://sonarqube:9000
SONAR_NETWORK ?= sonar-net
SONAR_TOKEN ?= sqa_0d0ae65f409f8edc4a7efae782901dc8f77ddfc7

.PHONY: test test-backend test-frontend clean coverage linting docker docker-clean

test: test-backend test-frontend

test-backend:
ifeq ($(OS),Windows_NT)
	cd backend && mvnw.cmd test
else
	cd backend && sh ./mvnw --batch-mode test
endif

test-frontend:
	cd frontend && npm ci
	cd frontend && npm test -- --watch=false

clean:
	cd backend && mvnw.cmd clean

coverage:
	mvn -f backend/pom.xml test
	mvn -f backend/pom.xml dependency:copy-dependencies -DoutputDirectory=target/dependency

linting: coverage
	docker run --rm -e "SONAR_HOST_URL=$(SONAR_HOST_URL)" -e "SONAR_TOKEN=$(SONAR_TOKEN)" --network "$(SONAR_NETWORK)" -v "$(CURDIR):/usr/src" sonarsource/sonar-scanner-cli

docker:
	docker build -t grade-compass-backend:latest backend

docker-clean:
	-docker rm -f notenkompass-backend
	docker compose -f backend/compose.yaml down --rmi all
	-docker image rm grade-compass-backend:latest grade-compass-backend:build
