# Источник: to-tickets

- **Репозиторий:** https://github.com/mattpocock/skills
- **Исходный путь:** `skills/engineering/to-tickets/`
- **Исходное имя навыка:** `to-tickets`
- **Версия:** commit `558baad362af1352fb24c7998d758ba15ed8d581` (ветка `main`)
- **Дата импорта:** 2026-12-31

## Изменения и исключения

- Перенесены: `SKILL.md`.
- Содержимое файла не изменялось.
- Категория источника: `engineering` (входит в промотируемый плагин источника).
- Не переносились: `agents/openai.yaml` (клиентская конфигурация Codex; флаги вызова сохранены в `SKILL.md` там, где они заданы), лицензионные материалы, корневые и категорийные `README.md`, `.claude-plugin/`, `.agents/`, `.changeset/`, `.github/`, `.out-of-scope/`, `.git/`, `docs/`, `scripts/`, `package.json`, `package-lock.json`, `AGENTS.md`, `CHANGELOG.md`, `CONTRIBUTING.md`, `GLOSSARY.md`, `SCOPE.md`, `deprecated/` и остальные навыки источника.

## Зависимости

- Требует настроенный issue tracker и triage-метки (см. `setup-matt-pocock-skills`).
- Для локального трекера пишет файлы в `.scratch/<feature>/issues/`; для GitHub/Linear и других использует их API/CLI по документации трекера.
- Использует `GLOSSARY.md` и ADR проекта-потребителя; `disable-model-invocation: true` сохранён.
- Совместимость: обычный `SKILL.md` с YAML-метаданными `name` и `description`; проверка в конкретных клиентах после сборки сетапа не проводилась.
