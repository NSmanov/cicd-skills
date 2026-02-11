---
name: cicd-pipelines
description: Generate production-ready CI/CD pipeline configurations for GitHub Actions. Creates workflows, security scanning, deploy configs, and dependency automation. Just describe your stack - no DevOps knowledge required.
---

# CI/CD Pipeline Skill

## Simple User Commands

Пользователь может запросить генерацию на естественном языке:

- "Создай CI/CD для Spring Boot проекта"
- "Настрой GitHub Actions для Next.js с деплоем на Coolify"
- "Создай пайплайн для Flutter Web приложения"
- "Добавь security scanning в существующий пайплайн"
- "Настрой автодеплой staging при пуше в develop"
- "Создай reusable workflow для Docker build"
- "Добавь Renovate для автообновления зависимостей"
- "Настрой CI для монорепо с backend и frontend"

**Skill автоматически определяет стек и принимает все архитектурные решения.**

---

## Overview

Skill генерирует CI/CD конфигурации для GitHub Actions.
Покрывает полный цикл: lint → test → security → build → publish → deploy
с учётом окружений (dev/staging/prod), секретов, кэширования и rollback.

### Scope & Skill Compatibility

Этот skill работает совместно с другими стековыми скиллами. Каждый отвечает за своё:

| Артефакт | cicd-pipelines | backend-skills | nextjs-patterns | fsd-flutter |
|----------|---------------|---------------|----------------|-------------|
| `.github/workflows/*` | ✅ генерирует | — | — | — |
| `.github/actions/*` | ✅ генерирует | — | — | — |
| `renovate.json` | ✅ генерирует | — | — | — |
| `.dockerignore` | ✅ генерирует | — | — | — |
| `Dockerfile` | ❌ | ✅ Spring Boot | — | — |
| `docker-compose.yml` | ❌ | ✅ | — | — |
| `.env.example` | ❌ | ✅ | — | — |
| Код приложения | ❌ | ✅ Java | ✅ Next.js | ✅ Flutter |

### Связи с другими skills

| Skill | Что даёт для cicd-pipelines |
|-------|---------------------------|
| **backend-skills** | Dockerfile, docker-compose, .env.example, health path, порт, Flyway миграции |
| **nextjs-patterns** | Паттерны Next.js App Router, build/test команды |
| **fsd-flutter** | Flutter build/test команды, Android signing, pubspec.lock |
| **typescript-conventions** | TypeScript lint/type-check правила для Next.js CI (tsc --noEmit, Biome) |
| **company-standards** | Naming conventions для secrets (SERVICE_ENV_PURPOSE), Docker standards |
| **coolify-deployment** | Coolify API URLs, app UUIDs, health check endpoints, deploy паттерны |
| **security-policies** | Security scanning требования, SAST/SCA policy |

**Правило:** cicd-pipelines генерирует только CI/CD конфигурации. Dockerfile, docker-compose, .env
создаются стековыми скиллами. Если при генерации CI/CD нет Dockerfile — подсказать пользователю
использовать соответствующий стековый скилл.

### Stack Profiles (маппинг на стековые скиллы)

При разведке проекта skill определяет профиль и использует параметры из стековых скиллов:

#### Profile: spring-boot (← backend-skills)

```
Detection:     build.gradle + spring-boot-starter | pom.xml + spring-boot
Health check:  /api/actuator/health
Build:         gradle bootJar -x test | mvn package -DskipTests
Test:          gradle test | mvn test
Test DB:       PostgreSQL 16-alpine service (port 5432)
Lint:          Checkstyle (gradle checkstyleMain checkstyleTest)
Security:      Trivy + OWASP DC (NVD_API_KEY) + CodeQL (java) + Gitleaks
Migrate:       Flyway (src/main/resources/db/migration)
Docker user:   spring:spring (UID/GID 1000)  ← из backend-skills Dockerfile
Docker port:   8080
Deploy:        Coolify (kgdigit/xpertnet)
Env vars:      DB_HOST, DB_PORT, DB_NAME, DB_USERNAME, DB_PASSWORD, JWT_SECRET,
               SPRING_PROFILES_ACTIVE  ← из backend-skills .env.example
```

#### Profile: nextjs (← nextjs-patterns)

```
Detection:     package.json → dependencies["next"]
Health check:  /api/health (создать если нет)
Build:         npm run build
Test:          npm test -- --coverage
Lint:          npx biome check . && npx tsc --noEmit
Security:      Trivy + CodeQL (javascript-typescript) + Gitleaks
Docker:        Next.js standalone output (output: 'standalone' в next.config)
Docker user:   app:app (UID/GID 1001)
Docker port:   3000
Deploy:        Coolify (kgdigit/xpertnet)
Env vars:      NODE_ENV, NEXT_PUBLIC_API_URL
```

#### Profile: flutter-web (← fsd-flutter)

```
Detection:     pubspec.yaml → flutter SDK
Health check:  / (nginx serves index.html)
Build:         flutter build web --release
Test:          flutter test --coverage
Lint:          dart analyze --fatal-infos && dart format --output=none --set-exit-if-changed .
Security:      Trivy + Gitleaks
Docker:        nginx:alpine serving build/web/
Docker port:   80
Deploy:        Coolify (kgdigit/xpertnet)
```

#### Profile: flutter-mobile (← fsd-flutter)

```
Detection:     pubspec.yaml + android/ directory
Build APK:     flutter build apk --release
Build AAB:     flutter build appbundle --release
Test:          flutter test --coverage
Lint:          dart analyze --fatal-infos && dart format --output=none --set-exit-if-changed .
Security:      Trivy + Gitleaks
Java:          temurin 17 (для Android SDK / Gradle)
Deploy:        artifact upload (APK: 30 дней, AAB: 90 дней)
Secrets:       KEYSTORE_PASSWORD, KEY_ALIAS, KEY_PASSWORD
```

#### Profile: python-fastapi

```
Detection:     requirements.txt + fastapi | pyproject.toml + fastapi
Health check:  /health
Build:         pip install -r requirements.txt
Test:          pytest --cov=app --cov-report=xml
Test DB:       PostgreSQL 16-alpine service (port 5432)
Lint:          ruff check . && ruff format --check .
Security:      Trivy + CodeQL (python) + Gitleaks
Docker user:   app:app (UID/GID 1000)
Docker port:   8000
Deploy:        Coolify (kgdigit/xpertnet)
Env vars:      DATABASE_URL, SECRET_KEY
```

#### Profile: monorepo

```
Detection:     backend/ + frontend/ directories | multiple package.json/build.gradle
Strategy:      Отдельный CI workflow на каждый сервис + path-based triggers
               Один CD workflow деплоит все (через needs/conditions)
Naming:        ci-backend.yml, ci-frontend.yml, cd.yml
```

### Supported Stacks

| Стек | Build | Test | Lint | Docker base |
|------|-------|------|------|-------------|
| Spring Boot (Gradle) | `gradle bootJar -x test` | `gradle test` | Checkstyle | eclipse-temurin:21-jre-jammy |
| Spring Boot (Maven) | `mvn package -DskipTests` | `mvn test` | Checkstyle | eclipse-temurin:21-jre-jammy |
| Next.js | `npm run build` | `npm test` | Biome | node:20-alpine |
| Flutter Web | `flutter build web --release` | `flutter test` | dart analyze | nginx:alpine |
| Flutter Mobile (Android) | `flutter build apk --release` | `flutter test` | dart analyze | (CI: subosito/flutter-action) |
| Python (FastAPI) | `pip install` | `pytest` | Ruff | python:3.12-slim |

---

## Mandatory Stage Order

```
1. lint         — линтинг и форматирование
2. test         — unit + integration тесты
3. security     — SAST, SCA, secret detection, container scan
4. build        — сборка артефактов (Docker image, JAR, bundle)
5. publish      — публикация в Container Registry
6. migrate      — миграции БД (forward-compatible, до деплоя кода)
7. deploy-stg   — деплой на staging (автоматический)
8. smoke-test   — smoke/e2e тесты после деплоя
9. deploy-prod  — деплой на production (manual approval)
```

### Stage Dependencies

```
lint ──┐
       ├──→ security ──→ build ──→ publish ──→ migrate ──→ deploy-stg ──→ smoke-test ──→ deploy-prod
test ──┘
       (lint + test параллельно)
```

### FORBIDDEN Stage Violations

```
❌ Deploy без прохождения test и security
❌ Publish без прохождения build
❌ deploy-prod без smoke-test на staging
❌ migrate после deploy (код может зависеть от новой схемы)
❌ Пропуск lint для "быстрого фикса"
```

---

## FORBIDDEN Patterns

### Глобальные запреты

```
❌ Хардкод секретов в workflow или Dockerfile
❌ Deploy без предварительных тестов
❌ `latest` тег для Docker images (кроме dev)
❌ Auto-deploy на production без manual approval
❌ Запуск контейнеров от root в production
❌ Пропуск security scan stage
❌ `git clone` вместо `actions/checkout`
❌ Хранение артефактов в git (binaries, JARs, node_modules)
❌ Deploy из feature branch на shared environment
❌ Один workflow файл >300 строк (разбить на reusable)
❌ Self-hosted runners без hardening
❌ `set -e` без `set -o pipefail` в shell scripts
❌ `curl | bash` для установки инструментов в CI
❌ Retry для deploy jobs (идемпотентность не гарантирована)
❌ Retry для тестов (скрывает flaky tests)
```

### Stack-Specific запреты

| Стек | Запрет | Правильно |
|------|--------|-----------|
| Node.js | `npm install` | `npm ci` |
| Node.js | `npx` для CI tools | Установить как devDependency |
| Gradle | `gradle build` (включает test) | `gradle bootJar -x test` (тесты отдельно) |
| Maven | `mvn package` (включает test) | `mvn package -DskipTests` (тесты отдельно) |
| Flutter | `flutter pub get` без lockfile | Коммитить `pubspec.lock` |
| Python | `pip install` без constraints | `pip install -r requirements.txt` |
| Docker | `ADD` для файлов | `COPY` (предсказуемое поведение) |

---

## Security Tool Stack

### Один инструмент на категорию — без вариантов

| Категория | Инструмент | Что проверяет | Когда |
|-----------|-----------|---------------|-------|
| SCA + Container + SBOM | **Trivy** | Уязвимости в зависимостях, образах, filesystem | Каждый PR |
| SCA (Java deep) | **OWASP Dependency-Check** | Транзитивные зависимости через NVD | Каждый PR (только Java) |
| SAST | **CodeQL** | Семантические уязвимости в коде | Каждый PR |
| Secret Detection | **Gitleaks** (CLI) | Утечки секретов в коде и git history | Каждый PR |
| SBOM | **Trivy** (cyclonedx) | Состав компонентов | Release (tag v*) |

