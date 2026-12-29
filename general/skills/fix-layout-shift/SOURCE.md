# Источник: fix-layout-shift

- **Репозиторий:** https://github.com/emilkowalski/skills
- **Исходный путь:** `skills/fix-layout-shift/`
- **Исходное имя навыка:** `fix-layout-shift`
- **Версия:** commit `3ee2f065beba5b627beba0217d79d17b9c2a8423` (ветка `main`)
- **Дата импорта:** 2026-12-31

## Изменения и исключения

- Перенесены: `CATALOG.md`, `SKILL.md`.
- Содержимое файлов навыка не изменялось.
- Не переносились: корневые файлы репозитория (`README.md`, `performance-cheatsheet.md`, `ui-cheatsheet.md`), `.claude-plugin/`, `.git/`, `.gitattributes`, `.gitignore`, лицензионные материалы и другие навыки источника.

## Зависимости

- Для браузерного обхода требуется Playwright (`npm i -D playwright-core`, `npx playwright-core install chromium`) и, для склеивания before/after видео, `ffmpeg` в `PATH`.
- Без браузера допускается ручной разбор через DevTools и `CATALOG.md`.
- Внешние скрипты в составе навыка не требуются.
- Связанные навыки коллекции: `break-ui`, `emil-design-eng`, `improve-animations`.
- Совместимость: обычный `SKILL.md` с YAML-метаданными `name` и `description`; набор перенесён в `general/skills/`, поэтому относительные ссылки между навыками набора продолжают работать. Проверка в конкретных клиентах после сборки сетапа не проводилась.
