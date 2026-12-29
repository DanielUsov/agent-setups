# Источник: implement-spec

- **Репозиторий:** https://github.com/mattpocock/skills
- **Исходный путь:** `skills/engineering/implement-spec/`
- **Исходное имя навыка:** `implement-spec`
- **Версия:** commit `558baad362af1352fb24c7998d758ba15ed8d581` (ветка `main`)
- **Дата импорта:** 2026-12-31

## Изменения и исключения

- Перенесены: `SKILL.md`.
- Содержимое файла не изменялось.
- Категория источника: `engineering` (входит в промотируемый плагин источника).
- Не переносились: `agents/openai.yaml` (клиентская конфигурация Codex; флаги вызова сохранены в `SKILL.md` там, где они заданы), лицензионные материалы, корневые и категорийные `README.md`, `.claude-plugin/`, `.agents/`, `.changeset/`, `.github/`, `.out-of-scope/`, `.git/`, `docs/`, `scripts/`, `package.json`, `package-lock.json`, `AGENTS.md`, `CHANGELOG.md`, `CONTRIBUTING.md`, `GLOSSARY.md`, `SCOPE.md`, `deprecated/` и остальные навыки источника.

## Зависимости

- Требует настроенный issue tracker (см. `setup-matt-pocock-skills`), субагентов, git worktrees и веток.
- Вызывает Skill tool `tdd` и `code-review`; при закрытии работы через PR открывает и обновляет draft PR.
- `disable-model-invocation: true` сохранён.
- Совместимость: обычный `SKILL.md` с YAML-метаданными `name` и `description`; проверка в конкретных клиентах после сборки сетапа не проводилась.
