# Aufruf: make linting <token>
ifeq ($(firstword $(MAKECMDGOALS)),linting)
SONAR_TOKEN := $(word 2,$(MAKECMDGOALS))
$(if $(SONAR_TOKEN),,$(error Aufruf: make linting <token>))
# Make hält den Token für ein zweites Target, daher eine leere Regel dafür
$(eval $(SONAR_TOKEN):;@)
endif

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
	@docker run --rm -e SONAR_HOST_URL=http://sonarqube:9000 -e SONAR_TOKEN=$(SONAR_TOKEN) --network sonar-net -v "$(CURDIR):/usr/src" sonarsource/sonar-scanner-cli

docker:
	docker build -t grade-compass-backend:latest backend

docker-clean:
	-docker rm -f notenkompass-backend
	docker compose -f backend/compose.yaml down --rmi all
	-docker image rm grade-compass-backend:latest grade-compass-backend:build