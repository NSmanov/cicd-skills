# CI/CD Pipelines Skill

Claude Code skill для генерации production-ready CI/CD конфигураций GitHub Actions. Опишите свой стек — skill сгенерирует все необходимые workflows.

---

## Совместимость со стековыми скиллами

Этот skill работает в связке с:

| Скилл | Что даёт для CI/CD |
|-------|-------------------|
| **backend-skills** | Dockerfile, docker-compose, .env.example, health path, порт, Flyway миграции |
| **nextjs-patterns** | Паттерны Next.js App Router, build/test команды |
| **fsd-flutter** | Flutter build/test команды, Android signing, pubspec.lock |

**cicd-pipelines** генерирует только CI/CD файлы (`.github/`). Dockerfile, docker-compose, .env создаются стековыми скиллами.

---

## Использование

### Полный CI/CD для проекта

```
Создай CI/CD для Spring Boot проекта с деплоем на Coolify
```

```
Настрой GitHub Actions для Next.js с staging и production
```

```
Создай пайплайн для Flutter Web приложения
```

```
Настрой CI для монорепо с backend и frontend
```

### Отдельные компоненты

```
Добавь security scanning в существующий пайплайн
Настрой Renovate для автообновления зависимостей
Добавь rollback workflow
Добавь PR checks с actionlint
```

---

## Что генерируется

```
.github/
├── workflows/
│   ├── ci.yml                  # lint → test → security → build → push + summary
│   ├── cd.yml                  # deploy staging → smoke → deploy prod + summary
│   ├── pr.yml                  # conditional CI, actionlint, PR size
│   ├── rollback.yml            # manual rollback via workflow_dispatch
│   ├── cleanup-registry.yml    # weekly cleanup Docker images
│   ├── reusable-docker.yml     # reusable: Docker build & push
│   ├── reusable-deploy.yml     # reusable: Coolify deploy + health check
│   ├── reusable-smoke.yml      # reusable: smoke test
│   └── reusable-security.yml   # reusable: Trivy + OWASP DC + CodeQL + Gitleaks
├── actions/
│   └── setup-env/
│       └── action.yml          # composite: Java/Node/Flutter/Python setup
├── .dockerignore               # (если нет)
└── renovate.json               # (если нет)
```

### Production-tested паттерны

Skill включает паттерны, проверенные на реальных проектах:

- **JaCoCo PR Comment** — автоматический отчёт покрытия в PR (Spring Boot)
- **npm audit** — security scan для Node.js зависимостей
- **NVD DB caching** — OWASP DC за 1-2 мин вместо 10
- **$GITHUB_STEP_SUMMARY** — красивый summary в GitHub UI
- **continue-on-error стратегия** — feature branches могут фейлиться, main/develop — strict
- **Docker image verification** — проверка образа после build
- **OWASP suppressions.xml** — подавление false positives
- **Два варианта CD** — отдельный cd.yml (complex) или deploy job в ci.yml (simple)

---

## Security Stack

| Инструмент | Категория | Стеки |
|-----------|-----------|-------|
| **Trivy** | SCA + Container + SBOM | Все |
| **OWASP Dependency-Check** | Deep SCA (NVD) | Java (с NVD_API_KEY) |
| **CodeQL** | SAST | Java, TypeScript, Python |
| **Gitleaks** | Secret Detection | Все |

---

## Deploy Target

| Окружение | Coolify Instance | Trigger |
|-----------|-----------------|---------|
| staging | xpertnet | push to develop |
| production | kgdigit | tag v* / manual approval |

---

## Stack Profiles

Skill автоматически определяет стек при разведке проекта:

| Файл | Profile | Security |
|------|---------|----------|
| `build.gradle` + Spring Boot | spring-boot | Trivy + OWASP DC + CodeQL + Gitleaks |
| `package.json` + Next.js | nextjs | Trivy + CodeQL + Gitleaks |
| `pubspec.yaml` + web/ | flutter-web | Trivy + Gitleaks |
| `pubspec.yaml` + android/ | flutter-mobile | Trivy + Gitleaks |
| `requirements.txt` + FastAPI | python-fastapi | Trivy + CodeQL + Gitleaks |
| backend/ + frontend/ | monorepo | per-service profiles |

---

## License

MIT
