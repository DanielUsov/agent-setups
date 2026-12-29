# Источник: setup-matt-pocock-skills

- **Репозиторий:** https://github.com/mattpocock/skills
- **Исходный путь:** `skills/engineering/setup-matt-pocock-skills/`
- **Исходное имя навыка:** `setup-matt-pocock-skills`
- **Версия:** commit `558baad362af1352fb24c7998d758ba15ed8d581` (ветка `main`)
- **Дата импорта:** 2026-12-31

## Изменения и исключения

- Перенесены: `SKILL.md`, `domain.md`, `issue-tracker-github.md`, `issue-tracker-gitlab.md`, `issue-tracker-local.md`, `triage-labels.md`.
- Содержимое файлов не изменялось.
- Категория источника: `engineering` (входит в промотируемый плагин источника).
- Не переносились: `agents/openai.yaml` (клиентская конфигурация Codex; флаги вызова сохранены в `SKILL.md` там, где они заданы), лицензионные материалы, корневые и категорийные `README.md`, `.claude-plugin/`, `.agents/`, `.changeset/`, `.github/`, `.out-of-scope/`, `.git/`, `docs/`, `scripts/`, `package.json`, `package-lock.json`, `AGENTS.md`, `CHANGELOG.md`, `CONTRIBUTING.md`, `GLOSSARY.md`, `SCOPE.md`, `deprecated/` и остальные навыки источника.

## Зависимости

- Для GitHub нужен `gh`, для GitLab — `glab`; также поддерживается локальный трекер в `.scratch/`, а Jira/Linear описываются пользователем как freeform-процесс.
- Создаёт `docs/agents/issue-tracker.md`, `docs/agents/domain.md` и при наличии навыка `triage` — `docs/agents/triage-labels.md` в проекте-потребителе.
- Включает шаблоны `issue-tracker-github.md`, `issue-tracker-gitlab.md`, `issue-tracker-local.md`, `triage-labels.md`, `domain.md`; ссылки на них разрешаются локально.
- `disable-model-invocation: true` сохранён. Связанные навыки коллекции: `triage`, `to-spec`, `to-tickets`, `wayfinder`, `grill-with-docs`, `domain-modeling`, `code-review`, `implement-spec`.
- Совместимость: обычный `SKILL.md` с YAML-метаданными `name` и `description`; проверка в конкретных клиентах после сборки сетапа не проводилась.
