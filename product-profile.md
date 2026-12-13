# Профиль продукта

[Профиль продукта][PRODUCT-PROFILE-TERM] Git Herder. Здесь записаны трекер,
нотация, карта репозиториев, роли, ветка и пороги этого продукта. Как заполнять
— в [принципе][PRODUCT-PROFILE-PRINCIPLE]. Файл собран из
[шаблона][PRODUCT-PROFILE-TEMPLATE].

## Слоты

| Слот                | Значение                                                                                                      |
| ------------------- | ------------------------------------------------------------------------------------------------------------- |
| Трекер              | GitHub Projects организации `git-herder`, доска <https://github.com/orgs/git-herder/projects/1>             |
| Нотация архитектуры | [ArchiMate][ARCHIMATE-MODEL-TERM]                                                                             |
| Основная ветка      | `master`                                                                                                      |

## Карта репозиториев

| Имя              | Вид         | Назначение                                                                 |
| ---------------- | ----------- | -------------------------------------------------------------------------- |
| `documentation`  | группа      | Контейнер документации, не git-репозиторий                                 |
| `product-intent` | репозиторий | [Замысел продукта][PRODUCT-INTENT-TERM]; входит в группу `documentation` |
| `specifications` | репозиторий | Прикладные спецификации; входит в группу `documentation`                  |
| `architecture`   | репозиторий | Архитектурная модель; входит в группу `documentation`                     |
| `ADR`            | репозиторий | [Architecture Decision][ARCHITECTURE-DECISION-TERM]                        |
| `playbook`       | репозиторий | Правила работы и словарь методологии                                       |
| `glossary`       | репозиторий | Язык продукта                                                              |
| `application`    | репозиторий | Прикладной код                                                             |

## Кто апрувит изменения профиля

Любой обладатель роли `Owner` в организации <https://github.com/git-herder>.

## Числовые пороги

Не задано.

<!-- LINKS -->

[PRODUCT-PROFILE-TERM]: ../../playbook/glossary/terms/product-profile.md
[PRODUCT-PROFILE-PRINCIPLE]: ../../playbook/principles/product-profile.md
[PRODUCT-PROFILE-TEMPLATE]: ../../playbook/templates/product-profile.md
[ARCHIMATE-MODEL-TERM]: ../../playbook/glossary/terms/archimate-model.md
[PRODUCT-INTENT-TERM]: ../../playbook/glossary/terms/product-intent.md
[ARCHITECTURE-DECISION-TERM]: ../../playbook/glossary/terms/architecture-decision.md