> **Gitleaks: CLI, не Action!** `gitleaks/gitleaks-action@v2` требует платную лицензию
> для GitHub Organizations. Используем бесплатный gitleaks CLI напрямую.

### Trivy Job

```yaml
trivy-scan:
  name: Trivy Vulnerability Scan
  runs-on: ubuntu-latest
  timeout-minutes: 10
  permissions:
    contents: read
    security-events: write    # ОБЯЗАТЕЛЬНО для upload-sarif (без этого: "Resource not accessible by integration")
  steps:
    - uses: actions/checkout@v4
    - name: Trivy filesystem scan (table — fail/pass)
      uses: aquasecurity/trivy-action@master
      with:
        scan-type: "fs"
        scan-ref: "."
        severity: "CRITICAL,HIGH"
        exit-code: "1"
        format: "table"
        ignore-unfixed: true
        trivyignores: ".trivyignore"
    - name: Trivy filesystem scan (SARIF — GitHub Security tab)
      if: always()
      uses: aquasecurity/trivy-action@master
      with:
        scan-type: "fs"
        scan-ref: "."
        severity: "CRITICAL,HIGH"
        format: "sarif"
        output: "trivy-fs.sarif"
        ignore-unfixed: true
        trivyignores: ".trivyignore"
    - name: Upload SARIF
      if: always()
      uses: github/codeql-action/upload-sarif@v3
      with:
        sarif_file: trivy-fs.sarif
```

**Два прохода Trivy (паттерн Grafana):**
- **Table** — с `exit-code: 1` для fail/pass, читаемый вывод в логах
- **SARIF** — без exit-code, всегда загружается в GitHub Security tab для трендов

### Trivy Container Scan (после build)

```yaml
trivy-image:
  name: Trivy Container Scan
  runs-on: ubuntu-latest
  timeout-minutes: 10
  needs: [build-and-push]
  permissions:
    contents: read
    security-events: write
  steps:
    - uses: actions/checkout@v4
    - name: Scan built image
      uses: aquasecurity/trivy-action@master
      with:
        image-ref: "ghcr.io/${{ github.repository }}@${{ needs.build-and-push.outputs.digest }}"
        severity: "CRITICAL,HIGH"
        exit-code: "1"
        format: "sarif"
        output: "trivy-image.sarif"
        ignore-unfixed: true
        trivyignores: ".trivyignore"
    - name: Upload SARIF
      if: always()
      uses: github/codeql-action/upload-sarif@v3
      with:
        sarif_file: trivy-image.sarif
```

### .trivyignore Template

Файл `.trivyignore` в корне проекта — подавление false positives и unfixable CVE:

```
# .trivyignore
# Формат: CVE-ID или пакет

# Spring Boot embedded Tomcat — low risk, internal only
CVE-2024-XXXXX

# Go stdlib — нет фикса в текущей версии
CVE-2024-YYYYY
```

### Trivy Rules

```
✅ --ignore-unfixed: не блокировать CI из-за CVE без доступного патча
✅ .trivyignore для подавления false positives (аналог owasp-suppressions.xml)
✅ Два прохода: table (fail/pass) + SARIF (GitHub Security)
✅ SARIF → GitHub Security tab для трендов и аудита
✅ severity: CRITICAL,HIGH (не блокировать MEDIUM/LOW)
✅ permissions: security-events: write (ОБЯЗАТЕЛЬНО для upload-sarif)

❌ Без --ignore-unfixed (CI будет фейлиться из-за нефиксируемых CVE)
❌ Без .trivyignore (alert fatigue → люди начнут игнорировать все alerts)
❌ Только SARIF без table (плохо читается в логах)
❌ Без security-events: write → "Resource not accessible by integration"
```

### OWASP Dependency-Check Job (только Java)

**Вариант A: GitHub Action (standalone)**

```yaml
owasp-dc:
  name: OWASP Dependency-Check
  runs-on: ubuntu-latest
  timeout-minutes: 10
  steps:
    - uses: actions/checkout@v4
    - name: Cache NVD database
      uses: actions/cache@v4
      with:
        path: ~/.gradle/dependency-check-data
        key: owasp-nvd-${{ runner.os }}-${{ hashFiles('**/build.gradle*') }}
        restore-keys: owasp-nvd-${{ runner.os }}-
    - name: OWASP Dependency-Check
      uses: dependency-check/Dependency-Check_Action@main
      with:
        project: "${{ github.repository }}"
        path: "."
        format: "SARIF"
        args: >-
          --nvdApiKey ${{ secrets.NVD_API_KEY }}
          --failOnCVSS 7
          --enableRetired
    - name: Upload SARIF
      if: always()
      uses: github/codeql-action/upload-sarif@v3
      with:
        sarif_file: reports/dependency-check-report.sarif
```

**Вариант B: Gradle plugin (рекомендуется для Spring Boot)**

Если в проекте уже есть `org.owasp.dependencycheck` в `build.gradle` — использовать его:

```yaml
owasp-dc:
  name: OWASP Dependency-Check
  runs-on: ubuntu-latest
  timeout-minutes: 10
  steps:
    - uses: actions/checkout@v4
    - uses: ./.github/actions/setup-env
      with:
        java-version: "21"
    - name: Cache NVD database
      uses: actions/cache@v4
      with:
        path: |
          ~/.gradle/dependency-check-data
          build/reports
        key: owasp-nvd-${{ runner.os }}-${{ hashFiles('**/build.gradle*') }}
        restore-keys: owasp-nvd-${{ runner.os }}-
    - name: Run OWASP Dependency-Check
      run: ./gradlew dependencyCheckAnalyze --no-daemon --stacktrace
      # Suppressions: owasp-suppressions.xml в корне проекта
      # failBuildOnCVSS настраивается в build.gradle
    - name: Upload security report
      uses: actions/upload-artifact@v4
      if: always()
      with:
        name: owasp-security-report
        path: |
          build/reports/dependency-check-report.html
          build/reports/dependency-check-report.json
        retention-days: 90
```

**Какой вариант выбрать:**

| Критерий | Action (A) | Gradle plugin (B) |
|----------|-----------|-------------------|
| SARIF → GitHub Security tab | ✅ | Нужен конвертер |
| suppressions.xml | Через args | ✅ Нативная поддержка |
| Интеграция с build | Отдельно | ✅ Часть Gradle lifecycle |
| Если плагин уже в проекте | Избыточно | ✅ Использовать |

**Правило:** Если `build.gradle` содержит `org.owasp.dependencycheck` — Вариант B. Иначе — Вариант A.

### OWASP DC Rules

```
✅ NVD_API_KEY обязателен (бесплатный: nvd.nist.gov/developers/request-an-api-key)
✅ NVD_API_KEY в GitHub Secrets на уровне Organization (один на все репо)
✅ Cache NVD database (без кэша: ~10 мин, с кэшем: ~1-2 мин)
✅ --failOnCVSS 7 / failBuildOnCVSS=9.0 (блокировать HIGH/CRITICAL)
✅ --enableRetired (проверять deprecated зависимости)
✅ owasp-suppressions.xml для подавления false positives
✅ Хранить отчёты 90 дней (аудит)

❌ Без NVD_API_KEY (5 req/30s = 10 мин вместо 1-2 мин)
❌ Без кэша NVD базы
❌ --failOnCVSS 0 (слишком шумно, блокирует LOW)
❌ Пропуск для "ускорения CI"
```

### CodeQL Job

```yaml
codeql:
  name: CodeQL Analysis
  runs-on: ubuntu-latest
  timeout-minutes: 15
  permissions:
    security-events: write
  strategy:
    matrix:
      language: ["java"]  # или ["javascript-typescript"], ["python"]
  steps:
    - uses: actions/checkout@v4
    - uses: github/codeql-action/init@v3
      with:
        languages: ${{ matrix.language }}
    - uses: github/codeql-action/autobuild@v3
    - uses: github/codeql-action/analyze@v3
      with:
        category: "/language:${{ matrix.language }}"
```

### Gitleaks Job

> **ВАЖНО:** `gitleaks/gitleaks-action@v2` требует платную лицензию (`GITLEAKS_LICENSE`)
> для GitHub Organizations. Используем бесплатный gitleaks CLI напрямую.

```yaml
gitleaks:
  name: Secret Detection
  runs-on: ubuntu-latest
  timeout-minutes: 5
  steps:
    - uses: actions/checkout@v4
      with:
        fetch-depth: 0
    - name: Install gitleaks
      run: |
        set -euo pipefail
        GITLEAKS_VERSION=$(curl -sf https://api.github.com/repos/gitleaks/gitleaks/releases/latest | jq -r '.tag_name' | sed 's/v//')
        curl -sSfL "https://github.com/gitleaks/gitleaks/releases/download/v${GITLEAKS_VERSION}/gitleaks_${GITLEAKS_VERSION}_linux_x64.tar.gz" | tar -xz -C /usr/local/bin gitleaks
    - name: Run gitleaks
      run: gitleaks detect --source . --verbose --redact --exit-code 1
```

### Gitleaks Rules

```
✅ gitleaks CLI (бесплатный, open-source) вместо gitleaks-action@v2 (платный для org)
✅ fetch-depth: 0 для проверки всей git history
✅ --redact для маскировки найденных секретов в логах
✅ --exit-code 1 для fail при обнаружении секретов
✅ .gitleaksignore в корне проекта для подавления false positives

❌ gitleaks/gitleaks-action@v2 (требует GITLEAKS_LICENSE для GitHub Organizations)
❌ fetch-depth: 1 (проверяет только последний коммит, секреты в history пропускаются)
```

### SBOM Generation (при Release)

```yaml
sbom:
  name: Generate SBOM
  runs-on: ubuntu-latest
  timeout-minutes: 10
  if: startsWith(github.ref, 'refs/tags/v')
  steps:
    - uses: actions/checkout@v4
    - name: Generate SBOM
      uses: aquasecurity/trivy-action@master
      with:
        scan-type: "fs"
        format: "cyclonedx"
        output: "sbom.json"
    - uses: actions/upload-artifact@v4
      with:
        name: sbom
        path: sbom.json
        retention-days: 365
```

### Security Stack by Project Type

| Обнаружен файл | Security jobs |
|----------------|--------------|
| `build.gradle` / `pom.xml` | Trivy + OWASP DC + CodeQL (java) + Gitleaks |
| `package.json` | Trivy + CodeQL (javascript-typescript) + Gitleaks |
| `pubspec.yaml` | Trivy + Gitleaks |
| `requirements.txt` | Trivy + CodeQL (python) + Gitleaks |

---

## Reusable Workflows

### Reusable Docker Build & Push

