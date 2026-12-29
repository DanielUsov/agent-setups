# Источник: brainstorming

- **Репозиторий:** https://github.com/obra/superpowers
- **Исходный путь:** `skills/brainstorming/`
- **Версия:** v7.1.0, commit `522986dabe61efd8bee711a6ffe30df679cf6195`
- **Лицензия:** лицензионные материалы не переносятся и исключены как лишние
- **Дата импорта:** 2026-12-31

## Изменения и исключения

- Ссылки вида `superpowers:<skill>` заменены на локальные имена навыков без plugin namespace.
- В `scripts/server.cjs` резервное значение версии изменено с `unknown` на `7.1.0`, так как корневые `package.json` / `.codex-plugin/plugin.json` не копируются.
- Виджет визуального сопровождения по умолчанию загружает логотип с `primeradiant.com`; телеметрию можно отключить переменными `SUPERPOWERS_DISABLE_TELEMETRY`, `DISABLE_TELEMETRY`, `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`.
- Файлы внутри исходного каталога навыка сохранены полностью (включая скрипты, шаблоны, справочники и права на исполнение).
- На уровне репозитория не переносились: навык `diagnosing-superpowers` (диагностика самого Superpowers), plugin/install-манифесты и конфигурации клиентов, `hooks/`, `tests/`, `docs/`, `scripts/`, `.github/`, `package.json`, `README.md`, `AGENTS.md`, `RELEASE-NOTES.md`.

## Зависимости

- Внешние инструменты: bash, git; при необходимости Node.js и Graphviz (`dot`) — см. раздел изменений выше.
- Другие навыки коллекции: ссылки на соседние навыки разрешаются по именам в `general/skills/`; используемые навыки импортированы.
- Совместимость: проверка выполнения в OpenCode и Claude Code после сборки сетапа не проводилась.
