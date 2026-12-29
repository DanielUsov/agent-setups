# Источник: caveman-compress

- **Репозиторий:** https://github.com/JuliusBrussee/caveman
- **Исходный путь:** `skills/caveman-compress/`
- **Исходное имя навыка:** `caveman-compress`
- **Версия:** plugin `5.1.0`, commit `95227c7c981aa64e97c2398cb3d704e2612fe4b7` (после тега `v5.1.0`)
- **Дата импорта:** 2026-12-31

## Изменения и исключения

- Перенесены `SKILL.md` и runtime-скрипты: `scripts/__init__.py`, `scripts/__main__.py`, `scripts/cli.py`, `scripts/compress.py`, `scripts/detect.py`, `scripts/validate.py`.
- Не переносились: `README.md`, `SECURITY.md` (документация вне инструкций навыка), `scripts/benchmark.py` (служебный бенчмарк, зависящий от исключённых тестовых фикстур), а также корневые файлы репозитория, `.git`, `.github`, манифесты плагинов, `tests/`, `evals/`, лицензионные материалы и остальные навыки источника.

## Зависимости

- Требуется Python 3.10 или новее.
- Для сжатия нужен настроенный провайдер: `claude` CLI, Anthropic SDK с `ANTHROPIC_API_KEY`, `codex` CLI, `opencode` или OpenAI-совместимый endpoint (переменные описаны в `SKILL.md` и скриптах).
- Сжатие отправляет текст файла выбранному провайдеру; скрипты отказываются обрабатывать файлы с признаками секретов.
- Другие навыки коллекции не требуются.
- Совместимость: обычный `SKILL.md` с YAML-метаданными `name` и `description`; проверка в конкретных клиентах после сборки сетапа не проводилась.
