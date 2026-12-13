# Профиль продукта

[Профиль продукта][PRODUCT-PROFILE-TERM] Git Herder. Состав слотов — в таблицах
ниже. Как заполнять — в [принципе][PRODUCT-PROFILE-PRINCIPLE]. Файл собран из
[шаблона][PRODUCT-PROFILE-TEMPLATE].

## Слоты

| Слот                | Значение                                                                                                      |
| ------------------- | ------------------------------------------------------------------------------------------------------------- |
| Трекер              | GitHub Projects организации `git-herder`, доска <https://github.com/orgs/git-herder/projects/1>             |
| Единица учёта       | issue с типом `feature`                                                                                       |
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

## Роли и владельцы репозиториев

| Слот                   | Значение        |
| ---------------------- | --------------- |
| Каталог ролей плейбука | не подключён    |

| Репозиторий или группа  | Кто апрувит изменения                                                                          |
| ----------------------- | ---------------------------------------------------------------------------------------------- |
| все репозитории профиля | любой обладатель роли `Owner` в организации <https://github.com/git-herder>                   |

## Среды и поставка

| Слот              | Значение                  |
| ----------------- | ------------------------- |
| Среды             | не используются           |
| Артефакт поставки | GitHub Release            |
| Версионирование   | тег semver на `master`    |

## Виды контрактов

| Вид                  | Где живёт            |
| -------------------- | -------------------- |
| Контракт CLI-команды | `specifications/cli/` |

## Языки и нотация

| Язык или формат | Нотация        |
| --------------- | -------------- |
| Go              | канон языка Go |

## Числовые пороги

| Порог                        | Значение   |
| ---------------------------- | ---------- |
| Покрытие тестами по строкам | не ниже 70% |

<!-- LINKS -->

[PRODUCT-PROFILE-TERM]: ../../playbook/glossary/terms/product-profile.md
[PRODUCT-PROFILE-PRINCIPLE]: ../../playbook/principles/product-profile.md
[PRODUCT-PROFILE-TEMPLATE]: ../../playbook/templates/product-profile.md
[ARCHIMATE-MODEL-TERM]: ../../playbook/glossary/terms/archimate-model.md
[PRODUCT-INTENT-TERM]: ../../playbook/glossary/terms/product-intent.md
[ARCHITECTURE-DECISION-TERM]: ../../playbook/glossary/terms/architecture-decision.md
