# Источник: handoff

- **Репозиторий:** https://github.com/mattpocock/skills
- **Исходный путь:** `skills/productivity/handoff/`
- **Исходное имя навыка:** `handoff`
- **Версия:** commit `558baad362af1352fb24c7998d758ba15ed8d581` (ветка `main`)
- **Дата импорта:** 2026-12-31

## Изменения и исключения

- Перенесены: `SKILL.md`.
- Содержимое файла не изменялось.
- Категория источника: `productivity` (входит в промотируемый плагин источника).
- Не переносились: `agents/openai.yaml` (клиентская конфигурация Codex; флаги вызова сохранены в `SKILL.md` там, где они заданы), лицензионные материалы, корневые и категорийные `README.md`, `.claude-plugin/`, `.agents/`, `.changeset/`, `.github/`, `.out-of-scope/`, `.git/`, `docs/`, `scripts/`, `package.json`, `package-lock.json`, `AGENTS.md`, `CHANGELOG.md`, `CONTRIBUTING.md`, `GLOSSARY.md`, `SCOPE.md`, `deprecated/` и остальные навыки источника.

## Зависимости

- Сохраняет документ во временную директорию ОС (`$TMPDIR`, иначе `/tmp`; в Windows `%TEMP%`), а не в рабочую директорию.
- `argument-hint` и `disable-model-invocation: true` сохранены; внешних инструментов нет.
- Совместимость: обычный `SKILL.md` с YAML-метаданными `name` и `description`; проверка в конкретных клиентах после сборки сетапа не проводилась.
