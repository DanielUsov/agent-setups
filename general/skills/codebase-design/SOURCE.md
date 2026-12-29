# Источник: codebase-design

- **Репозиторий:** https://github.com/mattpocock/skills
- **Исходный путь:** `skills/engineering/codebase-design/`
- **Исходное имя навыка:** `codebase-design`
- **Версия:** commit `558baad362af1352fb24c7998d758ba15ed8d581` (ветка `main`)
- **Дата импорта:** 2026-12-31

## Изменения и исключения

- Перенесены: `DEEPENING.md`, `DESIGN-IT-TWICE.md`, `SKILL.md`.
- Содержимое файлов не изменялось.
- Категория источника: `engineering` (входит в промотируемый плагин источника).
- Не переносились: `agents/openai.yaml` (клиентская конфигурация Codex; флаги вызова сохранены в `SKILL.md` там, где они заданы), лицензионные материалы, корневые и категорийные `README.md`, `.claude-plugin/`, `.agents/`, `.changeset/`, `.github/`, `.out-of-scope/`, `.git/`, `docs/`, `scripts/`, `package.json`, `package-lock.json`, `AGENTS.md`, `CHANGELOG.md`, `CONTRIBUTING.md`, `GLOSSARY.md`, `SCOPE.md`, `deprecated/` и остальные навыки источника.

## Зависимости

- Справочник по deep modules; `DEEPENING.md` и `DESIGN-IT-TWICE.md` разрешаются локально.
- `DESIGN-IT-TWICE.md` запускает параллельных субагентов с чистым контекстом; используется `GLOSSARY.md` проекта-потребителя.
- Связанные навыки коллекции: `tdd`, `improve-codebase-architecture`, `setup-ts-deep-modules`.
- Совместимость: обычный `SKILL.md` с YAML-метаданными `name` и `description`; проверка в конкретных клиентах после сборки сетапа не проводилась.
