# Источник: tdd

- **Репозиторий:** https://github.com/mattpocock/skills
- **Исходный путь:** `skills/engineering/tdd/`
- **Исходное имя навыка:** `tdd`
- **Версия:** commit `558baad362af1352fb24c7998d758ba15ed8d581` (ветка `main`)
- **Дата импорта:** 2026-12-31

## Изменения и исключения

- Перенесены: `SKILL.md`, `mocking.md`, `tests.md`.
- Содержимое файлов не изменялось.
- Категория источника: `engineering` (входит в промотируемый плагин источника).
- Не переносились: `agents/openai.yaml` (клиентская конфигурация Codex; флаги вызова сохранены в `SKILL.md` там, где они заданы), лицензионные материалы, корневые и категорийные `README.md`, `.claude-plugin/`, `.agents/`, `.changeset/`, `.github/`, `.out-of-scope/`, `.git/`, `docs/`, `scripts/`, `package.json`, `package-lock.json`, `AGENTS.md`, `CHANGELOG.md`, `CONTRIBUTING.md`, `GLOSSARY.md`, `SCOPE.md`, `deprecated/` и остальные навыки источника.

## Зависимости

- Вызывает Skill tool `codebase-design`; читает `GLOSSARY.md` и ADR проекта-потребителя.
- Включает `mocking.md` и `tests.md`; локальные ссылки на них разрешаются.
- Связанные навыки коллекции: `implement`, `implement-spec`, `code-review`.
- Совместимость: обычный `SKILL.md` с YAML-метаданными `name` и `description`; проверка в конкретных клиентах после сборки сетапа не проводилась.
