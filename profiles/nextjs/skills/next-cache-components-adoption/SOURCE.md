# Источник: next-cache-components-adoption

- **Репозиторий:** https://github.com/vercel/next.js
- **Исходный путь:** `skills/next-cache-components-adoption/` (ветка `canary`)
- **Исходное имя навыка:** `next-cache-components-adoption`
- **Версия:** не установлена: локальная копия в `tmp/next-skills` не содержит метаданных Git; исходный путь соответствует ветке `canary` репозитория `vercel/next.js`
- **Дата импорта:** 2026-12-31

## Изменения и исключения

- Перенесены: `SKILL.md`, `references/dev-only-validations.md`, `references/per-page-decisions.md`.
- Markdown-ссылки на `next-dev-loop`, `next-partial-prefetching-adoption` и `next-cache-components-optimizer` заменены на относительные ссылки на локальные `SKILL.md`; команды `npx skills add ...` сохранены как fallback.
- Не переносились: корневые файлы репозитория, `.git`, `.github`, лицензионные материалы и другие навыки источника; каталог навыка перенесён полностью.

## Зависимости

- Требуется Next.js 16.3+ с App Router, запускаемое приложение, `next dev` и `next build`, а также браузер или Playwright для runtime-проверок.
- Опциональный `next-dev-loop` (и его `agent-browser`) используется для предпочтительной проверки в браузере.
- Для старых версий без встроенных документации может предлагаться `npx @next/codemod@latest agents-md`; это внешняя команда, требующая согласия пользователя.
- Связанные навыки коллекции: `next-dev-loop`, `next-partial-prefetching-adoption`, `next-cache-components-optimizer` в этом же профиле.
- Внешние скрипты в составе навыка не требуются.
- Совместимость: обычный `SKILL.md` с YAML-метаданными `name` и `description` и локальными reference-файлами; проверка в конкретных клиентах после сборки сетапа не проводилась.
