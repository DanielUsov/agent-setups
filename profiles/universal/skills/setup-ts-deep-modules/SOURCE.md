# Источник: setup-ts-deep-modules

- **Репозиторий:** https://github.com/mattpocock/skills
- **Исходный путь:** `skills/in-progress/setup-ts-deep-modules/`
- **Исходное имя навыка:** `setup-ts-deep-modules`
- **Версия:** commit `558baad362af1352fb24c7998d758ba15ed8d581` (ветка `main`)
- **Дата импорта:** 2026-12-31

## Изменения и исключения

- Перенесены: `SKILL.md`, `dependency-cruiser.config.cjs`.
- Содержимое файлов не изменялось.
- Категория источника: `in-progress` (бета; не входит в промотируемый плагин источника и устанавливается отдельно).
- Не переносились: `agents/openai.yaml` (клиентская конфигурация Codex; флаги вызова сохранены в `SKILL.md` там, где они заданы), лицензионные материалы, корневые и категорийные `README.md`, `.claude-plugin/`, `.agents/`, `.changeset/`, `.github/`, `.out-of-scope/`, `.git/`, `docs/`, `scripts/`, `package.json`, `package-lock.json`, `AGENTS.md`, `CHANGELOG.md`, `CONTRIBUTING.md`, `GLOSSARY.md`, `SCOPE.md`, `deprecated/` и остальные навыки источника.

## Зависимости

- Требует пакетный менеджер проекта (`pnpm`, `yarn`, `bun` или `npm`) и установку пакета `dependency-cruiser` в devDependencies.
- Включает `dependency-cruiser.config.cjs`, который копируется в корень проекта-потребителя как `.dependency-cruiser.cjs`.
- Вызывает Skill tool `codebase-design` (импортирован в коллекцию); `disable-model-invocation: true` сохранён.
- Совместимость: обычный `SKILL.md` с YAML-метаданными `name` и `description`; проверка в конкретных клиентах после сборки сетапа не проводилась.
