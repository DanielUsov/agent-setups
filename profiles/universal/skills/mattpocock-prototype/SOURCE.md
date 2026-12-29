# Источник: mattpocock-prototype

- **Репозиторий:** https://github.com/mattpocock/skills
- **Исходный путь:** `skills/engineering/prototype/`
- **Исходное имя навыка:** `prototype`
- **Имя в коллекции:** `mattpocock-prototype`
- **Версия:** commit `558baad362af1352fb24c7998d758ba15ed8d581` (ветка `main`)
- **Дата импорта:** 2026-12-31

## Изменения и исключения

- Перенесены: `LOGIC.md`, `SKILL.md`, `UI.md`.
- Навык переименован из `prototype` в `mattpocock-prototype` из-за совпадения имени с навыком `prototype` из источника `emilkowalski/skills`; в `SKILL.md` изменено поле `name`.
- В `ask-matt/SKILL.md` (ссылки `/prototype`) и `wayfinder/SKILL.md` (вызов Skill tool) ссылки на переименованный навык обновлены.
- Остальное содержимое файлов не изменялось.
- Категория источника: `engineering` (входит в промотируемый плагин источника).
- Не переносились: `agents/openai.yaml` (клиентская конфигурация Codex; флаги вызова сохранены в `SKILL.md` там, где они заданы), лицензионные материалы, корневые и категорийные `README.md`, `.claude-plugin/`, `.agents/`, `.changeset/`, `.github/`, `.out-of-scope/`, `.git/`, `docs/`, `scripts/`, `package.json`, `package-lock.json`, `AGENTS.md`, `CHANGELOG.md`, `CONTRIBUTING.md`, `GLOSSARY.md`, `SCOPE.md`, `deprecated/` и остальные навыки источника.

## Зависимости

- Создаёт throwaway-прототип в проекте-потребителе; запуск через таск-раннер проекта (`pnpm`, `python`, `bun` и т.п.) или как одиночный HTML-файл.
- Внешних инструментов и скриптов не требуется.
- Связанные навыки коллекции: `ask-matt`, `wayfinder`.
- Совместимость: обычный `SKILL.md` с YAML-метаданными `name` и `description`; проверка в конкретных клиентах после сборки сетапа не проводилась.
