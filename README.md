# Git Herder — замысел продукта

**Git Herder** — открытая CLI-утилита для массовых операций над git-репозиториями на
[SCM-платформах](../../glossary/terms/scm-platform.md) и над локальными рабочими копиями этих
репозиториев. Продукт снимает рутину при работе с большими наборами репозиториев
в микросервисных и модульных системах. Когда работа идёт через ИИ-агента, это
[готовность к ИИ-агенту](capability/platform/agent-readiness.md).

Команда: `git-herder`, синонимы: `githerder`, `gherd`.

Слой мотивации — [бизнес-цели](../../playbook/glossary/terms/business-goal.md),
[бизнес-драйверы](../../playbook/glossary/terms/business-driver.md) и
[стейкхолдеры](../../playbook/glossary/terms/stakeholder.md):
<!-- markdownlint-disable MD060 -->
| Раздел                                                     | Файл                                                       |
| ---------------------------------------------------------- | ---------------------------------------------------------- |
| Стейкхолдеры                                               | [motivation/stakeholders.md](motivation/stakeholders.md) |
| Бизнес-драйверы                                            | [motivation/drivers.md](motivation/drivers.md)           |
| Бизнес-цели                                                | [motivation/goals.md](motivation/goals.md)               |
| [Capability](../../playbook/glossary/terms/capability.md) | [capability/README.md](capability/README.md) (каталог по контекстам) |

[Профиль продукта](../../playbook/glossary/terms/product-profile.md) этого
репозитория — [product-profile/index.md](product-profile/index.md).

## Вне области продукта

- рефакторинг кода и управление зависимостями между репозиториями (кроме операций
git и SCM API);
- хостинг SCM и замена GitLab, GitHub и других платформ;
- долговременное хранение секретов (учётные данные — через переменные окружения
или средства ОС).
