# Каталог capability Git Herder

Документы в этом каталоге описывают [Capability](../../../playbook/glossary/terms/capability.md)
продукта — устойчивые способности CLI, а не отдельные команды или user stories.
Трассировка к [бизнес-целям](../motivation/goals.md) — в каждом файле и в реестре
целей.

Файлы разложены по [ограниченным
контекстам](../../../playbook/glossary/terms/bounded-context.md) (подкаталоги).
Сквозные capability
в [`platform/`](platform/) обслуживают любую массовую операцию; прикладные — в
[`scm/`](scm/) (операции на [SCM-платформе](../../../glossary/terms/scm-platform.md))
и [`local/`](local/) (операции над локальными рабочими копиями на диске). Две
подмодели отбора — в
[единый отбор](platform/repository-selection.md).

## Сквозная платформа массового выполнения — `platform/`

Как Git Herder задаёт контекст, отбор, безопасность, сеть, вывод в терминал и
журнал для **всех** массовых команд и даёт
[готовность к ИИ-агенту](platform/agent-readiness.md).

| Capability | Файл |
| ---------- | ---- |
| Профили Git Herder | [profiles.md](platform/profiles.md) |
| Единый отбор для массовых операций | [repository-selection.md](platform/repository-selection.md) |
| Защита от случайных нежелательных изменений | [operation-preview.md](platform/operation-preview.md) |
| Отказоустойчивое выполнение массовых сетевых операций | [resilient-network-execution.md](platform/resilient-network-execution.md) |
| Обратная связь в терминале | [terminal-feedback.md](platform/terminal-feedback.md) |
| Трассировка выполнения | [operation-trace.md](platform/operation-trace.md) |
| Готовность к ИИ-агенту | [agent-readiness.md](platform/agent-readiness.md) |

## Операции на SCM-платформе — `scm/`

Чтение или изменение состояния репозиториев **на платформе** (API SCM). Вход —
**SCM-отбор** из [repository-selection.md](platform/repository-selection.md).

| Capability | Файл | Бизнес-цель |
| ---------- | ---- | ----------- |
| Массовое клонирование из SCM | [mass-clone.md](scm/mass-clone.md) | [BG-1](../motivation/goals.md#bg-1) |
| Отчёт о репозиториях в SCM | [scm-repository-reports.md](scm/scm-repository-reports.md) | [BG-2](../motivation/goals.md#bg-2) |
| Редактирование метаданных репозиториев на SCM | [scm-repository-metadata.md](scm/scm-repository-metadata.md) | [BG-4](../motivation/goals.md#bg-4) |

**Планируются** (цели есть, capability ещё не описаны): управление вебхуками
([BG-3](../motivation/goals.md#bg-3)).

## Операции над локальными рабочими копиями — `local/`

Действия **git** в workspace на диске. Вход — **локальный отбор** из
[repository-selection.md](platform/repository-selection.md). См. [local/README.md](local/README.md).

| Capability | Статус | Бизнес-цель |
| ---------- | ------ | ----------- |
| Публикация локальных рабочих копий в SCM | proposed | [BG-5](../motivation/goals.md#bg-5) |
| Массовое выполнение локальных git-операций | proposed | [BG-6](../motivation/goals.md#bg-6), [BG-7](../motivation/goals.md#bg-7), [BG-8](../motivation/goals.md#bg-8) |
| Двустороннее выравнивание рабочих копий | proposed | [BG-5](../motivation/goals.md#bg-5), [BG-6](../motivation/goals.md#bg-6) |

См. [publish-local-working-copies-to-scm.md](local/publish-local-working-copies-to-scm.md)
(первая публикация: API SCM, origin, push);
[mass-local-git-operations.md](local/mass-local-git-operations.md)
(pull, fetch, push в существующие remotes, merge, switch, remote);
[working-copy-exchange.md](local/working-copy-exchange.md)
(получение и отправка в одном прогоне).

Сквозная платформа (`platform/`) применяется к операциям в `scm/` и `local/` одинаково.