```yaml
# .github/workflows/reusable-docker.yml
name: Reusable Docker Build & Push

on:
  workflow_call:
    inputs:
      image-name:
        description: "Имя образа (без registry prefix)"
        required: true
        type: string
      dockerfile:
        description: "Путь к Dockerfile"
        type: string
        default: "./Dockerfile"
      context:
        description: "Docker build context"
        type: string
        default: "."
      build-args:
        description: "Docker build args (key=value, один на строку)"
        type: string
        default: ""
    outputs:
      image-tag:
        description: "Primary tag собранного образа"
        value: ${{ jobs.build.outputs.image-tag }}
      digest:
        description: "Digest образа"
        value: ${{ jobs.build.outputs.digest }}

jobs:
  build:
    name: Build & Push
    runs-on: ubuntu-latest
    timeout-minutes: 20
    permissions:
      contents: read
      packages: write
    outputs:
      image-tag: ${{ steps.meta.outputs.version }}
      digest: ${{ steps.push.outputs.digest }}
    steps:
      - uses: actions/checkout@v4

      - uses: docker/setup-buildx-action@v3

      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Docker meta
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ghcr.io/${{ inputs.image-name }}
          tags: |
            type=sha,prefix={{branch}}-
            type=semver,pattern=v{{version}}
            type=semver,pattern=v{{major}}.{{minor}}

      - name: Build and push
        id: push
        uses: docker/build-push-action@v6
        with:
          context: ${{ inputs.context }}
          file: ${{ inputs.dockerfile }}
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          build-args: ${{ inputs.build-args }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
          provenance: true
          sbom: true
```

### Reusable Deploy (Coolify)

```yaml
# .github/workflows/reusable-deploy.yml
name: Reusable Deploy

on:
  workflow_call:
    inputs:
      environment:
        description: "Target environment (staging | production)"
        required: true
        type: string
      image-tag:
        description: "Docker image tag to deploy"
        required: true
        type: string
      coolify-instance:
        description: "Coolify instance (kgdigit | xpertnet)"
        required: true
        type: string
      app-uuid:
        description: "Coolify application UUID"
        required: true
        type: string
      health-url:
        description: "URL для health check после деплоя"
        required: true
        type: string
    secrets:
      COOLIFY_TOKEN:
        required: true

jobs:
  deploy:
    name: Deploy to ${{ inputs.environment }}
    runs-on: ubuntu-latest
    timeout-minutes: 10
    environment:
      name: ${{ inputs.environment }}
      url: ${{ inputs.health-url }}
    concurrency:
      group: deploy-${{ inputs.environment }}
      cancel-in-progress: false
    steps:
      - name: Set Coolify URL
        id: coolify
        run: |
          set -euo pipefail
          if [ "${{ inputs.coolify-instance }}" = "kgdigit" ]; then
            echo "url=https://coolify.kgdigit.com" >> "$GITHUB_OUTPUT"
          else
            echo "url=https://coolify.xpertnet.ai" >> "$GITHUB_OUTPUT"
          fi

      - name: Trigger deployment
        id: trigger
        run: |
          set -euo pipefail
          RESPONSE=$(curl -sf -X POST \
            "${{ steps.coolify.outputs.url }}/api/v1/applications/${{ inputs.app-uuid }}/deploy" \
            -H "Authorization: Bearer ${{ secrets.COOLIFY_TOKEN }}" \
            -H "Content-Type: application/json" \
            -d '{"image_tag": "${{ inputs.image-tag }}"}')

          DEPLOYMENT_UUID=$(echo "$RESPONSE" | jq -r '.deployment_uuid')
          echo "deployment-uuid=${DEPLOYMENT_UUID}" >> "$GITHUB_OUTPUT"

      - name: Wait for deployment
        run: |
          set -euo pipefail
          for i in $(seq 1 30); do
            STATUS=$(curl -sf \
              "${{ steps.coolify.outputs.url }}/api/v1/deployments/${{ steps.trigger.outputs.deployment-uuid }}" \
              -H "Authorization: Bearer ${{ secrets.COOLIFY_TOKEN }}" | jq -r '.status')

            case "$STATUS" in
              "finished") echo "Deployment successful"; exit 0 ;;
              "failed"|"cancelled") echo "Deployment ${STATUS}"; exit 1 ;;
              *) echo "Attempt ${i}/30: status=${STATUS}"; sleep 10 ;;
            esac
          done
          echo "Deployment timeout (5 min)"; exit 1

      - name: Health check
        run: |
          set -euo pipefail
          for i in $(seq 1 12); do
            HTTP_CODE=$(curl -sf -o /dev/null -w "%{http_code}" \
              "${{ inputs.health-url }}" 2>/dev/null || echo "000")
            if [ "$HTTP_CODE" = "200" ]; then
              echo "Health check passed"
              exit 0
            fi
            echo "Attempt ${i}/12: HTTP ${HTTP_CODE}"
            sleep 5
          done
          echo "Health check failed after 60s"
          exit 1
```

### Reusable Smoke Test

```yaml
# .github/workflows/reusable-smoke.yml
name: Reusable Smoke Test

on:
  workflow_call:
    inputs:
      base-url:
        description: "Base URL приложения"
        required: true
        type: string
      health-path:
        description: "Путь для health check"
        type: string
        default: "/api/actuator/health"
      smoke-paths:
        description: "Пути для smoke test (JSON array)"
        type: string
        default: '[]'

jobs:
  smoke:
    name: Smoke Test
    runs-on: ubuntu-latest
    timeout-minutes: 5
    steps:
      - name: Health check
        run: |
          set -euo pipefail
          curl -sf "${{ inputs.base-url }}${{ inputs.health-path }}" | jq -e '.status == "UP"'
          echo "Health: OK"

      - name: Smoke endpoints
        if: inputs.smoke-paths != '[]'
        run: |
          set -euo pipefail
          echo '${{ inputs.smoke-paths }}' | jq -r '.[]' | while read -r path; do
            HTTP_CODE=$(curl -sf -o /dev/null -w "%{http_code}" "${{ inputs.base-url }}${path}")
            if [ "$HTTP_CODE" -ge 200 ] && [ "$HTTP_CODE" -lt 400 ]; then
              echo "OK: ${path} → ${HTTP_CODE}"
            else
              echo "FAIL: ${path} → ${HTTP_CODE}"
              exit 1
            fi
          done
          echo "Smoke tests passed"
```

### Reusable Security Scanning

```yaml
# .github/workflows/reusable-security.yml
name: Reusable Security

on:
  workflow_call:
    inputs:
      language:
        description: "Primary language: java, javascript-typescript, python, dart"
        required: true
        type: string
      enable-owasp-dc:
        description: "Enable OWASP Dependency-Check (Java projects)"
        type: boolean
        default: false
      owasp-dc-method:
        description: "OWASP DC method: action | gradle"
        type: string
        default: "action"

jobs:
  trivy:
    name: Trivy Filesystem Scan
    runs-on: ubuntu-latest
    timeout-minutes: 10
    permissions:
      contents: read
      security-events: write
    steps:
      - uses: actions/checkout@v4
      - name: Trivy filesystem scan
        uses: aquasecurity/trivy-action@master
        with:
          scan-type: "fs"
          scan-ref: "."
          severity: "CRITICAL,HIGH"
          exit-code: "1"
          format: "sarif"
          output: "trivy-fs.sarif"
      - name: Upload SARIF
        if: always()
        uses: github/codeql-action/upload-sarif@v3
        with:
          sarif_file: trivy-fs.sarif
          category: trivy-fs

  owasp-dc:
    name: OWASP Dependency-Check
    if: inputs.enable-owasp-dc
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v4
      - name: Cache NVD database
        uses: actions/cache@v4
        with:
          path: ~/.gradle/dependency-check-data
          key: owasp-nvd-${{ runner.os }}-${{ hashFiles('**/build.gradle*') }}
          restore-keys: owasp-nvd-${{ runner.os }}-

      # Вариант A: GitHub Action
      - name: OWASP DC (action)
        if: inputs.owasp-dc-method == 'action'
        uses: dependency-check/Dependency-Check_Action@main
        with:
          project: "${{ github.repository }}"
          path: "."
          format: "SARIF"
          args: >-
            --nvdApiKey ${{ secrets.NVD_API_KEY }}
            --failOnCVSS 7
            --enableRetired
      - name: Upload SARIF (action)
        if: inputs.owasp-dc-method == 'action' && always()
        uses: github/codeql-action/upload-sarif@v3
        with:
          sarif_file: reports/dependency-check-report.sarif
          category: owasp-dc

      # Вариант B: Gradle plugin
      - name: Setup Java (gradle)
        if: inputs.owasp-dc-method == 'gradle'
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: "21"
      - name: Setup Gradle (gradle)
        if: inputs.owasp-dc-method == 'gradle'
        uses: gradle/actions/setup-gradle@v4
      - name: OWASP DC (gradle)
        if: inputs.owasp-dc-method == 'gradle'
        run: ./gradlew dependencyCheckAnalyze --no-daemon --stacktrace
      - name: Upload report (gradle)
        if: inputs.owasp-dc-method == 'gradle' && always()
        uses: actions/upload-artifact@v4
        with:
          name: owasp-security-report
          path: |
            build/reports/dependency-check-report.html
            build/reports/dependency-check-report.json
          retention-days: 90

  codeql:
    name: CodeQL Analysis
    if: inputs.language != 'dart'
    runs-on: ubuntu-latest
    timeout-minutes: 15
    permissions:
      contents: read
      security-events: write
    steps:
      - uses: actions/checkout@v4
      - uses: github/codeql-action/init@v3
        with:
          languages: ${{ inputs.language }}
      - uses: github/codeql-action/autobuild@v3
      - uses: github/codeql-action/analyze@v3
        with:
          category: "/language:${{ inputs.language }}"

  gitleaks:
    name: Secret Detection
    runs-on: ubuntu-latest
    timeout-minutes: 5
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - name: Install gitleaks
        run: |
          set -euo pipefail
          GITLEAKS_VERSION=$(curl -sf https://api.github.com/repos/gitleaks/gitleaks/releases/latest | jq -r '.tag_name' | sed 's/v//')
          curl -sSfL "https://github.com/gitleaks/gitleaks/releases/download/v${GITLEAKS_VERSION}/gitleaks_${GITLEAKS_VERSION}_linux_x64.tar.gz" | tar -xz -C /usr/local/bin gitleaks
      - name: Run gitleaks
        run: gitleaks detect --source . --verbose --redact --exit-code 1
```

---

## Composite Actions

### Setup Environment

