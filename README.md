# mess-systems/capabilities

Модульный каталог возможностей компании (capabilities) на ArchiMate 4 и открытых стандартах. Каталог связывает типовые требования из [mess-systems/requirements](https://github.com/mess-systems/requirements) и эталонные архитектуры из [mess-systems/blueprints](https://github.com/mess-systems/blueprints) с моделями в [mess-systems/linked-workspace](https://github.com/mess-systems/linked-workspace). Проект mess.systems.

## Зачем

Каждая возможность или процесс описаны один раз в виде модуля: зачем они нужны (Motivation), какие требования к ним относятся, какое типовое решение их реализует и каким путём к нему перейти (Plateau, Work Package). Модуль можно подключить к модели архитектуры целиком, а требования модуля автоматически распространяются на группы систем.

Модульный формат рассчитан на **все домены возможностей компании**. Каталог начинается с четырёх разделов:

1. управление ИТ и управление услугами;
2. инфраструктура, платформы и инженерия поставки;
3. кибербезопасность и безопасная разработка (DevSecOps);
4. управление ИИ и внедрение ИИ.

Дальше формат расширяется на другие домены: данные, продажи, продукт, финансы, HR и другие.

Состав каталога строится **только на открытых стандартах**: COBIT 7, ITIL (Version 5) и ITIL 4, NIST CSF 2.0, NIST SSDF, OWASP SAMM, NIST AI RMF, ISO/IEC 42001 и открытый DevSecOps Assessment Framework. Оглавление — в [`TAXONOMY.md`](TAXONOMY.md). Формат модуля описан в [`SCHEMA.md`](SCHEMA.md).

Первый пилот: [«Управление секретами»](pilots/secrets-management/process.md), модуль `M-SECRETS`.

## Структура

```text
README.md
TAXONOMY.md                  оглавление по открытым стандартам
SCHEMA.md                    формат модуля (ArchiMate 4)
LICENSE                      CC BY 4.0
processes/                   модули по разделам (добавляются по мере готовности)
  governance-service-management/   раздел 1: управление ИТ и управление услугами
  platform-delivery/               раздел 2: инфраструктура, платформы и инженерия поставки
  security-devsecops/              раздел 3: кибербезопасность и безопасная разработка
  ai-governance/                   раздел 4: управление ИИ и внедрение ИИ
pilots/
  secrets-management/
    process.md               описание процесса
    requirements-module.yaml манифест модуля: требования, группировки, модель
    requirements/            типовые требования в формате mess-systems/requirements
    reference-model.arch.json
mappings/                    привязка модулей к открытым стандартам (по мере готовности)
```

## Связь с mess-systems/requirements

- Типовые требования хранятся в формате каталога `requirements`: один файл `T-<DOM>-NNN.md` с YAML front matter по [`templates/typical-requirement.md`](https://github.com/mess-systems/requirements/blob/main/templates/typical-requirement.md).
- Модуль собирает требования в набор, как [`profiles/sets/*.yaml`](https://github.com/mess-systems/requirements/tree/main/profiles/sets), или в класс, как [`profiles/classes/*.yaml`](https://github.com/mess-systems/requirements/tree/main/profiles/classes).
- Проект принимает требования через [`adoption.yaml`](https://github.com/mess-systems/requirements/blob/main/adoption.yaml) в режимах `inherit`, `refine`, `waive`. Каталог возможностей это не меняет: он добавляет, **к каким элементам модели** относится требование.
- Требования пилота описаны в формате каталога `requirements`. Со временем они могут переехать в `requirements/catalog/`, а здесь останутся ссылки на их ID.
- ID требований пилота взяты по правилам каталога `requirements`: схема [`schema/requirement.schema.json`](https://github.com/mess-systems/requirements/blob/main/schema/requirement.schema.json) допускает только `<префикс>-<тип>-<NNN>`, где тип — код домена. Поэтому новые требования пилота получили свободные номера `T-IAM-036…T-IAM-041` (возможность `secrets` относится к домену `iam`) и `T-SEC-004`. Существующие `T-IAM-008`, `T-IAM-024…027` переиспользуются, а не дублируются.

## Связь с linked-workspace

- Типовое решение модуля — модель `.archjson`, которую открывают в linked-workspace: Motivation, компоненты решения, группировки и дорожная карта внедрения.
- Модуль подключается к модели: группировка (например, «Внешние системы») получает требования модуля, и они действуют на все системы внутри неё.
- Для этого в linked-workspace нужны метамодель ArchiMate 4 (Motivation, Strategy, Implementation & Migration), семантический `GROUPING` и импорт модулей `requirements`.
- Пока linked-workspace использует каталог типов ArchiMate 3.2, эталонная модель пилота с типами ArchiMate 4 не проходит `mess-arch validate:archjson`.

## Внешние стандарты и атрибуция

- [COBIT 7](https://www.isaca.org/resources/cobit) (ISACA, 19.11.2026) и [ITIL (Version 5)](https://www.peoplecert.org/browse-certifications/it-governance-and-service-management/ITIL-1/itil-5-foundation-version-50-4154) (PeopleCert) — основа разделов 1 и 2.
- [NIST CSF 2.0](https://www.nist.gov/cyberframework), [NIST SSDF](https://csrc.nist.gov/projects/ssdf), [OWASP SAMM](https://owaspsamm.org/model/) — основа раздела 3.
- [NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework), [ISO/IEC 42001:2023](https://www.iso.org/standard/81230.html) — основа раздела 4.
- [Jet-Security-Team/DevSecOps-Assessment-Framework](https://github.com/Jet-Security-Team/DevSecOps-Assessment-Framework) (DAF), команда DevSecOps АО «Инфосистемы Джет», — источник уровней зрелости 0–4 для пилота (`T-DEV-SM`, `T-PROD-SM`, `T-CODE-SECDN`).
- Лицензия DAF — Beer-Ware (Revision 42). Уведомление об авторстве сохраняется: «Команда DevSecOps АО "Инфосистемы Джет" <daf@jet.su> создала этот Фреймворк. До тех пор, пока вы видите это уведомление, вы можете делать с этими материалами все, что угодно».
- Тексты стандартов в каталоге не копируются: указываются только коды и названия практик, целей и категорий.
- ArchiMate® — зарегистрированный товарный знак The Open Group.

## Лицензия

Материалы репозитория распространяются по лицензии [CC BY 4.0](LICENSE). Атрибуция: «mess.systems capabilities (https://github.com/mess-systems/capabilities), CC BY 4.0».
