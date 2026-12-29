# Источник: triage

- **Репозиторий:** https://github.com/mattpocock/skills
- **Исходный путь:** `skills/engineering/triage/`
- **Исходное имя навыка:** `triage`
- **Версия:** commit `558baad362af1352fb24c7998d758ba15ed8d581` (ветка `main`)
- **Дата импорта:** 2026-12-31

## Изменения и исключения

- Перенесены: `AGENT-BRIEF.md`, `OUT-OF-SCOPE.md`, `SKILL.md`.
- Содержимое файлов не изменялось.
- Категория источника: `engineering` (входит в промотируемый плагин источника).
- Не переносились: `agents/openai.yaml` (клиентская конфигурация Codex; флаги вызова сохранены в `SKILL.md` там, где они заданы), лицензионные материалы, корневые и категорийные `README.md`, `.claude-plugin/`, `.agents/`, `.changeset/`, `.github/`, `.out-of-scope/`, `.git/`, `docs/`, `scripts/`, `package.json`, `package-lock.json`, `AGENTS.md`, `CHANGELOG.md`, `CONTRIBUTING.md`, `GLOSSARY.md`, `SCOPE.md`, `deprecated/` и остальные навыки источника.

## Зависимости

- Требует настроенный issue tracker и соответствие triage-меток (см. `setup-matt-pocock-skills`); использует CLI трекера (для GitHub — `gh`).
- Вызывает Skill tool `grilling` и `domain-modeling`; читает `.out-of-scope/*.md`, `GLOSSARY.md` и ADR проекта-потребителя.
- Включает `AGENT-BRIEF.md` и `OUT-OF-SCOPE.md`; `disable-model-invocation: true` сохранён.
- Совместимость: обычный `SKILL.md` с YAML-метаданными `name` и `description`; проверка в конкретных клиентах после сборки сетапа не проводилась.
