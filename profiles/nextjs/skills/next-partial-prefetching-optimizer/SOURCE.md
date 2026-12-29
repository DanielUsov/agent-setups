# Источник: next-partial-prefetching-optimizer

- **Репозиторий:** https://github.com/vercel/next.js
- **Исходный путь:** `skills/next-partial-prefetching-optimizer/` (ветка `canary`)
- **Исходное имя навыка:** `next-partial-prefetching-optimizer`
- **Версия:** не установлена: локальная копия в `tmp/next-skills` не содержит метаданных Git; исходный путь соответствует ветке `canary` репозитория `vercel/next.js`
- **Дата импорта:** 2026-12-31

## Изменения и исключения

- Перенесены: `SKILL.md`, `reference/red-test-robustness.md`, `rig-template.md`.
- `SKILL.md` и reference-файлы перенесены без изменений; ссылок на связанные навыки в виде GitHub URL, требующих переписывания, нет.
- Не переносились: корневые файлы репозитория, `.git`, `.github`, лицензионные материалы и другие навыки источника; каталог навыка перенесён полностью.

## Зависимости

- Требуется Next.js 16.3+ с уже принятыми Cache Components и Partial Prefetching, `@next/playwright` `instant()` и production-совместимый браузерный rig/Playwright.
- Используются встроенные или онлайн-документация Next.js; внешние скрипты в составе навыка не требуются.
- Связанные навыки коллекции: `next-cache-components-adoption`, `next-cache-components-optimizer`, `next-partial-prefetching-adoption` в этом же профиле.
- Совместимость: обычный `SKILL.md` с YAML-метаданными `name` и `description` и локальными reference-файлами; проверка в конкретных клиентах после сборки сетапа не проводилась.