```yaml
# .github/actions/setup-env/action.yml
name: "Setup Environment"
description: "Настройка окружения с кэшированием зависимостей"

inputs:
  java-version:
    description: "Java version (empty = skip)"
    default: ""
  node-version:
    description: "Node.js version (empty = skip)"
    default: ""
  flutter-version:
    description: "Flutter version (empty = skip)"
    default: ""
  python-version:
    description: "Python version (empty = skip)"
    default: ""

runs:
  using: "composite"
  steps:
    - name: Setup Java
      if: inputs.java-version != ''
      uses: actions/setup-java@v4
      with:
        distribution: "temurin"
        java-version: ${{ inputs.java-version }}

    - name: Setup Gradle
      if: inputs.java-version != ''
      uses: gradle/actions/setup-gradle@v4
      with:
        cache-read-only: ${{ github.ref != 'refs/heads/main' && github.ref != 'refs/heads/develop' }}

    - name: Setup Node.js
      if: inputs.node-version != ''
      uses: actions/setup-node@v4
      with:
        node-version: ${{ inputs.node-version }}
        cache: "npm"

    - name: Install npm dependencies
      if: inputs.node-version != ''
      shell: bash
      run: npm ci

    - name: Setup Flutter
      if: inputs.flutter-version != ''
      uses: subosito/flutter-action@v2
      with:
        flutter-version: ${{ inputs.flutter-version }}
        cache: true

    - name: Install Flutter dependencies
      if: inputs.flutter-version != ''
      shell: bash
      run: flutter pub get

    - name: Setup Python
      if: inputs.python-version != ''
      uses: actions/setup-python@v5
      with:
        python-version: ${{ inputs.python-version }}
        cache: "pip"

    - name: Install Python dependencies
      if: inputs.python-version != ''
      shell: bash
      run: pip install -r requirements.txt
```

---

## Stack-Specific CI Templates

### Spring Boot (Gradle)

```yaml
# .github/workflows/ci.yml
name: CI

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

on:
  push:
    branches: [develop, main]
    paths:
      - "backend/**"       # Монорепо. Для standalone: "src/**"
      - "docker/**"
      - ".github/workflows/ci.yml"
      - ".github/actions/**"
  pull_request:
    branches: [develop, main]
    paths:
      - "backend/**"       # Монорепо. Для standalone: "src/**"
      - "docker/**"
      - ".github/workflows/ci.yml"
      - ".github/actions/**"

permissions:
  contents: read
  packages: write
  security-events: write

jobs:
  lint:
    name: Lint
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v4
      - uses: ./.github/actions/setup-env
        with:
          java-version: "21"
      - run: ./gradlew checkstyleMain checkstyleTest --no-daemon

  test:
    name: Test
    runs-on: ubuntu-latest
    timeout-minutes: 15
    services:
      postgres:
        image: postgres:16-alpine
        env:
          POSTGRES_DB: testdb
          POSTGRES_USER: test
          POSTGRES_PASSWORD: test
        ports: ["5432:5432"]
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
    steps:
      - uses: actions/checkout@v4
      - uses: ./.github/actions/setup-env
        with:
          java-version: "21"
      - name: Build
        run: ./gradlew assemble --no-daemon --stacktrace
      - name: Run tests with coverage
        run: ./gradlew test jacocoTestReport --continue --no-daemon --stacktrace
        # --continue: генерировать coverage report даже при падении тестов
        continue-on-error: ${{ github.ref != 'refs/heads/main' && github.ref != 'refs/heads/develop' }}
        # CONDITIONAL: feature branches могут фейлиться, main/develop — MUST pass
        env:
          SPRING_DATASOURCE_URL: jdbc:postgresql://localhost:5432/testdb
          SPRING_DATASOURCE_USERNAME: test
          SPRING_DATASOURCE_PASSWORD: test
          SPRING_PROFILES_ACTIVE: test
      - name: Upload coverage report
        uses: actions/upload-artifact@v4
        if: success() || failure()
        with:
          name: coverage-report
          path: build/reports/jacoco/
          retention-days: 7
      - name: Comment PR with coverage
        if: github.event_name == 'pull_request'
        uses: madrapps/jacoco-report@v1.6.1
        with:
          paths: build/reports/jacoco/test/jacocoTestReport.xml
          token: ${{ secrets.GITHUB_TOKEN }}
          min-coverage-overall: 60
          min-coverage-changed-files: 50
          title: "Backend Code Coverage Report"

  security:
    name: Security
    needs: [lint, test]
    uses: ./.github/workflows/reusable-security.yml
    with:
      language: java
      enable-owasp-dc: true
      owasp-dc-method: gradle  # или "action" если нет плагина в build.gradle
    secrets: inherit

  build-and-push:
    name: Build & Push
    needs: [security]
    if: github.event_name == 'push'
    uses: ./.github/workflows/reusable-docker.yml
    with:
      image-name: ${{ github.repository }}
    permissions:
      contents: read
      packages: write

  verify-image:
    name: Verify Docker Image
    needs: [build-and-push]
    runs-on: ubuntu-latest
    timeout-minutes: 5
    steps:
      - name: Pull and verify
        run: |
          set -euo pipefail
          docker pull ghcr.io/${{ github.repository }}:${{ needs.build-and-push.outputs.image-tag }}
          docker run --rm --entrypoint java \
            ghcr.io/${{ github.repository }}:${{ needs.build-and-push.outputs.image-tag }} \
            -version
          echo "Docker image verified successfully"

  summary:
    name: CI Summary
    runs-on: ubuntu-latest
    timeout-minutes: 2
    needs: [lint, test, security, build-and-push]
    if: always()
    steps:
      - name: Generate summary
        run: |
          echo "## CI Pipeline Summary" >> $GITHUB_STEP_SUMMARY
          echo "" >> $GITHUB_STEP_SUMMARY
          echo "| Stage | Status |" >> $GITHUB_STEP_SUMMARY
          echo "|-------|--------|" >> $GITHUB_STEP_SUMMARY
          echo "| Lint | ${{ needs.lint.result }} |" >> $GITHUB_STEP_SUMMARY
          echo "| Test | ${{ needs.test.result }} |" >> $GITHUB_STEP_SUMMARY
          echo "| Security | ${{ needs.security.result }} |" >> $GITHUB_STEP_SUMMARY
          echo "| Build & Push | ${{ needs.build-and-push.result || 'skipped' }} |" >> $GITHUB_STEP_SUMMARY
```

### Next.js

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [develop, main]
    paths:
      - "frontend/**"     # Монорепо. Для standalone: "src/**", "app/**"
      - ".github/workflows/ci.yml"
      - ".github/actions/**"
  pull_request:
    branches: [develop, main]
    paths:
      - "frontend/**"     # Монорепо. Для standalone: "src/**", "app/**"
      - ".github/workflows/ci.yml"
      - ".github/actions/**"

permissions:
  contents: read
  packages: write
  security-events: write

jobs:
  lint:
    name: Lint
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v4
      - uses: ./.github/actions/setup-env
        with:
          node-version: "20"
      - name: Type check
        run: npx tsc --noEmit
        # TypeScript compilation MUST pass — не ставим continue-on-error
      - name: Lint check
        run: npx biome check .
        continue-on-error: ${{ github.ref != 'refs/heads/main' && github.ref != 'refs/heads/develop' }}
        # Code style — feature branches могут фейлиться

  test:
    name: Test
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@v4
      - uses: ./.github/actions/setup-env
        with:
          node-version: "20"
      - run: npm test -- --coverage
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: coverage
          path: coverage/
          retention-days: 7

  npm-audit:
    name: npm Audit
    runs-on: ubuntu-latest
    timeout-minutes: 5
    steps:
      - uses: actions/checkout@v4
      - uses: ./.github/actions/setup-env
        with:
          node-version: "20"
      - name: Run npm audit
        run: npm audit --production --audit-level=moderate
        continue-on-error: true
        # npm audit может фейлиться из-за indirect deps — не блокируем CI
      - name: Generate audit report
        run: npm audit --json > npm-audit-report.json || true
      - uses: actions/upload-artifact@v4
        if: success() || failure()
        with:
          name: npm-audit-report
          path: npm-audit-report.json
          retention-days: 90

  security:
    name: Security
    needs: [lint, test]
    uses: ./.github/workflows/reusable-security.yml
    with:
      language: javascript-typescript
    secrets: inherit

  build-and-push:
    name: Build & Push
    needs: [security]
    if: github.event_name == 'push'
    uses: ./.github/workflows/reusable-docker.yml
    with:
      image-name: ${{ github.repository }}
    permissions:
      contents: read
      packages: write

  summary:
    name: CI Summary
    runs-on: ubuntu-latest
    timeout-minutes: 2
    needs: [lint, test, npm-audit, security, build-and-push]
    if: always()
    steps:
      - name: Generate summary
        run: |
          echo "## CI Pipeline Summary" >> $GITHUB_STEP_SUMMARY
          echo "" >> $GITHUB_STEP_SUMMARY
          echo "| Stage | Status |" >> $GITHUB_STEP_SUMMARY
          echo "|-------|--------|" >> $GITHUB_STEP_SUMMARY
          echo "| Lint | ${{ needs.lint.result }} |" >> $GITHUB_STEP_SUMMARY
          echo "| Test | ${{ needs.test.result }} |" >> $GITHUB_STEP_SUMMARY
          echo "| npm Audit | ${{ needs.npm-audit.result }} |" >> $GITHUB_STEP_SUMMARY
          echo "| Security | ${{ needs.security.result }} |" >> $GITHUB_STEP_SUMMARY
          echo "| Build & Push | ${{ needs.build-and-push.result || 'skipped' }} |" >> $GITHUB_STEP_SUMMARY
```

### Flutter Web

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [develop, main]
  pull_request:
    branches: [develop, main]

permissions:
  contents: read
  packages: write

jobs:
  lint:
    name: Lint
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v4
      - uses: ./.github/actions/setup-env
        with:
          flutter-version: "3.x"
      - run: dart analyze --fatal-infos
      - run: dart format --output=none --set-exit-if-changed .

  test:
    name: Test
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@v4
      - uses: ./.github/actions/setup-env
        with:
          flutter-version: "3.x"
      - run: flutter test --coverage

  security:
    name: Security
    needs: [lint, test]
    uses: ./.github/workflows/reusable-security.yml
    with:
      language: dart
    secrets: inherit

  # Flutter Web: сначала build, потом Docker (multi-stage Dockerfile сам делает flutter build)
  build-and-push:
    name: Build & Push
    needs: [security]
    if: github.event_name == 'push'
    uses: ./.github/workflows/reusable-docker.yml
    with:
      image-name: ${{ github.repository }}
    permissions:
      contents: read
      packages: write
    # NOTE: Dockerfile должен быть multi-stage:
    #   FROM ghcr.io/cirruslabs/flutter:stable AS build
    #   RUN flutter build web --release
    #   FROM nginx:alpine
    #   COPY --from=build /app/build/web /usr/share/nginx/html
```

