# Источник: ask-matt

- **Репозиторий:** https://github.com/mattpocock/skills
- **Исходный путь:** `skills/engineering/ask-matt/`
- **Исходное имя навыка:** `ask-matt`
- **Версия:** commit `558baad362af1352fb24c7998d758ba15ed8d581` (ветка `main`)
- **Дата импорта:** 2026-12-31

## Изменения и исключения

- Перенесены: `PHASE-BOUNDARIES.md`, `SKILL.md`.
- Ссылки на навык `/prototype` заменены на `/mattpocock-prototype`, так как имя локального навыка изменено из-за совпадения с `prototype` из `emilkowalski/skills`.
- Остальное содержимое файлов не изменялось.
- Категория источника: `engineering` (входит в промотируемый плагин источника).
- Не переносились: `agents/openai.yaml` (клиентская конфигурация Codex; флаги вызова сохранены в `SKILL.md` там, где они заданы), лицензионные материалы, корневые и категорийные `README.md`, `.claude-plugin/`, `.agents/`, `.changeset/`, `.github/`, `.out-of-scope/`, `.git/`, `docs/`, `scripts/`, `package.json`, `package-lock.json`, `AGENTS.md`, `CHANGELOG.md`, `CONTRIBUTING.md`, `GLOSSARY.md`, `SCOPE.md`, `deprecated/` и остальные навыки источника.

## Зависимости

- Роутер по навыкам коллекции; ссылается на навыки, импортированные в `general/skills/`.
- `/clear` и `/compact` относятся к командам клиента и не являются навыками коллекции; `/handoff` соответствует навыку `handoff`.
- `disable-model-invocation: true` сохранён; относительная ссылка на `PHASE-BOUNDARIES.md` разрешается локально.
- Связанные навыки коллекции: `grill-with-docs`, `grill-me`, `grilling`, `handoff`, `mattpocock-prototype`, `to-spec`, `to-tickets`, `implement`, `implement-spec`, `tdd`, `code-review`, `pr`, `retro`, `triage`, `diagnosing-bugs`, `wayfinder`, `improve-codebase-architecture`, `domain-modeling`, `codebase-design`, `research`, `to-questionnaire`, `wizard`, `wait-what`, `teach`, `writing-for-agents`, `setup-matt-pocock-skills`.
- Совместимость: обычный `SKILL.md` с YAML-метаданными `name` и `description`; проверка в конкретных клиентах после сборки сетапа не проводилась.
