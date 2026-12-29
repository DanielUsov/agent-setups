# Источник: ponytail

- **Репозиторий:** https://github.com/DietrichGebert/ponytail
- **Исходный путь:** `skills/ponytail/`
- **Исходное имя навыка:** `ponytail`
- **Версия:** commit `c01848810e995f356b91dfcf5d1d24fa8c5dda67` (ветка `main`)
- **Дата импорта:** 2026-12-31

## Изменения и исключения

- `SKILL.md` перенесён без изменений.
- Не переносились: корневые файлы репозитория (`README.md`, `AGENTS.md`, `INSTALL.md`, `CHANGELOG.md`, `package.json` и др.), `.git/`, `.github/`, клиентские манифесты и адаптеры (Claude Code, Codex, Cursor, Windsurf, Cline, Qoder, Kiro, OpenCode, pi и др.), `hooks/`, `scripts/`, `docs/`, `benchmarks/`, `assets/`, лицензионные материалы и остальные навыки источника.
- Hooks источника не переносились: они привязаны к событиям конкретных клиентов и не требуются для работы навыка. Автоматическая активация режима в начале сессии, отслеживание переключений `/ponytail`, статусная строка и band в этой коллекции не входят в комплект.
- Категория источника: плагин `ponytail`; команды и правило источника импортированы отдельно в `general/commands/` и `general/rules/`.

## Зависимости

- Внешние инструменты и скрипты не требуются.
- Связанные компоненты коллекции: `general/skills/ponytail-review/`, `general/skills/ponytail-audit/`, `general/skills/ponytail-debt/`, `general/skills/ponytail-gain/`, `general/skills/ponytail-help/`, `general/skills/ponytail-task-to-pr/`, `general/rules/ponytail.md`, команды `general/commands/ponytail*.md`.
- Совместимость: обычный `SKILL.md` с YAML-метаданными `name` и `description`; проверка в конкретных клиентах после сборки сетапа не проводилась.
