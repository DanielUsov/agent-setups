# Источник: ask-emil

- **Репозиторий:** https://github.com/emilkowalski/skills
- **Исходный путь:** `skills/ask-emil/`
- **Исходное имя навыка:** `ask-emil`
- **Версия:** commit `3ee2f065beba5b627beba0217d79d17b9c2a8423` (ветка `main`)
- **Дата импорта:** 2026-12-31

## Изменения и исключения

- Перенесены: `SKILL.md`.
- Содержимое файлов навыка не изменялось.
- Не переносились: корневые файлы репозитория (`README.md`, `performance-cheatsheet.md`, `ui-cheatsheet.md`), `.claude-plugin/`, `.git/`, `.gitattributes`, `.gitignore`, лицензионные материалы и другие навыки источника.

## Зависимости

- `disable-model-invocation: true` сохранён.
- Навык-роутер ссылается на остальные навыки набора: `ui-research`, `prototype`, `pick-ui-library`, `emil-design-eng`, `choreograph`, `gestures`, `animate-expo`, `ask-sonner`, `break-ui`, `improve-animations`, `mobile-native`, `fix-layout-shift`, `learn-taste`, `apple-design`, `animation-vocabulary`, `write-swift`; все они импортированы в `general/skills/`.
- Обозначения вида `/ui-research` и `/improve-animations review` сохранены в исходном виде как принятые в источнике имена/режимы навыков.
- Внешние инструменты и скрипты не требуются.
- Совместимость: обычный `SKILL.md` с YAML-метаданными `name` и `description`; набор перенесён в `general/skills/`, поэтому относительные ссылки между навыками набора продолжают работать. Проверка в конкретных клиентах после сборки сетапа не проводилась.
