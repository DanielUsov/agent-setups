# Источник: правила ECC (common, typescript, react, web)

- **Тип компонента:** наборы правил (rules)
- **Репозиторий:** https://github.com/affaan-m/ECC
- **Исходные пути:** `rules/common/` (10 файлов), `rules/typescript/` (5), `rules/react/` (5), `rules/web/` (7)
- **Версия:** commit `e6e43109fa6c1226ccdfa479bb968d3fa311b21e` (`v2.2.3-3059-ge6e43109f`)
- **Дата импорта:** 2026-12-31

## Изменения и исключения

- Файлы перенесены в `general/rules/ecc/<набор>/` с сохранением имён и относительных ссылок `../common/...`.
- `common/agents.md` адаптирован: удалены упоминания плагина `ecc@ecc`, префикса `ecc:`, команды `/ecc:ecc-guide` и полного списка агентов; таблица и примеры приведены к агентам, импортированным в коллекцию.
- `common/git-workflow.md`: удалено примечание про ECC-установку и `includeCoAuthoredBy`; заменено общей рекомендацией следовать соглашению репозитория.
- `common/hooks.md`: пути `~/.claude/settings.json` и `TodoWrite` обозначены как пример клиента Claude Code с обобщённой формулировкой.
- `typescript/hooks.md`: путь настроек обобщён как пример клиента Claude Code.
- `web/hooks.md`: добавлено примечание, что примеры используют формат hooks Claude Code и адаптируются под целевой клиент.
- `react/patterns.md`: ссылки на отсутствующие в коллекции навыки `skills/frontend-patterns/SKILL.md` и `skills/accessibility/SKILL.md` заменены на существующий `profiles/react/skills/react-patterns/SKILL.md` и агента `a11y-architect`.
- `react/testing.md`: удалены ссылки на отсутствующие навыки `e2e-testing` и `react-testing`; оставлена общая рекомендация использовать Playwright/Cypress и существующую тестовую инфраструктуру проекта.
- Не переносились правила других языков и стеков (`angular`, `arkts`, `cpp`, `csharp`, `dart`, `fsharp`, `golang`, `java`, `kotlin`, `nuxt`, `perl`, `php`, `python`, `react-native`, `ruby`, `rust`, `swift`, `vue`) и `rules/README.md` с инструкциями установки ECC.
- Лицензионные материалы не переносились.

## Зависимости и ограничения

- Относительные ссылки внутри наборов (`../common/...`, `./hooks.md`) сохранены и работают в структуре `general/rules/ecc/`.
- Ссылки на агентов (`planner`, `code-reviewer`, `security-reviewer`, `tdd-guide` и др.) соответствуют субагентам в `general/agents/`; `react-reviewer` и `react-build-resolver` находятся в `profiles/react/agents/`.
- Примеры hooks используют формат Claude Code; клиентские привязки событий не создавались, для других клиентов требуется адаптация через `adapters/`.
- `common/development-workflow.md` рекомендует Context7 и Exa как внешние инструменты; они не входят в коллекцию и должны предоставляться средой выполнения или подключаться как MCP-серверы.