### Flutter Mobile (Android)

```yaml
# .github/workflows/ci-android.yml
name: CI Android

on:
  push:
    branches: [develop, main]
  pull_request:
    branches: [develop, main]

jobs:
  lint-and-test:
    name: Lint & Test
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@v4
      - uses: ./.github/actions/setup-env
        with:
          flutter-version: "3.x"
      - run: dart analyze --fatal-infos
      - run: dart format --output=none --set-exit-if-changed .
      - run: flutter test --coverage

  build-apk:
    name: Build APK
    needs: [lint-and-test]
    if: github.event_name == 'push'
    runs-on: ubuntu-latest
    timeout-minutes: 30
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: "17"
      - uses: ./.github/actions/setup-env
        with:
          flutter-version: "3.x"
      - name: Build APK
        run: flutter build apk --release
        env:
          KEYSTORE_PASSWORD: ${{ secrets.KEYSTORE_PASSWORD }}
          KEY_ALIAS: ${{ secrets.KEY_ALIAS }}
          KEY_PASSWORD: ${{ secrets.KEY_PASSWORD }}
      - uses: actions/upload-artifact@v4
        with:
          name: release-apk
          path: build/app/outputs/flutter-apk/app-release.apk
          retention-days: 30

  build-aab:
    name: Build AAB (Play Store)
    needs: [lint-and-test]
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    timeout-minutes: 30
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: "17"
      - uses: ./.github/actions/setup-env
        with:
          flutter-version: "3.x"
      - name: Build AAB
        run: flutter build appbundle --release
        env:
          KEYSTORE_PASSWORD: ${{ secrets.KEYSTORE_PASSWORD }}
          KEY_ALIAS: ${{ secrets.KEY_ALIAS }}
          KEY_PASSWORD: ${{ secrets.KEY_PASSWORD }}
      - uses: actions/upload-artifact@v4
        with:
          name: release-aab
          path: build/app/outputs/bundle/release/app-release.aab
          retention-days: 90
```

### Python (FastAPI)

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [develop, main]
  pull_request:
    branches: [develop, main]

permissions:
  contents: read
  packages: write
  security-events: write

jobs:
  lint:
    name: Lint
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v4
      - uses: astral-sh/ruff-action@v1
        with:
          args: "check ."
      - uses: astral-sh/ruff-action@v1
        with:
          args: "format --check ."

  test:
    name: Test
    runs-on: ubuntu-latest
    timeout-minutes: 15
    services:
      postgres:
        image: postgres:16-alpine
        env:
          POSTGRES_DB: testdb
          POSTGRES_USER: test
          POSTGRES_PASSWORD: test
        ports: ["5432:5432"]
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
    steps:
      - uses: actions/checkout@v4
      - uses: ./.github/actions/setup-env
        with:
          python-version: "3.12"
      - run: pip install pytest pytest-cov
      - run: pytest --cov=app --cov-report=xml
        env:
          DATABASE_URL: postgresql://test:test@localhost:5432/testdb
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: coverage
          path: coverage.xml
          retention-days: 7

  security:
    name: Security
    needs: [lint, test]
    uses: ./.github/workflows/reusable-security.yml
    with:
      language: python
    secrets: inherit

  build-and-push:
    name: Build & Push
    needs: [security]
    if: github.event_name == 'push'
    uses: ./.github/workflows/reusable-docker.yml
    with:
      image-name: ${{ github.repository }}
    permissions:
      contents: read
      packages: write
```

---

## CD Template

**Два варианта trigger'а CD:**

| Подход | Плюсы | Минусы |
|--------|-------|--------|
| `workflow_run` (отдельный cd.yml) | Чистое разделение CI/CD | branch filter ненадёжен, сложная отладка |
| `deploy:` job в ci.yml (как в petro-service) | Простой, надёжный, всё в одном файле | CI файл длиннее, нет отдельного CD trigger |

**Рекомендация:** Для простых проектов — deploy job внутри ci.yml (Вариант B).
Для сложных (staging → smoke → production с approval) — отдельный cd.yml (Вариант A).

### Вариант A: Отдельный cd.yml (workflow_run)

```yaml
# .github/workflows/cd.yml
name: CD

on:
  workflow_run:
    workflows: [CI]
    types: [completed]
    branches: [develop, main]
  # FALLBACK: manual trigger если workflow_run не сработает
  workflow_dispatch:
    inputs:
      environment:
        description: "Target environment"
        required: true
        type: choice
        options: [staging, production]

permissions:
  contents: read
  packages: read

concurrency:
  group: cd-${{ github.event.workflow_run.head_branch || github.ref_name }}
  cancel-in-progress: false

jobs:
  # === STAGING ===
  deploy-staging:
    name: Deploy Staging
    if: >
      (github.event.workflow_run.conclusion == 'success' &&
       github.event.workflow_run.head_branch == 'develop') ||
      (github.event_name == 'workflow_dispatch' && inputs.environment == 'staging')
    uses: ./.github/workflows/reusable-deploy.yml
    with:
      environment: staging
      image-tag: develop-${{ github.event.workflow_run.head_sha || github.sha }}
      coolify-instance: xpertnet
      app-uuid: ${{ vars.COOLIFY_STG_APP_UUID }}
      health-url: ${{ vars.STAGING_URL }}/api/actuator/health
    secrets:
      COOLIFY_TOKEN: ${{ secrets.COOLIFY_XPERTNET_TOKEN }}

  smoke-staging:
    name: Smoke Test Staging
    needs: [deploy-staging]
    uses: ./.github/workflows/reusable-smoke.yml
    with:
      base-url: ${{ vars.STAGING_URL }}
      health-path: "/api/actuator/health"
      smoke-paths: '["/api/v1/version"]'

  # === PRODUCTION ===
  deploy-production:
    name: Deploy Production
    needs: [smoke-staging]
    if: >
      github.event.workflow_run.head_branch == 'main' ||
      (github.event_name == 'workflow_dispatch' && inputs.environment == 'production')
    uses: ./.github/workflows/reusable-deploy.yml
    with:
      environment: production
      image-tag: main-${{ github.event.workflow_run.head_sha || github.sha }}
      coolify-instance: kgdigit
      app-uuid: ${{ vars.COOLIFY_PROD_APP_UUID }}
      health-url: ${{ vars.PRODUCTION_URL }}/api/actuator/health
    secrets:
      COOLIFY_TOKEN: ${{ secrets.COOLIFY_KGDIGIT_TOKEN }}

  summary:
    name: Deploy Summary
    runs-on: ubuntu-latest
    timeout-minutes: 2
    needs: [deploy-staging, smoke-staging, deploy-production]
    if: always()
    steps:
      - name: Generate summary
        run: |
          echo "## Deploy Summary" >> $GITHUB_STEP_SUMMARY
          echo "" >> $GITHUB_STEP_SUMMARY
          echo "| Stage | Status |" >> $GITHUB_STEP_SUMMARY
          echo "|-------|--------|" >> $GITHUB_STEP_SUMMARY
          echo "| Deploy Staging | ${{ needs.deploy-staging.result || 'skipped' }} |" >> $GITHUB_STEP_SUMMARY
          echo "| Smoke Staging | ${{ needs.smoke-staging.result || 'skipped' }} |" >> $GITHUB_STEP_SUMMARY
          echo "| Deploy Production | ${{ needs.deploy-production.result || 'skipped' }} |" >> $GITHUB_STEP_SUMMARY
          echo "" >> $GITHUB_STEP_SUMMARY
          echo "**Branch:** ${{ github.event.workflow_run.head_branch || github.ref_name }}" >> $GITHUB_STEP_SUMMARY
          echo "**Commit:** ${{ github.event.workflow_run.head_sha || github.sha }}" >> $GITHUB_STEP_SUMMARY
          echo "**Triggered by:** ${{ github.actor }}" >> $GITHUB_STEP_SUMMARY
```

### Вариант B: Deploy job внутри ci.yml (простой, как petro-service)

```yaml
  # Добавить в конец ci.yml после build-and-push:
  deploy:
    name: Deploy to Coolify
    runs-on: ubuntu-latest
    timeout-minutes: 10
    needs: [test, security, build-and-push]
    if: |
      github.event_name == 'push' &&
      (github.ref == 'refs/heads/develop' || github.ref == 'refs/heads/main') &&
      needs.test.result == 'success' &&
      needs.build-and-push.result == 'success'
    steps:
      - name: Trigger Coolify Deployment
        run: |
          set -euo pipefail
          echo "Triggering deployment for branch: ${GITHUB_REF#refs/heads/}"

          if [ "${{ github.ref }}" = "refs/heads/develop" ]; then
            WEBHOOK_URL="${{ secrets.COOLIFY_STG_WEBHOOK_URL }}"
            TOKEN="${{ secrets.COOLIFY_XPERTNET_TOKEN }}"
            ENV_NAME="staging"
          else
            WEBHOOK_URL="${{ secrets.COOLIFY_PROD_WEBHOOK_URL }}"
            TOKEN="${{ secrets.COOLIFY_KGDIGIT_TOKEN }}"
            ENV_NAME="production"
          fi

          response=$(curl --request GET "${WEBHOOK_URL}" \
            --header "Authorization: Bearer ${TOKEN}" \
            --write-out "\nHTTP_STATUS:%{http_code}" \
            --silent --show-error)

          http_status=$(echo "$response" | grep "HTTP_STATUS" | cut -d':' -f2)

          if [ "$http_status" -ge 200 ] && [ "$http_status" -lt 300 ]; then
            echo "Deploy to ${ENV_NAME} triggered (HTTP ${http_status})"
          else
            echo "Deploy FAILED (HTTP ${http_status})"
            echo "$response"
            exit 1
          fi

      - name: Deployment Summary
        if: always()
        run: |
          echo "## Deploy Status" >> $GITHUB_STEP_SUMMARY
          echo "- **Branch:** ${GITHUB_REF#refs/heads/}" >> $GITHUB_STEP_SUMMARY
          echo "- **Commit:** ${{ github.sha }}" >> $GITHUB_STEP_SUMMARY
          echo "- **Triggered by:** ${{ github.actor }}" >> $GITHUB_STEP_SUMMARY
          echo "- **Status:** ${{ job.status }}" >> $GITHUB_STEP_SUMMARY
```

---

## Rollback Workflow

```yaml
# .github/workflows/rollback.yml
name: Rollback

on:
  workflow_dispatch:
    inputs:
      environment:
        description: "Environment"
        required: true
        type: choice
        options:
          - staging
          - production
      image-tag:
        description: "Image tag to rollback to (e.g. v1.2.3 or develop-a1b2c3d)"
        required: true
        type: string

