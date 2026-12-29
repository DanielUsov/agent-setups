# Источник: next-bundle-optimizer

- **Репозиторий:** https://github.com/vercel/next.js
- **Исходный путь:** `skills/next-bundle-optimizer/` (ветка `canary`)
- **Исходное имя навыка:** `next-bundle-optimizer`
- **Версия:** не установлена: локальная копия в `tmp/next-skills` не содержит метаданных Git; исходный путь соответствует ветке `canary` репозитория `vercel/next.js`
- **Дата импорта:** 2026-12-31

## Изменения и исключения

- Перенесены: `SKILL.md`, `references/client-dependencies.md`, `references/fix-patterns.md`, `references/graph-methods.md`.
- Markdown-ссылки на `next-cache-components-optimizer`, `next-partial-prefetching-optimizer` и `next-dev-loop` заменены на относительные ссылки на локальные `SKILL.md`; команды `npx skills add ...` сохранены как fallback.
- Не переносились: корневые файлы репозитория, `.git`, `.github`, лицензионные материалы и другие навыки источника; каталог навыка перенесён полностью.

## Зависимости

- Требуется установленный Next.js CLI с командами `next analyze` и `next analyze export`, а также installed Next.js schema `next/analyze/graph-v1.schema.json`.
- Для runtime-проверок используется `next-dev-loop` (требует `agent-browser`) или другой браузерный инструмент.
- Связанные навыки коллекции: `next-cache-components-optimizer`, `next-partial-prefetching-optimizer`, `next-dev-loop` в этом же профиле.
- Внешние скрипты в составе навыка не требуются.
- Совместимость: обычный `SKILL.md` с YAML-метаданными `name` и `description` и локальными reference-файлами; проверка в конкретных клиентах после сборки сетапа не проводилась.
