# Источник: next-cache-components-optimizer

- **Репозиторий:** https://github.com/vercel/next.js
- **Исходный путь:** `skills/next-cache-components-optimizer/` (ветка `canary`)
- **Исходное имя навыка:** `next-cache-components-optimizer`
- **Версия:** не установлена: локальная копия в `tmp/next-skills` не содержит метаданных Git; исходный путь соответствует ветке `canary` репозитория `vercel/next.js`
- **Дата импорта:** 2026-12-31

## Изменения и исключения

- Перенесены: `SKILL.md`, `reference/red-test-robustness.md`, `rig-template.md`, `test-template.md`.
- Markdown-ссылки на `next-cache-components-adoption` и `next-partial-prefetching-adoption` заменены на относительные ссылки на локальные `SKILL.md`.
- Не переносились: корневые файлы репозитория, `.git`, `.github`, лицензионные материалы и другие навыки источника; каталог навыка перенесён полностью.

## Зависимости

- Требуется Next.js 16.3+ с уже включённым Cache Components, `@next/playwright` `instant()` и production-совместимый браузерный rig/Playwright.
- Используются встроенные или онлайн-документация Next.js; внешние скрипты в составе навыка не требуются.
- Связанные навыки коллекции: `next-cache-components-adoption`, `next-partial-prefetching-adoption`, `next-partial-prefetching-optimizer` в этом же профиле.
- Совместимость: обычный `SKILL.md` с YAML-метаданными `name` и `description` и локальными reference-файлами; проверка в конкретных клиентах после сборки сетапа не проводилась.