# NOTE: Нельзя использовать ternary с secrets/vars — GHA маскирует их.
# Поэтому два отдельных job'а с if-условием.

jobs:
  rollback-staging:
    name: Rollback staging → ${{ inputs.image-tag }}
    if: inputs.environment == 'staging'
    uses: ./.github/workflows/reusable-deploy.yml
    with:
      environment: staging
      image-tag: ${{ inputs.image-tag }}
      coolify-instance: xpertnet
      app-uuid: ${{ vars.COOLIFY_STG_APP_UUID }}
      health-url: ${{ vars.STAGING_URL }}/api/actuator/health
    secrets:
      COOLIFY_TOKEN: ${{ secrets.COOLIFY_XPERTNET_TOKEN }}

  rollback-production:
    name: Rollback production → ${{ inputs.image-tag }}
    if: inputs.environment == 'production'
    uses: ./.github/workflows/reusable-deploy.yml
    with:
      environment: production
      image-tag: ${{ inputs.image-tag }}
      coolify-instance: kgdigit
      app-uuid: ${{ vars.COOLIFY_PROD_APP_UUID }}
      health-url: ${{ vars.PRODUCTION_URL }}/api/actuator/health
    secrets:
      COOLIFY_TOKEN: ${{ secrets.COOLIFY_KGDIGIT_TOKEN }}
```

### Rollback Rules

```
✅ Rollback = передеплой предыдущего стабильного артефакта
✅ workflow_dispatch для ручного триггера
✅ Указание конкретного image tag
✅ Health check после rollback

❌ git revert как rollback (новый код = новые риски)
❌ Rollback без указания конкретной версии
❌ Автоматический rollback без оповещения
```

---

## PR Workflows

```yaml
# .github/workflows/pr.yml
name: PR Checks

on:
  pull_request:
    types: [opened, synchronize, reopened]

jobs:
  # Определить что изменилось — пропустить CI для docs-only
  changes:
    name: Detect Changes
    runs-on: ubuntu-latest
    timeout-minutes: 2
    outputs:
      code: ${{ steps.filter.outputs.code }}
    steps:
      - uses: actions/checkout@v4
      - uses: dorny/paths-filter@v3
        id: filter
        with:
          filters: |
            code:
              - 'src/**'
              - 'build.gradle'
              - 'settings.gradle'
              - 'package.json'
              - 'package-lock.json'
              - 'pubspec.yaml'
              - 'pubspec.lock'
              - 'requirements.txt'
              - 'Dockerfile'
              - '.github/workflows/**'

  # CI только если изменился код
  ci:
    name: CI
    needs: [changes]
    if: needs.changes.outputs.code == 'true'
    uses: ./.github/workflows/ci.yml

  # Validate workflow YAML
  actionlint:
    name: Validate Workflows
    runs-on: ubuntu-latest
    timeout-minutes: 3
    steps:
      - uses: actions/checkout@v4
      - uses: reviewdog/action-actionlint@v1
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}

  # PR size label
  size-label:
    name: PR Size
    runs-on: ubuntu-latest
    timeout-minutes: 2
    permissions:
      pull-requests: write
    steps:
      - uses: codelytv/pr-size-labeler@v1
        with:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          xs_max_size: 10
          s_max_size: 100
          m_max_size: 500
          l_max_size: 1000
```

---

## Monorepo Patterns

Если в одном репозитории несколько сервисов — path-based triggers:

```yaml
# .github/workflows/ci-backend.yml
name: CI Backend

on:
  push:
    branches: [develop, main]
    paths:
      - "backend/**"
      - ".github/workflows/ci-backend.yml"
      - ".github/actions/**"
  pull_request:
    branches: [develop, main]
    paths:
      - "backend/**"
      - ".github/workflows/ci-backend.yml"
      - ".github/actions/**"

jobs:
  lint:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    defaults:
      run:
        working-directory: backend
    steps:
      - uses: actions/checkout@v4
      # ...
```

### Monorepo Structure

```
repo/
├── backend/
│   ├── src/
│   ├── build.gradle
│   └── Dockerfile
├── frontend/
│   ├── src/
│   ├── package.json
│   └── Dockerfile
└── .github/
    ├── workflows/
    │   ├── ci-backend.yml      # triggers on backend/**
    │   ├── ci-frontend.yml     # triggers on frontend/**
    │   ├── cd.yml              # deploys both
    │   ├── reusable-docker.yml
    │   ├── reusable-deploy.yml
    │   └── reusable-smoke.yml
    └── actions/
        └── setup-env/
            └── action.yml
```

### Monorepo Rules

```
✅ Отдельный CI workflow на каждый сервис
✅ paths filter — CI запускается только при изменении своего сервиса
✅ Включать в paths свой workflow файл и shared actions
✅ working-directory для изоляции команд
✅ Один CD workflow деплоит все сервисы (через needs/conditions)

❌ Один CI workflow на все сервисы (долго, нет изоляции)
❌ Деплоить всё при изменении одного сервиса
```

---

## Database Migration in CI/CD

### Migration Job

```yaml
migrate:
  name: Database Migration
  runs-on: ubuntu-latest
  timeout-minutes: 10
  environment:
    name: ${{ inputs.environment }}
  steps:
    - uses: actions/checkout@v4
    - name: Flyway validate (dry-run)
      uses: docker://flyway/flyway:10
      with:
        args: >-
          -url=${{ secrets.DB_URL }}
          -user=${{ secrets.DB_USERNAME }}
          -password=${{ secrets.DB_PASSWORD }}
          -locations=filesystem:./src/main/resources/db/migration
          validate

    - name: Flyway migrate
      uses: docker://flyway/flyway:10
      with:
        args: >-
          -url=${{ secrets.DB_URL }}
          -user=${{ secrets.DB_USERNAME }}
          -password=${{ secrets.DB_PASSWORD }}
          -locations=filesystem:./src/main/resources/db/migration
          migrate
```

### Migration Strategy: Expand-Contract

```
Шаг 1 (Expand):   V015__Add_new_column.sql      → деплой миграции
Шаг 2 (Migrate):  Деплой нового кода              → код пишет в обе колонки
Шаг 3 (Backfill): V016__Backfill_new_column.sql  → заполнить данные
Шаг 4 (Contract): V017__Drop_old_column.sql      → удалить старую колонку
```

### Migration Rules

```
✅ Миграции ДО деплоя нового кода
✅ validate перед migrate (dry-run)
✅ Forward-compatible (добавить колонку → деплой → удалить старую)
✅ Отдельный DB user для миграций (с DDL правами)
✅ Backup БД перед миграцией на production

❌ Миграции ПОСЛЕ деплоя
❌ DROP COLUMN в одной миграции с деплоем нового кода
❌ Миграции и деплой в одном job (разные failure domains)
```

---

## Integration Testing Strategy

### Когда что использовать

| Подход | Когда | Плюсы | Минусы |
|--------|-------|-------|--------|
| `services:` (GitHub Actions) | Простые зависимости (postgres, redis) | Нативный, быстрый | Только один экземпляр, базовая конфигурация |
| Testcontainers | Java/Spring Boot | Полный контроль, production-like | Нужен Docker-in-Docker, медленнее |
| docker-compose в CI | Сложная инфраструктура (несколько сервисов) | Переиспользует dev-compose | Сложнее отладка в CI |

### Services Example (PostgreSQL)

```yaml
services:
  postgres:
    image: postgres:16-alpine
    env:
      POSTGRES_DB: testdb
      POSTGRES_USER: test
      POSTGRES_PASSWORD: test
    ports: ["5432:5432"]
    options: >-
      --health-cmd pg_isready
      --health-interval 10s
      --health-timeout 5s
      --health-retries 5
```

### Testcontainers (Spring Boot)

```java
@SpringBootTest
@Testcontainers
class IntegrationTest {
    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:16-alpine");

    @DynamicPropertySource
    static void configureProperties(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", postgres::getJdbcUrl);
        registry.add("spring.datasource.username", postgres::getUsername);
        registry.add("spring.datasource.password", postgres::getPassword);
    }
}
```

### Integration Testing Rules

```
✅ services: для простых случаев (1 DB, 1 cache)
✅ Testcontainers для Spring Boot (production-like, portable)
✅ health-cmd в services для ready-check
✅ Отдельный test profile/config для CI

❌ docker-compose up в CI без необходимости
❌ Тесты против shared staging DB (изоляция!)
❌ Пропуск integration тестов "для скорости"
```

---

## Production Patterns (из реального опыта)

### continue-on-error стратегия

Feature/test ветки могут фейлиться — они для экспериментов. Main/develop — MUST pass.

```yaml
      - name: Run tests
        run: ./gradlew test --no-daemon
        continue-on-error: ${{ github.ref != 'refs/heads/main' && github.ref != 'refs/heads/develop' }}
        # CONDITIONAL: feature branches могут итерировать,
        # production branches (main, develop) MUST pass all tests
```

**Где применять:**

| Stage | main/develop | feature/* |
|-------|-------------|-----------|
| Type check (tsc) | Must pass | Must pass |
| Unit tests | Must pass | Can fail |
| Lint (code style) | Must pass | Can fail |
| npm audit | Can fail (indirect deps) | Can fail |
| Build | Must pass | Can fail |

### Docker Image Verification

После build — проверить что образ запускается:

```yaml
  verify-image:
    name: Verify Docker Image
    needs: [build-and-push]
    runs-on: ubuntu-latest
    timeout-minutes: 5
    steps:
      - name: Pull and verify
        run: |
          set -euo pipefail
          docker pull ghcr.io/${{ github.repository }}:${{ needs.build-and-push.outputs.image-tag }}
          docker run --rm --entrypoint java \
            ghcr.io/${{ github.repository }}:${{ needs.build-and-push.outputs.image-tag }} \
            -version
          echo "Docker image verified"
```

**Entrypoint по стеку:** `java -version` (Spring Boot), `node --version` (Next.js), `python --version` (FastAPI)

### $GITHUB_STEP_SUMMARY

Всегда добавлять summary в CI и CD — виден на странице workflow run:

```yaml
  summary:
    name: Pipeline Summary
    runs-on: ubuntu-latest
    timeout-minutes: 2
    needs: [lint, test, security, build-and-push]
    if: always()
    steps:
      - name: Generate summary
        run: |
          echo "## CI/CD Pipeline Summary" >> $GITHUB_STEP_SUMMARY
          echo "" >> $GITHUB_STEP_SUMMARY
          echo "| Stage | Status |" >> $GITHUB_STEP_SUMMARY
          echo "|-------|--------|" >> $GITHUB_STEP_SUMMARY
          echo "| Lint | ${{ needs.lint.result }} |" >> $GITHUB_STEP_SUMMARY
          echo "| Test | ${{ needs.test.result }} |" >> $GITHUB_STEP_SUMMARY
          echo "| Security | ${{ needs.security.result }} |" >> $GITHUB_STEP_SUMMARY
          echo "| Build | ${{ needs.build-and-push.result || 'skipped' }} |" >> $GITHUB_STEP_SUMMARY
