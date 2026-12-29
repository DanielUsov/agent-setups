# Источник: субагенты ECC

- **Тип компонента:** субагенты (Markdown с YAML-frontmatter)
- **Репозиторий:** https://github.com/affaan-m/ECC
- **Исходный путь:** `agents/<name>.md`
- **Версия:** commit `e6e43109fa6c1226ccdfa479bb968d3fa311b21e`
- **Дата импорта:** 2026-12-31

## Состав

Перенесены 23 субагента из `tmp/ECC/agents/`:
`a11y-architect`, `agent-evaluator`, `architect`, `build-error-resolver`,
`code-architect`, `code-explorer`, `code-reviewer`, `code-simplifier`,
`comment-analyzer`, `commit-reviewer`, `database-reviewer`, `doc-updater`,
`docs-lookup`, `e2e-runner`, `performance-optimizer`, `planner`,
`pr-test-analyzer`, `refactor-cleaner`, `security-reviewer`,
`silent-failure-hunter`, `tdd-guide`, `type-design-analyzer`,
`typescript-reviewer`.

## Изменения и исключения

- Удалены зависимости от плагинных префиксов `ecc:` и MCP-инструментов, пути
  клиента (`~/.claude`, `CLAUDE.md` и т.п.) и ссылки на отсутствующие навыки и
  команды коллекции.
- `docs-lookup` переведён на инструменты `Read, Grep, Glob, WebFetch, WebSearch`
  с опциональным использованием Context7.
- Удалена лицензионная атрибуция Supabase.
- Frontmatter оставлен в формате Claude Code (`name`, `description`, `tools`,
  `model`): поля `tools`/`model` являются клиентской привязкой и при сборке
  сетапа для других клиентов игнорируются или адаптируются.
- Не переносились: остальные субагенты источника, лицензионные материалы,
  клиентские привязки плагинов и манифесты установки.

## Зависимости

- Работают автономно; отдельные субагенты ссылаются на навыки коллекции
  (`using-superpowers`, `tdd` и др.) по смысловым именам.
- Внешние инструменты: стандартные Read/Grep/Glob/Bash; для `docs-lookup`
  опционально Context7 MCP.
