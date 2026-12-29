# Источник: next-partial-prefetching-adoption

- **Репозиторий:** https://github.com/vercel/next.js
- **Исходный путь:** `skills/next-partial-prefetching-adoption/` (ветка `canary`)
- **Исходное имя навыка:** `next-partial-prefetching-adoption`
- **Версия:** не установлена: локальная копия в `tmp/next-skills` не содержит метаданных Git; исходный путь соответствует ветке `canary` репозитория `vercel/next.js`
- **Дата импорта:** 2026-12-31

## Изменения и исключения

- Перенесены: `SKILL.md`, `rig-template.md`.
- Markdown-ссылки на `next-cache-components-adoption`, `next-dev-loop` и `next-cache-components-optimizer` заменены на относительные ссылки на локальные `SKILL.md`; команды `npx skills add ...` сохранены как fallback.
- Не переносились: корневые файлы репозитория, `.git`, `.github`, лицензионные материалы и другие навыки источника; каталог навыка перенесён полностью.

## Зависимости

- Требуется Next.js 16.3+, уже включённый Cache Components с проходящей сборкой, production-режим и браузер или Playwright для сохранения существующего prefetched UI.
- Опциональный `next-dev-loop` используется для навигаций и чтения dev overlay; для него нужен `agent-browser`.
- Может предлагаться `npx @next/codemod@latest agents-md` для старых версий без встроенных документации; команда требует согласия пользователя.
- Связанные навыки коллекции: `next-cache-components-adoption`, `next-dev-loop`, `next-cache-components-optimizer` в этом же профиле.
- Внешние скрипты в составе навыка не требуются.
- Совместимость: обычный `SKILL.md` с YAML-метаданными `name` и `description` и локальными reference-файлами; проверка в конкретных клиентах после сборки сетапа не проводилась.