```

### JaCoCo PR Comment (Spring Boot)

Автоматический комментарий в PR с покрытием — чтобы ревьюер видел:

```yaml
      - name: Comment PR with coverage
        if: github.event_name == 'pull_request'
        uses: madrapps/jacoco-report@v1.6.1
        with:
          paths: build/reports/jacoco/test/jacocoTestReport.xml
          token: ${{ secrets.GITHUB_TOKEN }}
          min-coverage-overall: 60
          min-coverage-changed-files: 50
          title: "Backend Code Coverage Report"
```

### Artifact Storage Management

GitHub Actions storage лимитирован. Паттерн из petro-service — отключить артефакты при нехватке:

```yaml
      - name: Upload test results
        uses: actions/upload-artifact@v4
        if: false  # Disabled due to storage quota limits — enable when quota allows
        with:
          name: test-results
          path: build/reports/tests/
          retention-days: 2
```

**Лучше:** Использовать минимальный `retention-days: 2` для промежуточных артефактов, сохраняя storage для важных (security reports: 90 дней, SBOM: 365 дней).

### OWASP suppressions.xml

Для подавления false positives — создать `owasp-suppressions.xml` в корне проекта:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<suppressions xmlns="https://jeremylong.github.io/DependencyCheck/dependency-suppression.1.3.xsd">
  <!-- Example: suppress false positive for Spring Boot Actuator -->
  <suppress>
    <notes>False positive: Spring Boot Actuator internal endpoint</notes>
    <cve>CVE-XXXX-XXXXX</cve>
  </suppress>
</suppressions>
```

Настроить в `build.gradle`:

```groovy
dependencyCheck {
    suppressionFile = "owasp-suppressions.xml"
    failBuildOnCVSS = 9.0f  // Только CRITICAL блокируют build
    nvd {
        apiKey = System.getenv("NVD_API_KEY") ?: ""
    }
}
```

### Production Patterns Rules

```
✅ continue-on-error для feature branches, strict для main/develop
✅ $GITHUB_STEP_SUMMARY в каждом workflow
✅ JaCoCo PR comment для code review
✅ Docker image verification после build
✅ owasp-suppressions.xml для false positives
✅ retention-days: 2 для промежуточных, 90 для security, 365 для SBOM

❌ continue-on-error на main/develop (кроме npm audit)
❌ `if: false` для отключения артефактов (лучше снизить retention)
❌ OWASP DC без suppressions (много false positives = alert fatigue)
❌ Summary без ссылки на критичные статусы
```

---

## Caching Patterns

### Cache by Stack

| Стек | Cache path | Cache key | Restore keys |
|------|-----------|-----------|--------------|
| Gradle | `~/.gradle/caches` | `gradle-${{ hashFiles('**/*.gradle*', '**/gradle-wrapper.properties') }}` | `gradle-` |
| Maven | `~/.m2/repository` | `maven-${{ hashFiles('**/pom.xml') }}` | `maven-` |
| npm | `~/.npm` | `npm-${{ hashFiles('**/package-lock.json') }}` | `npm-` |
| pnpm | `~/.pnpm-store` | `pnpm-${{ hashFiles('**/pnpm-lock.yaml') }}` | `pnpm-` |
| Flutter/Dart | `~/.pub-cache` | `pub-${{ hashFiles('**/pubspec.lock') }}` | `pub-` |
| Python pip | `~/.cache/pip` | `pip-${{ hashFiles('**/requirements*.txt') }}` | `pip-` |
| Docker layers | GHA cache | `docker-${{ hashFiles('**/Dockerfile') }}` | `docker-` |

### Docker Layer Caching

```yaml
- uses: docker/build-push-action@v6
  with:
    cache-from: type=gha
    cache-to: type=gha,mode=max
```

### Caching Rules

```
✅ hashFiles по lockfile для ключа кэша
✅ restore-keys для partial cache hit
✅ cache-read-only для feature branches (не засоряют кэш main)
✅ Docker GHA cache для layer caching

❌ Кэшировать build-артефакты между jobs (использовать upload-artifact)
❌ Кэшировать без lockfile в ключе
❌ GitHub cache лимит = 10GB на репозиторий (следить за размером)
```

---

## Concurrency, Timeout & Retry

### Concurrency

```yaml
# CI: cancel предыдущий run на той же ветке (экономит minutes)
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

# CD: НИКОГДА не cancel deploy
concurrency:
  group: deploy-${{ inputs.environment }}
  cancel-in-progress: false
```

### Timeout Recommendations

| Job | Timeout | Почему |
|-----|---------|--------|
| lint | 10 мин | Быстрый, если больше — что-то не так |
| unit test | 15 мин | С запасом для первого запуска без кэша |
| integration test | 20 мин | DB setup + тесты |
| security scan | 10 мин | Trivy быстрый, OWASP DC с API key ~2 мин |
| docker build | 20 мин | Первый build без кэша может быть долгим |
| deploy | 10 мин | Coolify deploy + health check |
| smoke test | 5 мин | Быстрые HTTP checks |
| flutter build (mobile) | 30 мин | Android SDK + Gradle = медленно |

### Retry (только сетевые операции)

```yaml
- name: Push to registry
  uses: nick-fields/retry@v3
  with:
    timeout_minutes: 5
    max_attempts: 3
    retry_wait_seconds: 10
    command: docker push ghcr.io/${{ github.repository }}:${{ env.TAG }}
```

### Retry Rules

```
✅ Retry для: docker push/pull, npm install, artifact upload
✅ max_attempts: 3
✅ retry_wait_seconds: exponential или fixed 10s

❌ Retry для deploy (не идемпотентно)
❌ Retry для тестов (скрывает flaky tests)
❌ Retry без timeout
```

---

## Artifact Retention Policy

| Артефакт | Retention | Обоснование |
|---------|-----------|-------------|
| Test results / coverage | 7 дней | Нужны только для текущего PR review |
| SARIF security reports | 90 дней | Для аудита и трендов |
| APK (debug/release) | 30 дней | QA тестирование |
| AAB (Play Store) | 90 дней | Release артефакт |
| SBOM | 365 дней | Compliance, аудит |
| Docker images (GHCR) | 10 последних tagged | Достаточно для rollback |
| Untagged images (GHCR) | 7 дней | Cleanup мусора |

---

## GitHub Actions Minutes Optimization

Бесплатный план = 2000 мин/мес. Рекомендации:

```
✅ Path filters — не запускать CI на docs-only изменениях
✅ Concurrency cancel-in-progress: true для CI (не тратить minutes на stale runs)
✅ Cache hit = быстрее jobs = меньше minutes
✅ Conditional security: OWASP DC только для Java, CodeQL только для supported languages
✅ Параллельные lint + test (2×10 мин = 10 мин wall time, но 20 мин billable)
✅ ubuntu-latest (1x multiplier). macOS = 10x, Windows = 2x

❌ Matrix builds без необходимости (каждая комбинация = отдельные minutes)
❌ Запуск всех security tools на каждый push (PR-only достаточно)
❌ Self-hosted runners без cost analysis
```

### Minutes Estimation

| Сценарий | Jobs | ~Minutes/run | При 10 push/день |
|----------|------|-------------|-------------------|
| PR (lint + test + security) | 4 parallel | ~15 мин billable | 150 мин/день |
| Push develop (CI + CD staging) | 6 sequential | ~25 мин billable | — |
| Push main (CI + CD prod) | 8 sequential | ~35 мин billable | — |

---

## Secrets Management

### Naming Convention

```
{SERVICE}_{ENV}_{PURPOSE}

Примеры:
  COOLIFY_KGDIGIT_TOKEN         # Production Coolify API token
  COOLIFY_XPERTNET_TOKEN        # Staging Coolify API token
  NVD_API_KEY                   # OWASP DC (shared, org-level)
  SLACK_WEBHOOK_URL             # Notifications
  KEYSTORE_PASSWORD             # Android signing
```

### Storage Strategy

| Секрет | Хранилище | Scope |
|--------|-----------|-------|
| NVD_API_KEY | GitHub Secrets (org) | Organization-wide |
| COOLIFY_*_TOKEN | GitHub Secrets (environment) | Per environment |
| DB credentials | GitHub Secrets (environment) | Per environment |
| GITHUB_TOKEN | Автоматический | Per workflow run |
| KEYSTORE_* | GitHub Secrets (repo) | Per repository |
| SLACK_WEBHOOK_URL | GitHub Secrets (org) | Organization-wide |

### Secrets Rules

```
✅ Environment-level secrets для deploy credentials
✅ Org-level для shared secrets (NVD_API_KEY, Slack)
✅ ${{ secrets.* }} автоматически маскируются в логах
✅ Ротация каждые 90 дней

❌ Хардкод в workflow YAML
❌ echo/print секретов (даже для отладки)
❌ Передача секретов между jobs через outputs
❌ Секреты в Docker build args (видны в image history)
```

---

## Notification Patterns

### Slack on Failure

```yaml
notify-failure:
  name: Notify Failure
  runs-on: ubuntu-latest
  timeout-minutes: 2
  if: failure()
  needs: [deploy-production]
  steps:
    - uses: slackapi/slack-github-action@v2
      with:
        webhook: ${{ secrets.SLACK_WEBHOOK_URL }}
        webhook-type: incoming-webhook
        payload: |
          {
            "text": ":red_circle: *Deploy FAILED*\n*Repo:* ${{ github.repository }}\n*Branch:* ${{ github.ref_name }}\n*Run:* <${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}|View logs>"
          }
```

### Slack on Success

```yaml
notify-success:
  name: Notify Success
  runs-on: ubuntu-latest
  timeout-minutes: 2
  if: success()
  needs: [deploy-production]
  steps:
    - uses: slackapi/slack-github-action@v2
      with:
        webhook: ${{ secrets.SLACK_WEBHOOK_URL }}
        webhook-type: incoming-webhook
        payload: |
          {
            "text": ":white_check_mark: *Deploy SUCCESS*\n*Repo:* ${{ github.repository }}\n*Branch:* ${{ github.ref_name }}\n*Tag:* ${{ github.ref_type == 'tag' && github.ref_name || 'N/A' }}"
          }
```

### Notification Rules

```
✅ Уведомление при failure на production deploy
✅ Summary при успешном production deploy
✅ Ссылка на workflow run

❌ Уведомление на каждый push/PR (шум)
❌ Уведомление без ссылки на logs
```

---

## Dependency Update Automation

### Renovate Configuration

