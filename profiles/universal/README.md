# Профиль universal

Универсальный профиль для задач разработки ПО, не привязанных к конкретному стеку. Содержит 84 навыка из пяти сторонних источников. Все навыки — полные копии каталогов из `general/skills/` вместе с ресурсами и `SOURCE.md`; профиль включается целиком.

## Состав

| Источник | Навыков | Основные входы |
|---|---|---|
| [mattpocock/skills](https://github.com/mattpocock/skills) | 39 | `/ask-matt`, `/grill-with-docs`, `/to-spec`, `/to-tickets`, `/implement`, `/implement-spec`, `/tdd`, `/diagnosing-bugs`, `/code-review`, `/pr`, `/retro` |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | 22 | `/caveman`, `investigate-first`, `verify-and-stop`, `caveman-review`, `caveman-commit`, `caveman-setup` |
| [obra/superpowers](https://github.com/obra/superpowers) | 15 | `using-superpowers`, `brainstorming`, `writing-plans`, `executing-plans`, `subagent-driven-development`, `test-driven-development`, `systematic-debugging`, `requesting-code-review`, `finishing-a-development-branch` |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 7 | `ponytail`, `ponytail-review`, `/ponytail-task-to-pr` |
| [blader/humanizer](https://github.com/blader/humanizer) | 1 | `humanizer` |

Происхождение, версия и локальные изменения каждого навыка — в `skills/<name>/SOURCE.md`.

## Приоритеты при конфликтах

Навыки пяти источников описывают конкурирующие процессы и пересекающиеся правила. При конфликте действуют решения ниже. Они не переписывают инструкции навыков, а определяют, какой навык выбирать. `disable-model-invocation: true` во frontmatter навыка всегда имеет приоритет над любыми правилами автовызова.

### 1. Вызов навыков: model-invoked и user-invoked

- Навык с `disable-model-invocation: true` вызывается только пользователем по явной команде. Агент не запускает его сам и не трактует как автоматический шаг, даже если он подходит по смыслу; вместо этого он предлагает пользователю вызвать навык. Это относится к `ask-matt`, `grill-me`, `grill-with-docs`, `implement`, `implement-spec`, `to-spec`, `to-tickets`, `triage`, `wayfinder`, `retro`, `handoff`, `claude-handoff`, `ultracave`, `megacave`, `ponytail-task-to-pr` и всем остальным навыкам с этим полем.
- Правило `using-superpowers` об обязательном вызове применимо только к model-invoked навыкам; оно не разрешает обходить `disable-model-invocation`.
- Если пользователь не вызвал ни один user-invoked навык, агент работает с model-invoked навыками и предлагает нужную команду, а не подменяет её ближайшим автоматическим навыком.

### 2. Основной цикл «идея → релиз»

- По умолчанию используется цепочка mattpocock: `/grill-with-docs` → `/to-spec` → `/to-tickets` → `/implement` или `/implement-spec` → `/code-review` → `/pr`; завершает `/retro`. Шаги `/grill-with-docs`, `/to-spec`, `/to-tickets`, `/implement`, `/implement-spec`, `/retro` — user-invoked, поэтому агент предлагает их пользователю, а не запускает сам. `tdd`, `code-review` и `pr` — model-invoked.
- Цепочка obra (`brainstorming` → `writing-plans` → `executing-plans` или `subagent-driven-development` → `requesting-code-review` → `finishing-a-development-branch`) используется только по явному запросу пользователя. `brainstorming` не применяется как автоматический первый шаг для любой творческой задачи, несмотря на формулировку в его `description`.
- `wayfinder` и `software-factory` — отдельные пользовательские сценарии; они не смешиваются с основным циклом без явного запроса.
- Внутри выбранной цепочки используются только её артефакты и пути: mattpocock хранит спецификации и тикеты в issue tracker (`.scratch/<feature>/issues/` для локального трекера), obra — планы в `docs/superpowers/plans/`.

### 3. TDD

- По умолчанию — `tdd`: согласование seam с пользователем до первого теста, вертикальные срезы, рефакторинг вне цикла red → green.
- `test-driven-development` (obra) — только внутри obra-цепочки или по явному запросу. Если применимы оба навыка, выбирается `tdd`.

### 4. Отладка

- По умолчанию для сложных багов и регрессий — `diagnosing-bugs` (сначала tight feedback loop).
- `systematic-debugging` — только в obra-цепочке или по явному запросу (`NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST`, требует `test-driven-development`).
- `investigate-first` — для задач, где исправление не санкционировано (валидация, расследование): «no edit until one credible mechanism». Если расследование показывает, что нужна правка, выполняется переход к `diagnosing-bugs` (или obra-протоколу), а не правка под `investigate-first`.
- `verify-and-stop` (caveman) и `verification-before-completion` (obra) совместимы: `verify-and-stop` — для validation-only задач и финальной проверки критериев, `verification-before-completion` — перед заявлением о завершении, коммитом или PR.

### 5. Ревью

- По умолчанию в matt-цепочке — `code-review`: два параллельных субагента (Standards + Spec), требуется настроенный issue tracker через `/setup-matt-pocock-skills` и зафиксированная точка сравнения.
- В obra-цепочке — `requesting-code-review` и `receiving-code-review`: один субагент-ревьюер по `code-reviewer.md`.
- `ponytail-review`, `caveman-review`, `caveman-evidence-review` — по явному запросу или как часть соответствующего ponytail/caveman-сценария.
- `pr` формирует тело PR и не заменяет ревью.
- Если `code-review` недоступен из-за отсутствия настроенного трекера, агент сообщает об этом и предлагает `/setup-matt-pocock-skills`; как временный вариант по согласованию с пользователем допустим `requesting-code-review`.

### 6. Написание навыков и документации для агентов

- По умолчанию — `writing-for-agents`, включая `SKILL-MECHANICS.md`.
- `writing-skills` (obra, «NO SKILL WITHOUT A FAILING TEST FIRST», требует TDD) — только по явному запросу или внутри obra-цепочки.

### 7. Стилевые режимы

- `caveman`/`ultracave`/`megacave`, `ponytail` и `humanizer` взаимоисключающи и включаются только явной командой пользователя (например, `/caveman`, «caveman mode», «ponytail», запрос на humanizer). Агент не включает их самостоятельно.
- Фразы вроде «be brief» или «less tokens» без названия режима дают краткий ответ в текущем сообщении, но не включают `caveman` на всю сессию.
- Одновременно активен не более одного стилевого режима; при явном переключении предыдущий считается выключенным.
- `humanizer` — про редактуру текста, а не про смену стиля ответов агента; применять его к ответам в caveman/ponytail-режиме нельзя.
- `caveman-commit` задаёт только формат сообщения коммита и не включает caveman-режим для ответов.

### 8. Git, PR и завершение работы

- В obra-цепочке — `finishing-a-development-branch` (проверка тестов, варианты интеграции, очистка) вместе с `using-git-worktrees`.
- `ponytail-task-to-pr` — только по явной команде `/ponytail-task-to-pr`; он оставляет PR открытым и несовместим с одновременным запуском `finishing-a-development-branch`.
- `git-guardrails-claude-code` — только Claude Code (настраивает PreToolUse hook); в других клиентах не применяется.

### 9. Дубли и парные навыки

- `handoff` vs `claude-handoff`: `claude-handoff` — только в Claude Code, когда нужен фоновый агент (`claude --bg`); в остальных случаях `handoff`.
- `implement` — по одному тикету в отдельном контексте; `implement-spec` — вся спецификация как task graph с субагентами.
- `grill-me` vs `grill-with-docs`: в рабочем каталоге с репозиторием — `grill-with-docs` (ведёт `GLOSSARY.md`/ADR), без каталога — `grill-me`; оба используют `grilling`.

## Внешние зависимости и настройка

- Issue tracker и доменные документы для matt-навыков: один раз выполнить `/setup-matt-pocock-skills` в целевом репозитории (конфигурация трекера, метки triage, `docs/agents/domain.md`).
- `gh` CLI, авторизованный в GitHub, — для `/ponytail-task-to-pr`, `triage`, `to-spec`/`to-tickets` с GitHub-трекером, `wayfinder`.
- Claude Code: `git-guardrails-claude-code`, `claude-handoff`, hooks caveman-режима (учёт режима через hook работает только в клиентах с hooks; без него caveman сообщает режим без трекинга).
- Caveman Cloud: `caveman-setup` и `caveman-compress` обращаются к внешнему gateway/провайдеру модели и требуют переменных окружения `GATEWAY`, `CAVE_API_KEY`, `PROVIDER_KEYS`, `DASHBOARD`; секреты не коммитятся.
- Node.js и Graphviz (`dot`) — для `writing-skills/render-graphs.js` при рендеринге диаграмм.
- Доменные документы: `GLOSSARY.md` и ADR в `docs/adr/` или `src/*/docs/adr/` читаются matt-навыками, если существуют.

## Ограничения

- Навыки профиля — копии из `general/skills/`; при обновлении источника изменения вносятся в обе копии, чтобы профиль оставался согласованным с общей базой.
- Сценарии, требующие hooks, фоновых агентов или специфичных инструментов клиента, работают только в поддерживающем клиенте.
- Проверка выполнения в OpenCode и Claude Code для собранного сетапа не проводилась.
