# Источник: loop-me

- **Репозиторий:** https://github.com/mattpocock/skills
- **Исходный путь:** `skills/in-progress/loop-me/`
- **Исходное имя навыка:** `loop-me`
- **Версия:** commit `558baad362af1352fb24c7998d758ba15ed8d581` (ветка `main`)
- **Дата импорта:** 2026-12-31

## Изменения и исключения

- Перенесены: `SKILL.md`.
- Содержимое файла не изменялось.
- Категория источника: `in-progress` (бета; не входит в промотируемый плагин источника и устанавливается отдельно).
- Не переносились: `agents/openai.yaml` (клиентская конфигурация Codex; флаги вызова сохранены в `SKILL.md` там, где они заданы), лицензионные материалы, корневые и категорийные `README.md`, `.claude-plugin/`, `.agents/`, `.changeset/`, `.github/`, `.out-of-scope/`, `.git/`, `docs/`, `scripts/`, `package.json`, `package-lock.json`, `AGENTS.md`, `CHANGELOG.md`, `CONTRIBUTING.md`, `GLOSSARY.md`, `SCOPE.md`, `deprecated/` и остальные навыки источника.

## Зависимости

- Stateful-сессия grilling; ссылается на `/grilling` (импортирован в коллекцию).
- Работает с `workflows/*.md` в рабочей директории потребителя; внешних инструментов нет.
- `argument-hint` и `disable-model-invocation: true` сохранены.
- Совместимость: обычный `SKILL.md` с YAML-метаданными `name` и `description`; проверка в конкретных клиентах после сборки сетапа не проводилась.