```json5
// renovate.json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "config:recommended",
    ":semanticCommitTypeAll(chore)",
    "group:recommended",
    "schedule:weekly"
  ],
  "labels": ["dependencies"],
  "vulnerabilityAlerts": {
    "enabled": true,
    "labels": ["security"]
  },
  "packageRules": [
    {
      "description": "Auto-merge patch updates with green CI",
      "matchUpdateTypes": ["patch"],
      "automerge": true,
      "automergeType": "pr",
      "platformAutomerge": true
    },
    {
      "description": "Group minor updates weekly",
      "matchUpdateTypes": ["minor"],
      "groupName": "minor-updates",
      "schedule": ["every weekend"]
    },
    {
      "description": "Major updates — manual review",
      "matchUpdateTypes": ["major"],
      "dependencyDashboardApproval": true
    },
    {
      "description": "GitHub Actions — auto-merge",
      "matchManagers": ["github-actions"],
      "automerge": true
    }
  ]
}
```

### Dependency Rules

```
✅ Renovate в каждом репозитории
✅ Auto-merge для patch с зелёным CI
✅ Weekly digest для minor updates
✅ Manual approval для major updates
✅ Vulnerability alerts → label "security"
✅ Lockfile обязателен в git

❌ Обновлять зависимости вручную
❌ Игнорировать vulnerability alerts
❌ Auto-merge major versions
```

---

## Container Registry

### GHCR (GitHub Container Registry) — единственный дефолт

```yaml
- uses: docker/login-action@v3
  with:
    registry: ghcr.io
    username: ${{ github.actor }}
    password: ${{ secrets.GITHUB_TOKEN }}
```

### Image Cleanup

```yaml
# .github/workflows/cleanup-registry.yml
name: Cleanup Registry

on:
  schedule:
    - cron: "0 2 * * 0"  # Воскресенье 02:00 UTC

jobs:
  cleanup:
    name: Delete Old Images
    runs-on: ubuntu-latest
    timeout-minutes: 10
    permissions:
      packages: write
    steps:
      - uses: actions/delete-package-versions@v5
        with:
          package-name: ${{ github.event.repository.name }}
          package-type: container
          min-versions-to-keep: 10
          delete-only-untagged-versions: true
```

### Docker Tag Strategy

| Контекст | Формат тега | Пример |
|----------|-------------|--------|
| Feature branch | `{branch}-{sha:7}` | `feature-auth-a1b2c3d` |
| Develop | `develop-{sha:7}` | `develop-a1b2c3d` |
| Main | `main-{sha:7}` | `main-a1b2c3d` |
| Release tag | `v{semver}` | `v1.2.3` |
| Release (major.minor) | `v{major}.{minor}` | `v1.2` |

### Registry Rules

```
✅ GHCR для всех GitHub-based проектов
✅ Хранить 10 последних tagged версий
✅ Удалять untagged еженедельно
✅ Immutable production tags (v1.2.3 не перезаписывается)

❌ Хранить все образы бесконечно
❌ Перезаписывать tagged production images
```

---

## Environment Configuration

### Environment Mapping

| Окружение | Branch | Trigger | Approval | Coolify |
|-----------|--------|---------|----------|---------|
| dev | feature/* | PR only (CI) | Нет | — |
| staging | develop | push | Нет | xpertnet |
| production | main + tag v* | push/manual | Environment Protection | kgdigit |

### GitHub Environment Protection (production)

```
Required reviewers:  1+
Wait timer:          0
Deployment branches: main, release/*
Secrets:             COOLIFY_KGDIGIT_TOKEN, DB_URL, DB_USERNAME, DB_PASSWORD
Variables:           COOLIFY_PROD_APP_UUID, PRODUCTION_URL
```

### GitHub Environment Protection (staging)

```
Required reviewers:  0
Deployment branches: develop
Secrets:             COOLIFY_XPERTNET_TOKEN, DB_URL, DB_USERNAME, DB_PASSWORD
Variables:           COOLIFY_STG_APP_UUID, STAGING_URL
```

---

## .dockerignore Template

```
.git
.github
.gitignore
.env
.env.*
!.env.example
node_modules
build
dist
.next
coverage
*.md
!README.md
.idea
.vscode
*.log
__pycache__
*.pyc
.pytest_cache
.dart_tool
.packages
**/test/
**/tests/
**/*.test.*
**/*.spec.*
**/src/test/
```

---

## Project Reconnaissance

### Обязательная разведка перед генерацией

**Шаг 1: Определить стек → выбрать Stack Profile**

| Обнаружен файл | Profile | Стековый скилл |
|----------------|---------|---------------|
| `build.gradle` + `spring-boot-starter` | spring-boot | backend-skills |
| `pom.xml` + `spring-boot-starter-parent` | spring-boot | backend-skills |
| `package.json` → `dependencies["next"]` | nextjs | nextjs-patterns |
| `pubspec.yaml` + `flutter` + `web/` | flutter-web | fsd-flutter |
| `pubspec.yaml` + `flutter` + `android/` | flutter-mobile | fsd-flutter |
| `requirements.txt` + `fastapi` | python-fastapi | — |
| `backend/` + `frontend/` dirs | monorepo | комбинация профилей |

**Шаг 2: Проверить артефакты стековых скиллов**

```
Для spring-boot (backend-skills):
  ✓ Dockerfile          → использовать как есть (multi-stage gradle → temurin)
  ✓ docker-compose.yml  → взять healthcheck path, порт, env vars
  ✓ .env.example        → взять список secrets для GitHub Secrets
  ✓ src/main/resources/db/migration/ → включить Flyway migrate job

Для nextjs (nextjs-patterns):
  ✓ next.config.*       → проверить output: 'standalone' (нужен для Docker)
  ✓ biome.json / .eslintrc* → определить lint tool
  ✓ package.json scripts → взять build/test/lint команды

Для flutter-web / flutter-mobile (fsd-flutter):
  ✓ pubspec.yaml        → определить Flutter версию, зависимости
  ✓ pubspec.lock        → должен быть в git (если нет — предупредить)
  ✓ android/app/build.gradle → проверить signing config
  ✓ web/                → если есть → flutter-web profile
  ✓ android/            → если есть → flutter-mobile profile (может быть оба)
```

**Шаг 3: Проверить существующие CI/CD**

```
- .github/workflows/*.yml → адаптировать, НЕ перезаписывать без подтверждения
- Если workflows есть → показать список и спросить: обновить или создать рядом?
```

**Шаг 4: Проверить структуру**

```
- Монорепо (backend/ + frontend/) → path-based triggers, отдельные CI workflows
- Один сервис                      → стандартный CI/CD
```

**Шаг 5: Проверить существующие инструменты**

```
- sonar-project.properties → интегрировать SonarQube (не заменять, добавить)
- .snyk                    → использовать Snyk вместо Trivy для SCA
- .eslintrc*               → ESLint вместо Biome для lint
- biome.json               → Biome (наш дефолт)
- .gitleaksignore          → Gitleaks уже настроен
```

**Шаг 6: Если нет Dockerfile — подсказать**

```
Нет Dockerfile для Spring Boot?
  → "Используйте backend-skills для генерации Dockerfile:
     'Создай Dockerfile для Spring Boot проекта'"

Нет Dockerfile для Next.js?
  → "Нужен Dockerfile с Next.js standalone output.
     Создать стандартный multi-stage Dockerfile?"

Нет Dockerfile для Flutter Web?
  → "Нужен Dockerfile с nginx для serving flutter build/web.
     Создать стандартный Dockerfile?"
```

### Reconnaissance Rules

```
✅ Определить Stack Profile перед генерацией
✅ Использовать параметры из стековых скиллов (порт, health path, user, env vars)
✅ Использовать существующий Dockerfile (не генерировать свой)
✅ Адаптировать lint tool под то что уже в проекте
✅ Если нет Dockerfile — направить к стековому скиллу

❌ Генерировать вслепую без анализа проекта
❌ Перезаписывать существующие workflows без подтверждения
❌ Генерировать Dockerfile (это зона ответственности стековых скиллов)
❌ Хардкодить health path не проверив docker-compose/application.yml
```

---

## Quick Reference: Generate CI/CD

При запросе "Создай CI/CD для {stack}" генерировать:

```
1.  .github/workflows/ci.yml                — CI (lint, test, security, build, push)
2.  .github/workflows/cd.yml                — CD (deploy staging → smoke → deploy prod)
3.  .github/workflows/rollback.yml           — Manual rollback
4.  .github/workflows/pr.yml                 — PR checks (conditional, actionlint, size label)
5.  .github/workflows/cleanup-registry.yml   — Scheduled image cleanup
6.  .github/workflows/reusable-docker.yml    — Reusable: Docker build & push
7.  .github/workflows/reusable-deploy.yml    — Reusable: Coolify deploy
8.  .github/workflows/reusable-smoke.yml     — Reusable: Smoke test
9.  .github/workflows/reusable-security.yml  — Reusable: Security scanning
10. .github/actions/setup-env/action.yml     — Composite: setup environment
11. .dockerignore                            — (если нет)
12. renovate.json                            — (если нет)
```

### При запросе отдельного компонента

| Запрос | Генерировать |
|--------|-------------|
| "Добавь security scan" | security jobs в ci.yml |
| "Настрой Docker build" | reusable-docker.yml + .dockerignore |
| "Добавь деплой на Coolify" | cd.yml + reusable-deploy.yml + reusable-smoke.yml |
| "Настрой Renovate" | renovate.json |
| "Добавь rollback" | rollback.yml |
| "Добавь уведомления" | notify jobs в cd.yml |
| "Добавь миграции в CI" | migrate job в cd.yml |
| "Настрой монорепо" | ci-backend.yml + ci-frontend.yml + path filters |
| "Добавь PR checks" | pr.yml + actionlint + size label |

---

## Global Rules

```
✅ Все секреты через GitHub Secrets (environment/org/repo level)
✅ Идемпотентный деплой (повторный запуск = тот же результат)
✅ Immutable artifacts (Docker tag не перезаписывается)
✅ Fail fast — первый failed stage останавливает пайплайн
✅ Concurrency control — один deploy на environment
✅ Timeout на каждый job
✅ Non-root в Docker контейнерах
✅ Health check после каждого deploy
✅ Lockfile в git
✅ SBOM при release
✅ Renovate для автообновления зависимостей
✅ Forward-compatible DB миграции
✅ actionlint для валидации workflow YAML
✅ Path filters для монорепо и docs-only changes

❌ Workflow файл >300 строк (разбить на reusable)
❌ Deploy без тестов
❌ Секреты в логах, build args, или коде
❌ latest тег в production
❌ git revert как rollback (передеплой артефакта)
❌ Retry для deploy и test jobs
❌ Cancel in-progress для deploy jobs
```
