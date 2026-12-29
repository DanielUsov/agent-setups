# Источник: software-factory

- **Репозиторий:** https://github.com/mattpocock/skills
- **Исходный путь:** `skills/in-progress/software-factory/`
- **Исходное имя навыка:** `software-factory`
- **Версия:** commit `558baad362af1352fb24c7998d758ba15ed8d581` (ветка `main`)
- **Дата импорта:** 2026-12-31

## Изменения и исключения

- Перенесены: `EXAMPLE-TASKS.md`, `GIT-HOSTS.md`, `OBSERVABILITY-PLATFORMS.md`, `RUNNERS.md`, `SKILL.md`, `TICKET-TRACKERS.md`.
- Содержимое файлов не изменялось.
- Категория источника: `in-progress` (бета; не входит в промотируемый плагин источника и устанавливается отдельно).
- Не переносились: `agents/openai.yaml` (клиентская конфигурация Codex; флаги вызова сохранены в `SKILL.md` там, где они заданы), лицензионные материалы, корневые и категорийные `README.md`, `.claude-plugin/`, `.agents/`, `.changeset/`, `.github/`, `.out-of-scope/`, `.git/`, `docs/`, `scripts/`, `package.json`, `package-lock.json`, `AGENTS.md`, `CHANGELOG.md`, `CONTRIBUTING.md`, `GLOSSARY.md`, `SCOPE.md`, `deprecated/` и остальные навыки источника.

## Зависимости

- Справочник по терминологии; включает `EXAMPLE-TASKS.md`, `TICKET-TRACKERS.md`, `GIT-HOSTS.md`, `RUNNERS.md`, `OBSERVABILITY-PLATFORMS.md`.
- Локальные ссылки на эти файлы разрешаются; внешних инструментов и скриптов нет.
- `disable-model-invocation: true` сохранён.
- Совместимость: обычный `SKILL.md` с YAML-метаданными `name` и `description`; проверка в конкретных клиентах после сборки сетапа не проводилась.
