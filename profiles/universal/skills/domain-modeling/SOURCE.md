# Источник: domain-modeling

- **Репозиторий:** https://github.com/mattpocock/skills
- **Исходный путь:** `skills/engineering/domain-modeling/`
- **Исходное имя навыка:** `domain-modeling`
- **Версия:** commit `558baad362af1352fb24c7998d758ba15ed8d581` (ветка `main`)
- **Дата импорта:** 2026-12-31

## Изменения и исключения

- Перенесены: `ADR-FORMAT.md`, `GLOSSARY-FORMAT.md`, `SKILL.md`.
- Содержимое файлов не изменялось.
- Категория источника: `engineering` (входит в промотируемый плагин источника).
- Не переносились: `agents/openai.yaml` (клиентская конфигурация Codex; флаги вызова сохранены в `SKILL.md` там, где они заданы), лицензионные материалы, корневые и категорийные `README.md`, `.claude-plugin/`, `.agents/`, `.changeset/`, `.github/`, `.out-of-scope/`, `.git/`, `docs/`, `scripts/`, `package.json`, `package-lock.json`, `AGENTS.md`, `CHANGELOG.md`, `CONTRIBUTING.md`, `GLOSSARY.md`, `SCOPE.md`, `deprecated/` и остальные навыки источника.

## Зависимости

- Включает локальные форматы `ADR-FORMAT.md` и `GLOSSARY-FORMAT.md`; ссылки на них разрешаются локально.
- Работает с `GLOSSARY.md`, `GLOSSARY-MAP.md` и `docs/adr/` проекта-потребителя; внешних инструментов нет.
- Связанные навыки коллекции: `grill-with-docs`, `triage`, `wayfinder`, `setup-matt-pocock-skills`, `improve-codebase-architecture`.
- Совместимость: обычный `SKILL.md` с YAML-метаданными `name` и `description`; проверка в конкретных клиентах после сборки сетапа не проводилась.
