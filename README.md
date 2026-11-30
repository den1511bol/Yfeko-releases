# Yfeko-releases

## Сборка APK без публикации исходников

Workflow `.github/workflows/build-apk.yml` (запуск вручную: Actions → Run workflow) клонирует приватный `Lotify.bot`
и собирает Android-APK. Исходников здесь нет, они существуют только на временной машине сборки.

Нужен один секрет: **`SOURCE_TOKEN`** — fine-grained токен GitHub с правом *Contents: Read-only* только на `Lotify.bot`
(Settings → Secrets and variables → Actions). Публикация релиза идёт встроенным токеном этого репозитория.

Разработчик: @yfeeeee
