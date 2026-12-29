# Источник: writing-for-agents

- **Репозиторий:** https://github.com/mattpocock/skills
- **Исходный путь:** `skills/productivity/writing-for-agents/`
- **Исходное имя навыка:** `writing-for-agents`
- **Версия:** commit `558baad362af1352fb24c7998d758ba15ed8d581` (ветка `main`)
- **Дата импорта:** 2026-12-31

## Изменения и исключения

- Перенесены: `SKILL-MECHANICS.md`, `SKILL.md`.
- Содержимое файла не изменялось.
- Категория источника: `productivity` (входит в промотируемый плагин источника).
- Не переносились: `agents/openai.yaml` (клиентская конфигурация Codex; флаги вызова сохранены в `SKILL.md` там, где они заданы), лицензионные материалы, корневые и категорийные `README.md`, `.claude-plugin/`, `.agents/`, `.changeset/`, `.github/`, `.out-of-scope/`, `.git/`, `docs/`, `scripts/`, `package.json`, `package-lock.json`, `AGENTS.md`, `CHANGELOG.md`, `CONTRIBUTING.md`, `GLOSSARY.md`, `SCOPE.md`, `deprecated/` и остальные навыки источника.

## Зависимости

- Практическое руководство по написанию документов для агентов; включает `SKILL-MECHANICS.md` (локальная ссылка разрешается).
- Внешних инструментов нет; субагенты упоминаются как концепция границ контекста.
- Совместимость: обычный `SKILL.md` с YAML-метаданными `name` и `description`; проверка в конкретных клиентах после сборки сетапа не проводилась.
