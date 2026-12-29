# Источник: wayfinder

- **Репозиторий:** https://github.com/mattpocock/skills
- **Исходный путь:** `skills/engineering/wayfinder/`
- **Исходное имя навыка:** `wayfinder`
- **Версия:** commit `558baad362af1352fb24c7998d758ba15ed8d581` (ветка `main`)
- **Дата импорта:** 2026-12-31

## Изменения и исключения

- Перенесены: `SKILL.md`.
- Вызов Skill tool с `"prototype"` заменён на `"mattpocock-prototype"` в соответствии с локальным именем импортированного навыка.
- Остальное содержимое файла не изменялось.
- Категория источника: `engineering` (входит в промотируемый плагин источника).
- Не переносились: `agents/openai.yaml` (клиентская конфигурация Codex; флаги вызова сохранены в `SKILL.md` там, где они заданы), лицензионные материалы, корневые и категорийные `README.md`, `.claude-plugin/`, `.agents/`, `.changeset/`, `.github/`, `.out-of-scope/`, `.git/`, `docs/`, `scripts/`, `package.json`, `package-lock.json`, `AGENTS.md`, `CHANGELOG.md`, `CONTRIBUTING.md`, `GLOSSARY.md`, `SCOPE.md`, `deprecated/` и остальные навыки источника.

## Зависимости

- Требует настроенный issue tracker и его wayfinding-операции (см. `setup-matt-pocock-skills`); при отсутствии настройки используется локальный markdown-трекер.
- Запускает субагентов и использует git-ветки; вызывает `research`, `mattpocock-prototype`, `grilling`, `domain-modeling` (все импортированы в коллекцию).
- `disable-model-invocation: true` сохранён.
- Совместимость: обычный `SKILL.md` с YAML-метаданными `name` и `description`; проверка в конкретных клиентах после сборки сетапа не проводилась.
