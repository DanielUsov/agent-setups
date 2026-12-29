# Источник: diagnosing-bugs

- **Репозиторий:** https://github.com/mattpocock/skills
- **Исходный путь:** `skills/engineering/diagnosing-bugs/`
- **Исходное имя навыка:** `diagnosing-bugs`
- **Версия:** commit `558baad362af1352fb24c7998d758ba15ed8d581` (ветка `main`)
- **Дата импорта:** 2026-12-31

## Изменения и исключения

- Перенесены: `SKILL.md`, `scripts/hitl-loop.template.sh`.
- Содержимое файлов не изменялось.
- Категория источника: `engineering` (входит в промотируемый плагин источника).
- Не переносились: `agents/openai.yaml` (клиентская конфигурация Codex; флаги вызова сохранены в `SKILL.md` там, где они заданы), лицензионные материалы, корневые и категорийные `README.md`, `.claude-plugin/`, `.agents/`, `.changeset/`, `.github/`, `.out-of-scope/`, `.git/`, `docs/`, `scripts/`, `package.json`, `package-lock.json`, `AGENTS.md`, `CHANGELOG.md`, `CONTRIBUTING.md`, `GLOSSARY.md`, `SCOPE.md`, `deprecated/` и остальные навыки источника.

## Зависимости

- Включает `scripts/hitl-loop.template.sh` (bash-шаблон; запускать через `bash`); требуется Bash.
- Читает `GLOSSARY.md` и ADR проекта-потребителя; использует git, тесты и инструменты проекта.
- Связанные навыки коллекции: `retro`, `improve-codebase-architecture`.
- Совместимость: обычный `SKILL.md` с YAML-метаданными `name` и `description`; проверка в конкретных клиентах после сборки сетапа не проводилась.
