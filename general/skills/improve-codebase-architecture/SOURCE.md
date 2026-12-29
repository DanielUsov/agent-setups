# Источник: improve-codebase-architecture

- **Репозиторий:** https://github.com/mattpocock/skills
- **Исходный путь:** `skills/engineering/improve-codebase-architecture/`
- **Исходное имя навыка:** `improve-codebase-architecture`
- **Версия:** commit `558baad362af1352fb24c7998d758ba15ed8d581` (ветка `main`)
- **Дата импорта:** 2026-12-31

## Изменения и исключения

- Перенесены: `HTML-REPORT.md`, `SKILL.md`.
- Содержимое файлов не изменялось.
- Категория источника: `engineering` (входит в промотируемый плагин источника).
- Не переносились: `agents/openai.yaml` (клиентская конфигурация Codex; флаги вызова сохранены в `SKILL.md` там, где они заданы), лицензионные материалы, корневые и категорийные `README.md`, `.claude-plugin/`, `.agents/`, `.changeset/`, `.github/`, `.out-of-scope/`, `.git/`, `docs/`, `scripts/`, `package.json`, `package-lock.json`, `AGENTS.md`, `CHANGELOG.md`, `CONTRIBUTING.md`, `GLOSSARY.md`, `SCOPE.md`, `deprecated/` и остальные навыки источника.

## Зависимости

- Использует `codebase-design`, `grilling` и `domain-modeling` (импортированы в коллекцию), а также `GLOSSARY.md` и `docs/adr/` проекта-потребителя.
- HTML-отчёт строится по `HTML-REPORT.md`; локальных скриптов нет.
- `disable-model-invocation: true` сохранён.
- Совместимость: обычный `SKILL.md` с YAML-метаданными `name` и `description`; проверка в конкретных клиентах после сборки сетапа не проводилась.
