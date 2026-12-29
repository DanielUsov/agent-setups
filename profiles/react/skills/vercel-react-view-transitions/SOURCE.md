# Источник: vercel-react-view-transitions

- **Репозиторий:** https://github.com/vercel-labs/agent-skills
- **Исходный путь:** `skills/react-view-transitions/`
- **Исходное имя навыка:** `vercel-react-view-transitions`
- **Версия:** metadata `1.0.0`, commit `18e8440f8e9eebe072fe1617bf19af957e942a97` (ветка `main`)
- **Дата импорта:** 2026-12-31

## Изменения и исключения

- Каталог переименован из `react-view-transitions` в `vercel-react-view-transitions` в соответствии с `name` из frontmatter.
- `SKILL.md` и файлы `references/` перенесены без изменений.
- В `REFERENCE.md` исправлены относительные ссылки на справочные файлы: `<file>.md` заменено на `references/<file>.md`, а `../SKILL.md` — на `SKILL.md`, чтобы скомпилированный документ работал из корня навыка.
- Не переносились: `README.md` навыка, `metadata.json` (метаданные сборки), корневые файлы репозитория, `.git`, другие навыки источника и лицензионные материалы.

## Зависимости

- Внешние инструменты и скрипты не требуются.
- Другие навыки коллекции не требуются.
- Рекомендации рассчитаны на React 19.3+ (без Next.js) либо на Next.js App Router со встроенным React canary; поддержка браузеров зависит от View Transition API.
- Совместимость: обычный `SKILL.md` с YAML-метаданными `name` и `description`; проверка в конкретных клиентах после сборки сетапа не проводилась.
