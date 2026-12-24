# Формат модуля процесса

Модуль процесса — одна папка `processes/<раздел>/<процесс>/` (для пилота `pilots/secrets-management/`) с описанием, манифестом, требованиями и типовой моделью.

```text
<процесс>/
  process.md                  описание процесса
  module.yaml                 манифест модуля
  requirements/T-<DOM>-NNN.md типовые требования (формат mess-systems/requirements)
  reference-model.arch.json   типовое решение для linked-workspace
```

Стандарт модели: **ArchiMate 4** (The Open Group, C260, апрель 2026). Проверка версии: [`archimate-version-check.md`](../../archimate-version-check.md). Если выйдет следующая версия, меняется поле `metamodel` в манифесте и каталог типов в linked-workspace; структура модуля остаётся прежней.

Название и место модуля в каталоге берутся из открытых стандартов (см. [`TAXONOMY.md`](TAXONOMY.md)); идентификатор модуля — `M-<источник>-<код>` или `M-<ТЕМА>` для сквозной темы, как `M-SECRETS`.

## 1. Манифест `module.yaml`

```yaml
id: M-SECRETS
title: Управление секретами
domain: security-devsecops
metamodel: archimate-4          # версия стандарта, подменяемая
status: draft
requirements:
  catalog: https://github.com/mess-systems/requirements
  release: 0.1.0
  items: [T-IAM-008, T-IAM-036]
groupings: []                   # правила привязки к группировкам, см. раздел 4
reference_model: reference-model.arch.json
standards: []                   # открытые стандарты: {standard, ids[]}
```

## 2. Элементы описания в `process.md`

### 2.1 Motivation
| Элемент | Что описывает в модуле |
|---|---|
| Stakeholder | кто заинтересован в процессе: владелец процесса, владельцы систем, безопасность, эксплуатация, разработка |
| Driver | что создаёт давление: утечки секретов, требования внешних проверок, рост числа интеграций |
| Assessment | оценка текущего состояния относительно драйвера |
| Goal | чего хотим достичь |
| Outcome | измеримый результат |
| Principle | общее правило проектирования |
| Requirement | проверяемое требование; в ArchiMate 4 сюда же относятся бывшие Constraint — требование, которое запрещает что-то (`requirementKind: constraint`) |

Отдельного элемента Constraint в ArchiMate 4 нет, поэтому запреты моделируются как Requirement.

Требования Motivation ссылаются на типовые требования `requirements` через свойство `requirementId` (например, `T-IAM-008`). Текст требования живёт в одном месте — в файле требования.

### 2.2 Решение: общие элементы и домены
ArchiMate 4 использует общие элементы поведения Process, Function, Event, Service, а также Role и Collaboration. Домен элемента виден по тому, кто его выполняет.

| Часть решения | Элементы |
|---|---|
| Кто выполняет | Business Actor, Role, Collaboration |
| Что делает процесс | Process, Function, Event, Service |
| Приложения | Application Component, Application Interface, Data Object |
| Технологии | Node, Device, System Software, Technology Interface, Artifact, Communication Network |
| Информация | Business Object, Data Object, Artifact |

### 2.3 Strategy (по необходимости)
Resource, Capability, Value Stream, Course of Action. Для процесса Capability отвечает на вопрос «что организация умеет делать», Course of Action — «какой подход выбран».

### 2.4 Implementation & Migration
| Элемент | Что описывает |
|---|---|
| Plateau | устойчивое состояние архитектуры: текущее, промежуточное, целевое |
| Assessment | разница между двумя Plateau (в ArchiMate 4 заменяет Gap) |
| Work Package | пакет работ с началом и концом |
| Deliverable | результат пакета работ |

Дорожная карта модуля: Plateau «как есть» -> Assessment -> Work Package -> Deliverable -> следующий Plateau -> ... -> целевой Plateau.

## 3. Связи

Используются связи ArchiMate: Composition, Aggregation, Assignment, Realization, Serving, Access, Influence, Triggering, Flow, Association, Specialization. У связи можно указать кратность (новое в ArchiMate 4), например «каждый Requirement реализуется хотя бы одним компонентом».

Основные связи модуля:
- Stakeholder -> Association -> Driver; Driver -> Association -> Assessment; Assessment -> Influence -> Goal.
- Goal -> Realization <- Outcome; Goal -> Realization <- Requirement (через декомпозицию цели).
- Requirement -> Realization <- элемент решения (Application Component, Process, Node).
- Requirement -> Aggregation <- Grouping (привязка требования к группировке).
- Work Package -> Realization -> Deliverable; Work Package -> Realization -> Plateau.

## 4. Семантический Grouping и наследование требований

`GROUPING` в модуле — элемент модели, а не рамка на одном виде. У группировки есть постоянный `id` и список членов, общий для всех видов.

### 4.1 Правила
1. Требование, принцип или ограничение (Requirement с `requirementKind: constraint`), привязанное к группировке связью Aggregation от группировки к требованию, **действует на все элементы — члены группировки**.
2. Вложенная группировка наследует требования родительской. Циклы запрещены.
3. Элемент может входить в несколько группировок и получает объединение их требований.
4. Наследование ничего не копирует в элемент: действующие требования вычисляются. У элемента видно, от какой группировки и какого модуля пришло каждое требование.
5. Исключение задаётся явно: требование проекта в `adoption.yaml` в режиме `waive` с причиной, владельцем и сроком пересмотра; уточнение — `refine` со ссылкой на уточняющие требования. Модуль не вводит своих режимов.
6. Членство в группировке — решение человека: агент может только предложить его через proposal.

### 4.2 Пример группировок для пилота
| Группировка | Кто входит | Что наследуется |
|---|---|---|
| `external-systems` | системы вне организации и интеграции с ними | запрет передачи секретов вне хранилища, именные учётные данные с датой окончания |
| `personal-data-systems` | системы, обрабатывающие персональные данные | секреты только из хранилища, ротация, журнал доступа к секретам |
| `ci-cd-pipelines` | конвейеры сборки и развёртывания | краткоживущие токены задания, сканирование секретов с блокировкой |

Подробно — в [`pilots/secrets-management/requirements-module.yaml`](pilots/secrets-management/requirements-module.yaml).

## 5. Типовая модель `reference-model.arch.json`

- Формат `.archjson` linked-workspace: `elements`, `relations`, `views`, без координат в элементах.
- Виды: «Мотивация», «Типовое решение», «Дорожная карта», при необходимости «Группировки и требования».
- Пока linked-workspace работает с каталогом 3.2, модель с типами ArchiMate 4 не пройдёт `mess-arch validate:archjson`. Она станет рабочей после обновления метамодели linked-workspace до ArchiMate 4.
